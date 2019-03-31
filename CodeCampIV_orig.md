SasView Code Camp-IV {#SasViewCodeCamp-IV}
====================

*(Last edited: 05-Jan-2016)*

Introduction {#Introduction}
------------

The fourth [[​]{.icon}SasView](http://www.sasview.org/){.ext-link} Code
Camp was held from March 15th to 22nd 2016, hosted by the
[[​]{.icon}Reactor Institute
Delft](http://www.tnw.tudelft.nl/en/cooperation/facilities/reactor-instituut-delft/){.ext-link}
at [[​]{.icon}TU Delft](http://tudelft.nl){.ext-link} in The
Netherlands.

Local arrangements were made by Wim Bouwman with details on the
[planning
page](http://trac.sasview.org/wiki/CodeCampIV/Planning){.wiki}.

Initial Goals {#InitialGoals}
-------------

The primary goals of this code camp were those from the
[[​]{.icon}roadmap](https://github.com/SasView/documents/blob/master/SasView%20Roadmap.md){.ext-link},
namely:

-   Move models to new independent sasmodels package

<!-- -->

-   Review all model documentation for accuracy

<!-- -->

-   Begin refactoring tutorial documentation to \"getting started\"
    tutorial

<!-- -->

-   Redesign model framework to use the new sasmodels package

<!-- -->

-   Enable OpenCl GPU utilization for models and work on simplifying
    access for all users

<!-- -->

-   Begin work on integrating SESANS into the SasView GUI

<!-- -->

-   Usual bug fixes and other minor improvements as time and interest
    permit

These items built on the work done at the previous code camp and are
focussed on the goal of delivering v4.0 of SasView, as per the roadmap.

> The major task for this release will be the separation of the model
> calculation code from the GUI. This work is currently underway with
> the model package in a separate repository (sasmodels) and models
> being gradually migrated to the new framework. This project will
> significantly clean up the code base and start disentangling the
> computational code from the GUI code which has crept in over the
> years. Importantly, it will also hugely simplify the process of
> implementing new models, provide the ability for users to drop in
> either a C or python SasView discoverable model and provide access to
> the built-in polydispersity functions. This has been identified as the
> biggest stumbling block for further uptake by the community: it is
> both a frustration to current users and is preventing many power users
> from embracing SasView more fully.

> Additionally, it will enable transparent access to multiprocessing and
> GPU support for many users. On most macs this could provide native
> speedups of 10 to 100 for complex fitting, while windows machines
> should see a modest speedups but will require the installation of
> OpenCl by most users to take full advantage of the GPU speedup. This
> process will be simplified as much as possible for the user. The
> sasmodels package will incorporate calculation of SESANS curves from
> SANS models as well as native SESANS models. This will enable the use
> of sasmodels with BUMPS in scripts to fit SESANS data and prepare for
> the integration of SESANS fitting into the SasView GUI. Finally,
> subject to the availability of sufficient resources, all the model
> documentation will be reviewed and the tutorial documentation will
> begin to be redone.

Participants {#Participants}
------------

+-----------------------+-----------------------+-----------------------+
| Paul Butler (NIST)    | Steve King (ISIS)     | Andrew Jackson (ESS)  |
+-----------------------+-----------------------+-----------------------+
| Jeff Krzywon (NIST)   | Richard Heenan (ISIS) | Torben Nielsen (ESS)  |
+-----------------------+-----------------------+-----------------------+
| Paul Kienzle (NIST)   | Wim Bouwman (DUT)     | Piotr Rozyczko (ESS)  |
+-----------------------+-----------------------+-----------------------+
| Adam Washington       | Jurrian Bakker (DUT)  | Wojciech Potrzebowski |
| (Sheffield)           |                       | (ESS)                 |
+-----------------------+-----------------------+-----------------------+
| Miguel Gonzales (ILL) | Steven Parnell (DUT)  |                       |
+-----------------------+-----------------------+-----------------------+

Progress and Outcomes {#ProgressandOutcomes}
---------------------

This code camp brought together 14 developers working for 7 days on the
[[​]{.icon}SasView](http://github.com/sasview/sasview){.ext-link} and
[[​]{.icon}sasmodels](http://github.com/sasview/sasmodels){.ext-link}
code. Amongst the group were two new developers from ESS, Piotr Rozyczko
and Wojciech Potrzebowski, and two new SESANS developers, Steven Parnell
and Adam Washington.

The camp began with updates from all the partner labs. ESS presented the
planned work that will be done under the
[[​]{.icon}SINE2020](http://sine2020.eu){.ext-link} EU funded project.
The goals for SINE2020 are aligned with the SasView roadmap and focus on
the separation of UI code from computational code, development of new
UIs (CLI and GUI), and on optimisation of algorithms to enable real-time
analysis during experiments. This funded effort will allow some tasks
that had been foreseen for further along in the roadmap (new GUI work)
to be brought forward. The advent of this new SasView targeted funding
was welcomed as an exciting development in the evolution of the project.

The focus of this code camp was getting the code base ready for a v4.0
release where the primary focus is on delivering a simpler way for users
to add their own scattering models and accelerating the calculations so
that 2D fitting becomes more readily usable. Development of the SESANS
code to a point where it is available for users of the instruments in
Delft and ISIS was another key goal.

To achieve this, the development team was broken into [working
groups](http://trac.sasview.org/wiki/CodeCampIV/Planning/WorkingGroups){.wiki}
focusing on:

-   Implementation of SESANS fitting
-   Development of the sasmodels package
-   Integration of sasmodels and build/release systems
-   Documentation

As the week progressed, individual developers lent their time to other
groups as needs arose.

Prior to the code camp, the developers had implemented the majority of
models from SasView into the new sasmodels package. During the camp,
time was spent checking the documentation and correctness of these
models, including making sure they matched the previous output of
SasView. The sasmodels package itself was worked on to enhance the
performance of polydispersity and orientation distribution calculations,
replace some core mathematical functions with faster routines, and begin
to enable the use of the multi-level models (such as multi-shell and RPA
models) from SasView. There had already been work, prior to the camp, to
separate GUI from calculation and one of the first changes at the camp
was the merging of this new structure - separation of code into sasgui
and sascalc sub-modules - into the code base.

At the end of the camp, all of the SasView model code was removed and
all model calculations were now called from sasmodels. Some vestiges
remain - in particular the easy sum/multi model framework is still from
the old code - but this should be weeded out over the coming months.

### Code Stats {#CodeStats}

Over the camp [30]{.query_count
title="30 tickets for which changetime=2016-03-12..2016-03-25&status=closed&group=milestone&desc=1&max=0&order=id"}
tickets related to the release 4.0 milestone were closed.

Over the period of the camp, nine developers contributed to the
[[​]{.icon}SasView code
repository](http://github.com/sasview/sasview){.ext-link}. There were
141 commits to all branches and master had 2,364 files changed with
13,351 additions and 201,308 deletions.

There were contributions from 11 developers to the [[​]{.icon}sasmodels
code repository](http://github.com/sasview/sasmodels){.ext-link}. There
were 244 commits to all branches and master had 201 commits, with 301
files changed and 11,538 additions and 7,489 deletions.

Next Steps {#NextSteps}
----------

We expect to produce an alpha release of 4.0 relatively soon to allow
user testing of the new build using sasmodels. This will contain simple
models (no multi-level and no magnetism) but will otherwise have all the
features of v3.1.2. It will support users adding models using the new
framework, which was the key goal for a v4.0. Once multi-level and
magnetic models are implemented there will be a beta release, which can
then be tested prior to a full v4.0 release. This will expose the users
to the new functionality and enable faster feedback on problems.

The ESS developers will be following the SINE2020 project plan, with the
next step being a redesign of the SasView-sascalc API as a first step to
full separation of UI and calculation codes.

Photos {#Photos}
------

[[​]{.icon}All photos from the code camp on
Flickr](https://www.flickr.com/gp/andrewjjackson/ZL874e){.ext-link}

[![](https://farm2.staticflickr.com/1570/25886176391_4fdc8fc3d6_n.jpg "https://farm2.staticflickr.com/1570/25886176391_4fdc8fc3d6_n.jpg")](https://farm2.staticflickr.com/1570/25886176391_4fdc8fc3d6_n.jpg)
[![](https://farm2.staticflickr.com/1683/25348441694_9f093a9ecc_n.jpg "https://farm2.staticflickr.com/1683/25348441694_9f093a9ecc_n.jpg")](https://farm2.staticflickr.com/1683/25348441694_9f093a9ecc_n.jpg)
[![](https://farm2.staticflickr.com/1694/25680359950_9e12bfe165_n.jpg "https://farm2.staticflickr.com/1694/25680359950_9e12bfe165_n.jpg")](https://farm2.staticflickr.com/1694/25680359950_9e12bfe165_n.jpg)

Ticket Summary {#TicketSummary}
--------------

### Milestone 4.0 Tickets Closed {#Milestone4.0TicketsClosed}

::: {xmlns="http://www.w3.org/1999/xhtml"}
Milestone: SasView 4.0.0 [(30 matches)]{.numrows} {#milestone-sasview-4.0.0-30-matches .report-result}
-------------------------------------------------

+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?statu | org/query?s | /query?stat | uery?status | g/query?sta |
| s=closed&ch | tatus=close | us=closed&c | =closed&cha | tus=closed& |
| angetime=20 | d&changetim | hangetime=2 | ngetime=201 | changetime= |
| 16-03-12..2 | e=2016-03-1 | 016-03-12.. | 6-03-12..20 | 2016-03-12. |
| 016-03-25&g | 2..2016-03- | 2016-03-25& | 16-03-25&gr | .2016-03-25 |
| roup=milest | 25&group=mi | group=miles | oup=milesto | &group=mile |
| one&max=0&c | lestone&max | tone&max=0& | ne&max=0&co | stone&max=0 |
| ol=id&col=r | =0&col=id&c | col=id&col= | l=id&col=re | &col=id&col |
| esolution&c | ol=resoluti | resolution& | solution&co | =resolution |
| ol=summary& | on&col=summ | col=summary | l=summary&c | &col=summar |
| col=owner&c | ary&col=own | &col=owner& | ol=owner&co | y&col=owner |
| ol=reporter | er&col=repo | col=reporte | l=reporter& | &col=report |
| &order=id " | rter&order= | r&order=sum | order=owner | er&order=re |
| Sort by Tic | resolution  | mary "Sort  |  "Sort by O | porter "Sor |
| ket (ascend | "Sort by Re | by Summary  | wner (ascen | t by Report |
| ing)")      | solution (a | (ascending) | ding)")     | er (ascendi |
|             | scending)") | ")          |             | ng)")       |
+=============+=============+=============+=============+=============+
| [\#556](/ti | fixed       | [4.0        |             | smk78       |
| cket/556 "V |             | Windows     |             |             |
| iew ticket" |             | local build |             |             |
| ){.closed}  |             | is          |             |             |
|             |             | broken](/ti |             |             |
|             |             | cket/556 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#547](/ti | fixed       | [Selecting  |             | smk78       |
| cket/547 "V |             | an S(Q)     |             |             |
| iew ticket" |             | causes      |             |             |
| ){.closed}  |             | SasView     |             |             |
|             |             | 4.0-alpha   |             |             |
|             |             | to          |             |             |
|             |             | hang](/tick |             |             |
|             |             | et/547 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#545](/ti | fixed       | [Integrated | smk78       | smk78       |
| cket/545 "V |             | documentati |             |             |
| iew ticket" |             | on          |             |             |
| ){.closed}  |             | tocs need   |             |             |
|             |             | manual      |             |             |
|             |             | updating    |             |             |
|             |             | when new    |             |             |
|             |             | models are  |             |             |
|             |             | added](/tic |             |             |
|             |             | ket/545 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#544](/ti | fixed       | [control    |             | ajj         |
| cket/544 "V |             | order in    |             |             |
| iew ticket" |             | which fit   |             |             |
| ){.closed}  |             | parameters  |             |             |
|             |             | appear in   |             |             |
|             |             | gui for     |             |             |
|             |             | user        |             |             |
|             |             | supplied    |             |             |
|             |             | models](/ti |             |             |
|             |             | cket/544 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#538](/ti | fixed       | [Need to    | krzywon     | butler      |
| cket/538 "V |             | clean out   |             |             |
| iew ticket" |             | old         |             |             |
| ){.closed}  |             | sasmodels   |             |             |
|             |             | infrastruct |             |             |
|             |             | ure         |             |             |
|             |             | from        |             |             |
|             |             | SasView](/t |             |             |
|             |             | icket/538 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#533](/ti | fixed       | [Make       |             | ajj         |
| cket/533 "V |             | polydispers |             |             |
| iew ticket" |             | y           |             |             |
| ){.closed}  |             | work in     |             |             |
|             |             | sasview     |             |             |
|             |             | with        |             |             |
|             |             | sasmodels]( |             |             |
|             |             | /ticket/533 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#532](/ti | fixed       | [Handling   | gonzalezm   | ajj         |
| cket/532 "V |             | of custom   |             |             |
| iew ticket" |             | models via  |             |             |
| ){.closed}  |             | sasmodels]( |             |             |
|             |             | /ticket/532 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#531](/ti | invalid     | [What\'s    |             | piotr       |
| cket/531 "V |             | going on    |             |             |
| iew ticket" |             | with fit    |             |             |
| ){.closed}  |             | threads?](/ |             |             |
|             |             | ticket/531  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#515](/ti | fixed       | [SasView    |             | butler      |
| cket/515 "V |             | Menu bar    |             |             |
| iew ticket" |             | clarity](/t |             |             |
| ){.closed}  |             | icket/515 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#511](/ti | fixed       | [Restructur |             | butler      |
| cket/511 "V |             | e           |             |             |
| iew ticket" |             | Document    |             |             |
| ){.closed}  |             | tree in     |             |             |
|             |             | User        |             |             |
|             |             | Documentati |             |             |
|             |             | on](/ticket |             |             |
|             |             | /511 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#509](/ti | fixed       | [Replace    | wojciech    | wojciech    |
| cket/509 "V |             | J1.c with   |             |             |
| iew ticket" |             | cephes      |             |             |
| ){.closed}  |             | implementat |             |             |
|             |             | ion](/ticke |             |             |
|             |             | t/509 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#506](/ti | fixed       | [Fix        | ajj         | butler      |
| cket/506 "V |             | loading of  |             |             |
| iew ticket" |             | models in   |             |             |
| ){.closed}  |             | models.py   |             |             |
|             |             | and         |             |             |
|             |             | autodiscove |             |             |
|             |             | ry](/ticket |             |             |
|             |             | /506 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#505](/ti | fixed       | [List       |             | butler      |
| cket/505 "V |             | modules     |             |             |
| iew ticket" |             | needing     |             |             |
| ){.closed}  |             | changing to |             |             |
|             |             | accommodate |             |             |
|             |             | sasmodels   |             |             |
|             |             | new         |             |             |
|             |             | structure]( |             |             |
|             |             | /ticket/505 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#498](/ti | fixed       | [\$HOME/.ma | ajj         | pkienzle    |
| cket/498 "V |             | tplotlib    |             |             |
| iew ticket" |             | conflicts]( |             |             |
| ){.closed}  |             | /ticket/498 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#484](/ti | fixed       | [lamellarPC | richardh    | pkienzle    |
| cket/484 "V |             | is          |             |             |
| iew ticket" |             | precision   |             |             |
| ){.closed}  |             | limited](/t |             |             |
|             |             | icket/484 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#476](/ti | fixed       | [autogenera |             | pkienzle    |
| cket/476 "V |             | te          |             |             |
| iew ticket" |             | theory      |             |             |
| ){.closed}  |             | curves for  |             |             |
|             |             | sasmodels   |             |             |
|             |             | documentati |             |             |
|             |             | on](/ticket |             |             |
|             |             | /476 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#471](/ti | fixed       | [Remove     | butler      | butler      |
| cket/471 "V |             | welcome     |             |             |
| iew ticket" |             | menu item   |             |             |
| ){.closed}  |             | from help   |             |             |
|             |             | menu](/tick |             |             |
|             |             | et/471 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#456](/ti | fixed       | [Provide    |             | smk78       |
| cket/456 "V |             | DREAM       |             |             |
| iew ticket" |             | Results     |             |             |
| ){.closed}  |             | Panel with  |             |             |
|             |             | something   |             |             |
|             |             | to identify |             |             |
|             |             | data and    |             |             |
|             |             | age of      |             |             |
|             |             | results     |             |             |
|             |             | shown](/tic |             |             |
|             |             | ket/456 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#439](/ti | fixed       | [Hayter     | richardh    | butler      |
| cket/439 "V |             | Penfold MSA |             |             |
| iew ticket" |             | code needs  |             |             |
| ){.closed}  |             | checking](/ |             |             |
|             |             | ticket/439  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#434](/ti | fixed       | [Display    |             | smk78       |
| cket/434 "V |             | which Fit   |             |             |
| iew ticket" |             | Option      |             |             |
| ){.closed}  |             | (optimizer) |             |             |
|             |             | is in use   |             |             |
|             |             | on the      |             |             |
|             |             | FitPage](/t |             |             |
|             |             | icket/434 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#411](/ti | fixed       | [No stop    | piotr       | pkienzle    |
| cket/411 "V |             | button on   |             |             |
| iew ticket" |             | simultaneou |             |             |
| ){.closed}  |             | s           |             |             |
|             |             | fit](/ticke |             |             |
|             |             | t/411 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#410](/ti | fixed       | [error with | ajj         | butler      |
| cket/410 "V |             | raspberry   |             |             |
| iew ticket" |             | model](/tic |             |             |
| ){.closed}  |             | ket/410 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#377](/ti | fixed       | [HayterMSAs | pkienzle    | richardh    |
| cket/377 "V |             | q           |             |             |
| iew ticket" |             | erratic     |             |             |
| ){.closed}  |             | results at  |             |             |
|             |             | very small  |             |             |
|             |             | Q and needs |             |             |
|             |             | test on     |             |             |
|             |             | Mac](/ticke |             |             |
|             |             | t/377 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#364](/ti | fixed       | [Possible   | smk78       | gonzalezm   |
| cket/364 "V |             | inconsisten |             |             |
| iew ticket" |             | cy          |             |             |
| ){.closed}  |             | in          |             |             |
|             |             | Poly\_Gauss |             |             |
|             |             | Coil        |             |             |
|             |             | model](/tic |             |             |
|             |             | ket/364 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#361](/ti | fixed       | [Check all  | richardh    | ajj         |
| cket/361 "V |             | models for  |             |             |
| iew ticket" |             | order of    |             |             |
| ){.closed}  |             | parameters  |             |             |
|             |             | being       |             |             |
|             |             | passed](/ti |             |             |
|             |             | cket/361 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#348](/ti | fixed       | [control    | richardh    | richardh    |
| cket/348 "V |             | order in    |             |             |
| iew ticket" |             | which fit   |             |             |
| ){.closed}  |             | parameters  |             |             |
|             |             | appear in   |             |             |
|             |             | gui](/ticke |             |             |
|             |             | t/348 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#347](/ti | fixed       | [lamellarFF | richardh    | richardh    |
| cket/347 "V |             | HG          |             |             |
| iew ticket" |             | investigate |             |             |
| ){.closed}  |             | polydisp    |             |             |
|             |             | integration |             |             |
|             |             | ](/ticket/3 |             |             |
|             |             | 47 "View ti |             |             |
|             |             | cket")      |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#319](/ti | fixed       | [sasmodels  |             | ajj         |
| cket/319 "V |             | unit        |             |             |
| iew ticket" |             | testing](/t |             |             |
| ){.closed}  |             | icket/319 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#318](/ti | fixed       | [Integratio | smk78       | ajj         |
| cket/318 "V |             | n           |             |             |
| iew ticket" |             | of          |             |             |
| ){.closed}  |             | sasmodels   |             |             |
|             |             | documentati |             |             |
|             |             | on          |             |             |
|             |             | with        |             |             |
|             |             | SasView](/t |             |             |
|             |             | icket/318 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#270](/ti | wontfix     | [Verify     |             | smk78       |
| cket/270 "V |             | that BUMPS  |             |             |
| iew ticket" |             | is          |             |             |
| ){.closed}  |             | computing   |             |             |
|             |             | reduced     |             |             |
|             |             | chisq       |             |             |
|             |             | correctly]( |             |             |
|             |             | /ticket/270 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
:::
