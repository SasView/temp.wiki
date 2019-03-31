\<html\>\<body\>\<h1
id=\"SwednessSANSCourse-SANSDataAnalysisusingSasView\"\>Swedness SANS
Course - SANS Data Analysis using SasView\</h1\>

\<tbody\>

**Table of Contents**

[4. Rapid Evaluation of SANS data](Tutorials_Swedness_Lab1B#section4)

[4.1 Background Information](Tutorials_Swedness_Lab1B#section41)

[4.2 Evaluation of the SANS data](Tutorials_Swedness_Lab1B#section42)

. [4.3 Guiner and Kratky Plots](Tutorials_Swedness_Lab1B#section43)

\</tbody\>

\<h2 id=\"a5.RapidEvaluationofSANSdata\"\>\<span class=\"wikianchor\"
id=\"section4\"\>5. Rapid Evaluation of SANS data\</span\>\</h2\>

This part of the exercise will use the same real SANS data as the last
exercise - taken from a study of surfactant self assembly in deep
eutectic solvents (DES).

If you are continuing directly from the first part of the exercise -
\"Familiarisation with [SasView?](Tutorials_Swedness_SasView) and Data
Handling\" you can skip to TASK 17, otherwise start with TASK 10.

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task10\"\> **TASK 10:** \</span\>
Restart SasView

Before starting this part of the exercise, you should have a clean
SasView instance. Quit SasView and restart it.

\</div\>\<h3 id=\"a4.1BackgroundInformation\"\>\<span
class=\"wikianchor\" id=\"section41\"\>4.1 Background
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
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1B/kemm37\_sds.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_sds.png)

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1B/kemm37\_choline.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_choline.png)

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1B/kemm37\_urea.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_urea.png)

\</tbody\>

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task11\"\> **TASK 11:** \</span\> If
you haven\'t already done so, download the SANS data :
[SwednessSasViewTutorialData.zip](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1B/SwednessSasViewTutorialData.zip "Attachment 'SwednessSasViewTutorialData.zip' in Tutorials/Swedness/Lab1B")
[​](http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1B/SwednessSasViewTutorialData.zip "Download")
and unzip the file in a known location on your filesystem. Note where
you have placed the data.

\</div\>

You should now have a folder called \"Subtracted\" containing a set of
files named as follows:

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1B/kemm37\_datafileslist.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_datafileslist.png)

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

\<h3 id=\"a4.2Evaluationofthesubtracteddata\"\>\<span
class=\"wikianchor\" id=\"section42\"\>4.2 Evaluation of the subtracted
data\</span\>\</h3\>

You will now load the background subtracted data into SasView and make a
plot in order to visually inspect the scattering curves.

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task15\"\> **TASK 14:** \</span\>
Restart SasView

Before starting this part of the exercise, you should have a clean
SasView instance. Quit SasView and restart it.

\</div\>\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task16\"\> **TASK 15:** \</span\> Click
on the \"Load Data\" button in the Data Explorer

Locate the folder where you placed the data, select all the files in the
\"subtracted\" folder and click \"Open\" in the dialog.

\</div\>

The Available Data section of the Data Explorer should look something
like:

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1B/kemm37\_loaddata.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_loaddata.png)

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task17\"\> **TASK 16:** \</span\> Plot
the loaded data

Make sure that all the datasets have check marks next to them in the
Available Data section of the Data Explorer, as shown above.

Click the \"New Plot\" button in the Data Explorer.

\</div\>

A new window should appear with a plot of the data that looks something
like:

[\<img
src=\"http://trac.sasview.org/raw-attachment/wiki/Tutorials/Swedness/Lab1B/kemm37\_dataplot.png\"
/\>](http://trac.sasview.org/attachment/wiki/Tutorials/Swedness/Lab1B/kemm37_dataplot.png)

\<div style=\"background: lightblue\" class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task18\"\> **TASK 17:** \</span\>
Examining the Data.

Visually inspect the data, zooming in and making additional plots as
needed.

-   What trends do you notice?
-   What can you say about the possible solution structure from looking
    at the data?

\</div\>\<h3 id=\"a4.3GuinerandKratkyPlots\"\>\<span
class=\"wikianchor\" id=\"section43\"\>4.3 Guiner and Kratky
Plots\</span\>\</h3\> \<div style=\"background: lightblue\"
class=\"wikipage\"\>

\<span class=\"wikianchor\" id=\"task19\"\> **TASK 18:** \</span\>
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

\<span class=\"wikianchor\" id=\"task20\"\> **TASK 19:** \</span\>
Kratky Plot

Select the lowest concentration data only in the data explorer by
ensuring only 0p2hSDS\_dChCldUrea\_sub.txt has a check mark next to it
and create a new plot of that data set.

-   Make a Kratky plot

\</div\>\<h2 id=\"WhatsNext\"\>What\'s Next?\</h2\>

You can now move on to the next exercise [SLD Calculation and Data
Fitting](Tutorials_Swedness_Lab1C)

\<h2 id=\"Resources\"\>\<span class=\"wikianchor\"
id=\"resources\"\>Resources\</span\>\</h2\>

-   NIST SLD calculator [\<span
    class=\"icon\"\>​\</span\>https://www.ncnr.nist.gov/resources/activation/](https://www.ncnr.nist.gov/resources/activation/)
-   NIST Scattering Length and Scattering Cross Section Database [\<span
    class=\"icon\"\>​\</span\>https://www.ncnr.nist.gov/resources/n-lengths/](https://www.ncnr.nist.gov/resources/n-lengths/)

\</body\>\</html\>
