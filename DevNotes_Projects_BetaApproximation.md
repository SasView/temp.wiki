\<html\>\<body\>

Beta Approximation Work Package
-------------------------------

Incorporation of the \'Beta Approximation\' or \'Beta Correction\' for
S(Q) has long been identified as an important, yet often ignored,
correction in model fitting. However, implementing it in SasView is
non-trivial.

As of Summer 2018 we are starting to lay the groundwork, with the help
of two vacation students, one in the US and one in the UK.

They will approach the implementation from both the bottom-up (changing
the code kernel to compute amplitudes instead of intensities, etc) and
the top-down (the UI, model parameterisation, choice of effective
radius, etc).

As part of the implementation process, computations from SasView are
also being validated against those from SASfit, FISH and Matlab.

### Tasks

-   Understand exactly what the Beta Approximation calculation requires
-   Figure out how the SasView \'middle layer\' needs to change to
    implement the Beta Approximation calculation
-   Decide how best to redesign the UI to allow a User to make use of
    the Beta Approximation calculation
-   Decide how best to implement the Effective Radius (ER) of
    interaction in S(Q) calculations (may involve an overhaul of
    constraints in SasView)
-   Provide unit tests
-   Provide documentation

### Guiding References

-   *Analysis of small angle neutron scattering spectra from
    polydisperse interacting colloids.* M Kotlarchyk & S‐H Chen.
    *Journal of Chemical Physics* 79, 2461 (1983) [\<span
    class=\"icon\"\>​\</span\>https://doi.org/10.1063/1.446055](https://doi.org/10.1063/1.446055)
-   *A critical examination of the decoupling approximation for
    small-angle scattering from hard ellipsoids of revolution.* DG
    Greene, DV Ferraro, AM Lenhoff & NJ Wagner. *Journal of Applied
    Crystallography* 49, 1734 (2016) [\<span
    class=\"icon\"\>​\</span\>https://doi.org/10.1107/S1600576716012929](https://doi.org/10.1107/S1600576716012929)
-   *SANS from concentrated dispersion.* S Kline. *NCNR Summer School.
    Neutron Small Angle Scattering and Reflectometry from Submicron
    Structures* . June 5 - 9, (2000) [\<span
    class=\"icon\"\>​\</span\>https://www.ncnr.nist.gov/programs/sans/pdf/sans\_conc\_disp.pdf](https://www.ncnr.nist.gov/programs/sans/pdf/sans_conc_disp.pdf)

Contributors
------------

-   Paul Kienzle & Greg Suczewski (student)
-   Richard Heenan & Torin Cooper-Bennun (student)
-   Yun Liu

<!-- -->

-   Paul Butler
-   Wojtek Potrzebowski
-   William Heller
-   Steve King

Tickets
-------

\<div xmlns=\"http://www.w3.org/1999/xhtml\"\>

Milestone: SasView 5.0.0 \<span class=\"numrows\"\>(7 matches)\</span\>
-----------------------------------------------------------------------

\<thead\> \</thead\> \<tbody\> \</tbody\> \<tbody\> \</tbody\> \<tbody\>
\</tbody\> \<tbody\> \</tbody\> \<tbody\> \</tbody\> \<tbody\>
\</tbody\> \<tbody\> \</tbody\>

\<tbody\>

[Ticket](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#1149](/ticket/1149 "View ticket")

[qt5 - Separate composition of mixture models in
GUI](/ticket/1149 "View ticket")

tcbennun

tcbennun

[\#1136](/ticket/1136 "View ticket")

fixed

[QT5 GUI - rename FitPage0 to Fitpage1 or rename M1 to
M0](/ticket/1136 "View ticket")

richardh

richardh

[\#1135](/ticket/1135 "View ticket")

[QT GUI - complex constraints (master
ticket)](/ticket/1135 "View ticket")

tcbennun

tcbennun

[\#1130](/ticket/1130 "View ticket")

fixed

[QT GUI - cannot fit any S(Q) params if using P(Q)S(Q)
model](/ticket/1130 "View ticket")

tcbennun

[\#1119](/ticket/1119 "View ticket")

duplicate

[external calls to sasmodels needing
beta(Q)](/ticket/1119 "View ticket")

richardh

richardh

[\#1116](/ticket/1116 "View ticket")

[qt5 user level, changes to model tab](/ticket/1116 "View ticket")

tcbennun

richardh

[\#1115](/ticket/1115 "View ticket")

wontfix

[qt5 user level S(Q) tab](/ticket/1115 "View ticket")

richardh

Milestone: SasView Next Release +1 \<span class=\"numrows\"\>(14 matches)\</span\>
----------------------------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#1153](/ticket/1153 "View ticket")

[Separate composition of mixture models in
GUI](/ticket/1153 "View ticket")

tcbennun

[\#1126](/ticket/1126 "View ticket")

[Passing additional computed, non-fitting, parameter values back from
models](/ticket/1126 "View ticket")

richardh

richardh

[\#1122](/ticket/1122 "View ticket")

[General documentation for beta(Q) modification of
S(Q)](/ticket/1122 "View ticket")

richardh

richardh

[\#1117](/ticket/1117 "View ticket")

fixed

[qt5 user level Data window](/ticket/1117 "View ticket")

richardh

[\#1114](/ticket/1114 "View ticket")

fixed

[qt5 gui - model parameter table not displaying well in
Windows](/ticket/1114 "View ticket")

tcbennun

richardh

[\#1113](/ticket/1113 "View ticket")

wontfix

[qt5 gui - constraints not working?](/ticket/1113 "View ticket")

richardh

richardh

[\#1065](/ticket/1065 "View ticket")

[Check the parameter names for complex mixture
models](/ticket/1065 "View ticket")

pkienzle

[\#1063](/ticket/1063 "View ticket")

[Need unit tests for combined models P(Q)S(Q)
etc](/ticket/1063 "View ticket")

awashington

awashington

[\#1001](/ticket/1001 "View ticket")

[allow mixtures with some components being
P\*S](/ticket/1001 "View ticket")

pkienzle

[\#780](/ticket/780 "View ticket")

[let the user set effective radius in
P(Q)\*S(Q)](/ticket/780 "View ticket")

pkienzle

[\#746](/ticket/746 "View ticket")

wontfix

[Consider enhanced fitting constraints](/ticket/746 "View ticket")

richardh

[\#587](/ticket/587 "View ticket")

[Refactor sum/product model](/ticket/587 "View ticket")

pkienzle

[\#487](/ticket/487 "View ticket")

[Constraints should be relational operator not assignment
operators](/ticket/487 "View ticket")

butler

[\#475](/ticket/475 "View ticket")

[Add volume fraction explicitly in all relevant
models](/ticket/475 "View ticket")

smk78

Milestone: sasmodels 1.0 \<span class=\"numrows\"\>(5 matches)\</span\>
-----------------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#1202](/ticket/1202 "View ticket")

fixed

[beta approx branch doesn\'t support ER/VR
tests](/ticket/1202 "View ticket")

GitHub \<noreply\@github.com\>

pkienzle

[\#1201](/ticket/1201 "View ticket")

fixed

[default effective radius type](/ticket/1201 "View ticket")

GitHub \<noreply\@github.com\>

pkienzle

[\#1121](/ticket/1121 "View ticket")

[validation of beta(Q) and other calculations against external
code](/ticket/1121 "View ticket")

richardh

[\#1120](/ticket/1120 "View ticket")

[beta(Q) approx models to edit](/ticket/1120 "View ticket")

richardh

richardh

[\#491](/ticket/491 "View ticket")

[adding support for F(Q) in sasmodels](/ticket/491 "View ticket")

wojciech

butler

Milestone: sasmodels Next Release +1 \<span class=\"numrows\"\>(2 matches)\</span\>
-----------------------------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?workpackage=Beta+Approximation+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#1118](/ticket/1118 "View ticket")

[middle level - sort out P(Q)S(Q) including
beta(Q)](/ticket/1118 "View ticket")

richardh

richardh

[\#1096](/ticket/1096 "View ticket")

[improve structure factor calculations with beta
approximation](/ticket/1096 "View ticket")

pkienzle

\</tbody\>

\</div\>

\</body\>\</html\>
