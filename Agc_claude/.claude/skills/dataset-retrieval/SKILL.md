---
name: dataset-retrieval
description: Guidance for retrieving data from dataset names using func_adl and ServiceX, producing a cached fileset ready for coffea processing.
---

# Dataset Retrieval

## Overview

This skill provides the necessary information to take an existing analysis pipeline up until the point where the datasets to process, and the variables and selections needed downstream, have been decided. It builds a `func_adl` query, delivers it with `ServiceX`, and produces a `fileset` dictionary of cached file locations ready to be handed off to `coffea` for processing.

## Existing analysis pipeline and what you should have

At this point in the analysis pipeline, you should have:

- A dictionary (e.g. `input_files`) mapping each dataset category (observed data, the signal process, and each background process) to a list of file paths/URLs or rucio dataset identifiers.
- Knowledge of the name of the tree in the input files (e.g. `"mini"`), and which branches/columns are available.
- Knowledge of the event-level selection needed to define the final state under study (e.g. requiring a specific number of leptons or jets), and of every variable needed downstream: quantities used to compute the discriminating variable, quantities used for event weighting (Monte Carlo weight, scale factors), and any systematic variations that should be computed at the query stage rather than later (e.g. because the ingredients needed for the variation would otherwise have to be carried through the whole pipeline unnecessarily).
- Global settings decided earlier in the pipeline, such as whether to bypass ServiceX's local cache (e.g. `IGNORE_CACHE`).

## Core workflow

1. Write a function that builds a `func_adl` query: select the tree, apply the event-level selection, and select the dictionary of output columns (including any systematics computed at this stage).
2. Build a bundle/list of `Sample` entries, one per dataset category, each pointing at that category's files and using the same query.
3. Call `servicex.deliver()` once on the bundle to retrieve/cache the data.
4. Turn the `results` returned by `deliver` into a `fileset` dictionary in the format `coffea` expects, and print it to confirm the data are ready.

Below are explanations of the steps in more detail.

## Write the func_adl query

Define a function named to describe what it selects (e.g. `get_<object>_query`), taking no arguments, and returning the query object:

```python
def get_<object>_query():
    """Performs event selection with func_adl transformer: <describe the event-level cut>.
    Also selects all columns needed further downstream for processing & histogram filling.
    """
    from servicex import query as q
    return q.FuncADL_Uproot().FromTree('<tree_name>')\
        .Where(lambda event: <event-level selection expression>).Select(
        lambda e: {
            "<output_column_1>": e.<branch_1>,
            "<output_column_2>": e.<branch_2>,
            # ... every column needed downstream ...
            # systematic variations that are simple functions of other branches
            "<systematic_variation_name>": <expression combining branches, e.g. e.branch_a * e.branch_b * 1.1>,
        }
    )
```

Guidelines:
- Use `q.FuncADL_Uproot().FromTree(<tree_name>)` for flat ROOT ntuples (this is the AGC-style workflow used here). If the input files are instead ATLAS xAOD PHYSLITE/PHYS derivations, use the `servicex` skill instead, which covers `FuncADLQueryPHYSLITE`/`FuncADLQueryPHYS` and the xAOD data model.
- The `.Where(...)` here is an event-level filter that runs before column selection; keep it to the minimal cut needed to define the final state (e.g. exact object multiplicity). Do not attempt signal/background discrimination here — that happens later in the analysis, once the data has been processed with `coffea`.
- `.Select(...)` must return a single flat dictionary of column names; never return a nested dictionary.
- Every column later needed by the discriminating-variable calculation, the event weighting, or the histogram filling must be listed in the output dictionary — only these columns are shipped back for downstream processing.
- Compute cheap systematic variations directly in this dictionary when they are simple algebraic combinations of other output columns (e.g. a scale factor's up/down variation), so unnecessary intermediate columns don't need to be carried downstream.

If a simpler, expression-based alternative is preferred for flat ntuples with straightforward branch names and no object-level filtering, an `UprootRaw` query can be used instead of `func_adl`:

```python
def get_<object>_query_uproot_raw():
    """Performs event selection with uproot-raw transformer: <describe the event-level cut>."""
    from servicex import query as q
    return q.UprootRaw([{'treename': '<tree_name>',
                         'expressions': ['<output_column_1>', '<output_column_2>', ...],
                         'aliases': { '<output_column>': '<branch_name_or_expression>', ... }
                        }])
```

`expressions` lists every output column name, and `aliases` maps any column whose name differs from the branch name (or that is a derived expression, such as a product of scale factors) to that expression string. Prefer `func_adl`'s `FuncADL_Uproot` when there is meaningful event-level filtering to apply via `.Where`; use `UprootRaw` when the selection is simple/expression-only and no lambda-based filtering is needed.

If both approaches are implemented, decide which to use with a boolean flag defined among the earlier global settings (e.g. `USE_SERVICEX_UPROOT_RAW`), and pick the query accordingly:

```python
query = get_<object>_query_uproot_raw() if USE_SERVICEX_UPROOT_RAW else get_<object>_query()
```

## Build the bundle and deliver with ServiceX

Use the query and the dictionary of input files/dataset names decided earlier to build a `ServiceX` bundle. Each dataset category becomes one `Sample`:

```python
import servicex

bundle = {
    'General': {'Delivery': 'LocalCache'},
    'Sample': [
        {
            'Name': ds_name,
            'Query': query,
            'Dataset': servicex.dataset.FileList(input_files[ds_name]),
            'IgnoreLocalCache': IGNORE_CACHE,
        }
        for ds_name in input_files.keys()
    ],
}
```

Replace `input_files` with whatever variable holds the dictionary mapping dataset category names to lists of files/DIDs. Use `servicex.dataset.FileList(...)` when datasets are given as explicit file paths/URLs; use `servicex.dataset.Rucio(<did>)` instead when a dataset is identified by a rucio DID.

Time and execute the delivery:

```python
import time
t0 = time.time()

results = servicex.deliver(bundle)
fileset = {name: {"files": results[name], "metadata": {"dataset_name": name}} for name in results}

print(f"execution took {time.time() - t0:.2f} seconds")
```

## Confirm the fileset

Print the `fileset` object in its own step to confirm that every dataset category resolved to a set of cached file locations:

```python
fileset
```

This `fileset` dictionary is what should be handed off next (e.g. to the `coffea-processing` skill) — its keys are the dataset category names, and each value has `"files"` (the cached file locations returned by ServiceX) and `"metadata"` (containing at least `"dataset_name"`, used downstream to identify which category of events is being processed).
