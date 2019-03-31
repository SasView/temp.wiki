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
    *Journal of Chemical Physics* 79, 2461 (1983)
    [​https://doi.org/10.1063/1.446055](https://doi.org/10.1063/1.446055)
-   *A critical examination of the decoupling approximation for
    small-angle scattering from hard ellipsoids of revolution.* DG
    Greene, DV Ferraro, AM Lenhoff & NJ Wagner. *Journal of Applied
    Crystallography* 49, 1734 (2016)
    [​https://doi.org/10.1107/S1600576716012929](https://doi.org/10.1107/S1600576716012929)
-   *SANS from concentrated dispersion.* S Kline. *NCNR Summer School.
    Neutron Small Angle Scattering and Reflectometry from Submicron
    Structures* . June 5 - 9, (2000)
    [​https://www.ncnr.nist.gov/programs/sans/pdf/sans\_conc\_disp.pdf](https://www.ncnr.nist.gov/programs/sans/pdf/sans_conc_disp.pdf)

Contributors
------------

-   Paul Kienzle & Greg Suczewski (student)
-   Richard Heenan & Torin Cooper-Bennun (student)
-   Yun Liu
-   Paul Butler
-   Wojtek Potrzebowski
-   William Heller
-   Steve King

Tickets
-------

Milestone: SasView 5.0.0 (7 matches)
------------------------------------

+-----------------------------------------------------------------------+
| [Ticket](http://trac.sasview.org/query?workpackage=Beta+Approximation |
| +Project&group=milestone&max=0&col=id&col=resolution&col=summary&col= |
| owner&col=reporter&order=id "Sort by Ticket (ascending)")             |
| [Resolution](http://trac.sasview.org/query?workpackage=Beta+Approxima |
| tion+Project&group=milestone&max=0&col=id&col=resolution&col=summary& |
| col=owner&col=reporter&order=resolution "Sort by Resolution (ascendin |
| g)")                                                                  |
| [Summary](http://trac.sasview.org/query?workpackage=Beta+Approximatio |
| n+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col |
| =owner&col=reporter&order=summary "Sort by Summary (ascending)")      |
| [Owner](http://trac.sasview.org/query?workpackage=Beta+Approximation+ |
| Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=o |
| wner&col=reporter&order=owner "Sort by Owner (ascending)")            |
| [Reporter](http://trac.sasview.org/query?workpackage=Beta+Approximati |
| on+Project&group=milestone&max=0&col=id&col=resolution&col=summary&co |
| l=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")   |
+=======================================================================+
| [\#1149](/ticket/1149 "View ticket") [qt5 - Separate composition of   |
| mixture models in GUI](/ticket/1149 "View ticket") tcbennun tcbennun  |
+-----------------------------------------------------------------------+
| Milestone: SasView Next Release +1 (14 matches)                       |
| -----------------------------------------------                       |
+-----------------------------------------------------------------------+
| [\#1153](/ticket/1153 "View ticket") [Separate composition of mixture |
| models in GUI](/ticket/1153 "View ticket") tcbennun                   |
+-----------------------------------------------------------------------+
| Milestone: sasmodels 1.0 (5 matches)                                  |
| ------------------------------------                                  |
+-----------------------------------------------------------------------+
| [\#1202](/ticket/1202 "View ticket") fixed [beta approx branch        |
| doesn\'t support ER/VR tests](/ticket/1202 "View ticket") GitHub      |
| \<noreply\@github.com\> pkienzle                                      |
+-----------------------------------------------------------------------+
| Milestone: sasmodels Next Release +1 (2 matches)                      |
| ------------------------------------------------                      |
+-----------------------------------------------------------------------+
| [\#1118](/ticket/1118 "View ticket") [middle level - sort out         |
| P(Q)S(Q) including beta(Q)](/ticket/1118 "View ticket") richardh      |
| richardh                                                              |
+-----------------------------------------------------------------------+
