# AGC with LLMs

This repository is a harness for testing how well Claude (via the `claude` CLI)
can implement pieces of an [Analysis Grand Challenge](https://agc.readthedocs.io/)
(AGC) physics analysis pipeline — ServiceX data retrieval, coffea processing,
histogram plotting, and cabinetry fitting/statistics. It lets you point Claude
at one step of that pipeline (or a chained sequence of steps), capture
everything it does in a sandboxed working directory, and store the
query/output/result for later inspection, comparison, or replay — either as a
single one-off prompt or as many repeated trials run in a controlled,
reproducible way.

There are two entry points, depending on whether you want to interactively
drive one prompt at a time or run a batch of repeated/chained trials:

- **`claude_controller.py`** — an interactive, menu-driven REPL for sending
  one query to Claude at a time, inspecting the result, and managing a
  JSONL archive of prompts.
- **`study_manager.py`** — a CLI for running a *study*: N independent (or
  sequential) trials of a predefined query (or chain of queries) against a
  clean sandbox, with generated files and results automatically organized
  into per-iteration output directories.

Both scripts drive Claude through `Agc_claude/run_automate.sh`, which invokes
`claude -p "<prompt>"` **inside an apptainer container** whose only visible
filesystem is the `Agc_claude/` directory (bind-mounted at `/workspace`).
This means Claude cannot see or touch anything outside of `Agc_claude/`
(including the rest of this repo, your `$HOME`, or the host OAuth session),
which makes every run reproducible and safe to repeat unattended. Furthermore, 
Claude is only allowed to create and modify files side of the `Claude_Sandbox/` 
subdirectory of `Agc_claude`.  Auth is via a long-lived token 
(`claude setup-token`), read either from `$CLAUDE_CODE_OAUTH_TOKEN`
 or from `~/.config/agc-claude/oauth_token`.

**Both `claude_controller.py` and `study_manager.py` must be run from the
`Agc_claude/` directory**, since all relative file paths (queries, start
files, run archives, generated files) are resolved relative to it.

```bash
cd Agc_claude
python ../claude_controller.py     # interactive mode
python ../study_manager.py cabinetry -n 5   # batch mode, 5 trials
```

## TO RUN ATLAS AGC IMPLEMENTATION

Simplest, using only test query

Using study manager (saves generated output in `generated_files/`):

```bash
cd Agc_claude
python ../study_manager.py agc_full -n 1
```
Replace 1 with however many times you want to run it.

Output is saved in `generated_files/agc_full_iterNNNN/`
where NNNN is a number.  The largest number for NNNN is the most recent run.

To look at Claude's output logs (not in the terminal, so you can see them later), go to `run_archives/` and find the .jsonl file `agc_full_iterNNNN_results.jsonl`.


## Repository layout

```
agc_with_llms/
├── claude_controller.py   # interactive REPL for one-off prompts
├── study_manager.py       # CLI for running repeated/chained trials (studies)
├── prompts.py             # Prompt / PromptDict data model + JSONL (de)serialization
├── analyze.py             # helpers for diffing a Claude-generated config against a reference
├── study_analyser.py      # plots a parameter (e.g. fitted signal_norm) across a study's trials
├── config.yml             # example/reference cabinetry config used for comparison
├── queries/                # .txt files containing reusable prompt text, one task per file
├── start_files/             # per-study starting file sets, copied into the sandbox before a trial
│   ├── start_files_servicex/
│   ├── start_files_coffea/
│   ├── start_files_hist/
│   └── start_files_cabinetry/
├── generated_files/        # output of studies: <study_name>_iterNNNN/<prompt_id>/...
├── run_archives/           # exported JSONL archives of prompts/trials (query+output+metadata)
├── analyser_plots/         # plots produced by study_analyser.py
└── Agc_claude/              # MUST be the cwd when running the scripts above
    ├── run_automate.sh      # sandboxed launcher: runs `claude -p` inside apptainer
    ├── Claude_Sandbox/       # working directory Claude actually reads/writes during a run
    ├── .claude/skills/       # skills available to Claude inside the sandbox (servicex, coffea-processing, hist-plotter, cabinetry-analysis, etc.)
    ├── .container/           # apptainer image, container-local home/venv/tmp
    └── RULES.md              # notes on how Claude should behave in the sandbox
```

## `claude_controller.py` — interactive prompt driver

Run it and you get a menu-driven loop for sending queries to Claude one at a
time, immediately inspecting the result, and managing an in-memory
`PromptDict` (a collection of `Prompt` objects, see `prompts.py`) that can be
exported to / imported from JSONL.

Main menu options:

1. **Load new prompt archive** — import a previously exported `.jsonl` file
   from `run_archives/` into the current in-memory directory (overwrites what's
   currently loaded, with a confirmation prompt).
2. **Prompt Claude with query** — either type an identifier + query directly,
   or supply the name of a `.txt` file in `queries/` (the filename becomes the
   identifier). The query is sent to Claude via `promptClaude()`, which runs
   `run_automate.sh` as a subprocess, times the call, and wraps stdout/stderr/
   returncode into a `Prompt` object added to the directory.
3. **View all prompts** — print a summary of every prompt currently loaded.
4. **Analysis tools** *(placeholder, currently one option)* — compare a
   Claude-generated config (extracted from a unified diff in a prompt's
   output) against a reference config file, via `analyze.compare_configs`.
5. **Export current directory** — write all currently loaded prompts to a new
   `.jsonl` file in `run_archives/`.
6. **Print specific prompt** — print the full query/output/error log for one
   prompt by identifier.
7. **Implement diff from specific prompt** — extract a ` ```diff ` block from
   a prompt's output (`extractDiff`) and pass it back to Claude to apply
   (`implementDiff`). This lets you review Claude's proposed patch before
   deciding whether to have it actually write the change.

Every query sent through `claude_controller.py` is prefixed with a fixed
`prompt_prefix` instructing Claude that this is a **non-interactive, one-shot
session** — it must not defer work to the background or expect a follow-up
turn, since the container process is killed as soon as it responds.

Note: the in-memory prompt directory is **not persisted automatically** —
exporting to JSONL (option 5) before loading a new archive or quitting is the
only way to keep a run's results.

## `study_manager.py` — batch studies of repeated/chained trials

`study_manager.py` automates running the *same* query (or a fixed sequence of
queries) against a clean sandbox multiple times, so you can measure
consistency/variance in Claude's output across trials, or chain multiple
pipeline steps (e.g. ServiceX → coffea → plotting → cabinetry) into one
combined study. It's invoked as a CLI, not interactively:

```bash
python ../study_manager.py <study_name> [--num_trials N | -n N]
```

`STUDIES` (near the bottom of the file) is the registry of predefined
studies. Each entry maps a name (e.g. `cabinetry`, `coffea`,
`servicex_coffea_plot_cabinetry`, `agc_full`) to:

- `query_files` — one or more `.txt` filenames from `queries/` to run, in
  order (a list of length 1 = single-step study, more = chained study)
- `start_dir` — which subdirectory of `start_files/` to seed the sandbox with
  before each trial
- `study_name` — the display name used for output directories
- `clear_sandbox` — whether to wipe the sandbox before the study (`True`) or
  stash existing files in `Agc_claude/temp_stash/` and restore them afterward
  (`False`)
- `seq` — whether this is a chained sequence of prompts (`SeqStudy`/`SeqTrial`)
  where each query builds on the sandbox state left by the previous one, or a
  single independent prompt per trial (`Study`/`Trial`)

### Core classes

- **`Trial`** — one independent run: copies `start_dir` into `Claude_Sandbox/`,
  sends one query to Claude (`implement_prompt`, reusing
  `claude_controller.promptClaude`), then moves every file Claude
  added/modified in the sandbox into `generated_files/<study>_iterNNNN/<prompt_id>/`
  (or `<prompt_id>_trialN/` when running more than one trial), leaving only
  `keep_files` (default `servicex.yaml`) behind.
- **`SeqTrial`** — like `Trial` but runs a *sequence* of queries against the
  same sandbox without resetting in between (so query 2 sees the files query 1
  produced), then moves everything generated across the whole sequence at the
  end. Used for chained studies like `plot_cabinetry` or `agc_full`.
- **`Study`** — owns a named series of trials: cleans/stashes the sandbox,
  creates a fresh auto-incrementing output directory
  (`generated_files/<name>_iterNNNN`, iteration number computed by scanning
  existing subdirectories), runs `num_trials` trials, restores any stashed
  files, and exports all resulting prompts to
  `run_archives/<name>_iterNNNN_results.jsonl`.
- **`SeqStudy`** — `Study` subclass for studies whose trials are `SeqTrial`s.

`generate_trial()` / `generate_seqtrial()` build `Trial`/`SeqTrial` objects
directly from `queries/*.txt` files, which is what `main()` uses to turn a
`STUDIES` entry into a runnable trial before calling
`study.run_study_obj(num_trials, trial)`.

Every study run leaves behind two things you can inspect later:

- `generated_files/<study>_iterNNNN/...` — the actual files Claude produced,
  one subdirectory per trial
- `run_archives/<study>_iterNNNN_results.jsonl` — the query, full Claude
  output, error log, return code, and success flag for every trial, loadable
  back into `claude_controller.py` via the "load archive" menu option

## Supporting modules

- **`prompts.py`** — defines `Prompt` (one query/output/error/success record)
  and `PromptDict` (an ordered collection of `Prompt`s with JSONL
  import/export, lookup by identifier, and summary printing). This is the
  shared data model used by both `claude_controller.py` and
  `study_manager.py`.
- **`analyze.py`** — `extract_config_from_output` pulls the added lines out of
  a unified diff in a prompt's output; `compare_configs` diffs that generated
  config line-by-line against a reference `.yml` (e.g. `config.yml`) to
  quantify how close Claude's generated cabinetry config is to a known-good
  one.
- **`study_analyser.py`** — reads `results.json` from every trial subdirectory
  of a given study in `generated_files/`, extracts a named parameter (e.g. a
  fitted `poi_val`/`poi_err` for the signal normalization), and plots it with
  error bars across trials, saving the figure to `analyser_plots/`.

## Queries and start files

- **`queries/*.txt`** — plain-text prompt bodies, one task per file (e.g.
  `implement_servicex.txt`, `implement_coffea.txt`, `implement_plotter.txt`,
  `implement_cabinetry.txt`, `implement_agc_full.txt`, `create_config.txt`,
  `create_workspace.txt`, `perform_fit.txt`). These are referenced by
  filename (without `.txt`) both when importing a query manually in
  `claude_controller.py` and when defining a study's `query_files` in
  `study_manager.py`.
- **`start_files/start_files_*`** — the file(s) copied into `Claude_Sandbox/`
  before a trial begins, giving Claude the right starting point for a given
  pipeline stage (e.g. `start_files_servicex` for a study that starts from
  ServiceX data retrieval, `start_files_cabinetry` for one that starts from an
  existing histogram file and needs a cabinetry config/workspace/fit).

## Sandbox environment (`Agc_claude/`)

Everything Claude actually reads and writes during a run lives under
`Agc_claude/Claude_Sandbox/`, inside the apptainer container launched by
`run_automate.sh`. `Agc_claude/.claude/skills/` provides Claude with
domain-specific skills for this sandbox (`servicex`, `dataset-retrieval`,
`coffea-processing`, `hist`, `hist-plotter`, `cabinetry-analysis`,
`vector-awkward`, `awkward-array`, `analysis-spec-builder`,
`standalone-script`, `cli-creator`), and `Agc_claude/RULES.md` documents
behavioral rules for Claude while working in the sandbox.
