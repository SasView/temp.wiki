SasView Code Camp V {#SasViewCodeCampV}
===================

Introduction {#Introduction}
------------

The fifth SasView Code Camp was held at the [[​]{.icon}Spallation
Neutron Source](http://neutrons.ornl.gov){.ext-link}, Oak Ridge,
Tennessee from 4th to 11th October, 2016

Local arrangements were made by Mathieu Doucet with details on the
[planning page](http://trac.sasview.org/wiki/CodeCampV/Planning){.wiki}.

Initial Goals {#InitialGoals}
-------------

The management team met on Monday afternoon just prior to the Code Camp
to work on a proposed set of goals for the Camp based on the
[[​]{.icon}published
roadmap](https://github.com/SasView/documents/blob/master/SasView%20Roadmap%202015-11-24.md){.ext-link}
but informed by the many developments and activities that have taken
place since the last official update. For example the ESS contribution
through its SINE2020 funding to work on refactoring the GUI, an activity
targeted for 2019 in the roadmap, makes moot some of the smaller GUI
enhancements envisaged earlier. Further, the final release of SasView
version 4.0, completing the work from the [previous Code Camp in
Delft](http://trac.sasview.org/wiki/CodeCampIV){.wiki}, was released
just prior to the code camp. The plan was presented to the developers
and after a brief disscussion the primary goals for the code camp, which
will be translated to the next update to the
[[​]{.icon}roadmap](https://github.com/SasView/documents/blob/master/SasView%20Roadmap.md){.ext-link},
were agreed:

-   TBA from list of tickets

<!-- -->

-   Add a new corfunc perspective

<!-- -->

-   Added file converter to support multifile data

<!-- -->

-   Integrate SESANS into the SasView GUI

<!-- -->

-   Fix Save Project when constrained fits are used

<!-- -->

-   Continue work on GUI refactoring (and the clean separation of UI
    from computational code).

<!-- -->

-   Work on increasing model coverage looking at non-overlap with SASfit
    models.

<!-- -->

-   Begin work refactoring/clean-up of Batch fitting (to include batch
    operations on roi such as box sum and slices).

<!-- -->

-   Finish model documentation review and formatting

<!-- -->

-   Add missing documentation and documentation of new functionality

<!-- -->

-   Work on improving infrastructure (build systems, 64 bit/Anaconda on
    all platforms of build machines, trac, licensing, etc)

These tasks build on the work done for release 4.0 and are aimed at a
4.1 release in late 2016/early 2017. The major items for this release
are the integration of SESANS analysis, improvements to the Save Project
functionality, inclusion of some models from SasFit, enhanced
documentation and improved reliability.

Participants {#Participants}
------------

+-----------------+:----------------+-----------------+-----------------+
| Mathieu Doucet  | Andrew Jackson  | Paul Butler     | Steve King      |
| (ORNL)          | (ESS)           | (NIST)          | (STFC)          |
+-----------------+-----------------+-----------------+-----------------+
| Ricardo Ferraz  | Piotr Rozyczko  | Jeff Krzywon    | Richard Heenan  |
| Leal (ORNL)     | (ESS)           | (NIST)          | (STFC)          |
+-----------------+-----------------+-----------------+-----------------+
| Wim Bouwman     | Wojciech        | Dirk Honecker   | David Mannicke  |
| (Delft)         | Potrzebowski    | (ILL)           | (ANSTO)         |
|                 | (ESS)           |                 |                 |
+-----------------+-----------------+-----------------+-----------------+
| Jurrian Bakker  |                 |                 |                 |
| (Delft)         |                 |                 |                 |
+-----------------+-----------------+-----------------+-----------------+

Progress and Outcomes {#ProgressandOutcomes}
---------------------

This code camp brought 13 developers together to work for 7 days on the
[[​]{.icon}SasView](http://github.com/sasview/sasview){.ext-link} and
[[​]{.icon}sasmodels](http://github.com/sasview/sasmodels){.ext-link}
code, documentation, and development infrastructure. One new developer,
Dirk Honecker from ILL, joined the project.

As usual the camp began with introductions and updates from all the
partner labs. NIST indicated that SasView usage has grown significantly
among its users and staff, a trend that should only continue with the
new features available in release of 4.0. This collaborative community
approach to analysis software development is key to NIST's ability to
provide maximum data analysis support for the long term and the hope is
to expand the number of staff able to contribute beyond the current 3
developers as time goes on. ANSTO have been focused on delivering data
reduction for two new beam lines - Kookaburra and Bilby - but they want
to be able to support their users who analyse their data using SasView.
ISIS were happy to report that they had somehow managed to hire a summer
undergrad to work on the code this summer who was extraordinarily
productive providing many fixes and new features to the project. Several
people asked about the possibility of hiring him again and it was
suggested that was not out of the realm of possibility. From the ILL,
Dirk Honecker introduced himself and said that his primary interest was
in getting magnetic and oriented models working properly. SNS has users
who use SasView and the primary interest from the facility is in
incorporating sasmodels into their web-based data work flow, requiring
some work on the sasmodels API. Delft has done some work on the SESANS
project but not progressed as much as it would have liked on the code
since last code camp. Their hope is that they can get an initial access
to modelling SESANS data from within the SasView GUI at this code camp.
Finally, ESS have continued the work laid out in the SINE2020 project -
the first new specific funding for SasView since the UTK NSF grant ended
mid 2012 - focusing on GUI redesign for SasView, SasFit integration work
and performance enhancement of sasmodels.

While not slated for deployment in the next release, the work on GUI
refactoring and SASfit model integration, tasks receiving the attention
of the full time SasView developers at ESS, continued at this code camp
in preparation for release 5.0. As part of that effort, some review
discussions were undertaken and a few other developers began to help
with those tasks both to speed up the development to meet our target
release but more importantly to start learning the new code base for a
smooth transition as the time approaches.

To focus the work for the code camp, the management team made proposed
we target late 2016 for a v4.1 release of the features discussed and
agreed. In order to achieve this, the development team was placed in
[groups?](http://trac.sasview.org/wiki/CodeCampVWorkingGroups){.missing
.wiki} focusing on:

-   New GUI
-   SESANS analysis integration
-   Sasmodels bug fixing and enhancement
-   SasView bug fixing and enhancement
-   Documentation & Training
-   Developer Infrastructure

By the end of the code camp, most of the main goals had been achieved.
SESANS functionality was working in the GUI - both transforming SANS
models automatically and calculating SESANS function directly. The save
project functionality had been improved and repaired. The models from
SASFit that do not currently overlap with sasmodels had been identified
and work started on shipping them to the sasmodels marketplace for users
to download. Refactoring of oriented cylinder-type models had begun to
improve the behaviour when using orientation distributions. The
documentation was broadly reviewed, then corrected and significantly
expanded and enhanced to keep pace with the large number of new features
and improved existing ones. As can be seen from the list of tickets that
were closed or worked on during the code camp, there was a lot of work
on stability improvements and bug fixing.

The work that had been done by Lewis O\'Driscoll at ISIS over the summer
was integrated into the main code base, adding a Correlation Function
perspective, and a data converter for file formats that put Q and I in
separate files. Perhaps the most exciting addition however is the
sasmodels
[[​]{.icon}marketplace](http://http://marketplace.sasview.org){.ext-link}
that Lewis wrote which is now live and has the potential of changing the
way new models are developed and shared.

At the same time, several infrastructure enhancements needed to support
the efficient development and deployment of SasView were made: some of
the build servers were upgraded to deploy with scipy 0.18 (which proved
to be more difficult than anticipated); a test build server for a 64bit
windows build was set up and it was agreed that 4.1 will be the last
32bit Windows release; the Trac server was properly integrated with
Github so that code browsing works and commit messages can add comments
to and close Trac tickets. The developers all became comfortable with a
branch-work-merge/pull request workflow, rather than committing all
changes to master. This approach will hopefully allow us to make more
frequent releases as we can choose to not include code in master that is
not yet stable enough.

Overall, very good progress was made towards the 4.1 release goals.

### Code Stats {#CodeStats}

Over the camp [81]{.query_count
title="81 tickets for which changetime=2016-10-03..2016-10-11&status=closed&group=milestone&desc=1&max=0&order=id"}
tickets were closed.

Over the period of the camp, ten developers contributed to the
[[​]{.icon}!SasView code
repository](http://github.com/sasview/sasview){.ext-link}. There were
113 commits to all branches and master had 344 files changed with 79,668
additions and 39,499 deletions.

There were contributions from 10 developers to the [[​]{.icon}sasmodels
code repository](http://github.com/sasview/sasmodels){.ext-link}. There
were 52 commits to all branches and master had 1 pull request and a
total of 46 commits. 57 files changed with 1,462 additions and 550
deletions.

Next Steps {#NextSteps}
----------

All the developers will continue to work on the tickets that are
assigned to them. The aim is for anything that is going to make it into
4.1 to be ready for merging with master by the end of October or
mid-November at latest. It is interesting to not the ever increasing
productivity and efficiency of the code camps, an indication of the
growth and maturation of the development community.

Photos {#Photos}
------

[[​]{.icon}All photos from the code camp on
Flickr](https://flic.kr/s/aHskJrKEMo){.ext-link}

[![](https://c2.staticflickr.com/6/5751/30181537281_e0590738ec_n.jpg "https://c2.staticflickr.com/6/5751/30181537281_e0590738ec_n.jpg")](https://c2.staticflickr.com/6/5751/30181537281_e0590738ec_n.jpg)
[![](https://c5.staticflickr.com/9/8419/30232050876_82ae34ae08_n.jpg "https://c5.staticflickr.com/9/8419/30232050876_82ae34ae08_n.jpg")](https://c5.staticflickr.com/9/8419/30232050876_82ae34ae08_n.jpg)
[![](https://c8.staticflickr.com/9/8560/30267014415_7605539c24_n.jpg "https://c8.staticflickr.com/9/8560/30267014415_7605539c24_n.jpg")](https://c8.staticflickr.com/9/8560/30267014415_7605539c24_n.jpg)

Ticket Summary {#TicketSummary}
--------------

### Tickets Closed {#TicketsClosed}

::: {xmlns="http://www.w3.org/1999/xhtml"}
Milestone: SansView 2.1.1 [(1 match)]{.numrows} {#milestone-sansview-2.1.1-1-match .report-result}
-----------------------------------------------

[Ticket](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")
:::

[Resolution](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#70](/ticket/70 "View ticket"){.closed}

fixed

[Hayter Penfold model gives incorrect result](/ticket/70 "View ticket")

butlerpd

Milestone: SasView 4.0.0 [(10 matches)]{.numrows} {#milestone-sasview-4.0.0-10-matches .report-result}
-------------------------------------------------

[Ticket](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#623](/ticket/623 "View ticket"){.closed}

fixed

[Data Info should display shape of 2D data](/ticket/623 "View ticket")

lewis

[\#622](/ticket/622 "View ticket"){.closed}

obsolete

[Data2D stores no information about the shape/dimensionality of the
data](/ticket/622 "View ticket")

lewis

[\#615](/ticket/615 "View ticket"){.closed}

fixed

[loading invariant analysis doesn\'t](/ticket/615 "View ticket")

butler

[\#585](/ticket/585 "View ticket"){.closed}

fixed

[Need to develop \"marketplace\" for new
models](/ticket/585 "View ticket")

lewis

butler

[\#447](/ticket/447 "View ticket"){.closed}

fixed

[Saving plot as Raw RGBA format generates an image-less
file](/ticket/447 "View ticket")

smk78

smk78

[\#445](/ticket/445 "View ticket"){.closed}

fixed

[Re-position of Add Text in a plot panel is not
possible](/ticket/445 "View ticket")

lewis

butler

[\#368](/ticket/368 "View ticket"){.closed}

fixed

[clean up ImageViewer interface](/ticket/368 "View ticket")

butler

butler

[\#293](/ticket/293 "View ticket"){.closed}

fixed

[Add polymer micelle model](/ticket/293 "View ticket")

butler

[\#259](/ticket/259 "View ticket"){.closed}

fixed

[Unselect all data does not include
sub-datasets](/ticket/259 "View ticket")

lewis

ajj

[\#245](/ticket/245 "View ticket"){.closed}

fixed

[Allow user to set plot range](/ticket/245 "View ticket")

lewis

mathieu

Milestone: SasView 4.1.0 [(64 matches)]{.numrows} {#milestone-sasview-4.1.0-64-matches .report-result}
-------------------------------------------------

[Ticket](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#755](/ticket/755 "View ticket"){.closed}

duplicate

[S(q) models should not have scale and background parameters
added](/ticket/755 "View ticket")

ajj

ajj

[\#752](/ticket/752 "View ticket"){.closed}

duplicate

[\"compute\" button still not working](/ticket/752 "View ticket")

richardh

[\#751](/ticket/751 "View ticket"){.closed}

fixed

[load\_models now ignores old sasview 3 custom
models](/ticket/751 "View ticket")

mathieu

richardh

[\#749](/ticket/749 "View ticket"){.closed}

fixed

[Also allow the Python Shell/Editor to be invoked from the Fitting \>
Edit Custom Models sub-menu](/ticket/749 "View ticket")

smk78

richardh

[\#748](/ticket/748 "View ticket"){.closed}

duplicate

[plug-in model unit tests from python shell not always
working?](/ticket/748 "View ticket")

pkienzle

richardh

[\#744](/ticket/744 "View ticket"){.closed}

fixed

[Old-style custom models don\'t load](/ticket/744 "View ticket")

wojciech

[\#739](/ticket/739 "View ticket"){.closed}

duplicate

[Load project issues](/ticket/739 "View ticket")

krzywon

richardh

[\#737](/ticket/737 "View ticket"){.closed}

fixed

[Fix Report Results](/ticket/737 "View ticket")

krzywon

smk78

[\#736](/ticket/736 "View ticket"){.closed}

fixed

[Review new File Converter documentation](/ticket/736 "View ticket")

smk78

smk78

[\#734](/ticket/734 "View ticket"){.closed}

fixed

[Review new GPU and OpenCL documentation](/ticket/734 "View ticket")

smk78

smk78

[\#733](/ticket/733 "View ticket"){.closed}

wontfix

[Check orientational distribution](/ticket/733 "View ticket")

dirk

dirk

[\#732](/ticket/732 "View ticket"){.closed}

fixed

[Let a custom model class name differ from its model
name](/ticket/732 "View ticket")

mathieu

mathieu

[\#730](/ticket/730 "View ticket"){.closed}

fixed

[Theories not deleted when before loading project
file](/ticket/730 "View ticket")

krzywon

krzywon

[\#722](/ticket/722 "View ticket"){.closed}

invalid

[Fitting Range and Checked Fit Parameters Not
Saved](/ticket/722 "View ticket")

krzywon

[\#720](/ticket/720 "View ticket"){.closed}

fixed

[Incorporate instructions for running the SESANS
GUI](/ticket/720 "View ticket")

smk78

smk78

[\#718](/ticket/718 "View ticket"){.closed}

fixed

[Magentism crashes SasView on Mac](/ticket/718 "View ticket")

wojciech

wojciech

[\#714](/ticket/714 "View ticket"){.closed}

fixed

[cannot set custom smearing without data](/ticket/714 "View ticket")

mathieu

pkienzle

[\#712](/ticket/712 "View ticket"){.closed}

fixed

[Clean up test data folder](/ticket/712 "View ticket")

smk78

smk78

[\#710](/ticket/710 "View ticket"){.closed}

fixed

[Update the test data documentation](/ticket/710 "View ticket")

smk78

smk78

[\#709](/ticket/709 "View ticket"){.closed}

fixed

[Update data\_formats.rst when File Converter branch
merged](/ticket/709 "View ticket")

smk78

smk78

[\#706](/ticket/706 "View ticket"){.closed}

fixed

[testing custom models - issues?](/ticket/706 "View ticket")

pkienzle

richardh

[\#705](/ticket/705 "View ticket"){.closed}

fixed

[No about menu item on Mac](/ticket/705 "View ticket")

ajj

ajj

[\#704](/ticket/704 "View ticket"){.closed}

fixed

[Add documentation on Hankel transformation for
SESANS](/ticket/704 "View ticket")

wimbouwman

wimbouwman

[\#703](/ticket/703 "View ticket"){.closed}

fixed

[Make the Python Shell Check Model error/info popup window
bigger](/ticket/703 "View ticket")

piotr

smk78

[\#701](/ticket/701 "View ticket"){.closed}

fixed

[Update documentation of data formats to Include
SESANS](/ticket/701 "View ticket")

wimbouwman

wimbouwman

[\#700](/ticket/700 "View ticket"){.closed}

fixed

[Add ANSTO logo to website footer](/ticket/700 "View ticket")

smk78

smk78

[\#698](/ticket/698 "View ticket"){.closed}

fixed

[Remove Select All parameters checkbox from
FitPage](/ticket/698 "View ticket")

mathieu

smk78

[\#697](/ticket/697 "View ticket"){.closed}

fixed

[Change default for parameter selection boxes on
FitPage](/ticket/697 "View ticket")

mathieu

smk78

[\#696](/ticket/696 "View ticket"){.closed}

fixed

[Investigate core shell bicelle model](/ticket/696 "View ticket")

butler

richardh

[\#694](/ticket/694 "View ticket"){.closed}

fixed

[Compute button does nothing when there is data in the fit
page](/ticket/694 "View ticket")

ajj

ajj

[\#693](/ticket/693 "View ticket"){.closed}

fixed

[Update Acknowledgement window](/ticket/693 "View ticket")

smk78

smk78

[\#692](/ticket/692 "View ticket"){.closed}

fixed

[Update About window](/ticket/692 "View ticket")

smk78

smk78

[\#690](/ticket/690 "View ticket"){.closed}

fixed

[Update acknowledgement text in local\_config.py when corfunc branch is
merged](/ticket/690 "View ticket")

smk78

smk78

[\#689](/ticket/689 "View ticket"){.closed}

fixed

[Generate Zenodo DOI\'s for 4.0-beta and 4.0
release](/ticket/689 "View ticket")

smk78

[\#687](/ticket/687 "View ticket"){.closed}

fixed

[Rescale smeared to unsmeared model](/ticket/687 "View ticket")

mathieu

mathieu

[\#684](/ticket/684 "View ticket"){.closed}

fixed

[Merge file converter branch](/ticket/684 "View ticket")

ajj

smk78

[\#683](/ticket/683 "View ticket"){.closed}

fixed

[Merge corfunc branch](/ticket/683 "View ticket")

ajj

smk78

[\#682](/ticket/682 "View ticket"){.closed}

fixed

[copy paste parameters should also copy
constraints](/ticket/682 "View ticket")

piotr

butler

[\#678](/ticket/678 "View ticket"){.closed}

wontfix

[Hard crash when running complex model on
GPU](/ticket/678 "View ticket")

pkienzle

[\#675](/ticket/675 "View ticket"){.closed}

fixed

[Reparameterize hollow\_cylinder](/ticket/675 "View ticket")

richardh

butler

[\#674](/ticket/674 "View ticket"){.closed}

fixed

[custom model name and id must be the same](/ticket/674 "View ticket")

mathieu

pkienzle

[\#673](/ticket/673 "View ticket"){.closed}

fixed

[custom models override builtin models of the same
name](/ticket/673 "View ticket")

mathieu

pkienzle

[\#666](/ticket/666 "View ticket"){.closed}

fixed

[OpenCL errors on exit](/ticket/666 "View ticket")

wojciech

pkienzle

[\#664](/ticket/664 "View ticket"){.closed}

fixed

[custom models not appearing with structure factor
button](/ticket/664 "View ticket")

mathieu

pkienzle

[\#662](/ticket/662 "View ticket"){.closed}

fixed

[Allow editing of C models from SasView GUI
tools](/ticket/662 "View ticket")

piotr

butler

[\#656](/ticket/656 "View ticket"){.closed}

fixed

[Add link to model marketplace in SasView](/ticket/656 "View ticket")

mathieu

lewis

[\#652](/ticket/652 "View ticket"){.closed}

fixed

[Logging is broken when \"error while determining build number\" is
emitted](/ticket/652 "View ticket")

wojciech

smk78

[\#638](/ticket/638 "View ticket"){.closed}

fixed

[Instrumental smearing not set automatically based on
data](/ticket/638 "View ticket")

mathieu

ajj

[\#637](/ticket/637 "View ticket"){.closed}

fixed

[Add timestamp to console log entries](/ticket/637 "View ticket")

piotr

ajj

[\#629](/ticket/629 "View ticket"){.closed}

fixed

[Save Analysis option greyed out](/ticket/629 "View ticket")

piotr

lewis

[\#624](/ticket/624 "View ticket"){.closed}

fixed

[custom models reloaded too often](/ticket/624 "View ticket")

wojciech

pkienzle

[\#616](/ticket/616 "View ticket"){.closed}

fixed

[Problem with Generic Scattering Calculator
buttons](/ticket/616 "View ticket")

butler

butler

[\#581](/ticket/581 "View ticket"){.closed}

fixed

[min value on flat background should not be zero but
-inf](/ticket/581 "View ticket")

richardh

richardh

[\#576](/ticket/576 "View ticket"){.closed}

fixed

[updated custom models not being recompiled](/ticket/576 "View ticket")

wojciech

pkienzle

[\#553](/ticket/553 "View ticket"){.closed}

fixed

[be\_polyelectrolyte model docs](/ticket/553 "View ticket")

richardh

richardh

[\#535](/ticket/535 "View ticket"){.closed}

fixed

[Change category management to load from models rather than default json
file](/ticket/535 "View ticket")

mathieu

ajj

[\#512](/ticket/512 "View ticket"){.closed}

fixed

[Add Menu Help to User Documentation](/ticket/512 "View ticket")

smk78

butler

[\#500](/ticket/500 "View ticket"){.closed}

fixed

[Support loading of data files from Anton Parr
SAXSess](/ticket/500 "View ticket")

krzywon

ajj

[\#493](/ticket/493 "View ticket"){.closed}

fixed

[Data Operations should allow for reasonable numerical fluctuations in
q](/ticket/493 "View ticket")

mathieu

butler

[\#419](/ticket/419 "View ticket"){.closed}

fixed

[Move GIT revision number to build script](/ticket/419 "View ticket")

wojciech

krzywon

[\#415](/ticket/415 "View ticket"){.closed}

duplicate

[Save Project and Save Analysis don\'t open on double
clicking](/ticket/415 "View ticket")

krzywon

krzywon

[\#288](/ticket/288 "View ticket"){.closed}

fixed

[Problem with multishell model - glitches at high
Q](/ticket/288 "View ticket")

ajj

ajj

[\#240](/ticket/240 "View ticket"){.closed}

fixed

[Fix License.txt](/ticket/240 "View ticket")

ajj

butler

[\#10](/ticket/10 "View ticket"){.closed}

fixed

[Save Analysis doesn\'t work for combined
models](/ticket/10 "View ticket")

jhjcho

ajjackson

Milestone: Admin Tasks [(2 matches)]{.numrows} {#milestone-admin-tasks-2-matches .report-result}
----------------------------------------------

[Ticket](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#711](/ticket/711 "View ticket"){.closed}

fixed

[github integration not working on sasmodels](/ticket/711 "View ticket")

ajj

butler

[\#699](/ticket/699 "View ticket"){.closed}

fixed

[Push new documentation to the website](/ticket/699 "View ticket")

ajj

smk78

Milestone: SasView Next Release +1 [(4 matches)]{.numrows} {#milestone-sasview-next-release-1-4-matches .report-result}
----------------------------------------------------------

[Ticket](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?status=closed&changetime=2016-10-03..2016-10-11&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#605](/ticket/605 "View ticket"){.closed}

obsolete

[swollen sphere parameterization](/ticket/605 "View ticket")

pkienzle

[\#503](/ticket/503 "View ticket"){.closed}

wontfix

[Problems with Proxies OS X 10.9](/ticket/503 "View ticket")

ajj

John White

[\#412](/ticket/412 "View ticket"){.closed}

wontfix

[Do we use libxml2?](/ticket/412 "View ticket")

smk78

[\#250](/ticket/250 "View ticket"){.closed}

wontfix

[On Mac with WX 3.0 can kill fitting perspective and can\'t get it
back](/ticket/250 "View ticket")

ajj

ajj
