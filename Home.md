# HTSView

HTSView is a tool for visualizing high throughput sequencing data.

## Table Of Contents

[TOC]

## Screenshots

![htsview1.png](https://bitbucket.org/repo/zkddMx/images/2015203515-htsview1.png)
HTSView creates beautiful plots from sequencing data.

![htsview2.png](https://bitbucket.org/repo/zkddMx/images/2993879406-htsview2.png)
Creating distributions of reads around transcription start sites is easy.

## Installation

* HTSView requires Java 1.7 or higher.
* All versions of HTSView are supplied in a self-contained folder and Java jar archive that require no installation.
* Download and unzip the latest version of HTSView in a folder of your choice.

If you are interested in downloading and compiling the source code, please see [Source Code](Source_Code) for more information on all of the required projects.

## Running

* **Windows** - Double click **htsview.bat**.
* **macOS** - Double click **htsview.command**.
* **Linux** - Run **htsview.sh**.

## Loading data

HTSView supports loading data directly from files or optionally can be partnered with the Experiments tool and web server to offer a fully searchable database of sequencing experiments which can be streamed from a remote server. Partnering HTSView with Experiments is more complicated that the standalone version of HTSView, but it can reduce a lab's data management burden, since you can have one (read only) copy of the raw data available to everyone rather than each person having individual copies of files. The data is centralized and its underlying structure is abstracted away from users.

## Opening a sequence file

HTSView supports reading BAM and SAM formats, which are commonly used to store read alignments from a high through put experiment.

1. Use the quick access **File Open** button on the top left of the toolbar to bring up the file open dialog box.
2. Alternatively, click on the **File** tab on the application toolbar to launch the file view. The file view lists files you have opened previously and provides shortcuts to directories you have opened files from.

## Plot Types

* [Samples](Samples)
* [Annotations](Annotations)

To delete plots from the display, select plots in the plot list and click on the **Delete** (trash icon) button to remove them. Once a plot is removed, it cannot be undone and must be re-added either by opening the sample again, or choosing an annotation plot again.

## Layout

The default layout is vertically oriented and uses a lot of white space to make plots look elegant. You can change the layout to a more compact view if desired.

Click the **Layout** tab and in the **Titles** tool bar and choose from either **Vertical**, **Wide**, or **Compact** views. The wide and compact views will move labels to the right of plots and remove white space to dense the plots.

## Region

* The plus (**+**) and minus (**-**) buttons zoom in and out over a given region, respectively.
* The location box shows the current genomic location. Type a genomic location and press **Enter** to go the specific location. Type a gene symbol to go the gene transcription start site.
* The left and right arrows scroll left and right at fixed intervals.

## Y Scale

The y-axis of each displayed sample can be adjusted independently. By default all the y-axes are the same to facilitate comparing samples.

### Options

* **Auto** - The scale is automatically decided to maximize the plot and fill the available space.
* **Normalize** - The read counts are normalized so that each library only contains one million reads. This makes comparison between peak heights of different samples possible.
* **Same** - The axes are set to the sample limits so that all samples appear at the same scale. The global limits are set by the sample that initially has the largest limits (as determined by the **Auto** and **Normalize** options). Turning off the **Same** option will allow each plot to scale independently.
* Setting the y-scale manually will turn off the auto option and force the axis limits to specific values.

## Resolution

* The resolution drop down allows you to change the data resolution for each track. 
* The resolutions are fixed at multiples of 10 bp. 
* The higher the resolution, the more data points must be rendered and you may start to see the interface
become less responsive. Pick the lowest resolution you can.
* Not every sample will support every resolution.
* Resolution does not apply to the individual reads plots.

## Style

The style button allows you to change how the sample is displayed. The tool bar version of the style button will set every sample to have the same style.

## Fonts

You can control the plot fonts using the **Font** tool bar on the **View** tab. Plot components are not required to honor font changes and may override changes here. Plots are sized according to a default font standard and therefore it may affect the plot layout, if fonts are significantly changed.

## Titles

* **Show** - Toggle whether plot titles are shown or not.
* **Vertical** - Vertically oriented layout utilizing white space.
* **Wide** - Titles and labels are moved to the right of plots to save vertical space.
* **Compact** - A wide layout that compacts the use of space even more.

## Margin

* Set the plot margin, the amount of white space in pixels surrounding the plots. The wide layouts will adjust some of these dimensions to fit titles as necessary.
* Width sets the width of all plots in the display since each must be the same width so that the genomic positions line up.
* Height sets the height of each plot to be the same. Plot heights can be individually adjusted using the sample edit tool. Some dynamic tracks set their height independently and will ignore this setting.

## Editing Individual Tracks

* Some tracks can be individually customized.
* Select one or more tracks on the tracks panel and click the **Edit** (pen) button. If multiple tracks are selected, the options for each will be cycled through, so you may see multiple edit windows.
* Not all tracks have editing options.


## Location History

HTSView logs all of the genomic locations you type in so that you have a history you can browse and use to move between locations without having to type them in.

Click the **View** tab and click the **Locations** button to enable the Locations list on the left of the screen.

## Tools

* [Read Distribution](Read_Distribution) - produce histograms of read counts around gene TSS or custom feature list.
* [Reads](Reads) - Extract genomic position of sample reads in region.