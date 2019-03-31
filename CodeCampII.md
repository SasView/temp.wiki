SasView Code Camp-II
====================

*(Last edited: 06-Apr-2014)*

**Introduction**

Code Camp-II was held at the [​Rutherford Appleton
Laboratory](http://www.stfc.ac.uk/2489.aspx) (RAL), UK, home to
[​ISIS](http://www.isis.stfc.ac.uk/) & the [​Diamond Light
Source](http://www.diamond.ac.uk/) . The Camp ran from the morning of
Monday 31 March until lunchtime on Sunday 6 April 2014 with a
\'meet-and-greet\' over dinner on the evening of Sunday 30 March.

The local arrangements were kindly made by Steve King (ISIS) with
details on the [planning page](CodeCampII_Proposal)

**Purpose of the Code Camp**

The high level objectives of the Code Camp were:

-   To learn about the SasView development environment
-   To progress and complete tickets in an encouraging and nurturing
    expert environment
-   To shape the future development of SasView

In addition, on the first day, a series of specific objectives were set:

-   Address admin issues (Such as build server configuration, ensuring
    the right people have access to UTK server etc)
-   Work on large key tasks (integration of bumps, restructuring of
    documentation, compatibility with wx 3.0, refactoring of C models)
-   Address all tickets needed for Release and have the code in a
    release build state.
-   Address tasks that participants have brought (requests from home
    institution and personal pet projects)
-   Address tickets on the wish list as time/skill/interest allow

**Participants**

-   Paul Butler (NIST)
-   Paul Kienzle (NIST)
-   Jeff Krzywon (NIST)
-   Mathieu Doucet (SNS)
-   Andrew Jackson (ESS)
-   Torben Nielsen (ESS)
-   Miguel Gonzalez (ILL)
-   Tobias Richter (DLS)
-   Richard Heenan (ISIS)
-   Steve King (ISIS)
-   Peter Parker (ISIS)

**Photos**

Photos from the code camp can be found at:
[​https://flic.kr/s/aHsjWgHg7G](https://flic.kr/s/aHsjWgHg7G)

**Progress/Outcomes**

There were over 100 commits to the SasView code repository, and over 50
tickets were addressed, created or updated during the week.

A survey of which versions of packages were being used was made (ticket
[\#213](http://trac.sasview.org/ticket/213 "task: Determine which versions of packages are being used vs nominal ... (closed: fixed)")
) and a table of results is available [in
pdf](http://trac.sasview.org/raw-attachment/ticket/213/sasview-dependencies-survey.pdf "Attachment 'sasview-dependencies-survey.pdf' in Ticket #213")
. Excellent progress was made on migrating to wx 3.0 (ticket
[\#216](http://trac.sasview.org/ticket/216 "enhancement: Update trunk to wx 3.0 (closed: fixed)")
) but was deemed too large a change to risk on a relase anticipated by
the end of the month and so will be actually implemented once the
release is made. Likewise, the change to the repository structure to
remove the last vestiges of the name \*sans\* and make the code layout
in the development environment more closely match that in the deployed
environement (ticket
[\#218](http://trac.sasview.org/ticket/218 "defect: Finish code reorg including removal of all mention of sans (closed: fixed)")
) was ready to push but deemed to risky so close to a release. It too
will be done after this release. Finally the project to replace the
optimizer (ticket
[\#214](http://trac.sasview.org/ticket/214 "enhancement: Integrate BUMPS as new optimization engine (closed: fixed)")
) is mostly complete but again is viewed as too risky to deploy for this
release.

Aside from these, work covering a lot of ground was done during the code
camp, including a new release of Refl1D. Much of this is documented to
some extent in the commits made this week and in the tickets below.

Importantly, several new developers (Torben Nielsen (ESS), Tobias
Richter (Diamond) and Richard Heenan (ISIS)) were introduced to the code
and have begun to make contributions. The existing developers made good
use of the week to make progress on existing tasks and to address new
ones.

There was discussion of the direction that SasView should head in, with
a presentation from Mathieu Doucet of his web-based data reduction using
Mantid. He proposed a similar approach for SasView and it was agreed
that he and Torben would work on some technology demonstrations using
the existing SasView code as a backend in order to allow the larger
group to make a decision later this year on the way forward. A number of
the long-term changes planned for SasView (for example using Bumps as
the fitting engine, re-working the data structures to include
constraints information, and changing the way that models are
interfaced) are also required to enable the development of a web-based
system with access to a HPC backend.

The general conclusion was that all participants had had a fruitful week
and look forward to the next Code Camp. It has been suggested that we
might increase the frequency to every 6 months, but we should at least
plan to meet next spring.

**Tickets Created and Addressed During the Code Camp**

Milestone: SasView 3.0.0 (13 matches)
-------------------------------------

+-----------------------------------------------------------------------+
| [Ticket](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or |
| &changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=r |
| esolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket |
|  (ascending)")                                                        |
| [Resolution](http://trac.sasview.org/query?time=2014-03-30..2014-04-0 |
| 7&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&c |
| ol=resolution&col=summary&col=owner&col=reporter&order=resolution "So |
| rt by Resolution (ascending)")                                        |
| [Summary](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&o |
| r&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col= |
| resolution&col=summary&col=owner&col=reporter&order=summary "Sort by  |
| Summary (ascending)")                                                 |
| [Owner](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or& |
| changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=re |
| solution&col=summary&col=owner&col=reporter&order=owner "Sort by Owne |
| r (ascending)")                                                       |
| [Reporter](http://trac.sasview.org/query?time=2014-03-30..2014-04-07& |
| or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col |
| =resolution&col=summary&col=owner&col=reporter&order=reporter "Sort b |
| y Reporter (ascending)")                                              |
+=======================================================================+
| [\#244](/ticket/244 "View ticket") fixed [Add new core shell          |
| ellipsoid model](/ticket/244 "View ticket") Heenan butler             |
+-----------------------------------------------------------------------+
| Milestone: SasView 3.1.0 (9 matches)                                  |
| ------------------------------------                                  |
+-----------------------------------------------------------------------+
| [\#241](/ticket/241 "View ticket") wontfix [Simultaneous Fit panel    |
| \"easy setup\" visually broken with wx                                |
| 3.0](/ticket/241 "View ticket") ajj ajj                               |
+-----------------------------------------------------------------------+
| Milestone: SasView 4.0.0 (1 match)                                    |
| ----------------------------------                                    |
+-----------------------------------------------------------------------+
| [\#237](/ticket/237 "View ticket") fixed [provide reader for canSAS   |
| 2d (hdf5) format](/ticket/237 "View ticket") krzywon Tobias Richter   |
+-----------------------------------------------------------------------+
| Milestone: SasView 4.1.0 (1 match)                                    |
| ----------------------------------                                    |
+-----------------------------------------------------------------------+
| [\#240](/ticket/240 "View ticket") fixed [Fix                         |
| License.txt](/ticket/240 "View ticket") ajj butler                    |
+-----------------------------------------------------------------------+
| Milestone: SasView 5.0.0 (1 match)                                    |
| ----------------------------------                                    |
+-----------------------------------------------------------------------+
| [\#238](/ticket/238 "View ticket") [Data objects should be            |
| independent of gui](/ticket/238 "View ticket") pkienzle               |
+-----------------------------------------------------------------------+
| Milestone: Admin Tasks (10 matches)                                   |
| -----------------------------------                                   |
+-----------------------------------------------------------------------+
| [\#239](/ticket/239 "View ticket") [Need to verify UTK vs. Caltech    |
| License ownership](/ticket/239 "View ticket") butler butler           |
+-----------------------------------------------------------------------+
| Milestone: SasView 5.1.0 (1 match)                                    |
| ----------------------------------                                    |
+-----------------------------------------------------------------------+
| [\#231](/ticket/231 "View ticket") [Option to send data to fit panel  |
| cloned from existing one](/ticket/231 "View ticket") ajj              |
+-----------------------------------------------------------------------+
| Milestone: SasView Next Release +1 (3 matches)                        |
| ----------------------------------------------                        |
+-----------------------------------------------------------------------+
| [\#243](/ticket/243 "View ticket") [Add Pegylated Vesicle             |
| Model](/ticket/243 "View ticket") Gonzalez butler                     |
+-----------------------------------------------------------------------+
