Swedness SANS Course - SANS Data Analysis using SasView {#SwednessSANSCourse-SANSDataAnalysisusingSasView}
=======================================================

+-----------------------------------------------------------------------+
| **Table of Contents**                                                 |
+=======================================================================+
| [4. Rapid Evaluation of SANS                                          |
| data](http://trac.sasview.org/wiki/Tutorials/Swedness/Lab1B#section4) |
| {.wiki}                                                               |
+-----------------------------------------------------------------------+
| [4.1 Background                                                       |
| Information](http://trac.sasview.org/wiki/Tutorials/Swedness/Lab1B#se |
| ction41){.wiki}                                                       |
+-----------------------------------------------------------------------+
| [4.2 Evaluation of the SANS                                           |
| data](http://trac.sasview.org/wiki/Tutorials/Swedness/Lab1B#section42 |
| ){.wiki}                                                              |
+-----------------------------------------------------------------------+
| . [4.3 Guiner and Kratky                                              |
| Plots](http://trac.sasview.org/wiki/Tutorials/Swedness/Lab1B#section4 |
| 3){.wiki}                                                             |
+-----------------------------------------------------------------------+

[5. Rapid Evaluation of SANS data]{#section4 .wikianchor} {#a5.RapidEvaluationofSANSdata}
---------------------------------------------------------

This part of the exercise will use the same real SANS data as the last
exercise - taken from a study of surfactant self assembly in deep
eutectic solvents (DES).

If you are continuing directly from the first part of the exercise -
\"Familiarisation with
[SasView?](http://trac.sasview.org/wiki/Tutorials/Swedness/SasView){.missing
.wiki} and Data Handling\" you can skip to TASK 17, otherwise start with
TASK 10.

::: {.wikipage style="background: lightblue"}
[**TASK 10:**]{#task10 .wikianchor} Restart SasView

Before starting this part of the exercise, you should have a clean
SasView instance. Quit SasView and restart it.
:::

### [4.1 Background Information]{#section41 .wikianchor} {#a4.1BackgroundInformation}

Deep eutectic solvents are a class of ionic liquids formed from a
hydrogen bond donor and a halide salt. At a certain mixture ratio, the
eutectic mixture, the melting point is significantly depressed to values
below room temperature.

Here we will examine the self-assembly of a
[[​]{.icon}surfactant](https://en.wikipedia.org/wiki/Surfactant){.ext-link},
[[​]{.icon}sodium dodecyl sulfate
(SDS)](https://en.wikipedia.org/wiki/Sodium_dodecyl_sulfate){.ext-link}
in the deep eutectic solvent formed from a 1:2 molar ratio mixture of
[[​]{.icon}choline
chloride](https://en.wikipedia.org/wiki/Choline_chloride){.ext-link} and
[[​]{.icon}urea](https://en.wikipedia.org/wiki/Urea){.ext-link}.

+-----------------------+-----------------------+-----------------------+
| Sodium Dodecyl        | Choline Chloride      | Urea                  |
| Sulfate               |                       |                       |
+-----------------------+-----------------------+-----------------------+
| [![](http://trac.sasv | [![](http://trac.sasv | [![](http://trac.sasv |
| iew.org/raw-attachmen | iew.org/raw-attachmen | iew.org/raw-attachmen |
| t/wiki/Tutorials/Swed | t/wiki/Tutorials/Swed | t/wiki/Tutorials/Swed |
| ness/Lab1B/kemm37_sds | ness/Lab1B/kemm37_cho | ness/Lab1B/kemm37_ure |
| .png)](http://trac.sa | line.png)](http://tra | a.png)](http://trac.s |
| sview.org/attachment/ | c.sasview.org/attachm | asview.org/attachment |
| wiki/Tutorials/Swedne | ent/wiki/Tutorials/Sw | /wiki/Tutorials/Swedn |
| ss/Lab1B/kemm37_sds.p | edness/Lab1B/kemm37_c | ess/Lab1B/kemm37_urea |
| ng)                   | holine.png)           | .png)                 |
+-----------------------+-----------------------+-----------------------+

::: {.wikipage style="background: lightblue"}
[**TASK 11:**]{#task11 .wikianchor} If you haven\'t already done so,
download the SANS data :
[SwednessSasViewTutorialData.zip](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1B/SwednessSasViewTutorialData.zip "Attachment 'SwednessSasViewTutorialData.zip' in Tutorials/Swedness/Lab1B"){.attachment}[​](http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1B/SwednessSasViewTutorialData.zip "Download"){.trac-rawlink}
and unzip the file in a known location on your filesystem. Note where
you have placed the data.
:::

You should now have a folder called \"Subtracted\" containing a set of
files named as follows:

[![](http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_datafileslist.png)](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_datafileslist.png)

The data are SANS curves collected on SANS2D at ISIS and D22 at ILL for
samples of protonated (normal) SDS in 1:2 d9-choline chloride:d4-urea.
This sample was chosen to give maximum contrast and minimum background
signal from incoherent scattering. There were 7 samples with 0.2 wt%,
0.5 wt%, 1.0 wt%, 2.0 wt%, 5.0 wt%, 7.5 wt% and 10 wt% of SDS in the DES
with the filenames corresponding to each sample given below:

+--------------------------------+------------------------------+
| Surfactant Concentration (wt%) | Data File                    |
+--------------------------------+------------------------------+
| 0.2                            | 0p2hSDS\_dChCldUrea\_sub.txt |
+--------------------------------+------------------------------+
| 0.5                            | 0p5hSDS\_dChCldUrea\_sub.txt |
+--------------------------------+------------------------------+
| 1.0                            | 1hSDS\_dChCldUrea\_sub.txt   |
+--------------------------------+------------------------------+
| 2.0                            | 2hSDS\_dChCldUrea\_sub.txt   |
+--------------------------------+------------------------------+
| 5.0                            | 5hSDS\_dChCldUrea\_sub.txt   |
+--------------------------------+------------------------------+
| 7.5                            | 7p5hSDS\_dChCldUrea\_sub.txt |
+--------------------------------+------------------------------+
| 10.0                           | 10hSDS\_dChCldUrea\_sub.txt  |
+--------------------------------+------------------------------+

All the data files have been processed to 1D scattering curves with the
solvent background subtracted to leave only the coherent scattering
signal on absolute scale.

### [4.2 Evaluation of the subtracted data]{#section42 .wikianchor} {#a4.2Evaluationofthesubtracteddata}

You will now load the background subtracted data into SasView and make a
plot in order to visually inspect the scattering curves.

::: {.wikipage style="background: lightblue"}
[**TASK 14:**]{#task15 .wikianchor} Restart SasView

Before starting this part of the exercise, you should have a clean
SasView instance. Quit SasView and restart it.
:::

::: {.wikipage style="background: lightblue"}
[**TASK 15:**]{#task16 .wikianchor} Click on the \"Load Data\" button in
the Data Explorer

Locate the folder where you placed the data, select all the files in the
\"subtracted\" folder and click \"Open\" in the dialog.
:::

The Available Data section of the Data Explorer should look something
like:

[![](http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_loaddata.png)](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_loaddata.png)

::: {.wikipage style="background: lightblue"}
[**TASK 16:**]{#task17 .wikianchor} Plot the loaded data

Make sure that all the datasets have check marks next to them in the
Available Data section of the Data Explorer, as shown above.

Click the \"New Plot\" button in the Data Explorer.
:::

A new window should appear with a plot of the data that looks something
like:

[![](http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_dataplot.png)](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_dataplot.png)

::: {.wikipage style="background: lightblue"}
[**TASK 17:**]{#task18 .wikianchor} Examining the Data.

Visually inspect the data, zooming in and making additional plots as
needed.

-   What trends do you notice?
-   What can you say about the possible solution structure from looking
    at the data?
:::

### [4.3 Guiner and Kratky Plots]{#section43 .wikianchor} {#a4.3GuinerandKratkyPlots}

::: {.wikipage style="background: lightblue"}
[**TASK 18:**]{#task19 .wikianchor} Guiner Analysis

Read the SasView Documentation here :
[[​]{.icon}http://www.sasview.org/docs/user/sasgui/guiframe/graph\_help.html](http://www.sasview.org/docs/user/sasgui/guiframe/graph_help.html){.ext-link}
which describes how to change the plotting scale and make linear fits.

Select only 7p5hSDS\_dChCldUrea\_sub.txt in the data explorer and create
a new plot of it.

-   Perform a guinier analysis
    -   Where is it likely to be linear for this data?

<!-- -->

-   If you were to be looking at the lowest concentration data, what
    type of guinier analysis would you need to do?
:::

::: {.wikipage style="background: lightblue"}
[**TASK 19:**]{#task20 .wikianchor} Kratky Plot

Select the lowest concentration data only in the data explorer by
ensuring only 0p2hSDS\_dChCldUrea\_sub.txt has a check mark next to it
and create a new plot of that data set.

-   Make a Kratky plot
:::

What\'s Next? {#WhatsNext}
-------------

You can now move on to the next exercise [SLD Calculation and Data
Fitting](http://trac.sasview.org/wiki/Tutorials/Swedness/Lab1C){.wiki}

[Resources]{#resources .wikianchor} {#Resources}
-----------------------------------

-   NIST SLD calculator
    [[​]{.icon}https://www.ncnr.nist.gov/resources/activation/](https://www.ncnr.nist.gov/resources/activation/){.ext-link}
-   NIST Scattering Length and Scattering Cross Section Database
    [[​]{.icon}https://www.ncnr.nist.gov/resources/n-lengths/](https://www.ncnr.nist.gov/resources/n-lengths/){.ext-link}
