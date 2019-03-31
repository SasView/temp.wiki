\<html\>\<body\>\<h1
id=\"KEMM37Lab1B-SANSDataAnalysisusingSasView\"\>KEMM37 Lab 1B - SANS
Data Analysis using SasView\</h1\>

\<tbody\>

**Table of Contents**

[5. Fitting SANS data](Tutorials_Swedness_Lab1C#section5)

[5.1 Background Information](Tutorials_Swedness_Lab1C#section51)

[5.2 Calculating Scattering Length
Density](Tutorials_Swedness_Lab1C#section52)

[5.3 Fitting the data](Tutorials_Swedness_Lab1C#section53)

[Resources](Tutorials_Swedness_Lab1C#resources)

\</tbody\>

\<h2 id=\"a5.FittingSANSdata\"\>\<span class=\"wikianchor\"
id=\"section5\"\>5. Fitting SANS data\</span\>\</h2\>

This part of the exercise will use the same real SANS data as the
previous exercises - taken from a study of surfactant self assembly in
deep eutectic solvents (DES).

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task10\"\> **TASK 10:** \</span\>
Restart SasView

Before starting this part of the exercise, you should have a clean
SasView instance. Quit SasView and restart it.

\</div\>\<h3 id=\"a5.1BackgroundInformation\"\>\<span
class=\"wikianchor\" id=\"section51\"\>5.1 Background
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
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1C/kemm37\_sds.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_sds.png)

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1C/kemm37\_choline.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_choline.png)

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1C/kemm37\_urea.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_urea.png)

\</tbody\>

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task11\"\> **TASK 11:** \</span\> If
you haven\'t already done so download the SANS data :
[SwednessSasViewTutorialData.zip](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1C/SwednessSasViewTutorialData.zip "Attachment 'SwednessSasViewTutorialData.zip' in Tutorials/Swedness/Lab1C")
[​](http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1C/SwednessSasViewTutorialData.zip "Download")
and unzip the file in a known location on your filesystem. Note where
you have placed the data.

\</div\>

You should now have a folder called \"Subtracted\" containing a set of
files named as follows:

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1C/kemm37\_datafileslist.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_datafileslist.png)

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

\<h3 id=\"a5.2CalculatingScatteringLengthDensity\"\>\<span
class=\"wikianchor\" id=\"section52\"\>5.2 Calculating Scattering Length
Density\</span\>\</h3\>

The scattering length density is given by

[\<img width=\"100px\"
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1C/kemm37\_sld.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_sld.png)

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
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1C/kemm37\_volumefraction\_sld.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1C/kemm37_volumefraction_sld.png)

\<h3 id=\"a5.3Fittingthedata\"\>\<span class=\"wikianchor\"
id=\"section5.\"\>5.3 Fitting the data\</span\>\</h3\> \<div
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
-   Select parameters to fit and run the fit by clicking \"Fit\" at the
    bottom of the fitting panel.
    -   Do you get a good fit?
    -   Are the parameters you get physically reasonable?

\</div\>\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task20\"\> **TASK 20:** \</span\>
Fitting the other data, starting with the 7.5 wt% data set.

Repeat for other concentrations

-   Does the same model fit all data?
    -   If not, what models do you use?
    -   What do you observe about the higher concentration data sets?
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
