SasView Code Camp-III
=====================

*(Last edited: 13-Jan-2015)*

Introduction
------------

The third [​SasView](http://www.sasview.org/) Code Camp was held from
February 11th to 20th 2015, hosted by the [​European Spallation
Source](http://www.europeanspallationsource.se) and held at the [​ESS
Data Management and Software
Centre](http://europeanspallationsource.se/data-management-and-software)
in Copenhagen.

Local arrangements were made by Torben Nielsen and Thomas Larsen with
details on the [planning page](CodeCampIII_Planning) .

Initial goals set for the Code Camp
-----------------------------------

-   Release 3.1 preparation with the minimum requirements:
    -   New Models interface
    -   Wx 3.0 and new documentation in installer version
    -   Fix model documentation format to include implementation and
        testing
    -   BUMPS cleaned up and PARK removed
    -   Major bugs fixed
    -   Some new models added?
    -   IF POSSIBLE
        -   ticket
            [\#23](http://trac.sasview.org/ticket/23 "enhancement: Provide ability to submit bug report directly from SasView (accepted)")
            and
            [\#262](http://trac.sasview.org/ticket/262 "enhancement: Provide acknowledgement text from UI (closed: fixed)")
            addressed (acknowledgement and bug report in GUI)
        -   Address tickets
            [\#239](http://trac.sasview.org/ticket/239 "defect: Need to verify UTK vs. Caltech License ownership (new)")
            and
            [\#240](http://trac.sasview.org/ticket/240 "defect: Fix License.txt (closed: fixed)")
            (licensing)
-   Non Release based Goals:
    -   Easy developer set up - Ticket
        [\#219](http://trac.sasview.org/ticket/219 "task: easy developer setup (closed: obsolete)")
    -   Create first draft of priority roadmap (from Monday Discussion)
        ticket
        [\#300](http://trac.sasview.org/ticket/300 "task: Develop Roadmap Document For SasView development (closed: fixed)")
    -   Report on code camp activities
    -   IF POSSIBLE
        -   Unit testing working properly - ticket
            [\#301](http://trac.sasview.org/ticket/301 "defect: Unit testing infrastructure is broken (closed: fixed)")
        -   Paper started - ticket
            [\#299](http://trac.sasview.org/ticket/299 "task: write SasView Paper (accepted)")
        -   Advances on other projects which could involve providing a
            design or a report on options etc.

Participants
------------

+------------------------+-----------------------+----------------------+
| Paul Butler (NIST)     | Steve King (ISIS)     | Andrew Jackson (ESS) |
+------------------------+-----------------------+----------------------+
| Jeff Krzywon (NIST)    | Peter Parker (ISIS)   | Torben Nielsen (ESS) |
+------------------------+-----------------------+----------------------+
| Paul Kienzle (NIST)    | Richard Heenan (ISIS) | Jurrian Bakker (DUT) |
+------------------------+-----------------------+----------------------+
| David Mannicke (ANSTO) | Miguel Gonzales (ILL) | Wim Bouwman (DUT)    |
+------------------------+-----------------------+----------------------+

Photos
------

Check back soon

Progress and Outcomes
---------------------

The Code Camp gathered 10 developers working full time for over a week
on the SasView code base. Further, the team was joined in the latter
half of the camp by 2 new developers (Wim Bouwman and Jurrian Bakker
from TUD) interested in adding support for SESANS data to the SasView
package.

The Camp began with an [introduction by Paul
Butler](http://trac.sasview.org/attachment/wiki/CodeCampIII/CodeCampIIIKickOff.pptx "Attachment 'CodeCampIIIKickOff.pptx' in CodeCampIII")
[​](http://trac.sasview.org/raw-attachment/wiki/CodeCampIII/CodeCampIIIKickOff.pptx "Download")
outlining the goals for the week. Three major themes were identified as
critical to the long term viability of SasView as a collaborative,
community project: good and well maintained documentation, both user and
developer, low barrier to entry for new developers, and ease of
including new models both for developers and users. A [schedule and
series of work packages](CodeCampIII_ScheduleAndWork) were formulated to
guide the work.

Besides addressing feature requests and bug fixes, the first task was to
migrate the SasView code repository from SourceForge, which has been
problematic of late, to Github. This was successfully accomplished.
Migration included redirecting host names, editing trac and web pages,
moving web pages hosting from UTK to github as well as updating all the
developer machines. In the process the final phase of renaming and
reorganizing the folders in the SasView tree was completed. The official
build servers and Jenkins site were moved to the DMSC servers and the
development finally moved from using the old Wx 2.8 to using Wx 3.0.

The move to Wx 3.0 enabled the work on documentation begun at Code Camp
II, addressing the first theme above, to be completed with a porting of
all the non-model documentation to RST files that can be built by
Sphinx. The use of Sphinx also allows the new documentation to be
integrated into the GUI as well as be delivered to the web. The
opportunity was take to simplify that part of the GUI code in the
process. Most of the non-model documentation was also carefully edited
and updated. This restructuring means that both the user documentation,
and the developer documentation, (provided in the docstrings included in
the code), are automatically generated and can be pushed to the website
with each build. Further simplification is expected when the new model
structure discussed below is completed. Thus the task of editing and
updating user documentation is now more manageable and should allow for
better and more timely upkeep as we move forward. Meanwhile the ease of
access to the developer documentation should encourage better code
documentation and starts addressing the second theme of lowering the
barrier to entry for new developers.

With respect to that second theme, getting a developer environment
properly installed has historically been a huge barrier, both for
"amateur" developers lacking experience in installing the plethora of
required packages and getting them running together, and for more
professional programmers who may have a number of the wrong versions of
required packages already installed. To address both issues, as well as
others, such as ensuring that new required packages get propagated
easily to developers and build machines, the Anaconda scientific python
distribution was explored. This looks like a promising solution and
significant progress was made in implementing it.

In order to address the third theme, a very large effort to completely
restructure the models interface, move models into an independent
package and support GPU computing was begun and, while not finished,
progressed far enough that a code branch integrating the new sasmodels
package into SasView was created. Approximately a quarter of the
existing models were moved to the new package during the code camp. The
next steps are to move the remaining models, integrate magnetic models,
ensure full test coverage, and generate a build with the new package for
beta testing. This work was much more ambitious than originally
envisaged, but it provides major advantages and it was determined that
it was better done as one integrated effort rather than piece by piece.
When complete, the learning curve for developers adding a new model
should drop from many days to a few hours while implementing a new model
should also drop from a day or more to a few hours at most. User
supplied models will have full access to the SasView infrastructure (in
particular the polydispersity algorithms) and will be able to be
supplied in C as well as python. As an added bonus, SasView will gain
transparent access to multiprocessing and GPUs on many computers.

The SESANS project, a completely new feature, championed by the Delft
group, progressed remarkably rapidly, partly aided by the new models
interface. Delft format data is now recognized by, and can be loaded
into, SasView. Further, the current sasmodels can be used (by running
through a Hankel transform routine), in conjunction with the BUMPS
optimization engine, to fit the data. Thus SESANS data can now be
analyzed with SasView using the command line using any models which have
been ported to the new structure. Adding support for analytical SESANS
models and fully integrating with the GUI will be the next steps. A
[report of SESANS
activities](http://trac.sasview.org/attachment/wiki/CodeCampIII/SESANSinSASVIEW5.pdf "Attachment 'SESANSinSASVIEW5.pdf' in CodeCampIII")
[​](http://trac.sasview.org/raw-attachment/wiki/CodeCampIII/SESANSinSASVIEW5.pdf "Download")
at the camp is attached

Finally, the group spent a half day discussing the long term needs,
desires and dreams for the future of SasView. Questions discussed ranged
from technologies to use and where they are currently headed, to
immediate requests from instrument scientists at facilities, to key new
features, and to visions for pipelining, web applications and submission
of large calculations to clusters. Priorities were also touched upon.
The goal is to use that discussion to develop the first roadmap document
for the project, an exercise currently underway.

Next Steps
----------

At the end of the camp, the progress on all of the work packages was
assessed and it was decided that the migration of models to the new,
separate, models package should not hold up a 3.1 release which has
other significant enhancements over 3.0. Thus the release plan is for a
3.1 release incorporating the new documentation, the move to wx3.0,
BUMPS as the only optimiser and bug fixes. There will then be a 4.0
release later in the year making use of the new models package which
will enable simpler adding of new models and GPU acceleration.

The management team is currently formulating a roadmap document which
will be circulated for comment amongst the developers before a public
version is released.

The developers will continue to migrate models to the new sasmodels
package and the necessary work to integrate it with the building of
SasView will be performed.

Tickets Created and Addressed During the Code Camp
--------------------------------------------------

Work Package: Reporting Enhancements (1 match)
----------------------------------------------

+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2015-02-11. | ime=2015-02 | =2015-02-11 | 015-02-11.. | e=2015-02-1 |
| .2015-02-21 | -11..2015-0 | ..2015-02-2 | 2015-02-21& | 1..2015-02- |
| &or&changet | 2-21&or&cha | 1&or&change | or&changeti | 21&or&chang |
| ime=2015-02 | ngetime=201 | time=2015-0 | me=2015-02- | etime=2015- |
| -11..2015-0 | 5-02-11..20 | 2-11..2015- | 11..2015-02 | 02-11..2015 |
| 2-21&group= | 15-02-21&gr | 02-21&group | -21&group=w | -02-21&grou |
| workpackage | oup=workpac | =workpackag | orkpackage& | p=workpacka |
| &max=0&col= | kage&max=0& | e&max=0&col | max=0&col=i | ge&max=0&co |
| id&col=reso | col=id&col= | =id&col=res | d&col=resol | l=id&col=re |
| lution&col= | resolution& | olution&col | ution&col=s | solution&co |
| summary&col | col=summary | =summary&co | ummary&col= | l=summary&c |
| =owner&col= | &col=owner& | l=owner&col | owner&col=r | ol=owner&co |
| reporter&or | col=reporte | =reporter&o | eporter&ord | l=reporter& |
| der=id "Sor | r&order=res | rder=summar | er=owner "S | order=repor |
| t by Ticket | olution "So | y "Sort by  | ort by Owne | ter "Sort b |
|  (ascending | rt by Resol | Summary (as | r (ascendin | y Reporter  |
| )")         | ution (asce | cending)")  | g)")        | (ascending) |
|             | nding)")    |             |             | ")          |
+=============+=============+=============+=============+=============+
| [\#331](/ti | fixed       | [Remove all |             | smk78       |
| cket/331 "V |             | references  |             |             |
| iew ticket" |             | to DANSE    |             |             |
| )           |             | from user   |             |             |
|             |             | feedback    |             |             |
|             |             | messages](/ |             |             |
|             |             | ticket/331  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Work Packag |             |             |             |             |
| e: SESANS I |             |             |             |             |
| ntegration  |             |             |             |             |
| (10 matches |             |             |             |             |
| )           |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| -           |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2015-02-11. | ime=2015-02 | =2015-02-11 | 015-02-11.. | e=2015-02-1 |
| .2015-02-21 | -11..2015-0 | ..2015-02-2 | 2015-02-21& | 1..2015-02- |
| &or&changet | 2-21&or&cha | 1&or&change | or&changeti | 21&or&chang |
| ime=2015-02 | ngetime=201 | time=2015-0 | me=2015-02- | etime=2015- |
| -11..2015-0 | 5-02-11..20 | 2-11..2015- | 11..2015-02 | 02-11..2015 |
| 2-21&group= | 15-02-21&gr | 02-21&group | -21&group=w | -02-21&grou |
| workpackage | oup=workpac | =workpackag | orkpackage& | p=workpacka |
| &max=0&col= | kage&max=0& | e&max=0&col | max=0&col=i | ge&max=0&co |
| id&col=reso | col=id&col= | =id&col=res | d&col=resol | l=id&col=re |
| lution&col= | resolution& | olution&col | ution&col=s | solution&co |
| summary&col | col=summary | =summary&co | ummary&col= | l=summary&c |
| =owner&col= | &col=owner& | l=owner&col | owner&col=r | ol=owner&co |
| reporter&or | col=reporte | =reporter&o | eporter&ord | l=reporter& |
| der=id "Sor | r&order=res | rder=summar | er=owner "S | order=repor |
| t by Ticket | olution "So | y "Sort by  | ort by Owne | ter "Sort b |
|  (ascending | rt by Resol | Summary (as | r (ascendin | y Reporter  |
| )")         | ution (asce | cending)")  | g)")        | (ascending) |
|             | nding)")    |             |             | ")          |
+-------------+-------------+-------------+-------------+-------------+
| [\#352](/ti |             | [SESANS     |             | pkienzle    |
| cket/352 "V |             | with finite |             |             |
| iew ticket" |             | acceptance  |             |             |
| )           |             | angles](/ti |             |             |
|             |             | cket/352 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#351](/ti |             | [SESANS for |             | pkienzle    |
| cket/351 "V |             | anistropic  |             |             |
| iew ticket" |             | scattering] |             |             |
| )           |             | (/ticket/35 |             |             |
|             |             | 1 "View tic |             |             |
|             |             | ket")       |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#350](/ti |             | [resolution |             | pkienzle    |
| cket/350 "V |             | for SESANS  |             |             |
| iew ticket" |             | model](/tic |             |             |
| )           |             | ket/350 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#346](/ti |             | [SESANS     | ajj         | pkienzle    |
| cket/346 "V |             | into GUI    |             |             |
| iew ticket" |             | Design](/ti |             |             |
| )           |             | cket/346 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#345](/ti | fixed       | [BUMPS fit  |             | pkienzle    |
| cket/345 "V |             | of          |             |             |
| iew ticket" |             | SESANS](/ti |             |             |
| )           |             | cket/345 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#344](/ti | fixed       | [Hankel     |             | pkienzle    |
| cket/344 "V |             | transform]( |             |             |
| iew ticket" |             | /ticket/344 |             |             |
| )           |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#343](/ti | duplicate   | [SESANS     |             | pkienzle    |
| cket/343 "V |             | data        |             |             |
| iew ticket" |             | loader](/ti |             |             |
| )           |             | cket/343 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#342](/ti |             | [analytical |             | pkienzle    |
| cket/342 "V |             | models for  |             |             |
| iew ticket" |             | sesans](/ti |             |             |
| )           |             | cket/342 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#341](/ti | fixed       | [add SESANS |             | butler      |
| cket/341 "V |             | reader](/ti |             |             |
| iew ticket" |             | cket/341 "V |             |             |
| )           |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#340](/ti | fixed       | [add        |             | pkienzle    |
| cket/340 "V |             | support for |             |             |
| iew ticket" |             | sesans to   |             |             |
| )           |             | sasmodels]( |             |             |
|             |             | /ticket/340 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Work Packag |             |             |             |             |
| e: SasModel |             |             |             |             |
| s Redesign  |             |             |             |             |
| (11 matches |             |             |             |             |
| )           |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| -           |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2015-02-11. | ime=2015-02 | =2015-02-11 | 015-02-11.. | e=2015-02-1 |
| .2015-02-21 | -11..2015-0 | ..2015-02-2 | 2015-02-21& | 1..2015-02- |
| &or&changet | 2-21&or&cha | 1&or&change | or&changeti | 21&or&chang |
| ime=2015-02 | ngetime=201 | time=2015-0 | me=2015-02- | etime=2015- |
| -11..2015-0 | 5-02-11..20 | 2-11..2015- | 11..2015-02 | 02-11..2015 |
| 2-21&group= | 15-02-21&gr | 02-21&group | -21&group=w | -02-21&grou |
| workpackage | oup=workpac | =workpackag | orkpackage& | p=workpacka |
| &max=0&col= | kage&max=0& | e&max=0&col | max=0&col=i | ge&max=0&co |
| id&col=reso | col=id&col= | =id&col=res | d&col=resol | l=id&col=re |
| lution&col= | resolution& | olution&col | ution&col=s | solution&co |
| summary&col | col=summary | =summary&co | ummary&col= | l=summary&c |
| =owner&col= | &col=owner& | l=owner&col | owner&col=r | ol=owner&co |
| reporter&or | col=reporte | =reporter&o | eporter&ord | l=reporter& |
| der=id "Sor | r&order=res | rder=summar | er=owner "S | order=repor |
| t by Ticket | olution "So | y "Sort by  | ort by Owne | ter "Sort b |
|  (ascending | rt by Resol | Summary (as | r (ascendin | y Reporter  |
| )")         | ution (asce | cending)")  | g)")        | (ascending) |
|             | nding)")    |             |             | ")          |
+-------------+-------------+-------------+-------------+-------------+
| [\#361](/ti | fixed       | [Check all  | richardh    | ajj         |
| cket/361 "V |             | models for  |             |             |
| iew ticket" |             | order of    |             |             |
| )           |             | parameters  |             |             |
|             |             | being       |             |             |
|             |             | passed](/ti |             |             |
|             |             | cket/361 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#359](/ti | obsolete    | [Be able to | ajj         | ajj         |
| cket/359 "V |             | use new     |             |             |
| iew ticket" |             | models from |             |             |
| )           |             | sasmodels   |             |             |
|             |             | alongside   |             |             |
|             |             | sas.models  |             |             |
|             |             | models](/ti |             |             |
|             |             | cket/359 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#330](/ti | fixed       | [allow      |             | pkienzle    |
| cket/330 "V |             | inf/-inf    |             |             |
| iew ticket" |             | for model   |             |             |
| )           |             | limits](/ti |             |             |
|             |             | cket/330 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#319](/ti | fixed       | [sasmodels  |             | ajj         |
| cket/319 "V |             | unit        |             |             |
| iew ticket" |             | testing](/t |             |             |
| )           |             | icket/319 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#317](/ti | fixed       | [Packaging  | trnielsen   | ajj         |
| cket/317 "V |             | of          |             |             |
| iew ticket" |             | sasmodels   |             |             |
| )           |             | (build      |             |             |
|             |             | scripts     |             |             |
|             |             | etc)](/tick |             |             |
|             |             | et/317 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#316](/ti | wontfix     | [Autogenera |             | ajj         |
| cket/316 "V |             | te          |             |             |
| iew ticket" |             | sasmodel    |             |             |
| )           |             | \"shims\"]( |             |             |
|             |             | /ticket/316 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#315](/ti | fixed       | [Be able to |             | ajj         |
| cket/315 "V |             | set choice  |             |             |
| iew ticket" |             | of device   |             |             |
| )           |             | for         |             |             |
|             |             | OpenCL](/ti |             |             |
|             |             | cket/315 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#314](/ti | fixed       | [Default to |             | ajj         |
| cket/314 "V |             | GPU when    |             |             |
| iew ticket" |             | using       |             |             |
| )           |             | OpenCL](/ti |             |             |
|             |             | cket/314 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#313](/ti | wontfix     | [Python     |             | ajj         |
| cket/313 "V |             | polydispers |             |             |
| iew ticket" |             | ity](/ticke |             |             |
| )           |             | t/313 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#312](/ti | fixed       | [Problem    |             | butler      |
| cket/312 "V |             | with slit   |             |             |
| iew ticket" |             | smearing](/ |             |             |
| )           |             | ticket/312  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#90](/tic | obsolete    | [Provide a  |             | stephen.kin |
| ket/90 "Vie |             | way for     |             | g\@stfc.ac. |
| w ticket")  |             | plugin      |             | uk          |
|             |             | models to   |             |             |
|             |             | use the     |             |             |
|             |             | built-in    |             |             |
|             |             | polydispers |             |             |
|             |             | ity         |             |             |
|             |             | functions]( |             |             |
|             |             | /ticket/90  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Work Packag |             |             |             |             |
| e: SasView  |             |             |             |             |
| Admin (12 m |             |             |             |             |
| atches)     |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| -------     |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2015-02-11. | ime=2015-02 | =2015-02-11 | 015-02-11.. | e=2015-02-1 |
| .2015-02-21 | -11..2015-0 | ..2015-02-2 | 2015-02-21& | 1..2015-02- |
| &or&changet | 2-21&or&cha | 1&or&change | or&changeti | 21&or&chang |
| ime=2015-02 | ngetime=201 | time=2015-0 | me=2015-02- | etime=2015- |
| -11..2015-0 | 5-02-11..20 | 2-11..2015- | 11..2015-02 | 02-11..2015 |
| 2-21&group= | 15-02-21&gr | 02-21&group | -21&group=w | -02-21&grou |
| workpackage | oup=workpac | =workpackag | orkpackage& | p=workpacka |
| &max=0&col= | kage&max=0& | e&max=0&col | max=0&col=i | ge&max=0&co |
| id&col=reso | col=id&col= | =id&col=res | d&col=resol | l=id&col=re |
| lution&col= | resolution& | olution&col | ution&col=s | solution&co |
| summary&col | col=summary | =summary&co | ummary&col= | l=summary&c |
| =owner&col= | &col=owner& | l=owner&col | owner&col=r | ol=owner&co |
| reporter&or | col=reporte | =reporter&o | eporter&ord | l=reporter& |
| der=id "Sor | r&order=res | rder=summar | er=owner "S | order=repor |
| t by Ticket | olution "So | y "Sort by  | ort by Owne | ter "Sort b |
|  (ascending | rt by Resol | Summary (as | r (ascendin | y Reporter  |
| )")         | ution (asce | cending)")  | g)")        | (ascending) |
|             | nding)")    |             |             | ")          |
+-------------+-------------+-------------+-------------+-------------+
| [\#333](/ti | fixed       | [write and  | mathieu     | butler      |
| cket/333 "V |             | submit      |             |             |
| iew ticket" |             | abstract    |             |             |
| )           |             | for SAS     |             |             |
|             |             | 2015](/tick |             |             |
|             |             | et/333 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#328](/ti |             | [Create     |             | butler      |
| cket/328 "V |             | SasView     |             |             |
| iew ticket" |             | organanizat |             |             |
| )           |             | ion         |             |             |
|             |             | and resolve |             |             |
|             |             | ownership   |             |             |
|             |             | issues](/ti |             |             |
|             |             | cket/328 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#321](/ti | fixed       | [Remove     |             | ajj         |
| cket/321 "V |             | references  |             |             |
| iew ticket" |             | to          |             |             |
| )           |             | sourceforge |             |             |
|             |             | ](/ticket/3 |             |             |
|             |             | 21 "View ti |             |             |
|             |             | cket")      |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#311](/ti | fixed       | [Obtain DOI | ajj         | ajj         |
| cket/311 "V |             | for Sasview |             |             |
| iew ticket" |             | releases](/ |             |             |
| )           |             | ticket/311  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#310](/ti | fixed       | [fix links  |             | butler      |
| cket/310 "V |             | on          |             |             |
| iew ticket" |             | webpages](/ |             |             |
| )           |             | ticket/310  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#309](/ti | fixed       | [change     |             | butler      |
| cket/309 "V |             | trac access |             |             |
| iew ticket" |             | to          |             |             |
| )           |             | trac.sasvie |             |             |
|             |             | w.org](/tic |             |             |
|             |             | ket/309 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#308](/ti | fixed       | [change     | butler      | butler      |
| cket/308 "V |             | CNAME for   |             |             |
| iew ticket" |             | www.sasview |             |             |
| )           |             | .org        |             |             |
|             |             | to point to |             |             |
|             |             | github      |             |             |
|             |             | page](/tick |             |             |
|             |             | et/308 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#306](/ti | fixed       | [Set up     |             | pkienzle    |
| cket/306 "V |             | build jobs  |             |             |
| iew ticket" |             | for bumps   |             |             |
| )           |             | and         |             |             |
|             |             | periodictab |             |             |
|             |             | le          |             |             |
|             |             | in          |             |             |
|             |             | Jenkins](/t |             |             |
|             |             | icket/306 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#305](/ti | fixed       | [migrate    | ajj         | ajj         |
| cket/305 "V |             | repository  |             |             |
| iew ticket" |             | to          |             |             |
| )           |             | github](/ti |             |             |
|             |             | cket/305 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#304](/ti | fixed       | [Migrate    |             | ajj         |
| cket/304 "V |             | mailing     |             |             |
| iew ticket" |             | lists away  |             |             |
| )           |             | from        |             |             |
|             |             | sourceforge |             |             |
|             |             | ](/ticket/3 |             |             |
|             |             | 04 "View ti |             |             |
|             |             | cket")      |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#303](/ti |             | [Integrate  | ajj         | ajj         |
| cket/303 "V |             | user and    |             |             |
| iew ticket" |             | developer   |             |             |
| )           |             | websites](/ |             |             |
|             |             | ticket/303  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#262](/ti | fixed       | [Provide    |             | smk78       |
| cket/262 "V |             | acknowledge |             |             |
| iew ticket" |             | ment        |             |             |
| )           |             | text from   |             |             |
|             |             | UI](/ticket |             |             |
|             |             | /262 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Work Packag |             |             |             |             |
| e: SasView  |             |             |             |             |
| Bug Fixing  |             |             |             |             |
| (17 matches |             |             |             |             |
| )           |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| -           |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2015-02-11. | ime=2015-02 | =2015-02-11 | 015-02-11.. | e=2015-02-1 |
| .2015-02-21 | -11..2015-0 | ..2015-02-2 | 2015-02-21& | 1..2015-02- |
| &or&changet | 2-21&or&cha | 1&or&change | or&changeti | 21&or&chang |
| ime=2015-02 | ngetime=201 | time=2015-0 | me=2015-02- | etime=2015- |
| -11..2015-0 | 5-02-11..20 | 2-11..2015- | 11..2015-02 | 02-11..2015 |
| 2-21&group= | 15-02-21&gr | 02-21&group | -21&group=w | -02-21&grou |
| workpackage | oup=workpac | =workpackag | orkpackage& | p=workpacka |
| &max=0&col= | kage&max=0& | e&max=0&col | max=0&col=i | ge&max=0&co |
| id&col=reso | col=id&col= | =id&col=res | d&col=resol | l=id&col=re |
| lution&col= | resolution& | olution&col | ution&col=s | solution&co |
| summary&col | col=summary | =summary&co | ummary&col= | l=summary&c |
| =owner&col= | &col=owner& | l=owner&col | owner&col=r | ol=owner&co |
| reporter&or | col=reporte | =reporter&o | eporter&ord | l=reporter& |
| der=id "Sor | r&order=res | rder=summar | er=owner "S | order=repor |
| t by Ticket | olution "So | y "Sort by  | ort by Owne | ter "Sort b |
|  (ascending | rt by Resol | Summary (as | r (ascendin | y Reporter  |
| )")         | ution (asce | cending)")  | g)")        | (ascending) |
|             | nding)")    |             |             | ")          |
+-------------+-------------+-------------+-------------+-------------+
| [\#358](/ti | fixed       | [Breaking   | krzywon     | krzywon     |
| cket/358 "V |             | Averaging   |             |             |
| iew ticket" |             | Unit        |             |             |
| )           |             | Tests](/tic |             |             |
|             |             | ket/358 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#357](/ti | fixed       | [Broken     | krzywon     | krzywon     |
| cket/357 "V |             | SciPyFit    |             |             |
| iew ticket" |             | Unit        |             |             |
| )           |             | Tests](/tic |             |             |
|             |             | ket/357 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#354](/ti | fixed       | [Fix menu   |             | butler      |
| cket/354 "V |             | bar on      |             |             |
| iew ticket" |             | generic     |             |             |
| )           |             | scattering  |             |             |
|             |             | calculator  |             |             |
|             |             | tool](/tick |             |             |
|             |             | et/354 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#349](/ti | fixed       | [Box Sum    |             | smk78       |
| cket/349 "V |             | slicer      |             |             |
| iew ticket" |             | parameter   |             |             |
| )           |             | boxes are   |             |             |
|             |             | no longer   |             |             |
|             |             | editable on |             |             |
|             |             | Windows](/t |             |             |
|             |             | icket/349 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#336](/ti | fixed       | [Refactor   |             | mathieu     |
| cket/336 "V |             | report      |             |             |
| iew ticket" |             | dialog      |             |             |
| )           |             | code](/tick |             |             |
|             |             | et/336 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#335](/ti | fixed       | [Report     | mathieu     | mathieu     |
| cket/335 "V |             | print       |             |             |
| iew ticket" |             | preview is  |             |             |
| )           |             | broken](/ti |             |             |
|             |             | cket/335 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#334](/ti | fixed       | [\"Paste\"  | LauraamFors | mathieu     |
| cket/334 "V |             | functionali | ter         |             |
| iew ticket" |             | ty          |             |             |
| )           |             | broken](/ti |             |             |
|             |             | cket/334 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#332](/ti | fixed       | [fix        | pkienzle    | pkienzle    |
| cket/332 "V |             | normalizati |             |             |
| iew ticket" |             | on          |             |             |
| )           |             | for angular |             |             |
|             |             | dispersion] |             |             |
|             |             | (/ticket/33 |             |             |
|             |             | 2 "View tic |             |             |
|             |             | ket")       |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#329](/ti | fixed       | [fit panel  |             | pkienzle    |
| cket/329 "V |             | not         |             |             |
| iew ticket" |             | defaulting  |             |             |
| )           |             | to min and  |             |             |
|             |             | max from    |             |             |
|             |             | model       |             |             |
|             |             | definition] |             |             |
|             |             | (/ticket/32 |             |             |
|             |             | 9 "View tic |             |             |
|             |             | ket")       |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#325](/ti | fixed       | [find and   | butler      | butler      |
| cket/325 "V |             | remove      |             |             |
| iew ticket" |             | rogue print |             |             |
| )           |             | statement]( |             |             |
|             |             | /ticket/325 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#320](/ti | fixed       | [Error      | gonzalezm   | gonzalezm   |
| cket/320 "V |             | boxes in    |             |             |
| iew ticket" |             | Fit panel   |             |             |
| )           |             | appear and  |             |             |
|             |             | disappear   |             |             |
|             |             | randomly](/ |             |             |
|             |             | ticket/320  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#276](/ti | fixed       | [Provide    |             | smk78       |
| cket/276 "V |             | better      |             |             |
| iew ticket" |             | error       |             |             |
| )           |             | message     |             |             |
|             |             | when CanSAS |             |             |
|             |             | file has    |             |             |
|             |             | invalid     |             |             |
|             |             | units](/tic |             |             |
|             |             | ket/276 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#269](/ti | fixed       | [Failure to | krzywon     | ajj         |
| cket/269 "V |             | assign      |             |             |
| iew ticket" |             | model when  |             |             |
| )           |             | using       |             |             |
|             |             | attached    |             |             |
|             |             | data        |             |             |
|             |             | file](/tick |             |             |
|             |             | et/269 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#265](/ti | fixed       | [Investigat |             | smk78       |
| cket/265 "V |             | e           |             |             |
| iew ticket" |             | why Image   |             |             |
| )           |             | Viewer tool |             |             |
|             |             | is not      |             |             |
|             |             | loading     |             |             |
|             |             | .TIF or     |             |             |
|             |             | .BMP](/tick |             |             |
|             |             | et/265 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#264](/ti | fixed       | [Remove     |             | smk78       |
| cket/264 "V |             | .TIF        |             |             |
| iew ticket" |             | extension   |             |             |
| )           |             | form Load   |             |             |
|             |             | Data file   |             |             |
|             |             | extension   |             |             |
|             |             | filter](/ti |             |             |
|             |             | cket/264 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#263](/ti | fixed       | [Error in   |             | Richard     |
| cket/263 "V |             | report      |             | Heenan      |
| iew ticket" |             | output for  |             |             |
| )           |             | fixed       |             |             |
|             |             | parameters] |             |             |
|             |             | (/ticket/26 |             |             |
|             |             | 3 "View tic |             |             |
|             |             | ket")       |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#234](/ti | fixed       | [Add        |             | smk78       |
| cket/234 "V |             | warning     |             |             |
| iew ticket" |             | about using |             |             |
| )           |             | the dataset |             |             |
|             |             | drop down   |             |             |
|             |             | on Batch    |             |             |
|             |             | page](/tick |             |             |
|             |             | et/234 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Work Packag |             |             |             |             |
| e: SasView  |             |             |             |             |
| Documentati |             |             |             |             |
| on (11 matc |             |             |             |             |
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
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2015-02-11. | ime=2015-02 | =2015-02-11 | 015-02-11.. | e=2015-02-1 |
| .2015-02-21 | -11..2015-0 | ..2015-02-2 | 2015-02-21& | 1..2015-02- |
| &or&changet | 2-21&or&cha | 1&or&change | or&changeti | 21&or&chang |
| ime=2015-02 | ngetime=201 | time=2015-0 | me=2015-02- | etime=2015- |
| -11..2015-0 | 5-02-11..20 | 2-11..2015- | 11..2015-02 | 02-11..2015 |
| 2-21&group= | 15-02-21&gr | 02-21&group | -21&group=w | -02-21&grou |
| workpackage | oup=workpac | =workpackag | orkpackage& | p=workpacka |
| &max=0&col= | kage&max=0& | e&max=0&col | max=0&col=i | ge&max=0&co |
| id&col=reso | col=id&col= | =id&col=res | d&col=resol | l=id&col=re |
| lution&col= | resolution& | olution&col | ution&col=s | solution&co |
| summary&col | col=summary | =summary&co | ummary&col= | l=summary&c |
| =owner&col= | &col=owner& | l=owner&col | owner&col=r | ol=owner&co |
| reporter&or | col=reporte | =reporter&o | eporter&ord | l=reporter& |
| der=id "Sor | r&order=res | rder=summar | er=owner "S | order=repor |
| t by Ticket | olution "So | y "Sort by  | ort by Owne | ter "Sort b |
|  (ascending | rt by Resol | Summary (as | r (ascendin | y Reporter  |
| )")         | ution (asce | cending)")  | g)")        | (ascending) |
|             | nding)")    |             |             | ")          |
+-------------+-------------+-------------+-------------+-------------+
| [\#360](/ti | obsolete    | [Several    |             | smk78       |
| cket/360 "V |             | model file  |             |             |
| iew ticket" |             | docstrings  |             |             |
| )           |             | are         |             |             |
|             |             | incorrectly |             |             |
|             |             | formatted]( |             |             |
|             |             | /ticket/360 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#356](/ti | fixed       | [Proof read | smk78       | smk78       |
| cket/356 "V |             | Sphinx help |             |             |
| iew ticket" |             | docs](/tick |             |             |
| )           |             | et/356 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#355](/ti | fixed       | [Finish     | smk         | smk78       |
| cket/355 "V |             | porting old |             |             |
| iew ticket" |             | html help   |             |             |
| )           |             | docs to     |             |             |
|             |             | rst](/ticke |             |             |
|             |             | t/355 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#339](/ti | fixed       | [get models | butler      | butler      |
| cket/339 "V |             | Detail      |             |             |
| iew ticket" |             | button      |             |             |
| )           |             | pointing to |             |             |
|             |             | proper      |             |             |
|             |             | sphinx      |             |             |
|             |             | documentati |             |             |
|             |             | on](/ticket |             |             |
|             |             | /339 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#338](/ti | fixed       | [Remove     | butler      | butler      |
| cket/338 "V |             | help\_panel |             |             |
| iew ticket" |             | files and   |             |             |
| )           |             | calls       |             |             |
|             |             | thereto](/t |             |             |
|             |             | icket/338 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#337](/ti | fixed       | [Fix broken | butler      | butler      |
| cket/337 "V |             | help on     |             |             |
| iew ticket" |             | load        |             |             |
| )           |             | image](/tic |             |             |
|             |             | ket/337 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#327](/ti | fixed       | [Need to    | butler      | butler      |
| cket/327 "V |             | update wiki |             |             |
| iew ticket" |             | pages](/tic |             |             |
| )           |             | ket/327 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#326](/ti | fixed       | [clean up   | butler      | butler      |
| cket/326 "V |             | Jae-Hie\'s  |             |             |
| iew ticket" |             | old         |             |             |
| )           |             | website](/t |             |             |
|             |             | icket/326 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#323](/ti | fixed       | [Fix access |             | butler      |
| cket/323 "V |             | to online   |             |             |
| iew ticket" |             | documentati |             |             |
| )           |             | on](/ticket |             |             |
|             |             | /323 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#318](/ti | fixed       | [Integratio | smk78       | ajj         |
| cket/318 "V |             | n           |             |             |
| iew ticket" |             | of          |             |             |
| )           |             | sasmodels   |             |             |
|             |             | documentati |             |             |
|             |             | on          |             |             |
|             |             | with        |             |             |
|             |             | SasView](/t |             |             |
|             |             | icket/318 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#297](/ti | fixed       | [Non Model  |             | butler      |
| cket/297 "V |             | Documentati |             |             |
| iew ticket" |             | on          |             |             |
| )           |             | needs to be |             |             |
|             |             | ported to   |             |             |
|             |             | ReST](/tick |             |             |
|             |             | et/297 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Work Packag |             |             |             |             |
| e: SasView  |             |             |             |             |
| Framework E |             |             |             |             |
| nhancements |             |             |             |             |
|  (2 matches |             |             |             |             |
| )           |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| -           |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2015-02-11. | ime=2015-02 | =2015-02-11 | 015-02-11.. | e=2015-02-1 |
| .2015-02-21 | -11..2015-0 | ..2015-02-2 | 2015-02-21& | 1..2015-02- |
| &or&changet | 2-21&or&cha | 1&or&change | or&changeti | 21&or&chang |
| ime=2015-02 | ngetime=201 | time=2015-0 | me=2015-02- | etime=2015- |
| -11..2015-0 | 5-02-11..20 | 2-11..2015- | 11..2015-02 | 02-11..2015 |
| 2-21&group= | 15-02-21&gr | 02-21&group | -21&group=w | -02-21&grou |
| workpackage | oup=workpac | =workpackag | orkpackage& | p=workpacka |
| &max=0&col= | kage&max=0& | e&max=0&col | max=0&col=i | ge&max=0&co |
| id&col=reso | col=id&col= | =id&col=res | d&col=resol | l=id&col=re |
| lution&col= | resolution& | olution&col | ution&col=s | solution&co |
| summary&col | col=summary | =summary&co | ummary&col= | l=summary&c |
| =owner&col= | &col=owner& | l=owner&col | owner&col=r | ol=owner&co |
| reporter&or | col=reporte | =reporter&o | eporter&ord | l=reporter& |
| der=id "Sor | r&order=res | rder=summar | er=owner "S | order=repor |
| t by Ticket | olution "So | y "Sort by  | ort by Owne | ter "Sort b |
|  (ascending | rt by Resol | Summary (as | r (ascendin | y Reporter  |
| )")         | ution (asce | cending)")  | g)")        | (ascending) |
|             | nding)")    |             |             | ")          |
+-------------+-------------+-------------+-------------+-------------+
| [\#322](/ti |             | [Need to    |             | butler      |
| cket/322 "V |             | streamline  |             |             |
| iew ticket" |             | requiring   |             |             |
| )           |             | new version |             |             |
|             |             | of          |             |             |
|             |             | packages](/ |             |             |
|             |             | ticket/322  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#218](/ti | fixed       | [Finish     | krzywon     | butler      |
| cket/218 "V |             | code reorg  |             |             |
| iew ticket" |             | including   |             |             |
| )           |             | removal of  |             |             |
|             |             | all mention |             |             |
|             |             | of          |             |             |
|             |             | sans](/tick |             |             |
|             |             | et/218 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Work Packag |             |             |             |             |
| e: SasView  |             |             |             |             |
| GUI Enhance |             |             |             |             |
| ments (1 ma |             |             |             |             |
| tch)        |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----        |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2015-02-11. | ime=2015-02 | =2015-02-11 | 015-02-11.. | e=2015-02-1 |
| .2015-02-21 | -11..2015-0 | ..2015-02-2 | 2015-02-21& | 1..2015-02- |
| &or&changet | 2-21&or&cha | 1&or&change | or&changeti | 21&or&chang |
| ime=2015-02 | ngetime=201 | time=2015-0 | me=2015-02- | etime=2015- |
| -11..2015-0 | 5-02-11..20 | 2-11..2015- | 11..2015-02 | 02-11..2015 |
| 2-21&group= | 15-02-21&gr | 02-21&group | -21&group=w | -02-21&grou |
| workpackage | oup=workpac | =workpackag | orkpackage& | p=workpacka |
| &max=0&col= | kage&max=0& | e&max=0&col | max=0&col=i | ge&max=0&co |
| id&col=reso | col=id&col= | =id&col=res | d&col=resol | l=id&col=re |
| lution&col= | resolution& | olution&col | ution&col=s | solution&co |
| summary&col | col=summary | =summary&co | ummary&col= | l=summary&c |
| =owner&col= | &col=owner& | l=owner&col | owner&col=r | ol=owner&co |
| reporter&or | col=reporte | =reporter&o | eporter&ord | l=reporter& |
| der=id "Sor | r&order=res | rder=summar | er=owner "S | order=repor |
| t by Ticket | olution "So | y "Sort by  | ort by Owne | ter "Sort b |
|  (ascending | rt by Resol | Summary (as | r (ascendin | y Reporter  |
| )")         | ution (asce | cending)")  | g)")        | (ascending) |
|             | nding)")    |             |             | ")          |
+-------------+-------------+-------------+-------------+-------------+
| [\#348](/ti | fixed       | [control    | richardh    | richardh    |
| cket/348 "V |             | order in    |             |             |
| iew ticket" |             | which fit   |             |             |
| )           |             | parameters  |             |             |
|             |             | appear in   |             |             |
|             |             | gui](/ticke |             |             |
|             |             | t/348 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Work Packag |             |             |             |             |
| e: SasView  |             |             |             |             |
| GUI Redesig |             |             |             |             |
| n (1 match) |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2015-02-11. | ime=2015-02 | =2015-02-11 | 015-02-11.. | e=2015-02-1 |
| .2015-02-21 | -11..2015-0 | ..2015-02-2 | 2015-02-21& | 1..2015-02- |
| &or&changet | 2-21&or&cha | 1&or&change | or&changeti | 21&or&chang |
| ime=2015-02 | ngetime=201 | time=2015-0 | me=2015-02- | etime=2015- |
| -11..2015-0 | 5-02-11..20 | 2-11..2015- | 11..2015-02 | 02-11..2015 |
| 2-21&group= | 15-02-21&gr | 02-21&group | -21&group=w | -02-21&grou |
| workpackage | oup=workpac | =workpackag | orkpackage& | p=workpacka |
| &max=0&col= | kage&max=0& | e&max=0&col | max=0&col=i | ge&max=0&co |
| id&col=reso | col=id&col= | =id&col=res | d&col=resol | l=id&col=re |
| lution&col= | resolution& | olution&col | ution&col=s | solution&co |
| summary&col | col=summary | =summary&co | ummary&col= | l=summary&c |
| =owner&col= | &col=owner& | l=owner&col | owner&col=r | ol=owner&co |
| reporter&or | col=reporte | =reporter&o | eporter&ord | l=reporter& |
| der=id "Sor | r&order=res | rder=summar | er=owner "S | order=repor |
| t by Ticket | olution "So | y "Sort by  | ort by Owne | ter "Sort b |
|  (ascending | rt by Resol | Summary (as | r (ascendin | y Reporter  |
| )")         | ution (asce | cending)")  | g)")        | (ascending) |
|             | nding)")    |             |             | ")          |
+-------------+-------------+-------------+-------------+-------------+
| [\#353](/ti | fixed       | [Add help   |             | butler      |
| cket/353 "V |             | button to   |             |             |
| iew ticket" |             | panels](/ti |             |             |
| )           |             | cket/353 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Work Packag |             |             |             |             |
| e: SasView  |             |             |             |             |
| QA and test |             |             |             |             |
| ing (4 matc |             |             |             |             |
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
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2015-02-11. | ime=2015-02 | =2015-02-11 | 015-02-11.. | e=2015-02-1 |
| .2015-02-21 | -11..2015-0 | ..2015-02-2 | 2015-02-21& | 1..2015-02- |
| &or&changet | 2-21&or&cha | 1&or&change | or&changeti | 21&or&chang |
| ime=2015-02 | ngetime=201 | time=2015-0 | me=2015-02- | etime=2015- |
| -11..2015-0 | 5-02-11..20 | 2-11..2015- | 11..2015-02 | 02-11..2015 |
| 2-21&group= | 15-02-21&gr | 02-21&group | -21&group=w | -02-21&grou |
| workpackage | oup=workpac | =workpackag | orkpackage& | p=workpacka |
| &max=0&col= | kage&max=0& | e&max=0&col | max=0&col=i | ge&max=0&co |
| id&col=reso | col=id&col= | =id&col=res | d&col=resol | l=id&col=re |
| lution&col= | resolution& | olution&col | ution&col=s | solution&co |
| summary&col | col=summary | =summary&co | ummary&col= | l=summary&c |
| =owner&col= | &col=owner& | l=owner&col | owner&col=r | ol=owner&co |
| reporter&or | col=reporte | =reporter&o | eporter&ord | l=reporter& |
| der=id "Sor | r&order=res | rder=summar | er=owner "S | order=repor |
| t by Ticket | olution "So | y "Sort by  | ort by Owne | ter "Sort b |
|  (ascending | rt by Resol | Summary (as | r (ascendin | y Reporter  |
| )")         | ution (asce | cending)")  | g)")        | (ascending) |
|             | nding)")    |             |             | ")          |
+-------------+-------------+-------------+-------------+-------------+
| [\#347](/ti | fixed       | [lamellarFF | richardh    | richardh    |
| cket/347 "V |             | HG          |             |             |
| iew ticket" |             | investigate |             |             |
| )           |             | polydisp    |             |             |
|             |             | integration |             |             |
|             |             | ](/ticket/3 |             |             |
|             |             | 47 "View ti |             |             |
|             |             | cket")      |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#324](/ti | fixed       | [Set        |             | ajj         |
| cket/324 "V |             | logging to  |             |             |
| iew ticket" |             | capture     |             |             |
| )           |             | warnings](/ |             |             |
|             |             | ticket/324  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#307](/ti | fixed       | [Edit       |             | butler      |
| cket/307 "V |             | Pylint      |             |             |
| iew ticket" |             | preferences |             |             |
| )           |             | ](/ticket/3 |             |             |
|             |             | 07 "View ti |             |             |
|             |             | cket")      |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#302](/ti | fixed       | [Replace    | mathieu     | ajj         |
| cket/302 "V |             | pisa with   |             |             |
| iew ticket" |             | xhtml2pdf]( |             |             |
| )           |             | /ticket/302 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
