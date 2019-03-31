KEMM37 Lab 1B - SANS Data Analysis using SasView {#KEMM37Lab1B-SANSDataAnalysisusingSasView}
================================================

+-----------------------------------------------------------------------+
| **Table of Contents**                                                 |
+=======================================================================+
| [5. Fitting SANS                                                      |
| data](http://trac.sasview.org/wiki/Tutorials/Swedness/Lab1C#section5) |
| {.wiki}                                                               |
+-----------------------------------------------------------------------+
| [5.1 Background                                                       |
| Information](http://trac.sasview.org/wiki/Tutorials/Swedness/Lab1C#se |
| ction51){.wiki}                                                       |
+-----------------------------------------------------------------------+
| [5.2 Calculating Scattering Length                                    |
| Density](http://trac.sasview.org/wiki/Tutorials/Swedness/Lab1C#sectio |
| n52){.wiki}                                                           |
+-----------------------------------------------------------------------+
| [5.3 Fitting the                                                      |
| data](http://trac.sasview.org/wiki/Tutorials/Swedness/Lab1C#section53 |
| ){.wiki}                                                              |
+-----------------------------------------------------------------------+
| [Resources](http://trac.sasview.org/wiki/Tutorials/Swedness/Lab1C#res |
| ources){.wiki}                                                        |
+-----------------------------------------------------------------------+

[5. Fitting SANS data]{#section5 .wikianchor} {#a5.FittingSANSdata}
---------------------------------------------

This part of the exercise will use the same real SANS data as the
previous exercises - taken from a study of surfactant self assembly in
deep eutectic solvents (DES).

::: {.wikipage style="background: lightblue"}
[**TASK 10:**]{#task10 .wikianchor} Restart SasView

Before starting this part of the exercise, you should have a clean
SasView instance. Quit SasView and restart it.
:::

### [5.1 Background Information]{#section51 .wikianchor} {#a5.1BackgroundInformation}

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
| ness/Lab1C/kemm37_sds | ness/Lab1C/kemm37_cho | ness/Lab1C/kemm37_ure |
| .png)](http://trac.sa | line.png)](http://tra | a.png)](http://trac.s |
| sview.org/attachment/ | c.sasview.org/attachm | asview.org/attachment |
| wiki/Tutorials/Swedne | ent/wiki/Tutorials/Sw | /wiki/Tutorials/Swedn |
| ss/Lab1C/kemm37_sds.p | edness/Lab1C/kemm37_c | ess/Lab1C/kemm37_urea |
| ng)                   | holine.png)           | .png)                 |
+-----------------------+-----------------------+-----------------------+

::: {.wikipage style="background: lightblue"}
[**TASK 11:**]{#task11 .wikianchor} If you haven\'t already done so
download the SANS data :
[SwednessSasViewTutorialData.zip](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1C/SwednessSasViewTutorialData.zip "Attachment 'SwednessSasViewTutorialData.zip' in Tutorials/Swedness/Lab1C"){.attachment}[​](http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1C/SwednessSasViewTutorialData.zip "Download"){.trac-rawlink}
and unzip the file in a known location on your filesystem. Note where
you have placed the data.
:::

You should now have a folder called \"Subtracted\" containing a set of
files named as follows:

[![](http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_datafileslist.png)](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_datafileslist.png)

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

Additionally there is a folder called \"Not subtracted\" containing the
data for task 14.

### [5.2 Calculating Scattering Length Density]{#section52 .wikianchor} {#a5.2CalculatingScatteringLengthDensity}

The scattering length density is given by

[![](http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_sld.png){width="100px"}](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_sld.png)

Scattering lengths of relevant elements:

+-------------+----------------------------+
| **Element** | **Scattering Length (fm)** |
+:============+============================+
| C           | 6.646                      |
+-------------+----------------------------+
| H           | -3.739                     |
+-------------+----------------------------+
| D           | 6.671                      |
+-------------+----------------------------+
| N           | 9.36                       |
+-------------+----------------------------+
| O           | 5.803                      |
+-------------+----------------------------+
| Cl          | 9.577                      |
+-------------+----------------------------+

Physical properties of the DES components:

+-----------------+-----------------+-----------------+-----------------+
| **Component**   | **Chemical      | **Molecular     | **Density       |
|                 | Formula**       | Volume (Å3)**   | (g/cm3)**       |
+=================+:===============:+================:+================:+
| d9-Choline      | C5H5D9NOCl      | 210.77          | 1.17            |
| Chloride        |                 |                 |                 |
+-----------------+-----------------+-----------------+-----------------+
| d4-Urea         | CD4N2O          | 75.55           | 1.41            |
+-----------------+-----------------+-----------------+-----------------+

::: {.wikipage style="background: lightblue"}
[**TASK 12:**]{#task12 .wikianchor} Calculate the scattering length
density (SLD) of a 1:2 mole ratio mixture of choline chloride and urea.

Use the information in the table above to calculate the SLD. There are
multiple ways to do so, including:

-   Calculating by hand
-   Using a spreadsheet
-   Using the SLD calculator built in to SasView (in the Tools menu).
-   Using online calculators e.g.
    [[​]{.icon}https://www.ncnr.nist.gov/resources/activation/](https://www.ncnr.nist.gov/resources/activation/){.ext-link}

Try calculating by hand and one or more of the other ways and see if you
get the same answer!
:::

Remember that in mixtures, we use the volume fraction of each component
to calculate the overall scattering length density:

[![](http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_volumefraction_sld.png){width="200px"}](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_volumefraction_sld.png)

### [5.3 Fitting the data]{#section5. .wikianchor} {#a5.3Fittingthedata}

::: {.wikipage style="background: lightblue"}
[**TASK 19:**]{#task19 .wikianchor} Fitting the lowest concentration
data.

Select the lowest concentration data only in the data explorer by
ensuring only 0p2hSDS\_dChCldUrea\_sub.txt has a check mark next to it
and click "Send to\" fitting.

-   Select the model for the structure you predicted for this dataset.
    -   How does it compare to the data?
-   Fill in parameters you know and adjust the others to see how close
    you get to the data.
-   Select parameters to fit and run the fit by clicking \"Fit\" at the
    bottom of the fitting panel.
    -   Do you get a good fit?
    -   Are the parameters you get physically reasonable?
:::

::: {.wikipage style="background: lightblue"}
[**TASK 20:**]{#task20 .wikianchor} Fitting the other data, starting
with the 7.5 wt% data set.

Repeat for other concentrations

-   Does the same model fit all data?
    -   If not, what models do you use?
    -   What do you observe about the higher concentration data sets?
-   What is consistent between datasets? What is different?
:::

::: {.wikipage style="background: lightblue"}
[**TASK 21:**]{#task21 .wikianchor} Summarising the results

Having fitted all the data sets you can now summarise the results and
comment on the trends you observe.
:::

[Resources]{#resources .wikianchor} {#Resources}
-----------------------------------

-   NIST SLD calculator
    [[​]{.icon}https://www.ncnr.nist.gov/resources/activation/](https://www.ncnr.nist.gov/resources/activation/){.ext-link}
-   NIST Scattering Length and Scattering Cross Section Database
    [[​]{.icon}https://www.ncnr.nist.gov/resources/n-lengths/](https://www.ncnr.nist.gov/resources/n-lengths/){.ext-link}
