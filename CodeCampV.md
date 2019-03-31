SasView Code Camp V
===================

Introduction
------------

The fifth SasView Code Camp was held at the [​Spallation Neutron
Source](http://neutrons.ornl.gov), Oak Ridge, Tennessee from 4th to 11th
October, 2016

Local arrangements were made by Mathieu Doucet with details on the
[planning page](CodeCampV_Planning).

Initial Goals
-------------

The management team met on Monday afternoon just prior to the Code Camp
to work on a proposed set of goals for the Camp based on the [​published
roadmap](https://github.com/SasView/documents/blob/master/SasView%20Roadmap%202015-11-24.md)
but informed by the many developments and activities that have taken
place since the last official update. For example the ESS contribution
through its SINE2020 funding to work on refactoring the GUI, an activity
targeted for 2019 in the roadmap, makes moot some of the smaller GUI
enhancements envisaged earlier. Further, the final release of SasView
version 4.0, completing the work from the [previous Code Camp in
Delft](CodeCampIV), was released just prior to the code camp. The plan
was presented to the developers and after a brief disscussion the
primary goals for the code camp, which will be translated to the next
update to the
[​roadmap](https://github.com/SasView/documents/blob/master/SasView%20Roadmap.md),
were agreed:

-   TBA from list of tickets
-   Add a new corfunc perspective
-   Added file converter to support multifile data
-   Integrate SESANS into the SasView GUI
-   Fix Save Project when constrained fits are used
-   Continue work on GUI refactoring (and the clean separation of UI
    from computational code).
-   Work on increasing model coverage looking at non-overlap with SASfit
    models.
-   Begin work refactoring/clean-up of Batch fitting (to include batch
    operations on roi such as box sum and slices).
-   Finish model documentation review and formatting
-   Add missing documentation and documentation of new functionality
-   Work on improving infrastructure (build systems, 64 bit/Anaconda on
    all platforms of build machines, trac, licensing, etc)

These tasks build on the work done for release 4.0 and are aimed at a
4.1 release in late 2016/early 2017. The major items for this release
are the integration of SESANS analysis, improvements to the Save Project
functionality, inclusion of some models from SasFit, enhanced
documentation and improved reliability.

Participants
------------

+-----------------+-----------------+-----------------+-----------------+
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

Progress and Outcomes
---------------------

This code camp brought 13 developers together to work for 7 days on the
[​SasView](http://github.com/sasview/sasview) and
[​sasmodels](http://github.com/sasview/sasmodels) code, documentation,
and development infrastructure. One new developer, Dirk Honecker from
ILL, joined the project.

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
[groups?](CodeCampVWorkingGroups) focusing on:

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
sasmodels [​marketplace](http://http://marketplace.sasview.org) that
Lewis wrote which is now live and has the potential of changing the way
new models are developed and shared.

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

### Code Stats

Over the camp 81 tickets were closed.

Over the period of the camp, ten developers contributed to the
[​!SasView code repository](http://github.com/sasview/sasview). There
were 113 commits to all branches and master had 344 files changed with
79,668 additions and 39,499 deletions.

There were contributions from 10 developers to the [​sasmodels code
repository](http://github.com/sasview/sasmodels). There were 52 commits
to all branches and master had 1 pull request and a total of 46 commits.
57 files changed with 1,462 additions and 550 deletions.

Next Steps
----------

All the developers will continue to work on the tickets that are
assigned to them. The aim is for anything that is going to make it into
4.1 to be ready for merging with master by the end of October or
mid-November at latest. It is interesting to not the ever increasing
productivity and efficiency of the code camps, an indication of the
growth and maturation of the development community.

Photos
------

[​All photos from the code camp on Flickr](https://flic.kr/s/aHskJrKEMo)

[![](https://c2.staticflickr.com/6/5751/30181537281_e0590738ec_n.jpg)](https://c2.staticflickr.com/6/5751/30181537281_e0590738ec_n.jpg)
[![](https://c5.staticflickr.com/9/8419/30232050876_82ae34ae08_n.jpg)](https://c5.staticflickr.com/9/8419/30232050876_82ae34ae08_n.jpg)
[![](https://c8.staticflickr.com/9/8560/30267014415_7605539c24_n.jpg)](https://c8.staticflickr.com/9/8560/30267014415_7605539c24_n.jpg)

Ticket Summary
--------------

### Tickets Closed

Milestone: SansView 2.1.1 (1 match)
-----------------------------------

+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?statu | org/query?s | /query?stat | uery?status | g/query?sta |
| s=closed&ch | tatus=close | us=closed&c | =closed&cha | tus=closed& |
| angetime=20 | d&changetim | hangetime=2 | ngetime=201 | changetime= |
| 16-10-03..2 | e=2016-10-0 | 016-10-03.. | 6-10-03..20 | 2016-10-03. |
| 016-10-11&g | 3..2016-10- | 2016-10-11& | 16-10-11&gr | .2016-10-11 |
| roup=milest | 11&group=mi | group=miles | oup=milesto | &group=mile |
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
| [\#70](/tic | fixed       | [Hayter     |             | butlerpd    |
| ket/70 "Vie |             | Penfold     |             |             |
| w ticket")  |             | model gives |             |             |
|             |             | incorrect   |             |             |
|             |             | result](/ti |             |             |
|             |             | cket/70 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView 4.0 |             |             |             |             |
| .0 (10 matc |             |             |             |             |
| hes)        |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----        |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?statu | org/query?s | /query?stat | uery?status | g/query?sta |
| s=closed&ch | tatus=close | us=closed&c | =closed&cha | tus=closed& |
| angetime=20 | d&changetim | hangetime=2 | ngetime=201 | changetime= |
| 16-10-03..2 | e=2016-10-0 | 016-10-03.. | 6-10-03..20 | 2016-10-03. |
| 016-10-11&g | 3..2016-10- | 2016-10-11& | 16-10-11&gr | .2016-10-11 |
| roup=milest | 11&group=mi | group=miles | oup=milesto | &group=mile |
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
+-------------+-------------+-------------+-------------+-------------+
| [\#623](/ti | fixed       | [Data Info  |             | lewis       |
| cket/623 "V |             | should      |             |             |
| iew ticket" |             | display     |             |             |
| )           |             | shape of 2D |             |             |
|             |             | data](/tick |             |             |
|             |             | et/623 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#622](/ti | obsolete    | [Data2D     |             | lewis       |
| cket/622 "V |             | stores no   |             |             |
| iew ticket" |             | information |             |             |
| )           |             | about the   |             |             |
|             |             | shape/dimen |             |             |
|             |             | sionality   |             |             |
|             |             | of the      |             |             |
|             |             | data](/tick |             |             |
|             |             | et/622 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#615](/ti | fixed       | [loading    |             | butler      |
| cket/615 "V |             | invariant   |             |             |
| iew ticket" |             | analysis    |             |             |
| )           |             | doesn\'t](/ |             |             |
|             |             | ticket/615  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#585](/ti | fixed       | [Need to    | lewis       | butler      |
| cket/585 "V |             | develop     |             |             |
| iew ticket" |             | \"marketpla |             |             |
| )           |             | ce\"        |             |             |
|             |             | for new     |             |             |
|             |             | models](/ti |             |             |
|             |             | cket/585 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#447](/ti | fixed       | [Saving     | smk78       | smk78       |
| cket/447 "V |             | plot as Raw |             |             |
| iew ticket" |             | RGBA format |             |             |
| )           |             | generates   |             |             |
|             |             | an          |             |             |
|             |             | image-less  |             |             |
|             |             | file](/tick |             |             |
|             |             | et/447 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#445](/ti | fixed       | [Re-positio | lewis       | butler      |
| cket/445 "V |             | n           |             |             |
| iew ticket" |             | of Add Text |             |             |
| )           |             | in a plot   |             |             |
|             |             | panel is    |             |             |
|             |             | not         |             |             |
|             |             | possible](/ |             |             |
|             |             | ticket/445  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#368](/ti | fixed       | [clean up   | butler      | butler      |
| cket/368 "V |             | ImageViewer |             |             |
| iew ticket" |             | interface]( |             |             |
| )           |             | /ticket/368 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#293](/ti | fixed       | [Add        |             | butler      |
| cket/293 "V |             | polymer     |             |             |
| iew ticket" |             | micelle     |             |             |
| )           |             | model](/tic |             |             |
|             |             | ket/293 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#259](/ti | fixed       | [Unselect   | lewis       | ajj         |
| cket/259 "V |             | all data    |             |             |
| iew ticket" |             | does not    |             |             |
| )           |             | include     |             |             |
|             |             | sub-dataset |             |             |
|             |             | s](/ticket/ |             |             |
|             |             | 259 "View t |             |             |
|             |             | icket")     |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#245](/ti | fixed       | [Allow user | lewis       | mathieu     |
| cket/245 "V |             | to set plot |             |             |
| iew ticket" |             | range](/tic |             |             |
| )           |             | ket/245 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView 4.1 |             |             |             |             |
| .0 (64 matc |             |             |             |             |
| hes)        |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----        |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?statu | org/query?s | /query?stat | uery?status | g/query?sta |
| s=closed&ch | tatus=close | us=closed&c | =closed&cha | tus=closed& |
| angetime=20 | d&changetim | hangetime=2 | ngetime=201 | changetime= |
| 16-10-03..2 | e=2016-10-0 | 016-10-03.. | 6-10-03..20 | 2016-10-03. |
| 016-10-11&g | 3..2016-10- | 2016-10-11& | 16-10-11&gr | .2016-10-11 |
| roup=milest | 11&group=mi | group=miles | oup=milesto | &group=mile |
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
+-------------+-------------+-------------+-------------+-------------+
| [\#755](/ti | duplicate   | [S(q)       | ajj         | ajj         |
| cket/755 "V |             | models      |             |             |
| iew ticket" |             | should not  |             |             |
| )           |             | have scale  |             |             |
|             |             | and         |             |             |
|             |             | background  |             |             |
|             |             | parameters  |             |             |
|             |             | added](/tic |             |             |
|             |             | ket/755 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#752](/ti | duplicate   | [\"compute\ |             | richardh    |
| cket/752 "V |             | "           |             |             |
| iew ticket" |             | button      |             |             |
| )           |             | still not   |             |             |
|             |             | working](/t |             |             |
|             |             | icket/752 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#751](/ti | fixed       | [load\_mode | mathieu     | richardh    |
| cket/751 "V |             | ls          |             |             |
| iew ticket" |             | now ignores |             |             |
| )           |             | old sasview |             |             |
|             |             | 3 custom    |             |             |
|             |             | models](/ti |             |             |
|             |             | cket/751 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#749](/ti | fixed       | [Also allow | smk78       | richardh    |
| cket/749 "V |             | the Python  |             |             |
| iew ticket" |             | Shell/Edito |             |             |
| )           |             | r           |             |             |
|             |             | to be       |             |             |
|             |             | invoked     |             |             |
|             |             | from the    |             |             |
|             |             | Fitting \>  |             |             |
|             |             | Edit Custom |             |             |
|             |             | Models      |             |             |
|             |             | sub-menu](/ |             |             |
|             |             | ticket/749  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#748](/ti | duplicate   | [plug-in    | pkienzle    | richardh    |
| cket/748 "V |             | model unit  |             |             |
| iew ticket" |             | tests from  |             |             |
| )           |             | python      |             |             |
|             |             | shell not   |             |             |
|             |             | always      |             |             |
|             |             | working?](/ |             |             |
|             |             | ticket/748  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#744](/ti | fixed       | [Old-style  |             | wojciech    |
| cket/744 "V |             | custom      |             |             |
| iew ticket" |             | models      |             |             |
| )           |             | don\'t      |             |             |
|             |             | load](/tick |             |             |
|             |             | et/744 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#739](/ti | duplicate   | [Load       | krzywon     | richardh    |
| cket/739 "V |             | project     |             |             |
| iew ticket" |             | issues](/ti |             |             |
| )           |             | cket/739 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#737](/ti | fixed       | [Fix Report | krzywon     | smk78       |
| cket/737 "V |             | Results](/t |             |             |
| iew ticket" |             | icket/737 " |             |             |
| )           |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#736](/ti | fixed       | [Review new | smk78       | smk78       |
| cket/736 "V |             | File        |             |             |
| iew ticket" |             | Converter   |             |             |
| )           |             | documentati |             |             |
|             |             | on](/ticket |             |             |
|             |             | /736 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#734](/ti | fixed       | [Review new | smk78       | smk78       |
| cket/734 "V |             | GPU and     |             |             |
| iew ticket" |             | OpenCL      |             |             |
| )           |             | documentati |             |             |
|             |             | on](/ticket |             |             |
|             |             | /734 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#733](/ti | wontfix     | [Check      | dirk        | dirk        |
| cket/733 "V |             | orientation |             |             |
| iew ticket" |             | al          |             |             |
| )           |             | distributio |             |             |
|             |             | n](/ticket/ |             |             |
|             |             | 733 "View t |             |             |
|             |             | icket")     |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#732](/ti | fixed       | [Let a      | mathieu     | mathieu     |
| cket/732 "V |             | custom      |             |             |
| iew ticket" |             | model class |             |             |
| )           |             | name differ |             |             |
|             |             | from its    |             |             |
|             |             | model       |             |             |
|             |             | name](/tick |             |             |
|             |             | et/732 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#730](/ti | fixed       | [Theories   | krzywon     | krzywon     |
| cket/730 "V |             | not deleted |             |             |
| iew ticket" |             | when before |             |             |
| )           |             | loading     |             |             |
|             |             | project     |             |             |
|             |             | file](/tick |             |             |
|             |             | et/730 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#722](/ti | invalid     | [Fitting    |             | krzywon     |
| cket/722 "V |             | Range and   |             |             |
| iew ticket" |             | Checked Fit |             |             |
| )           |             | Parameters  |             |             |
|             |             | Not         |             |             |
|             |             | Saved](/tic |             |             |
|             |             | ket/722 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#720](/ti | fixed       | [Incorporat | smk78       | smk78       |
| cket/720 "V |             | e           |             |             |
| iew ticket" |             | instruction |             |             |
| )           |             | s           |             |             |
|             |             | for running |             |             |
|             |             | the SESANS  |             |             |
|             |             | GUI](/ticke |             |             |
|             |             | t/720 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#718](/ti | fixed       | [Magentism  | wojciech    | wojciech    |
| cket/718 "V |             | crashes     |             |             |
| iew ticket" |             | SasView on  |             |             |
| )           |             | Mac](/ticke |             |             |
|             |             | t/718 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#714](/ti | fixed       | [cannot set | mathieu     | pkienzle    |
| cket/714 "V |             | custom      |             |             |
| iew ticket" |             | smearing    |             |             |
| )           |             | without     |             |             |
|             |             | data](/tick |             |             |
|             |             | et/714 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#712](/ti | fixed       | [Clean up   | smk78       | smk78       |
| cket/712 "V |             | test data   |             |             |
| iew ticket" |             | folder](/ti |             |             |
| )           |             | cket/712 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#710](/ti | fixed       | [Update the | smk78       | smk78       |
| cket/710 "V |             | test data   |             |             |
| iew ticket" |             | documentati |             |             |
| )           |             | on](/ticket |             |             |
|             |             | /710 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#709](/ti | fixed       | [Update     | smk78       | smk78       |
| cket/709 "V |             | data\_forma |             |             |
| iew ticket" |             | ts.rst      |             |             |
| )           |             | when File   |             |             |
|             |             | Converter   |             |             |
|             |             | branch      |             |             |
|             |             | merged](/ti |             |             |
|             |             | cket/709 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#706](/ti | fixed       | [testing    | pkienzle    | richardh    |
| cket/706 "V |             | custom      |             |             |
| iew ticket" |             | models -    |             |             |
| )           |             | issues?](/t |             |             |
|             |             | icket/706 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#705](/ti | fixed       | [No about   | ajj         | ajj         |
| cket/705 "V |             | menu item   |             |             |
| iew ticket" |             | on          |             |             |
| )           |             | Mac](/ticke |             |             |
|             |             | t/705 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#704](/ti | fixed       | [Add        | wimbouwman  | wimbouwman  |
| cket/704 "V |             | documentati |             |             |
| iew ticket" |             | on          |             |             |
| )           |             | on Hankel   |             |             |
|             |             | transformat |             |             |
|             |             | ion         |             |             |
|             |             | for         |             |             |
|             |             | SESANS](/ti |             |             |
|             |             | cket/704 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#703](/ti | fixed       | [Make the   | piotr       | smk78       |
| cket/703 "V |             | Python      |             |             |
| iew ticket" |             | Shell Check |             |             |
| )           |             | Model       |             |             |
|             |             | error/info  |             |             |
|             |             | popup       |             |             |
|             |             | window      |             |             |
|             |             | bigger](/ti |             |             |
|             |             | cket/703 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#701](/ti | fixed       | [Update     | wimbouwman  | wimbouwman  |
| cket/701 "V |             | documentati |             |             |
| iew ticket" |             | on          |             |             |
| )           |             | of data     |             |             |
|             |             | formats to  |             |             |
|             |             | Include     |             |             |
|             |             | SESANS](/ti |             |             |
|             |             | cket/701 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#700](/ti | fixed       | [Add ANSTO  | smk78       | smk78       |
| cket/700 "V |             | logo to     |             |             |
| iew ticket" |             | website     |             |             |
| )           |             | footer](/ti |             |             |
|             |             | cket/700 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#698](/ti | fixed       | [Remove     | mathieu     | smk78       |
| cket/698 "V |             | Select All  |             |             |
| iew ticket" |             | parameters  |             |             |
| )           |             | checkbox    |             |             |
|             |             | from        |             |             |
|             |             | FitPage](/t |             |             |
|             |             | icket/698 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#697](/ti | fixed       | [Change     | mathieu     | smk78       |
| cket/697 "V |             | default for |             |             |
| iew ticket" |             | parameter   |             |             |
| )           |             | selection   |             |             |
|             |             | boxes on    |             |             |
|             |             | FitPage](/t |             |             |
|             |             | icket/697 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#696](/ti | fixed       | [Investigat | butler      | richardh    |
| cket/696 "V |             | e           |             |             |
| iew ticket" |             | core shell  |             |             |
| )           |             | bicelle     |             |             |
|             |             | model](/tic |             |             |
|             |             | ket/696 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#694](/ti | fixed       | [Compute    | ajj         | ajj         |
| cket/694 "V |             | button does |             |             |
| iew ticket" |             | nothing     |             |             |
| )           |             | when there  |             |             |
|             |             | is data in  |             |             |
|             |             | the fit     |             |             |
|             |             | page](/tick |             |             |
|             |             | et/694 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#693](/ti | fixed       | [Update     | smk78       | smk78       |
| cket/693 "V |             | Acknowledge |             |             |
| iew ticket" |             | ment        |             |             |
| )           |             | window](/ti |             |             |
|             |             | cket/693 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#692](/ti | fixed       | [Update     | smk78       | smk78       |
| cket/692 "V |             | About       |             |             |
| iew ticket" |             | window](/ti |             |             |
| )           |             | cket/692 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#690](/ti | fixed       | [Update     | smk78       | smk78       |
| cket/690 "V |             | acknowledge |             |             |
| iew ticket" |             | ment        |             |             |
| )           |             | text in     |             |             |
|             |             | local\_conf |             |             |
|             |             | ig.py       |             |             |
|             |             | when        |             |             |
|             |             | corfunc     |             |             |
|             |             | branch is   |             |             |
|             |             | merged](/ti |             |             |
|             |             | cket/690 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#689](/ti | fixed       | [Generate   |             | smk78       |
| cket/689 "V |             | Zenodo      |             |             |
| iew ticket" |             | DOI\'s for  |             |             |
| )           |             | 4.0-beta    |             |             |
|             |             | and 4.0     |             |             |
|             |             | release](/t |             |             |
|             |             | icket/689 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#687](/ti | fixed       | [Rescale    | mathieu     | mathieu     |
| cket/687 "V |             | smeared to  |             |             |
| iew ticket" |             | unsmeared   |             |             |
| )           |             | model](/tic |             |             |
|             |             | ket/687 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#684](/ti | fixed       | [Merge file | ajj         | smk78       |
| cket/684 "V |             | converter   |             |             |
| iew ticket" |             | branch](/ti |             |             |
| )           |             | cket/684 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#683](/ti | fixed       | [Merge      | ajj         | smk78       |
| cket/683 "V |             | corfunc     |             |             |
| iew ticket" |             | branch](/ti |             |             |
| )           |             | cket/683 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#682](/ti | fixed       | [copy paste | piotr       | butler      |
| cket/682 "V |             | parameters  |             |             |
| iew ticket" |             | should also |             |             |
| )           |             | copy        |             |             |
|             |             | constraints |             |             |
|             |             | ](/ticket/6 |             |             |
|             |             | 82 "View ti |             |             |
|             |             | cket")      |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#678](/ti | wontfix     | [Hard crash |             | pkienzle    |
| cket/678 "V |             | when        |             |             |
| iew ticket" |             | running     |             |             |
| )           |             | complex     |             |             |
|             |             | model on    |             |             |
|             |             | GPU](/ticke |             |             |
|             |             | t/678 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#675](/ti | fixed       | [Reparamete | richardh    | butler      |
| cket/675 "V |             | rize        |             |             |
| iew ticket" |             | hollow\_cyl |             |             |
| )           |             | inder](/tic |             |             |
|             |             | ket/675 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#674](/ti | fixed       | [custom     | mathieu     | pkienzle    |
| cket/674 "V |             | model name  |             |             |
| iew ticket" |             | and id must |             |             |
| )           |             | be the      |             |             |
|             |             | same](/tick |             |             |
|             |             | et/674 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#673](/ti | fixed       | [custom     | mathieu     | pkienzle    |
| cket/673 "V |             | models      |             |             |
| iew ticket" |             | override    |             |             |
| )           |             | builtin     |             |             |
|             |             | models of   |             |             |
|             |             | the same    |             |             |
|             |             | name](/tick |             |             |
|             |             | et/673 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#666](/ti | fixed       | [OpenCL     | wojciech    | pkienzle    |
| cket/666 "V |             | errors on   |             |             |
| iew ticket" |             | exit](/tick |             |             |
| )           |             | et/666 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#664](/ti | fixed       | [custom     | mathieu     | pkienzle    |
| cket/664 "V |             | models not  |             |             |
| iew ticket" |             | appearing   |             |             |
| )           |             | with        |             |             |
|             |             | structure   |             |             |
|             |             | factor      |             |             |
|             |             | button](/ti |             |             |
|             |             | cket/664 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#662](/ti | fixed       | [Allow      | piotr       | butler      |
| cket/662 "V |             | editing of  |             |             |
| iew ticket" |             | C models    |             |             |
| )           |             | from        |             |             |
|             |             | SasView GUI |             |             |
|             |             | tools](/tic |             |             |
|             |             | ket/662 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#656](/ti | fixed       | [Add link   | mathieu     | lewis       |
| cket/656 "V |             | to model    |             |             |
| iew ticket" |             | marketplace |             |             |
| )           |             | in          |             |             |
|             |             | SasView](/t |             |             |
|             |             | icket/656 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#652](/ti | fixed       | [Logging is | wojciech    | smk78       |
| cket/652 "V |             | broken when |             |             |
| iew ticket" |             | \"error     |             |             |
| )           |             | while       |             |             |
|             |             | determining |             |             |
|             |             | build       |             |             |
|             |             | number\" is |             |             |
|             |             | emitted](/t |             |             |
|             |             | icket/652 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#638](/ti | fixed       | [Instrument | mathieu     | ajj         |
| cket/638 "V |             | al          |             |             |
| iew ticket" |             | smearing    |             |             |
| )           |             | not set     |             |             |
|             |             | automatical |             |             |
|             |             | ly          |             |             |
|             |             | based on    |             |             |
|             |             | data](/tick |             |             |
|             |             | et/638 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#637](/ti | fixed       | [Add        | piotr       | ajj         |
| cket/637 "V |             | timestamp   |             |             |
| iew ticket" |             | to console  |             |             |
| )           |             | log         |             |             |
|             |             | entries](/t |             |             |
|             |             | icket/637 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#629](/ti | fixed       | [Save       | piotr       | lewis       |
| cket/629 "V |             | Analysis    |             |             |
| iew ticket" |             | option      |             |             |
| )           |             | greyed      |             |             |
|             |             | out](/ticke |             |             |
|             |             | t/629 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#624](/ti | fixed       | [custom     | wojciech    | pkienzle    |
| cket/624 "V |             | models      |             |             |
| iew ticket" |             | reloaded    |             |             |
| )           |             | too         |             |             |
|             |             | often](/tic |             |             |
|             |             | ket/624 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#616](/ti | fixed       | [Problem    | butler      | butler      |
| cket/616 "V |             | with        |             |             |
| iew ticket" |             | Generic     |             |             |
| )           |             | Scattering  |             |             |
|             |             | Calculator  |             |             |
|             |             | buttons](/t |             |             |
|             |             | icket/616 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#581](/ti | fixed       | [min value  | richardh    | richardh    |
| cket/581 "V |             | on flat     |             |             |
| iew ticket" |             | background  |             |             |
| )           |             | should not  |             |             |
|             |             | be zero but |             |             |
|             |             | -inf](/tick |             |             |
|             |             | et/581 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#576](/ti | fixed       | [updated    | wojciech    | pkienzle    |
| cket/576 "V |             | custom      |             |             |
| iew ticket" |             | models not  |             |             |
| )           |             | being       |             |             |
|             |             | recompiled] |             |             |
|             |             | (/ticket/57 |             |             |
|             |             | 6 "View tic |             |             |
|             |             | ket")       |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#553](/ti | fixed       | [be\_polyel | richardh    | richardh    |
| cket/553 "V |             | ectrolyte   |             |             |
| iew ticket" |             | model       |             |             |
| )           |             | docs](/tick |             |             |
|             |             | et/553 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#535](/ti | fixed       | [Change     | mathieu     | ajj         |
| cket/535 "V |             | category    |             |             |
| iew ticket" |             | management  |             |             |
| )           |             | to load     |             |             |
|             |             | from models |             |             |
|             |             | rather than |             |             |
|             |             | default     |             |             |
|             |             | json        |             |             |
|             |             | file](/tick |             |             |
|             |             | et/535 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#512](/ti | fixed       | [Add Menu   | smk78       | butler      |
| cket/512 "V |             | Help to     |             |             |
| iew ticket" |             | User        |             |             |
| )           |             | Documentati |             |             |
|             |             | on](/ticket |             |             |
|             |             | /512 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#500](/ti | fixed       | [Support    | krzywon     | ajj         |
| cket/500 "V |             | loading of  |             |             |
| iew ticket" |             | data files  |             |             |
| )           |             | from Anton  |             |             |
|             |             | Parr        |             |             |
|             |             | SAXSess](/t |             |             |
|             |             | icket/500 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#493](/ti | fixed       | [Data       | mathieu     | butler      |
| cket/493 "V |             | Operations  |             |             |
| iew ticket" |             | should      |             |             |
| )           |             | allow for   |             |             |
|             |             | reasonable  |             |             |
|             |             | numerical   |             |             |
|             |             | fluctuation |             |             |
|             |             | s           |             |             |
|             |             | in          |             |             |
|             |             | q](/ticket/ |             |             |
|             |             | 493 "View t |             |             |
|             |             | icket")     |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#419](/ti | fixed       | [Move GIT   | wojciech    | krzywon     |
| cket/419 "V |             | revision    |             |             |
| iew ticket" |             | number to   |             |             |
| )           |             | build       |             |             |
|             |             | script](/ti |             |             |
|             |             | cket/419 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#415](/ti | duplicate   | [Save       | krzywon     | krzywon     |
| cket/415 "V |             | Project and |             |             |
| iew ticket" |             | Save        |             |             |
| )           |             | Analysis    |             |             |
|             |             | don\'t open |             |             |
|             |             | on double   |             |             |
|             |             | clicking](/ |             |             |
|             |             | ticket/415  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#288](/ti | fixed       | [Problem    | ajj         | ajj         |
| cket/288 "V |             | with        |             |             |
| iew ticket" |             | multishell  |             |             |
| )           |             | model -     |             |             |
|             |             | glitches at |             |             |
|             |             | high        |             |             |
|             |             | Q](/ticket/ |             |             |
|             |             | 288 "View t |             |             |
|             |             | icket")     |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#240](/ti | fixed       | [Fix        | ajj         | butler      |
| cket/240 "V |             | License.txt |             |             |
| iew ticket" |             | ](/ticket/2 |             |             |
| )           |             | 40 "View ti |             |             |
|             |             | cket")      |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#10](/tic | fixed       | [Save       | jhjcho      | ajjackson   |
| ket/10 "Vie |             | Analysis    |             |             |
| w ticket")  |             | doesn\'t    |             |             |
|             |             | work for    |             |             |
|             |             | combined    |             |             |
|             |             | models](/ti |             |             |
|             |             | cket/10 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| Admin Tasks |             |             |             |             |
|  (2 matches |             |             |             |             |
| )           |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| -           |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?statu | org/query?s | /query?stat | uery?status | g/query?sta |
| s=closed&ch | tatus=close | us=closed&c | =closed&cha | tus=closed& |
| angetime=20 | d&changetim | hangetime=2 | ngetime=201 | changetime= |
| 16-10-03..2 | e=2016-10-0 | 016-10-03.. | 6-10-03..20 | 2016-10-03. |
| 016-10-11&g | 3..2016-10- | 2016-10-11& | 16-10-11&gr | .2016-10-11 |
| roup=milest | 11&group=mi | group=miles | oup=milesto | &group=mile |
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
+-------------+-------------+-------------+-------------+-------------+
| [\#711](/ti | fixed       | [github     | ajj         | butler      |
| cket/711 "V |             | integration |             |             |
| iew ticket" |             | not working |             |             |
| )           |             | on          |             |             |
|             |             | sasmodels]( |             |             |
|             |             | /ticket/711 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#699](/ti | fixed       | [Push new   | ajj         | smk78       |
| cket/699 "V |             | documentati |             |             |
| iew ticket" |             | on          |             |             |
| )           |             | to the      |             |             |
|             |             | website](/t |             |             |
|             |             | icket/699 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView Nex |             |             |             |             |
| t Release + |             |             |             |             |
| 1 (4 matche |             |             |             |             |
| s)          |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| --          |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?statu | org/query?s | /query?stat | uery?status | g/query?sta |
| s=closed&ch | tatus=close | us=closed&c | =closed&cha | tus=closed& |
| angetime=20 | d&changetim | hangetime=2 | ngetime=201 | changetime= |
| 16-10-03..2 | e=2016-10-0 | 016-10-03.. | 6-10-03..20 | 2016-10-03. |
| 016-10-11&g | 3..2016-10- | 2016-10-11& | 16-10-11&gr | .2016-10-11 |
| roup=milest | 11&group=mi | group=miles | oup=milesto | &group=mile |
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
+-------------+-------------+-------------+-------------+-------------+
| [\#605](/ti | obsolete    | [swollen    |             | pkienzle    |
| cket/605 "V |             | sphere      |             |             |
| iew ticket" |             | parameteriz |             |             |
| )           |             | ation](/tic |             |             |
|             |             | ket/605 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#503](/ti | wontfix     | [Problems   | ajj         | John White  |
| cket/503 "V |             | with        |             |             |
| iew ticket" |             | Proxies OS  |             |             |
| )           |             | X           |             |             |
|             |             | 10.9](/tick |             |             |
|             |             | et/503 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#412](/ti | wontfix     | [Do we use  |             | smk78       |
| cket/412 "V |             | libxml2?](/ |             |             |
| iew ticket" |             | ticket/412  |             |             |
| )           |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#250](/ti | wontfix     | [On Mac     | ajj         | ajj         |
| cket/250 "V |             | with WX 3.0 |             |             |
| iew ticket" |             | can kill    |             |             |
| )           |             | fitting     |             |             |
|             |             | perspective |             |             |
|             |             | and can\'t  |             |             |
|             |             | get it      |             |             |
|             |             | back](/tick |             |             |
|             |             | et/250 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
