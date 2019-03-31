SasView Code Camp-II {#SasViewCodeCamp-II}
====================

*(Last edited: 06-Apr-2014)*

\

**Introduction**

Code Camp-II was held at the [[ ​ ]{.icon} Rutherford Appleton
Laboratory](http://www.stfc.ac.uk/2489.aspx){.ext-link} (RAL), UK, home
to [[ ​ ]{.icon} ISIS](http://www.isis.stfc.ac.uk/){.ext-link} & the [[
​ ]{.icon} Diamond Light Source](http://www.diamond.ac.uk/){.ext-link} .
The Camp ran from the morning of Monday 31 March until lunchtime on
Sunday 6 April 2014 with a \'meet-and-greet\' over dinner on the evening
of Sunday 30 March.

The local arrangements were kindly made by Steve King (ISIS) with
details on the [planning page](CodeCampII_Proposal){.wiki}

\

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

\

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

\

**Photos**

Photos from the code camp can be found at: [[ ​ ]{.icon}
https://flic.kr/s/aHsjWgHg7G](https://flic.kr/s/aHsjWgHg7G){.ext-link}

\

**Progress/Outcomes**

There were over 100 commits to the SasView code repository, and over 50
tickets were addressed, created or updated during the week.

A survey of which versions of packages were being used was made (ticket
[\#213](http://trac.sasview.org/ticket/213 "task: Determine which versions of packages are being used vs nominal ... (closed: fixed)"){.closed
.ticket} ) and a table of results is available [in
pdf](http://trac.sasview.org/raw-attachment/ticket/213/sasview-dependencies-survey.pdf "Attachment 'sasview-dependencies-survey.pdf' in Ticket #213"){.attachment}
. Excellent progress was made on migrating to wx 3.0 (ticket
[\#216](http://trac.sasview.org/ticket/216 "enhancement: Update trunk to wx 3.0 (closed: fixed)"){.closed
.ticket} ) but was deemed too large a change to risk on a relase
anticipated by the end of the month and so will be actually implemented
once the release is made. Likewise, the change to the repository
structure to remove the last vestiges of the name \*sans\* and make the
code layout in the development environment more closely match that in
the deployed environement (ticket
[\#218](http://trac.sasview.org/ticket/218 "defect: Finish code reorg including removal of all mention of sans (closed: fixed)"){.closed
.ticket} ) was ready to push but deemed to risky so close to a release.
It too will be done after this release. Finally the project to replace
the optimizer (ticket
[\#214](http://trac.sasview.org/ticket/214 "enhancement: Integrate BUMPS as new optimization engine (closed: fixed)"){.closed
.ticket} ) is mostly complete but again is viewed as too risky to deploy
for this release.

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

\

**Tickets Created and Addressed During the Code Camp**

::: {xmlns="http://www.w3.org/1999/xhtml"}
Milestone: SasView 3.0.0 [ (13 matches) ]{.numrows} {#milestone-sasview-3.0.0-13-matches .report-result}
---------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")
:::

[Resolution](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#244](/ticket/244 "View ticket"){.closed}

fixed

[Add new core shell ellipsoid model](/ticket/244 "View ticket")

Heenan

butler

[\#242](/ticket/242 "View ticket"){.closed}

fixed

[Add rectangular pizm models](/ticket/242 "View ticket")

Gonzalez

Gonzales

[\#235](/ticket/235 "View ticket"){.closed}

fixed

[Remove the dataset drop down on single fit
pages](/ticket/235 "View ticket")

ajj

smk78

[\#233](/ticket/233 "View ticket"){.closed}

fixed

[Fits saved in Cansas format do not fit the cansas format so they cannot
be reloaded](/ticket/233 "View ticket")

krzywon

krzywon

[\#232](/ticket/232 "View ticket"){.closed}

fixed

[Should be able to copy parameters in a way that is pasteable to excel
etc](/ticket/232 "View ticket")

ajj

[\#229](/ticket/229 "View ticket"){.closed}

fixed

[change title of simultaneous fit](/ticket/229 "View ticket")

butler

butler

[\#228](/ticket/228 "View ticket"){.closed}

fixed

[Get build working on Mavericks (OS X 10.9)](/ticket/228 "View ticket")

ajj

[\#225](/ticket/225 "View ticket"){.closed}

fixed

[Provide FAQ on website](/ticket/225 "View ticket")

smk78

smk78

[\#213](/ticket/213 "View ticket"){.closed}

fixed

[Determine which versions of packages are being used vs nominal
requirements](/ticket/213 "View ticket")

ajj

ajj

[\#212](/ticket/212 "View ticket"){.closed}

fixed

[Clicking close button on main window raises
exception](/ticket/212 "View ticket")

mathieu

mathieu

[\#210](/ticket/210 "View ticket"){.closed}

fixed

[Problem with Box Averaging in Qx](/ticket/210 "View ticket")

krzywon

butler

[\#204](/ticket/204 "View ticket"){.closed}

fixed

[SasView no longer writing CanSAS XML files compliant with the
schema](/ticket/204 "View ticket")

King

smk78

[\#199](/ticket/199 "View ticket"){.closed}

fixed

[Documentation for Pringles model](/ticket/199 "View ticket")

ajj

ajj

Milestone: SasView 3.1.0 [ (9 matches) ]{.numrows} {#milestone-sasview-3.1.0-9-matches .report-result}
--------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#241](/ticket/241 "View ticket"){.closed}

wontfix

[Simultaneous Fit panel \"easy setup\" visually broken with wx
3.0](/ticket/241 "View ticket")

ajj

ajj

[\#234](/ticket/234 "View ticket"){.closed}

fixed

[Add warning about using the dataset drop down on Batch
page](/ticket/234 "View ticket")

smk78

[\#226](/ticket/226 "View ticket"){.closed}

fixed

[Provide description of NIST 2D formats read by
SasView](/ticket/226 "View ticket")

butler

smk78

[\#221](/ticket/221 "View ticket"){.closed}

fixed

[Restructure documentation infrastructure -
implement](/ticket/221 "View ticket")

King/Parker

butler

[\#220](/ticket/220 "View ticket"){.closed}

fixed

[Restructure documentation infrastructure - agree
technology/plan](/ticket/220 "View ticket")

Parker/Jackson/King/Butler

butler

[\#218](/ticket/218 "View ticket"){.closed}

fixed

[Finish code reorg including removal of all mention of
sans](/ticket/218 "View ticket")

krzywon

butler

[\#216](/ticket/216 "View ticket"){.closed}

fixed

[Update trunk to wx 3.0](/ticket/216 "View ticket")

mathieu

butler

[\#215](/ticket/215 "View ticket"){.closed}

fixed

[winFuncs problem](/ticket/215 "View ticket")

butler

[\#214](/ticket/214 "View ticket"){.closed}

fixed

[Integrate BUMPS as new optimization engine](/ticket/214 "View ticket")

kienzle

butler

Milestone: SasView 4.0.0 [ (1 match) ]{.numrows} {#milestone-sasview-4.0.0-1-match .report-result}
------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#237](/ticket/237 "View ticket"){.closed}

fixed

[provide reader for canSAS 2d (hdf5) format](/ticket/237 "View ticket")

krzywon

Tobias Richter

Milestone: SasView 4.1.0 [ (1 match) ]{.numrows} {#milestone-sasview-4.1.0-1-match .report-result}
------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#240](/ticket/240 "View ticket"){.closed}

fixed

[Fix License.txt](/ticket/240 "View ticket")

ajj

butler

Milestone: SasView 5.0.0 [ (1 match) ]{.numrows} {#milestone-sasview-5.0.0-1-match .report-result}
------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#238](/ticket/238 "View ticket")

[Data objects should be independent of gui](/ticket/238 "View ticket")

pkienzle

Milestone: Admin Tasks [ (10 matches) ]{.numrows} {#milestone-admin-tasks-10-matches .report-result}
-------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#239](/ticket/239 "View ticket")

[Need to verify UTK vs. Caltech License
ownership](/ticket/239 "View ticket")

butler

butler

[\#227](/ticket/227 "View ticket"){.closed}

fixed

[Need onboarding list](/ticket/227 "View ticket")

butler

butler

[\#224](/ticket/224 "View ticket"){.closed}

fixed

[Build System consistency and robustness - scripts in
repo](/ticket/224 "View ticket")

Tobias Richter

butler

[\#223](/ticket/223 "View ticket"){.closed}

obsolete

[Build System consistency and robustness -
packages](/ticket/223 "View ticket")

Jackson/Krzywon/Doucet/Torben

butler

[\#222](/ticket/222 "View ticket"){.closed}

fixed

[Build System consistency and robustness- wiki
pages](/ticket/222 "View ticket")

Jackson

butler

[\#219](/ticket/219 "View ticket"){.closed}

obsolete

[easy developer setup](/ticket/219 "View ticket")

Parker

butler

[\#217](/ticket/217 "View ticket"){.closed}

invalid

[Verify Correctness of Shulz Zimm
Distribution](/ticket/217 "View ticket")

gonzales/butler/ajj/heenan

butler

[\#211](/ticket/211 "View ticket")

[Reorganize users on danse.chem.utk.edu](/ticket/211 "View ticket")

butler

butler

[\#201](/ticket/201 "View ticket"){.closed}

fixed

[Mac build failures](/ticket/201 "View ticket")

Peter Parker

ajj

[\#200](/ticket/200 "View ticket"){.closed}

fixed

[License Survey](/ticket/200 "View ticket")

butler

ajj

Milestone: SasView 5.1.0 [ (1 match) ]{.numrows} {#milestone-sasview-5.1.0-1-match .report-result}
------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#231](/ticket/231 "View ticket")

[Option to send data to fit panel cloned from existing
one](/ticket/231 "View ticket")

ajj

Milestone: SasView Next Release +1 [ (3 matches) ]{.numrows} {#milestone-sasview-next-release-1-3-matches .report-result}
------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?time=2014-03-30..2014-04-07&or&changetime=2014-03-30..2014-04-07&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#243](/ticket/243 "View ticket")

[Add Pegylated Vesicle Model](/ticket/243 "View ticket")

Gonzalez

butler

[\#236](/ticket/236 "View ticket"){.closed}

invalid

[Add Method to Save and Load Fitting Parameters When Saving/Loading
Fits](/ticket/236 "View ticket")

krzywon

krzywon

[\#230](/ticket/230 "View ticket"){.closed}

fixed

[Default \"load data\" directory to the last one
used](/ticket/230 "View ticket")

ajj
