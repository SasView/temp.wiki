\<html\>\<body\>\<h1
id=\"Exercise9-SANSDataAnalysisusingSasView\"\>Exercise 9 - SANS Data
Analysis using SasView\</h1\>

\<tbody\>

**Table of Contents**

[Introduction](TartuSchoolSasView#intro)

[1. Familiarisation with SasView](TartuSchoolSasView#section1)

[2. Exploring geometrical models](TartuSchoolSasView#section2)

[2.1 Spheres](TartuSchoolSasView#section21)

[2.2 Cylinders](TartuSchoolSasView#section22)

[2.3 Polydispersity](TartuSchoolSasView#section23)

[3. Fitting SANS data](TartuSchoolSasView#section3)

[3.1 Background Information](TartuSchoolSasView#section31)

[3.2 Calculating Scattering Length
Density](TartuSchoolSasView#section32)

[3.3 Loading, Plotting, and Examining the
data](TartuSchoolSasView#section33)

[3.4 Guinier and Kratky Plots](TartuSchoolSasView#section34)

[3.5 Fitting the data](TartuSchoolSasView#section35)

[Resources](TartuSchoolSasView#resources)

\</tbody\>

\<h2 id=\"Introduction\"\>\<span class=\"wikianchor\"
id=\"intro\"\>Introduction\</span\>\</h2\>

This exercise will introduce you to analysing SANS data using
geometrical models in SasView. You will first look at how different
shapes produce different scattering patterns, and how the model
parameters affect the scattering pattern. You will then load some real
SANS data and attempt to fit models to the data in SasView.

The exercise is divided into 3 sections:

1.  [Familiarisation with SasView](TartuSchoolSasView#section1)
2.  [Exploring geometrical models](TartuSchoolSasView#section2)
3.  [Fitting SANS data](TartuSchoolSasView#section3)

Before beginning the exercise, you must first ensure that SasView is
installed. If you have not done so already, follow [these installation
instructions](TartuSchoolSasViewInstall) .

Tasks you should perform are shown thus:

\<div style=\"background: lightblue\" class=\"wikipage\"\>

**TASK 0:** Install SasView. Installation instructions can be found
here: [TartuSchoolSasViewInstall](TartuSchoolSasViewInstall)

\</div\>\<h2 id=\"a1.FamiliarisationwithSasView\"\>\<span
class=\"wikianchor\" id=\"section1\"\>1.\</span\> Familiarisation with
SasView\</h2\> \<div style=\"background: lightblue\"
class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task1\"\> **TASK 1:** \</span\> Start
SasView. The application should open and look something like the images
below.

\</div\>

\<tbody\>

[\<img width=\"500px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_sasviewmac.png\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_sasviewmac.png)

[\<img width=\"500px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_sasviewwin.png\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_sasviewwin.png)

SasView 4.1.2 on Mac OS

SasView 4.1.2 on Windows 10

\</tbody\>

The SasView user interface contains 4 main areas:

-   The Data Explorer
    -   This is where data is loaded and can then be plotted or sent to
        the various types of analysis.
    -   Models not associated with data (called \"Theories\" in
        !Sasview) can be plotted and converted to datasets.
-   The Analysis Panel (which defaults to showing Fitting)
    -   This is where you do the work of analysing data or generating
        theories
    -   SasView currently supports four analysis tools:
        -   Fitting - for theory generation or model fitting to 1D and
            2D SANS, SAXS, or SESANS data
        -   P(r) Inversion - for converting I(Q) to P(r)
        -   Invariant - for calculating the scattering invariant from a
            1D data set
        -   Correlation Function - for performing a correlation function
            analysis of a 1D data set
-   The plot windows (which appear when something is plotted)
-   The menus, toolbar, and status area.

The capabilities of SasView are described in more detail in the [\<span
class=\"icon\"\>​\</span\>application
documentation](http://www.sasview.org/docs/user/user.html) with links to
the relevant parts of the documentation available as \"Help\" buttons in
each part of the GUI.

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task2\"\> **TASK 2:** \</span\> Briefly
familiarise yourself with SasView panels, menus and documentation. Try
changing to different analysis tools.

\</div\>\<h2 id=\"a2.Exploringgeometricalmodels\"\>\<span
class=\"wikianchor\" id=\"section2\"\>2. Exploring geometrical
models\</span\>\</h2\>

In this part of the exercise, you will plot the scattering patterns
calculated using different geometrical models and explore the effect
that the model parameters have on the scattering.

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task3\"\> **TASK 3:** \</span\> Restart
SasView

Before starting this part of the exercise, you should have a clean
SasView instance. Quit SasView and restart it.

\</div\>\<h3 id=\"a2.1Spheres\"\>\<span class=\"wikianchor\"
id=\"section21\"\>2.1 Spheres\</span\>\</h3\> \<div style=\"background:
lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task4\"\> **TASK 4:** \</span\> Plot
the scattering from a collection of spherical particles

In the Fit Panel, there should be a single tab labelled \"Fitpage1\". In
that tab, choose the model category \"Sphere\" and the model \"sphere\".

\</div\>

The fit panel and a plot panel that appears should look like the
following:

[\<img width=\"500px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_fitpage1\_1.png\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_fitpage1_1.png)
[\<img width=\"500px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_sphere.png\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_sphere.png)

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task5\"\> **TASK 5:** \</span\> Change
the parameters and note the changes in the scattering pattern.

In the \"Fitpage1\" tab, scroll down to the bottom and:

-   Increase \"Npts\" to 200
-   Check the \"Log\" box

Next, click \"Compute\"

This will improve the fidelity of the modelled curve.

Now scroll back up and try adjusting the various model parameters one at
a time. Pressing enter after changing a value should recalculate the
scattering. If not, use the Compute button.

What effect do the each of the parameters have on the scattering curve?

-   scale
-   background
-   sld and sld\_solvent
-   radius

\</div\>\<h3 id=\"a2.2Cylinders\"\>\<span class=\"wikianchor\"
id=\"section22\"\>2.2 Cylinders\</span\>\</h3\> \<div
style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task6\"\> **TASK 6:** \</span\> Plot
the scattering from a collection of cylindrical particles

From the \"Fitting\" menu, select \"New Fit Page\".

In the Fit panel, a new tab labelled \"Fitpage2\" should appear. In that
tab, choose the model category \"Cylinder\" and the model \"cylinder\".

\</div\>

The fit panel and a plot panel that appears should look like the
following:

[\<img width=\"500px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_fitpage2\_1.png\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_fitpage2_1.png)
[\<img width=\"500px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_cylinder.png\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_cylinder.png)

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task7\"\> **TASK 7:** \</span\> Change
the parameters and note the changes in the scattering pattern.

In the \"Fitpage2\" tab, scroll down to the bottom and:

-   Increase \"Npts\" to 200
-   Check the \"Log\" box

Next, click \"Compute\"

This will improve the fidelity of the modelled curve.

Now scroll back up and try adjusting the various model parameters one at
a time. Pressing enter after changing a value should recalculate the
scattering. If not, use the Compute button.

What effect do the each of the parameters have on the scattering curve?

-   scale
-   background
-   sld and sld\_solvent
-   radius
-   length

\</div\>\<h3 id=\"a2.3Polydispersity\"\>\<span class=\"wikianchor\"
id=\"section23\"\>2.3 Polydispersity\</span\>\</h3\> \<div
style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task8\"\> **TASK 8:** \</span\> Apply
polydispersity to model parameters

Select the \"Fitpage1\" tab that contains the sphere model.

Find the section labelled \"Polydispersity and Orientational
Distribution\"

Click the \"On\" radio button and a new section should appear labelled
\"Distribution of radius\".

Enter a value for \"PD\[ratio\]\" between 0.0 and 1.0 - this is the
polydispersity defined as sigma\_r/r.

What effect does varying the polydispersity have on the scattering
curve?

Repeat the exercise for the cylinder model in \"Fitpage2\"

\</div\>\<h2 id=\"a3.FittingSANSdata\"\>\<span class=\"wikianchor\"
id=\"section3\"\>3. Fitting SANS data\</span\>\</h2\>

This part of the exercise will use real SANS data taken from a study of
surfactant self assembly in deep eutectic solvents (DES).

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task9\"\> **TASK 9:** \</span\> Restart
SasView

Before starting this part of the exercise, you should have a clean
SasView instance. Quit SasView and restart it.

\</div\>\<h3 id=\"a3.1BackgroundInformation\"\>\<span
class=\"wikianchor\" id=\"section31\"\>3.1 Background
Information\</span\>\</h3\>

Deep eutectic solvents are a class of ionic liquids formed from a
hydrogen bond donor and a halide salt. At a certain mixture ratio, the
eutectic mixture, the melting point is significantly depressed to values
below room temperature.

Here we will examine the self-assembly of a [\<span
class=\"icon\"\>​\</span\>surfactant](https://en.wikipedia.org/wiki/Surfactant)
, [\<span class=\"icon\"\>​\</span\>sodium dodecyl sulfate
(SDS)](https://en.wikipedia.org/wiki/Sodium_dodecyl_sulfate) in the deep
eutectic solvent formed from a 1:2 molar ratio mixture of [\<span
class=\"icon\"\>​\</span\>choline
chloride](https://en.wikipedia.org/wiki/Choline_chloride) and [\<span
class=\"icon\"\>​\</span\>urea](https://en.wikipedia.org/wiki/Urea) .

\<tbody\>

Sodium Dodecyl Sulfate

Choline Chloride

Urea

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_sds.png\"
alt=\"Structure of SDS\" title=\"Structure of SDS\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_sds.png)

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_choline.png\"
alt=\"Structure of choline chloride\" title=\"Structure of choline
chloride\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_choline.png)

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_urea.png\"
alt=\"Structure of Urea\" title=\"Structure of Urea\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_urea.png)

\</tbody\>

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task10\"\> **TASK 10:** \</span\>
Download the SANS data :
[TartuSasViewTutorialData.zip](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/TartuSasViewTutorialData.zip "Attachment 'TartuSasViewTutorialData.zip' in TartuSchoolSasView")
[​](http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/TartuSasViewTutorialData.zip "Download")
and unzip the file in a known location on your filesystem. Note where
you have placed the data.

\</div\>

You should now have a folder containing a set of files named as follows:

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_datafileslist.png\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_datafileslist.png)

The data are SANS curves collected on SANS2D at ISIS and D22 at ILL for
samples of protonated (normal) SDS in 1:2 d9-choline chloride:d4-urea.
This sample was chosen to give maximum contrast and minimum background
signal from incoherent scattering. There were 7 samples with 0.2 wt%,
0.5 wt%, 1.0 wt%, 2.0 wt%, 5.0 wt%, 7.5 wt% and 10 wt% of SDS in the DES
with the filenames corresponding to each sample given below:

\<tbody\>

Surfactant Concentration (wt%)

Data File

0.2

0p2hSDS\_dChCldUrea\_sub.txt

0.5

0p5hSDS\_dChCldUrea\_sub.txt

1.0

1hSDS\_dChCldUrea\_sub.txt

2.0

2hSDS\_dChCldUrea\_sub.txt

5.0

5hSDS\_dChCldUrea\_sub.txt

7.5

7p5hSDS\_dChCldUrea\_sub.txt

10.0

10hSDS\_dChCldUrea\_sub.txt

\</tbody\>

All the data files have been processed to 1D scattering curves with the
solvent background subtracted to leave only the coherent scattering
signal on absolute scale.

\<h3 id=\"a3.2CalculatingScatteringLengthDensity\"\>\<span
class=\"wikianchor\" id=\"section32\"\>3.2 Calculating Scattering Length
Density\</span\>\</h3\>

The scattering length density is given by

[\<img width=\"100px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_sld.png\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_sld.png)

Scattering lengths of relevant elements:

\<tbody\>

**Element**

**Scattering Length (fm)**

C

6.646

H

-3.739

D

6.671

N

9.36

O

5.803

Cl

9.577

\</tbody\>

Physical properties of the DES components:

\<tbody\>

**Component**

**Chemical Formula**

**Molecular Volume (Å3)**

**Density (g/cm3)**

d9-Choline Chloride

C5H5D9NOCl

210.77

1.17

d4-Urea

CD4N2O

75.55

1.41

\</tbody\>

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task11\"\> **TASK 11:** \</span\>
Calculate the scattering length density (SLD) of a 1:2 mole ratio
mixture of choline chloride and urea.

Use the information in the table above to calculate the SLD. There are
multiple ways to do so, including:

-   Calculating by hand
-   Using a spreadsheet
-   Using the SLD calculator built in to SasView (in the Tools menu).
-   Using online calculators e.g. [\<span
    class=\"icon\"\>​\</span\>https://www.ncnr.nist.gov/resources/activation/](https://www.ncnr.nist.gov/resources/activation/)

Try multiple ways and see if you get the same answer!

Remember that in mixtures, we use the volume fraction of each component
to calculate the overall scattering length density:

[\<img width=\"200px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/kemm37\_volumefraction\_sld.png\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/kemm37_volumefraction_sld.png)

-   The scattering length density of SDS is 0.3x10\<sup\>-6\</sup\>
    Å\<sup\>-2\</sup\>. If you have time, convince yourself that this is
    the correct value.

\</div\>\<h3 id=\"a3.3LoadingPlottingandExaminingthedata\"\>\<span
class=\"wikianchor\" id=\"section33\"\>3.3 Loading, Plotting, and
Examining the data\</span\>\</h3\>

You will now load the data into SasView and make a plot in order to
visually inspect the scattering curves.

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task12\"\> **TASK 12:** \</span\> Click
on the \"Load Data\" button in the Data Explorer

Locate the folder where you placed the data, select all the files in
that folder and click \"Open\" in the dialog.

\</div\>

The Available Data section of the Data Explorer should look something
like:

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_loaddata.png\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_loaddata.png)

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task13\"\> **TASK 13:** \</span\> Plot
the loaded data

Make sure that all the datasets have check marks next to them in the
Available Data section of the Data Explorer, as shown above.

Click the \"New Plot\" button in the Data Explorer.

\</div\>

A new window should appear with a plot of the data that looks something
like:

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/tartu\_dataplot.png\"
/\>](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/tartu_dataplot.png)

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task14\"\> **TASK 14:** \</span\>
Examining the Data.

Visually inspect the data, zooming in and making additional plots as
needed.

-   What trends do you notice?
-   What can you say about the possible solution structure from looking
    at the data?

\</div\>\<h3 id=\"a3.4GuinerandKratkyPlots\"\>\<span
class=\"wikianchor\" id=\"section34\"\>3.4 Guiner and Kratky
Plots\</span\>\</h3\> \<div style=\"background: lightblue\"
class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task15\"\> **TASK 15:** \</span\>
Guiner Analysis

Read the SasView Documentation here : [\<span
class=\"icon\"\>​\</span\>http://www.sasview.org/docs/user/sasgui/guiframe/graph\_help.html](http://www.sasview.org/docs/user/sasgui/guiframe/graph_help.html)
which describes how to change the plotting scale and make linear fits.

Select only 7p5hSDS\_dChCldUrea\_sub.txt in the data explorer and create
a new plot of it.

-   Perform a guinier analysis
    -   Where is it likely to be linear for this data?

<!-- -->

-   If you were to be looking at the lowest concentration data, what
    type of guinier analysis would you need to do?

\</div\>\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task16\"\> **TASK 16:** \</span\>
Kratky Plot

Select the lowest concentration data only in the data explorer by
ensuring only 0p2hSDS\_dChCldUrea\_sub.txt has a check mark next to it
and create a new plot of that data set.

-   Make a Kratky plot

Repeat for the 7p5hSDS\_dChCldUrea\_sub.txt dataset.

-   What do these plots tell you about your data and initial evaluation?

\</div\>\<h3 id=\"a3.5Fittingthedata\"\>\<span class=\"wikianchor\"
id=\"section35\"\>3.5 Fitting the data\</span\>\</h3\> \<div
style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task17\"\> **TASK 17:** \</span\>
Fitting the lowest concentration data.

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

\</div\>\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task18\"\> **TASK 18:** \</span\>
Fitting the other data, starting with the 7.5 wt% data set.

Repeat for other concentrations

-   Does the same model fit all data?
-   What is consistent between datasets? What is different?

\</div\>\<h2 id=\"Resources\"\>\<span class=\"wikianchor\"
id=\"resources\"\>Resources\</span\>\</h2\>

-   The original
    [paper](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/MicelleStructureinDeepEutecticSolvents.pdf "Attachment 'MicelleStructureinDeepEutecticSolvents.pdf' in TartuSchoolSasView")
    [​](http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/MicelleStructureinDeepEutecticSolvents.pdf "Download")
    and [supplementary
    information](http://trac.sasview.org/attachment/wiki/TartuSchoolSasView/MicelleStructureinDeepEutecticSolventsSupplementaryInformation.pdf "Attachment 'MicelleStructureinDeepEutecticSolventsSupplementaryInformation.pdf' in TartuSchoolSasView")
    [​](http://trac.sasview.org/raw-attachment/wiki/TartuSchoolSasView/MicelleStructureinDeepEutecticSolventsSupplementaryInformation.pdf "Download")
-   NIST SLD calculator [\<span
    class=\"icon\"\>​\</span\>https://www.ncnr.nist.gov/resources/activation/](https://www.ncnr.nist.gov/resources/activation/)
-   NIST Scattering Length and Scattering Cross Section Database [\<span
    class=\"icon\"\>​\</span\>https://www.ncnr.nist.gov/resources/n-lengths/](https://www.ncnr.nist.gov/resources/n-lengths/)

\</body\>\</html\>
