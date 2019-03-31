SasView Code Camp-III {#SasViewCodeCamp-III}
=====================

*(Last edited: 13-Jan-2015)*

Introduction {#Introduction}
------------

The third [[​]{.icon}SasView](http://www.sasview.org/){.ext-link} Code
Camp was held from February 11th to 20th 2015, hosted by the
[[​]{.icon}European Spallation
Source](http://www.europeanspallationsource.se){.ext-link} and held at
the [[​]{.icon}ESS Data Management and Software
Centre](http://europeanspallationsource.se/data-management-and-software){.ext-link}
in Copenhagen.

Local arrangements were made by Torben Nielsen and Thomas Larsen with
details on the [planning
page](http://trac.sasview.org/wiki/CodeCampIII/Planning){.wiki}.

Initial goals set for the Code Camp {#InitialgoalssetfortheCodeCamp}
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
            [\#23](http://trac.sasview.org/ticket/23 "enhancement: Provide ability to submit bug report directly from SasView (accepted)"){.accepted
            .ticket} and
            [\#262](http://trac.sasview.org/ticket/262 "enhancement: Provide acknowledgement text from UI (closed: fixed)"){.closed
            .ticket} addressed (acknowledgement and bug report in GUI)
        -   Address tickets
            [\#239](http://trac.sasview.org/ticket/239 "defect: Need to verify UTK vs. Caltech License ownership (new)"){.new
            .ticket} and
            [\#240](http://trac.sasview.org/ticket/240 "defect: Fix License.txt (closed: fixed)"){.closed
            .ticket} (licensing)
-   Non Release based Goals:
    -   Easy developer set up - Ticket
        [\#219](http://trac.sasview.org/ticket/219 "task: easy developer setup (closed: obsolete)"){.closed
        .ticket}
    -   Create first draft of priority roadmap (from Monday Discussion)
        ticket
        [\#300](http://trac.sasview.org/ticket/300 "task: Develop Roadmap Document For SasView development (closed: fixed)"){.closed
        .ticket}
    -   Report on code camp activities
    -   IF POSSIBLE
        -   Unit testing working properly - ticket
            [\#301](http://trac.sasview.org/ticket/301 "defect: Unit testing infrastructure is broken (closed: fixed)"){.closed
            .ticket}
        -   Paper started - ticket
            [\#299](http://trac.sasview.org/ticket/299 "task: write SasView Paper (accepted)"){.accepted
            .ticket}
        -   Advances on other projects which could involve providing a
            design or a report on options etc.

Participants {#Participants}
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

Photos {#Photos}
------

Check back soon

Progress and Outcomes {#ProgressandOutcomes}
---------------------

The Code Camp gathered 10 developers working full time for over a week
on the SasView code base. Further, the team was joined in the latter
half of the camp by 2 new developers (Wim Bouwman and Jurrian Bakker
from TUD) interested in adding support for SESANS data to the SasView
package.

The Camp began with an [introduction by Paul
Butler](http://trac.sasview.org/attachment/wiki/CodeCampIII/CodeCampIIIKickOff.pptx "Attachment 'CodeCampIIIKickOff.pptx' in CodeCampIII"){.attachment}[​](http://trac.sasview.org/raw-attachment/wiki/CodeCampIII/CodeCampIIIKickOff.pptx "Download"){.trac-rawlink}
outlining the goals for the week. Three major themes were identified as
critical to the long term viability of SasView as a collaborative,
community project: good and well maintained documentation, both user and
developer, low barrier to entry for new developers, and ease of
including new models both for developers and users. A [schedule and
series of work
packages](http://trac.sasview.org/wiki/CodeCampIII/ScheduleAndWork){.wiki}
were formulated to guide the work.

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
activities](http://trac.sasview.org/attachment/wiki/CodeCampIII/SESANSinSASVIEW5.pdf "Attachment 'SESANSinSASVIEW5.pdf' in CodeCampIII"){.attachment}[​](http://trac.sasview.org/raw-attachment/wiki/CodeCampIII/SESANSinSASVIEW5.pdf "Download"){.trac-rawlink}
at the camp is attached

Finally, the group spent a half day discussing the long term needs,
desires and dreams for the future of SasView. Questions discussed ranged
from technologies to use and where they are currently headed, to
immediate requests from instrument scientists at facilities, to key new
features, and to visions for pipelining, web applications and submission
of large calculations to clusters. Priorities were also touched upon.
The goal is to use that discussion to develop the first roadmap document
for the project, an exercise currently underway.

Next Steps {#NextSteps}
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

Tickets Created and Addressed During the Code Camp {#TicketsCreatedandAddressedDuringtheCodeCamp}
--------------------------------------------------

::: {xmlns="http://www.w3.org/1999/xhtml"}
Work Package: Reporting Enhancements [(1 match)]{.numrows} {#work-package-reporting-enhancements-1-match .report-result}
----------------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")
:::

[Resolution](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#331](/ticket/331 "View ticket"){.closed}

fixed

[Remove all references to DANSE from user feedback
messages](/ticket/331 "View ticket")

smk78

Work Package: SESANS Integration [(10 matches)]{.numrows} {#work-package-sesans-integration-10-matches .report-result}
---------------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#352](/ticket/352 "View ticket")

[SESANS with finite acceptance angles](/ticket/352 "View ticket")

pkienzle

[\#351](/ticket/351 "View ticket")

[SESANS for anistropic scattering](/ticket/351 "View ticket")

pkienzle

[\#350](/ticket/350 "View ticket")

[resolution for SESANS model](/ticket/350 "View ticket")

pkienzle

[\#346](/ticket/346 "View ticket")

[SESANS into GUI Design](/ticket/346 "View ticket")

ajj

pkienzle

[\#345](/ticket/345 "View ticket"){.closed}

fixed

[BUMPS fit of SESANS](/ticket/345 "View ticket")

pkienzle

[\#344](/ticket/344 "View ticket"){.closed}

fixed

[Hankel transform](/ticket/344 "View ticket")

pkienzle

[\#343](/ticket/343 "View ticket"){.closed}

duplicate

[SESANS data loader](/ticket/343 "View ticket")

pkienzle

[\#342](/ticket/342 "View ticket")

[analytical models for sesans](/ticket/342 "View ticket")

pkienzle

[\#341](/ticket/341 "View ticket"){.closed}

fixed

[add SESANS reader](/ticket/341 "View ticket")

butler

[\#340](/ticket/340 "View ticket"){.closed}

fixed

[add support for sesans to sasmodels](/ticket/340 "View ticket")

pkienzle

Work Package: SasModels Redesign [(11 matches)]{.numrows} {#work-package-sasmodels-redesign-11-matches .report-result}
---------------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#361](/ticket/361 "View ticket"){.closed}

fixed

[Check all models for order of parameters being
passed](/ticket/361 "View ticket")

richardh

ajj

[\#359](/ticket/359 "View ticket"){.closed}

obsolete

[Be able to use new models from sasmodels alongside sas.models
models](/ticket/359 "View ticket")

ajj

ajj

[\#330](/ticket/330 "View ticket"){.closed}

fixed

[allow inf/-inf for model limits](/ticket/330 "View ticket")

pkienzle

[\#319](/ticket/319 "View ticket"){.closed}

fixed

[sasmodels unit testing](/ticket/319 "View ticket")

ajj

[\#317](/ticket/317 "View ticket"){.closed}

fixed

[Packaging of sasmodels (build scripts etc)](/ticket/317 "View ticket")

trnielsen

ajj

[\#316](/ticket/316 "View ticket"){.closed}

wontfix

[Autogenerate sasmodel \"shims\"](/ticket/316 "View ticket")

ajj

[\#315](/ticket/315 "View ticket"){.closed}

fixed

[Be able to set choice of device for OpenCL](/ticket/315 "View ticket")

ajj

[\#314](/ticket/314 "View ticket"){.closed}

fixed

[Default to GPU when using OpenCL](/ticket/314 "View ticket")

ajj

[\#313](/ticket/313 "View ticket"){.closed}

wontfix

[Python polydispersity](/ticket/313 "View ticket")

ajj

[\#312](/ticket/312 "View ticket"){.closed}

fixed

[Problem with slit smearing](/ticket/312 "View ticket")

butler

[\#90](/ticket/90 "View ticket"){.closed}

obsolete

[Provide a way for plugin models to use the built-in polydispersity
functions](/ticket/90 "View ticket")

stephen.king\@stfc.ac.uk

Work Package: SasView Admin [(12 matches)]{.numrows} {#work-package-sasview-admin-12-matches .report-result}
----------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#333](/ticket/333 "View ticket"){.closed}

fixed

[write and submit abstract for SAS 2015](/ticket/333 "View ticket")

mathieu

butler

[\#328](/ticket/328 "View ticket")

[Create SasView organanization and resolve ownership
issues](/ticket/328 "View ticket")

butler

[\#321](/ticket/321 "View ticket"){.closed}

fixed

[Remove references to sourceforge](/ticket/321 "View ticket")

ajj

[\#311](/ticket/311 "View ticket"){.closed}

fixed

[Obtain DOI for Sasview releases](/ticket/311 "View ticket")

ajj

ajj

[\#310](/ticket/310 "View ticket"){.closed}

fixed

[fix links on webpages](/ticket/310 "View ticket")

butler

[\#309](/ticket/309 "View ticket"){.closed}

fixed

[change trac access to trac.sasview.org](/ticket/309 "View ticket")

butler

[\#308](/ticket/308 "View ticket"){.closed}

fixed

[change CNAME for www.sasview.org to point to github
page](/ticket/308 "View ticket")

butler

butler

[\#306](/ticket/306 "View ticket"){.closed}

fixed

[Set up build jobs for bumps and periodictable in
Jenkins](/ticket/306 "View ticket")

pkienzle

[\#305](/ticket/305 "View ticket"){.closed}

fixed

[migrate repository to github](/ticket/305 "View ticket")

ajj

ajj

[\#304](/ticket/304 "View ticket"){.closed}

fixed

[Migrate mailing lists away from sourceforge](/ticket/304 "View ticket")

ajj

[\#303](/ticket/303 "View ticket")

[Integrate user and developer websites](/ticket/303 "View ticket")

ajj

ajj

[\#262](/ticket/262 "View ticket"){.closed}

fixed

[Provide acknowledgement text from UI](/ticket/262 "View ticket")

smk78

Work Package: SasView Bug Fixing [(17 matches)]{.numrows} {#work-package-sasview-bug-fixing-17-matches .report-result}
---------------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#358](/ticket/358 "View ticket"){.closed}

fixed

[Breaking Averaging Unit Tests](/ticket/358 "View ticket")

krzywon

krzywon

[\#357](/ticket/357 "View ticket"){.closed}

fixed

[Broken SciPyFit Unit Tests](/ticket/357 "View ticket")

krzywon

krzywon

[\#354](/ticket/354 "View ticket"){.closed}

fixed

[Fix menu bar on generic scattering calculator
tool](/ticket/354 "View ticket")

butler

[\#349](/ticket/349 "View ticket"){.closed}

fixed

[Box Sum slicer parameter boxes are no longer editable on
Windows](/ticket/349 "View ticket")

smk78

[\#336](/ticket/336 "View ticket"){.closed}

fixed

[Refactor report dialog code](/ticket/336 "View ticket")

mathieu

[\#335](/ticket/335 "View ticket"){.closed}

fixed

[Report print preview is broken](/ticket/335 "View ticket")

mathieu

mathieu

[\#334](/ticket/334 "View ticket"){.closed}

fixed

[\"Paste\" functionality broken](/ticket/334 "View ticket")

LauraamForster

mathieu

[\#332](/ticket/332 "View ticket"){.closed}

fixed

[fix normalization for angular dispersion](/ticket/332 "View ticket")

pkienzle

pkienzle

[\#329](/ticket/329 "View ticket"){.closed}

fixed

[fit panel not defaulting to min and max from model
definition](/ticket/329 "View ticket")

pkienzle

[\#325](/ticket/325 "View ticket"){.closed}

fixed

[find and remove rogue print statement](/ticket/325 "View ticket")

butler

butler

[\#320](/ticket/320 "View ticket"){.closed}

fixed

[Error boxes in Fit panel appear and disappear
randomly](/ticket/320 "View ticket")

gonzalezm

gonzalezm

[\#276](/ticket/276 "View ticket"){.closed}

fixed

[Provide better error message when CanSAS file has invalid
units](/ticket/276 "View ticket")

smk78

[\#269](/ticket/269 "View ticket"){.closed}

fixed

[Failure to assign model when using attached data
file](/ticket/269 "View ticket")

krzywon

ajj

[\#265](/ticket/265 "View ticket"){.closed}

fixed

[Investigate why Image Viewer tool is not loading .TIF or
.BMP](/ticket/265 "View ticket")

smk78

[\#264](/ticket/264 "View ticket"){.closed}

fixed

[Remove .TIF extension form Load Data file extension
filter](/ticket/264 "View ticket")

smk78

[\#263](/ticket/263 "View ticket"){.closed}

fixed

[Error in report output for fixed parameters](/ticket/263 "View ticket")

Richard Heenan

[\#234](/ticket/234 "View ticket"){.closed}

fixed

[Add warning about using the dataset drop down on Batch
page](/ticket/234 "View ticket")

smk78

Work Package: SasView Documentation [(11 matches)]{.numrows} {#work-package-sasview-documentation-11-matches .report-result}
------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#360](/ticket/360 "View ticket"){.closed}

obsolete

[Several model file docstrings are incorrectly
formatted](/ticket/360 "View ticket")

smk78

[\#356](/ticket/356 "View ticket"){.closed}

fixed

[Proof read Sphinx help docs](/ticket/356 "View ticket")

smk78

smk78

[\#355](/ticket/355 "View ticket"){.closed}

fixed

[Finish porting old html help docs to rst](/ticket/355 "View ticket")

smk

smk78

[\#339](/ticket/339 "View ticket"){.closed}

fixed

[get models Detail button pointing to proper sphinx
documentation](/ticket/339 "View ticket")

butler

butler

[\#338](/ticket/338 "View ticket"){.closed}

fixed

[Remove help\_panel files and calls thereto](/ticket/338 "View ticket")

butler

butler

[\#337](/ticket/337 "View ticket"){.closed}

fixed

[Fix broken help on load image](/ticket/337 "View ticket")

butler

butler

[\#327](/ticket/327 "View ticket"){.closed}

fixed

[Need to update wiki pages](/ticket/327 "View ticket")

butler

butler

[\#326](/ticket/326 "View ticket"){.closed}

fixed

[clean up Jae-Hie\'s old website](/ticket/326 "View ticket")

butler

butler

[\#323](/ticket/323 "View ticket"){.closed}

fixed

[Fix access to online documentation](/ticket/323 "View ticket")

butler

[\#318](/ticket/318 "View ticket"){.closed}

fixed

[Integration of sasmodels documentation with
SasView](/ticket/318 "View ticket")

smk78

ajj

[\#297](/ticket/297 "View ticket"){.closed}

fixed

[Non Model Documentation needs to be ported to
ReST](/ticket/297 "View ticket")

butler

Work Package: SasView Framework Enhancements [(2 matches)]{.numrows} {#work-package-sasview-framework-enhancements-2-matches .report-result}
--------------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#322](/ticket/322 "View ticket")

[Need to streamline requiring new version of
packages](/ticket/322 "View ticket")

butler

[\#218](/ticket/218 "View ticket"){.closed}

fixed

[Finish code reorg including removal of all mention of
sans](/ticket/218 "View ticket")

krzywon

butler

Work Package: SasView GUI Enhancements [(1 match)]{.numrows} {#work-package-sasview-gui-enhancements-1-match .report-result}
------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#348](/ticket/348 "View ticket"){.closed}

fixed

[control order in which fit parameters appear in
gui](/ticket/348 "View ticket")

richardh

richardh

Work Package: SasView GUI Redesign [(1 match)]{.numrows} {#work-package-sasview-gui-redesign-1-match .report-result}
--------------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#353](/ticket/353 "View ticket"){.closed}

fixed

[Add help button to panels](/ticket/353 "View ticket")

butler

Work Package: SasView QA and testing [(4 matches)]{.numrows} {#work-package-sasview-qa-and-testing-4-matches .report-result}
------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2015-02-11..2015-02-21&or&changetime=2015-02-11..2015-02-21&group=workpackage&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#347](/ticket/347 "View ticket"){.closed}

fixed

[lamellarFFHG investigate polydisp
integration](/ticket/347 "View ticket")

richardh

richardh

[\#324](/ticket/324 "View ticket"){.closed}

fixed

[Set logging to capture warnings](/ticket/324 "View ticket")

ajj

[\#307](/ticket/307 "View ticket"){.closed}

fixed

[Edit Pylint preferences](/ticket/307 "View ticket")

butler

[\#302](/ticket/302 "View ticket"){.closed}

fixed

[Replace pisa with xhtml2pdf](/ticket/302 "View ticket")

mathieu

ajj
