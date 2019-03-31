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

<!-- -->

-   Paul Butler
-   Wojtek Potrzebowski
-   William Heller
-   Steve King

Tickets
-------

Milestone: SasView 5.0.0 (7 matches)
------------------------------------

+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?workp | org/query?w | /query?work | uery?workpa | g/query?wor |
| ackage=Beta | orkpackage= | package=Bet | ckage=Beta+ | kpackage=Be |
| +Approximat | Beta+Approx | a+Approxima | Approximati | ta+Approxim |
| ion+Project | imation+Pro | tion+Projec | on+Project& | ation+Proje |
| &group=mile | ject&group= | t&group=mil | group=miles | ct&group=mi |
| stone&max=0 | milestone&m | estone&max= | tone&max=0& | lestone&max |
| &col=id&col | ax=0&col=id | 0&col=id&co | col=id&col= | =0&col=id&c |
| =resolution | &col=resolu | l=resolutio | resolution& | ol=resoluti |
| &col=summar | tion&col=su | n&col=summa | col=summary | on&col=summ |
| y&col=owner | mmary&col=o | ry&col=owne | &col=owner& | ary&col=own |
| &col=report | wner&col=re | r&col=repor | col=reporte | er&col=repo |
| er&order=id | porter&orde | ter&order=s | r&order=own | rter&order= |
|  "Sort by T | r=resolutio | ummary "Sor | er "Sort by | reporter "S |
| icket (asce | n "Sort by  | t by Summar |  Owner (asc | ort by Repo |
| nding)")    | Resolution  | y (ascendin | ending)")   | rter (ascen |
|             | (ascending) | g)")        |             | ding)")     |
|             | ")          |             |             |             |
+=============+=============+=============+=============+=============+
| [\#1149](/t |             | [qt5 -      | tcbennun    | tcbennun    |
| icket/1149  |             | Separate    |             |             |
| "View ticke |             | composition |             |             |
| t")         |             | of mixture  |             |             |
|             |             | models in   |             |             |
|             |             | GUI](/ticke |             |             |
|             |             | t/1149 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1136](/t | fixed       | [QT5 GUI -  | richardh    | richardh    |
| icket/1136  |             | rename      |             |             |
| "View ticke |             | FitPage0 to |             |             |
| t")         |             | Fitpage1 or |             |             |
|             |             | rename M1   |             |             |
|             |             | to          |             |             |
|             |             | M0](/ticket |             |             |
|             |             | /1136 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1135](/t |             | [QT GUI -   | tcbennun    | tcbennun    |
| icket/1135  |             | complex     |             |             |
| "View ticke |             | constraints |             |             |
| t")         |             | (master     |             |             |
|             |             | ticket)](/t |             |             |
|             |             | icket/1135  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1130](/t | fixed       | [QT GUI -   |             | tcbennun    |
| icket/1130  |             | cannot fit  |             |             |
| "View ticke |             | any S(Q)    |             |             |
| t")         |             | params if   |             |             |
|             |             | using       |             |             |
|             |             | P(Q)S(Q)    |             |             |
|             |             | model](/tic |             |             |
|             |             | ket/1130 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1119](/t | duplicate   | [external   | richardh    | richardh    |
| icket/1119  |             | calls to    |             |             |
| "View ticke |             | sasmodels   |             |             |
| t")         |             | needing     |             |             |
|             |             | beta(Q)](/t |             |             |
|             |             | icket/1119  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1116](/t |             | [qt5 user   | tcbennun    | richardh    |
| icket/1116  |             | level,      |             |             |
| "View ticke |             | changes to  |             |             |
| t")         |             | model       |             |             |
|             |             | tab](/ticke |             |             |
|             |             | t/1116 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1115](/t | wontfix     | [qt5 user   |             | richardh    |
| icket/1115  |             | level S(Q)  |             |             |
| "View ticke |             | tab](/ticke |             |             |
| t")         |             | t/1115 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView Nex |             |             |             |             |
| t Release + |             |             |             |             |
| 1 (14 match |             |             |             |             |
| es)         |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ---         |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?workp | org/query?w | /query?work | uery?workpa | g/query?wor |
| ackage=Beta | orkpackage= | package=Bet | ckage=Beta+ | kpackage=Be |
| +Approximat | Beta+Approx | a+Approxima | Approximati | ta+Approxim |
| ion+Project | imation+Pro | tion+Projec | on+Project& | ation+Proje |
| &group=mile | ject&group= | t&group=mil | group=miles | ct&group=mi |
| stone&max=0 | milestone&m | estone&max= | tone&max=0& | lestone&max |
| &col=id&col | ax=0&col=id | 0&col=id&co | col=id&col= | =0&col=id&c |
| =resolution | &col=resolu | l=resolutio | resolution& | ol=resoluti |
| &col=summar | tion&col=su | n&col=summa | col=summary | on&col=summ |
| y&col=owner | mmary&col=o | ry&col=owne | &col=owner& | ary&col=own |
| &col=report | wner&col=re | r&col=repor | col=reporte | er&col=repo |
| er&order=id | porter&orde | ter&order=s | r&order=own | rter&order= |
|  "Sort by T | r=resolutio | ummary "Sor | er "Sort by | reporter "S |
| icket (asce | n "Sort by  | t by Summar |  Owner (asc | ort by Repo |
| nding)")    | Resolution  | y (ascendin | ending)")   | rter (ascen |
|             | (ascending) | g)")        |             | ding)")     |
|             | ")          |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1153](/t |             | [Separate   |             | tcbennun    |
| icket/1153  |             | composition |             |             |
| "View ticke |             | of mixture  |             |             |
| t")         |             | models in   |             |             |
|             |             | GUI](/ticke |             |             |
|             |             | t/1153 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1126](/t |             | [Passing    | richardh    | richardh    |
| icket/1126  |             | additional  |             |             |
| "View ticke |             | computed,   |             |             |
| t")         |             | non-fitting |             |             |
|             |             | ,           |             |             |
|             |             | parameter   |             |             |
|             |             | values back |             |             |
|             |             | from        |             |             |
|             |             | models](/ti |             |             |
|             |             | cket/1126 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1122](/t |             | [General    | richardh    | richardh    |
| icket/1122  |             | documentati |             |             |
| "View ticke |             | on          |             |             |
| t")         |             | for beta(Q) |             |             |
|             |             | modificatio |             |             |
|             |             | n           |             |             |
|             |             | of          |             |             |
|             |             | S(Q)](/tick |             |             |
|             |             | et/1122 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1117](/t | fixed       | [qt5 user   |             | richardh    |
| icket/1117  |             | level Data  |             |             |
| "View ticke |             | window](/ti |             |             |
| t")         |             | cket/1117 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1114](/t | fixed       | [qt5 gui -  | tcbennun    | richardh    |
| icket/1114  |             | model       |             |             |
| "View ticke |             | parameter   |             |             |
| t")         |             | table not   |             |             |
|             |             | displaying  |             |             |
|             |             | well in     |             |             |
|             |             | Windows](/t |             |             |
|             |             | icket/1114  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1113](/t | wontfix     | [qt5 gui -  | richardh    | richardh    |
| icket/1113  |             | constraints |             |             |
| "View ticke |             | not         |             |             |
| t")         |             | working?](/ |             |             |
|             |             | ticket/1113 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1065](/t |             | [Check the  |             | pkienzle    |
| icket/1065  |             | parameter   |             |             |
| "View ticke |             | names for   |             |             |
| t")         |             | complex     |             |             |
|             |             | mixture     |             |             |
|             |             | models](/ti |             |             |
|             |             | cket/1065 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1063](/t |             | [Need unit  | awashington | awashington |
| icket/1063  |             | tests for   |             |             |
| "View ticke |             | combined    |             |             |
| t")         |             | models      |             |             |
|             |             | P(Q)S(Q)    |             |             |
|             |             | etc](/ticke |             |             |
|             |             | t/1063 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1001](/t |             | [allow      |             | pkienzle    |
| icket/1001  |             | mixtures    |             |             |
| "View ticke |             | with some   |             |             |
| t")         |             | components  |             |             |
|             |             | being       |             |             |
|             |             | P\*S](/tick |             |             |
|             |             | et/1001 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#780](/ti |             | [let the    |             | pkienzle    |
| cket/780 "V |             | user set    |             |             |
| iew ticket" |             | effective   |             |             |
| )           |             | radius in   |             |             |
|             |             | P(Q)\*S(Q)] |             |             |
|             |             | (/ticket/78 |             |             |
|             |             | 0 "View tic |             |             |
|             |             | ket")       |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#746](/ti | wontfix     | [Consider   |             | richardh    |
| cket/746 "V |             | enhanced    |             |             |
| iew ticket" |             | fitting     |             |             |
| )           |             | constraints |             |             |
|             |             | ](/ticket/7 |             |             |
|             |             | 46 "View ti |             |             |
|             |             | cket")      |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#587](/ti |             | [Refactor   |             | pkienzle    |
| cket/587 "V |             | sum/product |             |             |
| iew ticket" |             | model](/tic |             |             |
| )           |             | ket/587 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#487](/ti |             | [Constraint |             | butler      |
| cket/487 "V |             | s           |             |             |
| iew ticket" |             | should be   |             |             |
| )           |             | relational  |             |             |
|             |             | operator    |             |             |
|             |             | not         |             |             |
|             |             | assignment  |             |             |
|             |             | operators]( |             |             |
|             |             | /ticket/487 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#475](/ti |             | [Add volume |             | smk78       |
| cket/475 "V |             | fraction    |             |             |
| iew ticket" |             | explicitly  |             |             |
| )           |             | in all      |             |             |
|             |             | relevant    |             |             |
|             |             | models](/ti |             |             |
|             |             | cket/475 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| sasmodels 1 |             |             |             |             |
| .0 (5 match |             |             |             |             |
| es)         |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ---         |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?workp | org/query?w | /query?work | uery?workpa | g/query?wor |
| ackage=Beta | orkpackage= | package=Bet | ckage=Beta+ | kpackage=Be |
| +Approximat | Beta+Approx | a+Approxima | Approximati | ta+Approxim |
| ion+Project | imation+Pro | tion+Projec | on+Project& | ation+Proje |
| &group=mile | ject&group= | t&group=mil | group=miles | ct&group=mi |
| stone&max=0 | milestone&m | estone&max= | tone&max=0& | lestone&max |
| &col=id&col | ax=0&col=id | 0&col=id&co | col=id&col= | =0&col=id&c |
| =resolution | &col=resolu | l=resolutio | resolution& | ol=resoluti |
| &col=summar | tion&col=su | n&col=summa | col=summary | on&col=summ |
| y&col=owner | mmary&col=o | ry&col=owne | &col=owner& | ary&col=own |
| &col=report | wner&col=re | r&col=repor | col=reporte | er&col=repo |
| er&order=id | porter&orde | ter&order=s | r&order=own | rter&order= |
|  "Sort by T | r=resolutio | ummary "Sor | er "Sort by | reporter "S |
| icket (asce | n "Sort by  | t by Summar |  Owner (asc | ort by Repo |
| nding)")    | Resolution  | y (ascendin | ending)")   | rter (ascen |
|             | (ascending) | g)")        |             | ding)")     |
|             | ")          |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1202](/t | fixed       | [beta       | GitHub      | pkienzle    |
| icket/1202  |             | approx      | \<noreply\@ |             |
| "View ticke |             | branch      | github.com\ |             |
| t")         |             | doesn\'t    | >           |             |
|             |             | support     |             |             |
|             |             | ER/VR       |             |             |
|             |             | tests](/tic |             |             |
|             |             | ket/1202 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1201](/t | fixed       | [default    | GitHub      | pkienzle    |
| icket/1201  |             | effective   | \<noreply\@ |             |
| "View ticke |             | radius      | github.com\ |             |
| t")         |             | type](/tick | >           |             |
|             |             | et/1201 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1121](/t |             | [validation |             | richardh    |
| icket/1121  |             | of beta(Q)  |             |             |
| "View ticke |             | and other   |             |             |
| t")         |             | calculation |             |             |
|             |             | s           |             |             |
|             |             | against     |             |             |
|             |             | external    |             |             |
|             |             | code](/tick |             |             |
|             |             | et/1121 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1120](/t |             | [beta(Q)    | richardh    | richardh    |
| icket/1120  |             | approx      |             |             |
| "View ticke |             | models to   |             |             |
| t")         |             | edit](/tick |             |             |
|             |             | et/1120 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#491](/ti |             | [adding     | wojciech    | butler      |
| cket/491 "V |             | support for |             |             |
| iew ticket" |             | F(Q) in     |             |             |
| )           |             | sasmodels]( |             |             |
|             |             | /ticket/491 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| sasmodels N |             |             |             |             |
| ext Release |             |             |             |             |
|  +1 (2 matc |             |             |             |             |
| hes)        |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----        |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?workp | org/query?w | /query?work | uery?workpa | g/query?wor |
| ackage=Beta | orkpackage= | package=Bet | ckage=Beta+ | kpackage=Be |
| +Approximat | Beta+Approx | a+Approxima | Approximati | ta+Approxim |
| ion+Project | imation+Pro | tion+Projec | on+Project& | ation+Proje |
| &group=mile | ject&group= | t&group=mil | group=miles | ct&group=mi |
| stone&max=0 | milestone&m | estone&max= | tone&max=0& | lestone&max |
| &col=id&col | ax=0&col=id | 0&col=id&co | col=id&col= | =0&col=id&c |
| =resolution | &col=resolu | l=resolutio | resolution& | ol=resoluti |
| &col=summar | tion&col=su | n&col=summa | col=summary | on&col=summ |
| y&col=owner | mmary&col=o | ry&col=owne | &col=owner& | ary&col=own |
| &col=report | wner&col=re | r&col=repor | col=reporte | er&col=repo |
| er&order=id | porter&orde | ter&order=s | r&order=own | rter&order= |
|  "Sort by T | r=resolutio | ummary "Sor | er "Sort by | reporter "S |
| icket (asce | n "Sort by  | t by Summar |  Owner (asc | ort by Repo |
| nding)")    | Resolution  | y (ascendin | ending)")   | rter (ascen |
|             | (ascending) | g)")        |             | ding)")     |
|             | ")          |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1118](/t |             | [middle     | richardh    | richardh    |
| icket/1118  |             | level -     |             |             |
| "View ticke |             | sort out    |             |             |
| t")         |             | P(Q)S(Q)    |             |             |
|             |             | including   |             |             |
|             |             | beta(Q)](/t |             |             |
|             |             | icket/1118  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1096](/t |             | [improve    |             | pkienzle    |
| icket/1096  |             | structure   |             |             |
| "View ticke |             | factor      |             |             |
| t")         |             | calculation |             |             |
|             |             | s           |             |             |
|             |             | with beta   |             |             |
|             |             | approximati |             |             |
|             |             | on](/ticket |             |             |
|             |             | /1096 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
