\<html\>\<body\>\<h1
id=\"Exercise9-SANSDataAnalysisusingSasView\"\>Exercise 9 - SANS Data
Analysis using SasView\</h1\>

\<tbody\>

**Table of Contents**

[Introduction](Tutorials_KU_SAS#intro)

[1. Familiarisation with SasView](Tutorials_KU_SAS#section1)

[2. Exploring geometrical models](Tutorials_KU_SAS#section2)

[2.1 Spheres](Tutorials_KU_SAS#section21)

[2.2 Cylinders](Tutorials_KU_SAS#section22)

[2.3 Polydispersity](Tutorials_KU_SAS#section23)

[2.4 Resolution](Tutorials_KU_SAS#section24)

[3. Fitting SANS data](Tutorials_KU_SAS#section3)

[3.1 Background Information](Tutorials_KU_SAS#section31)

[3.2 Calculating Scattering Length Density](Tutorials_KU_SAS#section32)

[3.3 Loading and Plotting the data](Tutorials_KU_SAS#section33)

[3.4 Fitting the data](Tutorials_KU_SAS#section34)

[Resources](Tutorials_KU_SAS#resources)

\</tbody\>

\<h2 id=\"Introduction\"\>\<span class=\"wikianchor\"
id=\"intro\"\>Introduction\</span\>\</h2\>

This exercise will introduce you to analysing SANS data using
geometrical models in SasView. In the firstly you will look at how
different shapes produce different scattering patterns, and how the
model parameters affect the scattering pattern. You will then load some
real SANS data and attempt to fit models to the data in SasView.

This first exercise is divided into 2 sections:

1.  [Familiarisation with SasView](Tutorials_KU_SAS#section1)
2.  [Exploring geometrical models](Tutorials_KU_SAS#section2)

Before beginning the exercise, you must first ensure that SasView is
installed. If you have not done so already, follow [these installation
instructions](KEMM37_InstallSasView) .

Tasks you should perform are shown thus:

\<div style=\"background: lightblue\" class=\"wikipage\"\>

**TASK 0:** Install SasView. Installation instructions can be found
here: [KEMM37/InstallSasView](KEMM37_InstallSasView)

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
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_sasviewmac.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_sasviewmac.png)

[\<img width=\"500px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_sasviewwin.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_sasviewwin.png)

SasView 4.1.2 on Mac OS

SasView 4.1.2 on Windows 10

\</tbody\>

The SasView user interface contains 4 main areas:

-   The Data Explorer
    -   This is where data is loaded and can then be plotted or sent to
        the various types of analysis.
    -   Models not associated with data (called \"Theories\" in SasView)
        can be plotted and converted to datasets.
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
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_fitpage1\_1.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_fitpage1_1.png)
[\<img width=\"500px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_sphere.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_sphere.png)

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
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_fitpage2\_1.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_fitpage2_1.png)
[\<img width=\"500px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_cylinder.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_cylinder.png)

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

-   Click the \"On\" radio button and a new section should appear
    labelled \"Distribution of radius\".

<!-- -->

-   Enter a value for \"PD\[ratio\]\" between 0.0 and 1.0 - this is the
    polydispersity defined as sigma\_r/r.

What effect does varying the polydispersity have on the scattering
curve?

Repeat the exercise for the cylinder model in \"Fitpage2\"

\</div\>\<h3 id=\"a2.4Resolution\"\>\<span class=\"wikianchor\"
id=\"section24\"\>2.4 Resolution\</span\>\</h3\> \<div
style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task9\"\> **TASK 9:** \</span\> Apply
resolution functions to your model

Select the \"Fitpage1\" tab that contains the sphere model.

Find the section labelled \"Polydispersity and Orientational
Distribution\"

-   Click the \"Off\" radio button and the polydispersity section should
    disappear

Find the section labelled \"Set Instrumental Smearing\"

-   Click on the \"Custom Pinhole Smear\" radio button and a data entry
    box should appear.

<!-- -->

-   Enter a value for the percentage dQ/Q that is applied to the model -
    start with a value of 10.

<!-- -->

-   Try various values of dQ/Q ranging from 1% to 50%.

What effect does this have on the scattering curve?

\</div\>\<h2 id=\"a3.FittingSANSdata\"\>\<span class=\"wikianchor\"
id=\"section3\"\>3. Fitting SANS data\</span\>\</h2\>

This part of the exercise will use real SANS data taken from a study of
surfactant self assembly in deep eutectic solvents (DES).

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task10\"\> **TASK 10:** \</span\>
Restart SasView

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
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_sds.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_sds.png)

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_choline.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_choline.png)

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_urea.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_urea.png)

\</tbody\>

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task11\"\> **TASK 11:** \</span\>
Download the SANS data :
[KUSasViewTutorialData.zip](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/KUSasViewTutorialData.zip "Attachment 'KUSasViewTutorialData.zip' in Tutorials/KU/SAS")
[​](http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/KUSasViewTutorialData.zip "Download")
and unzip the file in a known location on your filesystem. Note where
you have placed the data.

\</div\>

You should now have a folder called \"Subtracted\" containing a set of
files named as follows:

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_datafileslist.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_datafileslist.png)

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

Additionally there is a folder called \"Not subtracted\" containing the
data for task 14.

\<h3 id=\"a3.2CalculatingScatteringLengthDensity\"\>\<span
class=\"wikianchor\" id=\"section32\"\>3.2 Calculating Scattering Length
Density\</span\>\</h3\>

The scattering length density is given by

[\<img width=\"100px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_sld.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_sld.png)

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

\<span class=\"wikianchor\" id=\"task12\"\> **TASK 12:** \</span\>
Calculate the scattering length density (SLD) of a 1:2 mole ratio
mixture of choline chloride and urea.

Use the information in the table above to calculate the SLD. There are
multiple ways to do so, including:

-   Calculating by hand
-   Using a spreadsheet
-   Using the SLD calculator built in to SasView (in the Tools menu).
-   Using online calculators e.g. [\<span
    class=\"icon\"\>​\</span\>https://www.ncnr.nist.gov/resources/activation/](https://www.ncnr.nist.gov/resources/activation/)

Try calculating by hand and one or more of the other ways and see if you
get the same answer!

\</div\>

Remember that in mixtures, we use the volume fraction of each component
to calculate the overall scattering length density:

[\<img width=\"200px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_volumefraction\_sld.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_volumefraction_sld.png)

\<h3 id=\"a3.5LoadingdataandSubtractingaSolventBackground\"\>\<span
class=\"wikianchor\" id=\"section33\"\>3.5 Loading data and Subtracting
a Solvent Background\</span\>\</h3\>

You will now load in the original reduced data for the 0.5 wt%
concentration of SDS and subtract the solvent background from it.

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task13\"\> **TASK 13:** \</span\> Click
on the \"Load Data\" button in the Data Explorer

Locate the folder where you placed the data, select all the files in the
\"Not subtracted\" folder and click \"Open\" in the dialog.

\</div\>\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task14\"\> **TASK 14:** \</span\>
Subtract the solvent background using the \"Data Operation\" Tool

From the \"Tools\" menu, select \"Data Operation\".

\</div\>

You should have a window that looks something like this:

[\<img width=\"500px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_dataoperation.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_dataoperation.png)

\<div style=\"background: lightblue\" class=\"wikipage\"\>

Give your output data set a name of your choosing in the \"Output Data
Name\" box

In the \"Data 1\" drop down, select the sample data set
\"0p5hSDS\_dChCldUrea.txt\".

In the \"Operator\" drop down, choose \"-\" (minus)

In the \"Data 2\" drop down, select the solvent data set
\"dChCldUrea.txt\".

Click \"Apply\", then \"Close\"

In the data explorer, there should now be a data set with the name you
chose above.

Make a plot of the original data sets and your subtracted one to compare
them and check you did the subtraction correctly. Make sure that there
are check marks next to \"0p5hSDS\_dChCldUrea.txt\", \"dChCldUrea.txt\",
and the dataset with the name you chose. Click on \"New Plot\" at the
bottom of the Data Explorer.

Does the result look reasonable? What effects have subtracting the
solvent scattering from the sample scattering had on the scattering
curve? What are possible sources of the background signal that you are
removing?

\</div\>\<h3 id=\"a3.4LoadingandPlottingthesubtracteddata\"\>\<span
class=\"wikianchor\" id=\"section34\"\>3.4 Loading and Plotting the
subtracted data\</span\>\</h3\>

You will now load the background subtracted data into SasView and make a
plot in order to visually inspect the scattering curves.

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task15\"\> **TASK 15:** \</span\>
Restart SasView

Before starting this part of the exercise, you should have a clean
SasView instance. Quit SasView and restart it.

\</div\>\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task16\"\> **TASK 16:** \</span\> Click
on the \"Load Data\" button in the Data Explorer

Locate the folder where you placed the data, select all the files in the
\"subtracted\" folder and click \"Open\" in the dialog.

\</div\>

The Available Data section of the Data Explorer should look something
like:

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_loaddata.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_loaddata.png)

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task17\"\> **TASK 17:** \</span\> Plot
the loaded data

Make sure that all the datasets have check marks next to them in the
Available Data section of the Data Explorer, as shown above.

Click the \"New Plot\" button in the Data Explorer.

\</div\>

A new window should appear with a plot of the data that looks something
like:

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/KU/SAS/kemm37\_dataplot.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/KU/SAS/kemm37_dataplot.png)

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task18\"\> **TASK 18:** \</span\>
Examining the Data.

Visually inspect the data, zooming in and making additional plots as
needed.

-   What trends do you notice?
-   What can you say about the possible solution structure from looking
    at the data?

\</div\>\<h3 id=\"a3.5Fittingthedata\"\>\<span class=\"wikianchor\"
id=\"section35\"\>3.5 Fitting the data\</span\>\</h3\> \<div
style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task19\"\> **TASK 19:** \</span\>
Fitting the lowest concentration data.

Select the lowest concentration data only in the data explorer by
ensuring only 0p2hSDS\_dChCldUrea\_sub.txt has a check mark next to it
and click "Send to\" fitting.

-   Select the model for the structure you predicted for this dataset.
    -   How does it compare to the data?
-   Fill in parameters you know and adjust the others to see how close
    you get to the data.
    -   You calculated the solvent SLD earlier, and the SLD of
        protonated SDS is 0.33x10\<sup\>-6\</sup\> A\<sup\>-2\</sup\>
-   Select parameters to fit and run the fit by clicking \"Fit\" at the
    bottom of the fitting panel.
    -   Do you get a good fit?
    -   Are the parameters you get physically reasonable?

\</div\>\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task20\"\> **TASK 20:** \</span\>
Fitting the other data, starting with the 7.5 wt% data set.

Repeat for other concentrations

-   Does the same model fit all data?
-   What is consistent between datasets? What is different?

\</div\>\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task21\"\> **TASK 21:** \</span\>
Summarising the results

Having fitted all the data sets you can now summarise the results and
comment on the trends you observe.

\</div\>\<h2 id=\"Resources\"\>\<span class=\"wikianchor\"
id=\"resources\"\>Resources\</span\>\</h2\>

-   NIST SLD calculator [\<span
    class=\"icon\"\>​\</span\>https://www.ncnr.nist.gov/resources/activation/](https://www.ncnr.nist.gov/resources/activation/)
-   NIST Scattering Length and Scattering Cross Section Database [\<span
    class=\"icon\"\>​\</span\>https://www.ncnr.nist.gov/resources/n-lengths/](https://www.ncnr.nist.gov/resources/n-lengths/)

\</body\>\</html\>
