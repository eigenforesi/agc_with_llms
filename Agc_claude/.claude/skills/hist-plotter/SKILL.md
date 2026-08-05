---
name: hist-plotter
description: Guidance for plotting the histograms of data and the discriminating variable, and saving histograms to a .root file.
---

# Histogram Plotter

## Overview

This skill provides the necessary information to take an existing analysis pipeline up until the point where the histograms of the data and the discriminating variable are created.  This will plot the histograms using the libraries mplhep, hist, and matplotlib, and then save the histograms to a .root file using uproot.  This is in preparation for the statistical analysis which will be implemented later.

## Existing analysis pipeline and what you should have

At this point in the analysis pipeline, you should have:

- An object called `all_histograms` - this is the object storing all the histogram data which we will put nicely on histograms and save them

## Core workflow

To implement this step, you must:

1. Produce a histogram of the discriminating variable with the signal, background, and data overlaid on the same plot.  This will be done using the libraries mplhep, hist, and matplotlib.

2. Produce histograms of kinematic variables and save them to a .root file using uproot.  This will be done for all regions.

## Plot discriminating variable

First, make sure the libraries `mplhep`, `hist`, and `matplotlib` are imported.

We will now plot the discriminating variable on a histogram.

Use mplhep.histplot() to plot the actual data as:

```python
mplhep.histplot(all_histograms['data'], label='Data', color='black', histtype='errorbar')
```

Now we will use hist.Hist.plot1d() to plot the signal and background histograms on top of the data (right now every bin may not add up to the data, but this will be the case later when we do the statistical analysis).  Use the following code to plot the signal and background histograms:

```python
hist.Hist.plot1d(all_histograms['MC'][:, :, 'nominal'],
stack=True,
histtype='fill',
color=<"Make a list of a color of your choice for every process, signal and different backgrounds">)
```
Do not forget to replace the argument for the color with an actual list of colors for the signal and different backgrounds.

We want to plot an error band for the MC predicted statistical undertainties on the same plot.  Use the following code to do this:

```python
utils.plot_errorband(bin_edge_low, bin_edge_high, num_bins, all_histograms)
```

Finally, save the plot as a .png and .pdf file:

```python
plt.savefig("<name of discriminating variable>")
```

Replace <name of discriminating variable> with the actual name of the discriminating variable.


## Plot histograms of variable, scale factors, and variations and save to .root file

We are now going to plot the discriminating variable, along with the scale factors and variations generated previously by MC simulation, along with the histogram of the data, and save them to a .root file.  This will allow us to make a statistical model taking into account all this information.

First create a file called `histograms.root`:

```python
file_name = "histograms.root"
```

Make sure uproot is imported, and then use the following code to save the histograms to the newly created .root file:

```python
with uproot.recreate(file_name) as f:
    f["data"] = all_histograms['data']

    # Now, for every process (signal and backgrounds):
    f["<name of process>"] = all_histograms['MC'][:, <process>, 'nominal']
    f["<name of process>_SF_up"] = all_histograms['MC'][:, <process>, 'scaleFactorUP']
    f["<name of process>_SF_down"] = all_histograms['MC'][:, <process>, 'scaleFactorDOWN']
    f["<name of process>_<name of discriminating variable>_up"] = all_histograms['MC'][:, <process>, '<name of discriminating variable>UP']
    f["<name of process>_<name of discriminating variable>_down"] = all_histograms['MC'][:, <process>, '<name of discriminating variable>DOWN']
```

Be sure to replace all the placeholders in <> with their actual names, and repeat this code for every signal and background process we have, ensuring it is inside the with statement.