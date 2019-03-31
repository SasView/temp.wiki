Exercise 9 - SANS Data Analysis using SasView {#Exercise9-SANSDataAnalysisusingSasView}
=============================================

+-----------------------------------------------------------------------+
| **Table of Contents**                                                 |
+=======================================================================+
| [Introduction](http://trac.sasview.org/wiki/KEMM37/Lab1A#intro){.wiki |
| }                                                                     |
+-----------------------------------------------------------------------+
| [1. Familiarisation with                                              |
| SasView](http://trac.sasview.org/wiki/KEMM37/Lab1A#section1){.wiki}   |
+-----------------------------------------------------------------------+
| [2. Exploring geometrical                                             |
| models](http://trac.sasview.org/wiki/KEMM37/Lab1A#section2){.wiki}    |
+-----------------------------------------------------------------------+
| [2.1                                                                  |
| Spheres](http://trac.sasview.org/wiki/KEMM37/Lab1A#section21){.wiki}  |
+-----------------------------------------------------------------------+
| [2.2                                                                  |
| Cylinders](http://trac.sasview.org/wiki/KEMM37/Lab1A#section22){.wiki |
| }                                                                     |
+-----------------------------------------------------------------------+
| [2.3                                                                  |
| Polydispersity](http://trac.sasview.org/wiki/KEMM37/Lab1A#section23){ |
| .wiki}                                                                |
+-----------------------------------------------------------------------+
| [2.4                                                                  |
| Resolution](http://trac.sasview.org/wiki/KEMM37/Lab1A#section24){.wik |
| i}                                                                    |
+-----------------------------------------------------------------------+

[Introduction]{#intro .wikianchor} {#Introduction}
----------------------------------

This exercise will introduce you to analysing SANS data using
geometrical models in SasView. In the first lab session you will look at
how different shapes produce different scattering patterns, and how the
model parameters affect the scattering pattern. In the second lab
session you will then load some real SANS data and attempt to fit models
to the data in SasView.

This first exercise is divided into 2 sections:

1.  [Familiarisation with
    SasView](http://trac.sasview.org/wiki/KEMM37/Lab1A#section1){.wiki}
2.  [Exploring geometrical
    models](http://trac.sasview.org/wiki/KEMM37/Lab1A#section2){.wiki}

Before beginning the exercise, you must first ensure that SasView is
installed. If you have not done so already, follow [these installation
instructions](http://trac.sasview.org/wiki/KEMM37/InstallSasView){.wiki}.

Tasks you should perform are shown thus:

::: {.wikipage style="background: lightblue"}
**TASK 0:** Install SasView. Installation instructions can be found
here:
[KEMM37/InstallSasView](http://trac.sasview.org/wiki/KEMM37/InstallSasView){.wiki}
:::

[1.]{#section1 .wikianchor} Familiarisation with SasView {#a1.FamiliarisationwithSasView}
--------------------------------------------------------

::: {.wikipage style="background: lightblue"}
[**TASK 1:**]{#task1 .wikianchor} Start SasView. The application should
open and look something like the images below.
:::

+-----------------------------------+-----------------------------------+
| [![](http://trac.sasview.org/raw- | [![](http://trac.sasview.org/raw- |
| attachment/wiki/KEMM37/Lab1A/kemm | attachment/wiki/KEMM37/Lab1A/kemm |
| 37_sasviewmac.png){width="500px"} | 37_sasviewwin.png){width="500px"} |
| ](http://trac.sasview.org/attachm | ](http://trac.sasview.org/attachm |
| ent/wiki/KEMM37/Lab1A/kemm37_sasv | ent/wiki/KEMM37/Lab1A/kemm37_sasv |
| iewmac.png)                       | iewwin.png)                       |
+-----------------------------------+-----------------------------------+
| SasView 4.1.2 on Mac OS           | SasView 4.1.2 on Windows 10       |
+-----------------------------------+-----------------------------------+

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

The capabilities of SasView are described in more detail in the
[[​]{.icon}application
documentation](http://www.sasview.org/docs/user/user.html){.ext-link}
with links to the relevant parts of the documentation available as
\"Help\" buttons in each part of the GUI.

::: {.wikipage style="background: lightblue"}
[**TASK 2:**]{#task2 .wikianchor} Briefly familiarise yourself with
SasView panels, menus and documentation. Try changing to different
analysis tools.
:::

[2. Exploring geometrical models]{#section2 .wikianchor} {#a2.Exploringgeometricalmodels}
--------------------------------------------------------

In this part of the exercise, you will plot the scattering patterns
calculated using different geometrical models and explore the effect
that the model parameters have on the scattering.

::: {.wikipage style="background: lightblue"}
[**TASK 3:**]{#task3 .wikianchor} Restart SasView

Before starting this part of the exercise, you should have a clean
SasView instance. Quit SasView and restart it.
:::

### [2.1 Spheres]{#section21 .wikianchor} {#a2.1Spheres}

::: {.wikipage style="background: lightblue"}
[**TASK 4:**]{#task4 .wikianchor} Plot the scattering from a collection
of spherical particles

In the Fit Panel, there should be a single tab labelled \"Fitpage1\". In
that tab, choose the model category \"Sphere\" and the model \"sphere\".
:::

The fit panel and a plot panel that appears should look like the
following:

[![](http://trac.sasview.org/raw-attachment/wiki/KEMM37/Lab1A/kemm37_fitpage1_1.png){width="500px"}](http://trac.sasview.org/attachment/wiki/KEMM37/Lab1A/kemm37_fitpage1_1.png)
[![](http://trac.sasview.org/raw-attachment/wiki/KEMM37/Lab1A/kemm37_sphere.png){width="500px"}](http://trac.sasview.org/attachment/wiki/KEMM37/Lab1A/kemm37_sphere.png)

::: {.wikipage style="background: lightblue"}
[**TASK 5:**]{#task5 .wikianchor} Change the parameters and note the
changes in the scattering pattern.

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
:::

### [2.2 Cylinders]{#section22 .wikianchor} {#a2.2Cylinders}

::: {.wikipage style="background: lightblue"}
[**TASK 6:**]{#task6 .wikianchor} Plot the scattering from a collection
of cylindrical particles

From the \"Fitting\" menu, select \"New Fit Page\".

In the Fit panel, a new tab labelled \"Fitpage2\" should appear. In that
tab, choose the model category \"Cylinder\" and the model \"cylinder\".
:::

The fit panel and a plot panel that appears should look like the
following:

[![](http://trac.sasview.org/raw-attachment/wiki/KEMM37/Lab1A/kemm37_fitpage2_1.png){width="500px"}](http://trac.sasview.org/attachment/wiki/KEMM37/Lab1A/kemm37_fitpage2_1.png)[![](http://trac.sasview.org/raw-attachment/wiki/KEMM37/Lab1A/kemm37_cylinder.png){width="500px"}](http://trac.sasview.org/attachment/wiki/KEMM37/Lab1A/kemm37_cylinder.png)

::: {.wikipage style="background: lightblue"}
[**TASK 7:**]{#task7 .wikianchor} Change the parameters and note the
changes in the scattering pattern.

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
:::

### [2.3 Polydispersity]{#section23 .wikianchor} {#a2.3Polydispersity}

::: {.wikipage style="background: lightblue"}
[**TASK 8:**]{#task8 .wikianchor} Apply polydispersity to model
parameters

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
:::

### [2.4 Resolution]{#section24 .wikianchor} {#a2.4Resolution}

::: {.wikipage style="background: lightblue"}
[**TASK 9:**]{#task9 .wikianchor} Apply resolution functions to your
model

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
:::

What\'s Next? {#WhatsNext}
-------------

You can now move on to the second lab session looking at fitting of data
: [Lab 1B Data
Fitting](http://trac.sasview.org/wiki/KEMM37/Lab1B){.wiki}
