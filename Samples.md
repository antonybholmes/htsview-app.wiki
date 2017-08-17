# Samples

Once you have loaded a sample there are multiple editing options available to customize their appearance.

## Editing colors and plot size

1. Select a sample from the plot list on the right of the screen.
2. Click on the **Edit** (pen) button to adjust options.
3. If you select multiple samples at once, the customization dialog for each sample will be cycled through when you click the edit button, allowing multiple samples to be quickly edited at once.

## Plot style

Sample plots can be displayed using different plot types. Use the style button to choose from:

* **Joined** - The read histogram is a line linking counts at each position.
* **Joined Smooth** - The read histogram is a smoothed line linking counts at each position.
* **Filled** - The read histogram is a line linking counts at each position and the area under the line is colored.
* **Filled Smooth** - The read histogram is a smoothed line linking counts at each position and the area under the line is colored.
* **Lines** - A series of lines at at plot point indicating the signal value.
* **Bars** - A series of bars at at plot point indicating the signal value. Bars occupy the full width of each bin to form a continuous color block.
* **Scatter** - The signal is plotted as a scatter plot of coordinates.

## Y-Axis

The Y-axis can be adjusted to make plots easier to read. By default a sample's signal is normalized to the library size and the y-axis is auto-sized so that all plots have the same range.

* You can use the **Y scale** tool bar to set all of the plots at once, or use the plot editor to set them individually.
* The **Max** option manually sets the y maximum (the minimum is always 0).
* The **Normalize** option normalizes read counts to reads per million mapped reads (rpm).
* The **Same** option forces all plots to have the same maximum y.

## Resolution

The resolution of sample plots can be adjusted depending on the accuracy required. The higher the resolution the more complex the plot and the more memory required. It is best practice to use the lowest resolution you can, especially if you are graphing multiple plots. If you are looking at large genomic range, sampling the signal every 1kb or 100kb may be sufficient.

HTSView does not currently restrict the resolution settings, but it is inadvisable to use 1 or 10 bp resolution to look at a whole chromosome. HTSView will attempt to render this, but it may take a very long time or the application will run of memory dealing with potentially millions of data points. 

## Overlaying samples

As well as a multi-plot view, HTSView can overlay multiple plots on top of each other if you want to compare multiple samples in the same plot.

1. Select a sample from the plot list.
2. Click and drag the sample over another until they highlight and then release the mouse. The dragged sample will become a child of the target sample (indicated by the indentation). Samples are added as children in the order they are dragged.
3. HTSView supports transparent colors to make it easier to see samples underneath each other.
4. To move a sample back to its own plot, click on a child sample and drag either to the beginning, end or between two root samples until a black insertion line appears. Release the mouse to move the sample to its new position.