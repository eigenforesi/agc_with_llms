---
name: coffea-processing
description: Guidance for processing the data and creating histograms of data with necessary cuts, selections, and event weights.
---

# Coffea Processing

## Overview

This skill provides the necessary information to take an existing analysis pipeline up until the point where the data has been retrieved with ServiceX.  This will work on the processing of ServiceX data with coffea and will result in the creation of histogram objects (which we will later use for plotting them and fitting them).

The main things we need to do is normalize the events based on the correct luminosity and cross-section; then, apply cuts to select the events with the final state we want, and then create a class for the analysis to inherit from a coffea processor.

## Existing analysis pipeline and what you should have

At this point in the analysis pipeline, you should have:

- A fileset which contiains addresses of the dataset files that were previously obtained from ServiceX from a query.

## Normalize events

Write a method that takes in a sample name as a string and outputs the cross-section as a float.  It should obtain a cross-section map from an infofile imported previously using `infofile.infos[sample]` where `sample` is the string with the sample name passed as an argument to this method. The luminosity specified should be in pb^-1.  Calculate the xsec weight using the luminosity and variables from the xsec_map, and output the xsec_weight

## Select events

Write a method that will select events based on their final state.  The arguments will depend on the final state and what is necessary to specify it.  For example, we might want to ensure there are two taus in the final state and that they are opposite sign; in this case we might want to have the lepton charge and the lepton type as the arguments, and then ensuring that the sum of the lepton charges is 0 and that the the sum of the sum of the lepton types is 30 (since taus have pdg id 15 and we want 2 of them).  Use pdg IDs to select types of particles.

Use awkward methods like ak.sum() in order to sum charges or types.  The method should return an awkward array with selected events that satisfy the selections we want.

Note that this is only selecting a particular final state.  We are not yet trying to distinguish between signal and background events that produced this final state.


## Create class

Create a class with the title corresponding to the name of the analysis (eg. HHbbtautauAnalysis if we're working on HH->bbtautau).  It should inherit from the class `processor.ProcessorABC`

The constructor method should have only itself as the argument and do nothing (use `pass`).

Define a method called `process()` which takes in self and an `events` argument (which is an awkward array).  Everything that follows should go in this process(self, events) method.

### The process() method

Register the `vector` package's behavior with awkward array.  This will enable us to manipulate 4-vectors when we do selections and calculations.

Use `events.metadata["dataset_name"]` to access the particular category of data we are dealing with (actual data, simulated signal, simulated background process 1, etc.)

Perform the event selection by redefining events using `events = events[<name of our final state selection method>(events.<relevant variable needed to select events>, <add more variables as necessary>)]`

Construct 4-vectors using 
```
particles = ak.zip(
    {"pt": events.<pt>,
    "eta": events.<eta>,
    "phi": events.<phi>,
    "energy": events.<energy>},
    with_name="Momentum4D",
    )
```
Of course, you can replace particles with a more specific name depending on what you have.

Now that we have the 4-vectors for each event, use them to calculate whatever discriminating variable we need.  For example, if we are doing an analysis with the final state being a di-tau system, we might want to use the invariant mass as the discriminating variable.  Be sure to use the discriminating variable specified in the query by the user rather than coming up with one yourself.  For a di-tau system for example:
`m_invariant = (particles[:, 0] + particles[:, 1]).mass / 1000
We divide by 1000 so that the mass plotted on the histograms will be in GeV

Create a histogram object which we will use for plotting data later.  Use 
```
<discriminating_variable>_hist_data = hist.Hist.new.Reg(
            num_bins,
            bin_edge_low,
            bin_edge_high,
            name="<discriminating_variable>",
            label="<Nice label for discriminating variable [put unit in square brackets like this]>",
        ).Weight()
```

For the MC histograms, we need something slightly more complicated in that it needs 3 axes, one for the variable, another for the category (signal, bkgd 1, bkgd 2, etc.), and another for the variations (nominal and systematic variations).  Use the following code to do this:

```
<discriminating_variable>_hist_MC = (
            hist.Hist.new.Reg(
                num_bins,
                bin_edge_low,
                bin_edge_high,
                name="<discriminating_variable>",
                label="<Same label as before for discriminating variable>",
            )
            .StrCat([k for k in fileset.keys() if k != "Data"], name="dataset")  ## this selects all the categories that are NOT the observed data
            .StrCat(
                ["nominal", <list of strings, each one corresponding to categories of systematic variation, usually separate category for each UP and DOWN>],
                name="variation",
            )
            .Weight()
        )
```


Now it is time to fill the histograms we just created.  Filling the histogram with observed data is easy, so let's do that first.

Create an if-else statement.  If the dataset_category is "Data", fill the data histogram with data like
`<discriminating_variable>_hist_data.fill(<discriminating_variable (as specified by histogram)>=<discriminating_variable (what variable we are putting in)>)`

Else (this falls into the category of MC, no need to specify with elif, just use else):

{within else statement} we need to find the filenames which could correspond to the MC simulated samples.  Use re.findall() to do this, searching for datasets with similar formats as those specified earlier in the analysis (where we chose what files to process).  Take the first element of this list of files (use [0]), this is our "sample".

{still within else statement} Calculate the basic weight as the cross-section weight multiplied by events.mcWeight.  The cross-section weight will be obtained by using the method you defined before for normalizing events, and the input argument "sample" will be the sample you just got in the previous step.  Then define the totalWeights as the basic weight multiplyed by events.scaleFactor.

{still within else statement} Calculate the systematic variations for the weight.  Define the totalWeightsUp as the basic weight multiplied by events.scaleFactorUP.  Likewise for totalWeightsDown, using the basic weight multiplied by scaleFactorDOWN.

{still within else statement} Now we fill the weighted histogram for MC data with the nominal data and systematic variations.  To fill the histogram, use:
```
<discriminating_variable>_hist_MC.fill(
    <discriminating_variable (as specified by histogram)>=<discriminating_variable (what variable we are putting in)>,
    dataset=dataset_category,
    variation="nominal",
    weight=totalWeights,
)
```

{still within else statement} We must also fill the histogram with every source of systematic uncertainty that we specified (the same list as specified when we created the `<discriminating_variable>_hist_MC` histogram and specified the "variation" axis).  This represents the histogram as it would be if the systematics were shifted up or down one standard deviation.  Fill each of them:

If the systematic uncertainty has to do with SCALE FACTORS, fill the histogram like this: use the same method as for filling nominal, only set variation to "scaleFactorUP" and weight to totalWeightsUp.  Keep the variable plotted the same (<discriminating_variable>). Same goes for "scaleFactorDOWN" and totalWeightsDown.

If the systematic uncertainty is variations in the discriminating variable itself (it's name will involve the name of the discriminating variable), fill the thistogram like this: use the same method as for filling nominal, only set variation to "<name_of_systematic_uncertainty>", weight to totalWeights, and the discriminating variable we are plotting to `<discriminating_variable> * 1.01` if we are dealing with an UPWARD variation.  We use `<discriminating_variable> * 0.99` if we are dealing with a DOWNWARD variation.

{now we exit the else statement, as we are done with filling the MC histograms}  We now return the dictionary of the histograms we created.  This object that should be returned is
`{"data": <discriminating_variable>_hist_data, "MC: <discriminating_variable>_hist_MC}`

This ends the process() method


### The postprocess() method

Define a method called postprocess() which takes in itself and an argument called "accumulator".  This method should just do nothing (use "pass")


This concludes the class for the analysis (the one that inherits from processor.ProcessorABC)


## Produce the histograms

Now that the processor class is defined, we need to actually run it over the fileset to produce the histograms.

First, define an executor from `coffea.processor`. For local processing, use:
`executor = processor.FuturesExecutor(workers=NUM_CORES)`
where `NUM_CORES` is a global setting for how many cores to use, defined earlier in the pipeline alongside the other global settings (e.g. `CHUNKSIZE`).

Next, define a `processor.Runner` using this executor:
```
run = processor.Runner(executor=executor, savemetrics=True, metadata_cache={},
                       chunksize=CHUNKSIZE, schema=BaseSchema)
```
`CHUNKSIZE` controls how many events are processed per chunk, and `schema` should be `BaseSchema` unless the data source requires something else.

Before calling the runner, determine the tree name to pass to it. This depends on which ServiceX query method was used earlier to retrieve the data: if the data was queried with a raw uproot-style transformer (e.g. `UprootRaw`), use the actual tree name of the input files; if it was queried with `func_adl`, ServiceX names the returned tree `"servicex"`. For example:
```
tree_name = "<original_tree_name>" if <flag for which query method was used> else "servicex"
```

Finally, call the runner to process the fileset and produce the histograms:
```
all_histograms, metrics = run(
    fileset=fileset,
    treename=tree_name,
    processor_instance=<AnalysisClassName>(),
)
```
`fileset` is the dictionary of files obtained from ServiceX earlier, and `<AnalysisClassName>` is the processor class defined in the previous step. `all_histograms` is a dictionary matching whatever the `process()` method returns (e.g. `{"data": ..., "MC": ...}`), and `metrics` contains runtime statistics about the processing that are not otherwise needed.

It is useful to time this step, since it is often the most expensive part of the pipeline. Record a timestamp with `t0 = time.time()` immediately before calling `run(...)`, then after it returns print how long it took:
```
print(f"execution took {time.time() - t0:.2f} seconds")
```

