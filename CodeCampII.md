SasView Code Camp-II
====================

*(Last edited: 06-Apr-2014)*

\

**Introduction**

Code Camp-II was held at the [​Rutherford Appleton
Laboratory](http://www.stfc.ac.uk/2489.aspx) (RAL), UK, home to
[​ISIS](http://www.isis.stfc.ac.uk/) & the [​Diamond Light
Source](http://www.diamond.ac.uk/) . The Camp ran from the morning of
Monday 31 March until lunchtime on Sunday 6 April 2014 with a
\'meet-and-greet\' over dinner on the evening of Sunday 30 March.

The local arrangements were kindly made by Steve King (ISIS) with
details on the [planning page](CodeCampII_Proposal)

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

Photos from the code camp can be found at:
[​https://flic.kr/s/aHsjWgHg7G](https://flic.kr/s/aHsjWgHg7G)

\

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

\

**Tickets Created and Addressed During the Code Camp**

Milestone: SasView 3.0.0 (13 matches)
-------------------------------------

+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2014-03-30. | ime=2014-03 | =2014-03-30 | 014-03-30.. | e=2014-03-3 |
| .2014-04-07 | -30..2014-0 | ..2014-04-0 | 2014-04-07& | 0..2014-04- |
| &or&changet | 4-07&or&cha | 7&or&change | or&changeti | 07&or&chang |
| ime=2014-03 | ngetime=201 | time=2014-0 | me=2014-03- | etime=2014- |
| -30..2014-0 | 4-03-30..20 | 3-30..2014- | 30..2014-04 | 03-30..2014 |
| 4-07&group= | 14-04-07&gr | 04-07&group | -07&group=m | -04-07&grou |
| milestone&m | oup=milesto | =milestone& | ilestone&ma | p=milestone |
| ax=0&col=id | ne&max=0&co | max=0&col=i | x=0&col=id& | &max=0&col= |
| &col=resolu | l=id&col=re | d&col=resol | col=resolut | id&col=reso |
| tion&col=su | solution&co | ution&col=s | ion&col=sum | lution&col= |
| mmary&col=o | l=summary&c | ummary&col= | mary&col=ow | summary&col |
| wner&col=re | ol=owner&co | owner&col=r | ner&col=rep | =owner&col= |
| porter&orde | l=reporter& | eporter&ord | orter&order | reporter&or |
| r=id "Sort  | order=resol | er=summary  | =owner "Sor | der=reporte |
| by Ticket ( | ution "Sort | "Sort by Su | t by Owner  | r "Sort by  |
| ascending)" |  by Resolut | mmary (asce | (ascending) | Reporter (a |
| )           | ion (ascend | nding)")    | ")          | scending)") |
|             | ing)")      |             |             |             |
+=============+=============+=============+=============+=============+
| [\#244](/ti | fixed       | [Add new    | Heenan      | butler      |
| cket/244 "V |             | core shell  |             |             |
| iew ticket" |             | ellipsoid   |             |             |
| )           |             | model](/tic |             |             |
|             |             | ket/244 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#242](/ti | fixed       | [Add        | Gonzalez    | Gonzales    |
| cket/242 "V |             | rectangular |             |             |
| iew ticket" |             | pizm        |             |             |
| )           |             | models](/ti |             |             |
|             |             | cket/242 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#235](/ti | fixed       | [Remove the | ajj         | smk78       |
| cket/235 "V |             | dataset     |             |             |
| iew ticket" |             | drop down   |             |             |
| )           |             | on single   |             |             |
|             |             | fit         |             |             |
|             |             | pages](/tic |             |             |
|             |             | ket/235 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#233](/ti | fixed       | [Fits saved | krzywon     | krzywon     |
| cket/233 "V |             | in Cansas   |             |             |
| iew ticket" |             | format do   |             |             |
| )           |             | not fit the |             |             |
|             |             | cansas      |             |             |
|             |             | format so   |             |             |
|             |             | they cannot |             |             |
|             |             | be          |             |             |
|             |             | reloaded](/ |             |             |
|             |             | ticket/233  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#232](/ti | fixed       | [Should be  |             | ajj         |
| cket/232 "V |             | able to     |             |             |
| iew ticket" |             | copy        |             |             |
| )           |             | parameters  |             |             |
|             |             | in a way    |             |             |
|             |             | that is     |             |             |
|             |             | pasteable   |             |             |
|             |             | to excel    |             |             |
|             |             | etc](/ticke |             |             |
|             |             | t/232 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#229](/ti | fixed       | [change     | butler      | butler      |
| cket/229 "V |             | title of    |             |             |
| iew ticket" |             | simultaneou |             |             |
| )           |             | s           |             |             |
|             |             | fit](/ticke |             |             |
|             |             | t/229 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#228](/ti | fixed       | [Get build  |             | ajj         |
| cket/228 "V |             | working on  |             |             |
| iew ticket" |             | Mavericks   |             |             |
| )           |             | (OS X       |             |             |
|             |             | 10.9)](/tic |             |             |
|             |             | ket/228 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#225](/ti | fixed       | [Provide    | smk78       | smk78       |
| cket/225 "V |             | FAQ on      |             |             |
| iew ticket" |             | website](/t |             |             |
| )           |             | icket/225 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#213](/ti | fixed       | [Determine  | ajj         | ajj         |
| cket/213 "V |             | which       |             |             |
| iew ticket" |             | versions of |             |             |
| )           |             | packages    |             |             |
|             |             | are being   |             |             |
|             |             | used vs     |             |             |
|             |             | nominal     |             |             |
|             |             | requirement |             |             |
|             |             | s](/ticket/ |             |             |
|             |             | 213 "View t |             |             |
|             |             | icket")     |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#212](/ti | fixed       | [Clicking   | mathieu     | mathieu     |
| cket/212 "V |             | close       |             |             |
| iew ticket" |             | button on   |             |             |
| )           |             | main window |             |             |
|             |             | raises      |             |             |
|             |             | exception]( |             |             |
|             |             | /ticket/212 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#210](/ti | fixed       | [Problem    | krzywon     | butler      |
| cket/210 "V |             | with Box    |             |             |
| iew ticket" |             | Averaging   |             |             |
| )           |             | in          |             |             |
|             |             | Qx](/ticket |             |             |
|             |             | /210 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#204](/ti | fixed       | [SasView no | King        | smk78       |
| cket/204 "V |             | longer      |             |             |
| iew ticket" |             | writing     |             |             |
| )           |             | CanSAS XML  |             |             |
|             |             | files       |             |             |
|             |             | compliant   |             |             |
|             |             | with the    |             |             |
|             |             | schema](/ti |             |             |
|             |             | cket/204 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#199](/ti | fixed       | [Documentat | ajj         | ajj         |
| cket/199 "V |             | ion         |             |             |
| iew ticket" |             | for         |             |             |
| )           |             | Pringles    |             |             |
|             |             | model](/tic |             |             |
|             |             | ket/199 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView 3.1 |             |             |             |             |
| .0 (9 match |             |             |             |             |
| es)         |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ---         |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2014-03-30. | ime=2014-03 | =2014-03-30 | 014-03-30.. | e=2014-03-3 |
| .2014-04-07 | -30..2014-0 | ..2014-04-0 | 2014-04-07& | 0..2014-04- |
| &or&changet | 4-07&or&cha | 7&or&change | or&changeti | 07&or&chang |
| ime=2014-03 | ngetime=201 | time=2014-0 | me=2014-03- | etime=2014- |
| -30..2014-0 | 4-03-30..20 | 3-30..2014- | 30..2014-04 | 03-30..2014 |
| 4-07&group= | 14-04-07&gr | 04-07&group | -07&group=m | -04-07&grou |
| milestone&m | oup=milesto | =milestone& | ilestone&ma | p=milestone |
| ax=0&col=id | ne&max=0&co | max=0&col=i | x=0&col=id& | &max=0&col= |
| &col=resolu | l=id&col=re | d&col=resol | col=resolut | id&col=reso |
| tion&col=su | solution&co | ution&col=s | ion&col=sum | lution&col= |
| mmary&col=o | l=summary&c | ummary&col= | mary&col=ow | summary&col |
| wner&col=re | ol=owner&co | owner&col=r | ner&col=rep | =owner&col= |
| porter&orde | l=reporter& | eporter&ord | orter&order | reporter&or |
| r=id "Sort  | order=resol | er=summary  | =owner "Sor | der=reporte |
| by Ticket ( | ution "Sort | "Sort by Su | t by Owner  | r "Sort by  |
| ascending)" |  by Resolut | mmary (asce | (ascending) | Reporter (a |
| )           | ion (ascend | nding)")    | ")          | scending)") |
|             | ing)")      |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#241](/ti | wontfix     | [Simultaneo | ajj         | ajj         |
| cket/241 "V |             | us          |             |             |
| iew ticket" |             | Fit panel   |             |             |
| )           |             | \"easy      |             |             |
|             |             | setup\"     |             |             |
|             |             | visually    |             |             |
|             |             | broken with |             |             |
|             |             | wx          |             |             |
|             |             | 3.0](/ticke |             |             |
|             |             | t/241 "View |             |             |
|             |             |  ticket")   |             |             |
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
| [\#226](/ti | fixed       | [Provide    | butler      | smk78       |
| cket/226 "V |             | description |             |             |
| iew ticket" |             | of NIST 2D  |             |             |
| )           |             | formats     |             |             |
|             |             | read by     |             |             |
|             |             | SasView](/t |             |             |
|             |             | icket/226 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#221](/ti | fixed       | [Restructur | King/Parker | butler      |
| cket/221 "V |             | e           |             |             |
| iew ticket" |             | documentati |             |             |
| )           |             | on          |             |             |
|             |             | infrastruct |             |             |
|             |             | ure         |             |             |
|             |             | -           |             |             |
|             |             | implement]( |             |             |
|             |             | /ticket/221 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#220](/ti | fixed       | [Restructur | Parker/Jack | butler      |
| cket/220 "V |             | e           | son/King/Bu |             |
| iew ticket" |             | documentati | tler        |             |
| )           |             | on          |             |             |
|             |             | infrastruct |             |             |
|             |             | ure         |             |             |
|             |             | - agree     |             |             |
|             |             | technology/ |             |             |
|             |             | plan](/tick |             |             |
|             |             | et/220 "Vie |             |             |
|             |             | w ticket")  |             |             |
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
| [\#216](/ti | fixed       | [Update     | mathieu     | butler      |
| cket/216 "V |             | trunk to wx |             |             |
| iew ticket" |             | 3.0](/ticke |             |             |
| )           |             | t/216 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#215](/ti | fixed       | [winFuncs   |             | butler      |
| cket/215 "V |             | problem](/t |             |             |
| iew ticket" |             | icket/215 " |             |             |
| )           |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#214](/ti | fixed       | [Integrate  | kienzle     | butler      |
| cket/214 "V |             | BUMPS as    |             |             |
| iew ticket" |             | new         |             |             |
| )           |             | optimizatio |             |             |
|             |             | n           |             |             |
|             |             | engine](/ti |             |             |
|             |             | cket/214 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView 4.0 |             |             |             |             |
| .0 (1 match |             |             |             |             |
| )           |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| -           |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2014-03-30. | ime=2014-03 | =2014-03-30 | 014-03-30.. | e=2014-03-3 |
| .2014-04-07 | -30..2014-0 | ..2014-04-0 | 2014-04-07& | 0..2014-04- |
| &or&changet | 4-07&or&cha | 7&or&change | or&changeti | 07&or&chang |
| ime=2014-03 | ngetime=201 | time=2014-0 | me=2014-03- | etime=2014- |
| -30..2014-0 | 4-03-30..20 | 3-30..2014- | 30..2014-04 | 03-30..2014 |
| 4-07&group= | 14-04-07&gr | 04-07&group | -07&group=m | -04-07&grou |
| milestone&m | oup=milesto | =milestone& | ilestone&ma | p=milestone |
| ax=0&col=id | ne&max=0&co | max=0&col=i | x=0&col=id& | &max=0&col= |
| &col=resolu | l=id&col=re | d&col=resol | col=resolut | id&col=reso |
| tion&col=su | solution&co | ution&col=s | ion&col=sum | lution&col= |
| mmary&col=o | l=summary&c | ummary&col= | mary&col=ow | summary&col |
| wner&col=re | ol=owner&co | owner&col=r | ner&col=rep | =owner&col= |
| porter&orde | l=reporter& | eporter&ord | orter&order | reporter&or |
| r=id "Sort  | order=resol | er=summary  | =owner "Sor | der=reporte |
| by Ticket ( | ution "Sort | "Sort by Su | t by Owner  | r "Sort by  |
| ascending)" |  by Resolut | mmary (asce | (ascending) | Reporter (a |
| )           | ion (ascend | nding)")    | ")          | scending)") |
|             | ing)")      |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#237](/ti | fixed       | [provide    | krzywon     | Tobias      |
| cket/237 "V |             | reader for  |             | Richter     |
| iew ticket" |             | canSAS 2d   |             |             |
| )           |             | (hdf5)      |             |             |
|             |             | format](/ti |             |             |
|             |             | cket/237 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView 4.1 |             |             |             |             |
| .0 (1 match |             |             |             |             |
| )           |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| -           |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2014-03-30. | ime=2014-03 | =2014-03-30 | 014-03-30.. | e=2014-03-3 |
| .2014-04-07 | -30..2014-0 | ..2014-04-0 | 2014-04-07& | 0..2014-04- |
| &or&changet | 4-07&or&cha | 7&or&change | or&changeti | 07&or&chang |
| ime=2014-03 | ngetime=201 | time=2014-0 | me=2014-03- | etime=2014- |
| -30..2014-0 | 4-03-30..20 | 3-30..2014- | 30..2014-04 | 03-30..2014 |
| 4-07&group= | 14-04-07&gr | 04-07&group | -07&group=m | -04-07&grou |
| milestone&m | oup=milesto | =milestone& | ilestone&ma | p=milestone |
| ax=0&col=id | ne&max=0&co | max=0&col=i | x=0&col=id& | &max=0&col= |
| &col=resolu | l=id&col=re | d&col=resol | col=resolut | id&col=reso |
| tion&col=su | solution&co | ution&col=s | ion&col=sum | lution&col= |
| mmary&col=o | l=summary&c | ummary&col= | mary&col=ow | summary&col |
| wner&col=re | ol=owner&co | owner&col=r | ner&col=rep | =owner&col= |
| porter&orde | l=reporter& | eporter&ord | orter&order | reporter&or |
| r=id "Sort  | order=resol | er=summary  | =owner "Sor | der=reporte |
| by Ticket ( | ution "Sort | "Sort by Su | t by Owner  | r "Sort by  |
| ascending)" |  by Resolut | mmary (asce | (ascending) | Reporter (a |
| )           | ion (ascend | nding)")    | ")          | scending)") |
|             | ing)")      |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#240](/ti | fixed       | [Fix        | ajj         | butler      |
| cket/240 "V |             | License.txt |             |             |
| iew ticket" |             | ](/ticket/2 |             |             |
| )           |             | 40 "View ti |             |             |
|             |             | cket")      |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView 5.0 |             |             |             |             |
| .0 (1 match |             |             |             |             |
| )           |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| -           |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2014-03-30. | ime=2014-03 | =2014-03-30 | 014-03-30.. | e=2014-03-3 |
| .2014-04-07 | -30..2014-0 | ..2014-04-0 | 2014-04-07& | 0..2014-04- |
| &or&changet | 4-07&or&cha | 7&or&change | or&changeti | 07&or&chang |
| ime=2014-03 | ngetime=201 | time=2014-0 | me=2014-03- | etime=2014- |
| -30..2014-0 | 4-03-30..20 | 3-30..2014- | 30..2014-04 | 03-30..2014 |
| 4-07&group= | 14-04-07&gr | 04-07&group | -07&group=m | -04-07&grou |
| milestone&m | oup=milesto | =milestone& | ilestone&ma | p=milestone |
| ax=0&col=id | ne&max=0&co | max=0&col=i | x=0&col=id& | &max=0&col= |
| &col=resolu | l=id&col=re | d&col=resol | col=resolut | id&col=reso |
| tion&col=su | solution&co | ution&col=s | ion&col=sum | lution&col= |
| mmary&col=o | l=summary&c | ummary&col= | mary&col=ow | summary&col |
| wner&col=re | ol=owner&co | owner&col=r | ner&col=rep | =owner&col= |
| porter&orde | l=reporter& | eporter&ord | orter&order | reporter&or |
| r=id "Sort  | order=resol | er=summary  | =owner "Sor | der=reporte |
| by Ticket ( | ution "Sort | "Sort by Su | t by Owner  | r "Sort by  |
| ascending)" |  by Resolut | mmary (asce | (ascending) | Reporter (a |
| )           | ion (ascend | nding)")    | ")          | scending)") |
|             | ing)")      |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#238](/ti |             | [Data       |             | pkienzle    |
| cket/238 "V |             | objects     |             |             |
| iew ticket" |             | should be   |             |             |
| )           |             | independent |             |             |
|             |             | of          |             |             |
|             |             | gui](/ticke |             |             |
|             |             | t/238 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| Admin Tasks |             |             |             |             |
|  (10 matche |             |             |             |             |
| s)          |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| --          |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2014-03-30. | ime=2014-03 | =2014-03-30 | 014-03-30.. | e=2014-03-3 |
| .2014-04-07 | -30..2014-0 | ..2014-04-0 | 2014-04-07& | 0..2014-04- |
| &or&changet | 4-07&or&cha | 7&or&change | or&changeti | 07&or&chang |
| ime=2014-03 | ngetime=201 | time=2014-0 | me=2014-03- | etime=2014- |
| -30..2014-0 | 4-03-30..20 | 3-30..2014- | 30..2014-04 | 03-30..2014 |
| 4-07&group= | 14-04-07&gr | 04-07&group | -07&group=m | -04-07&grou |
| milestone&m | oup=milesto | =milestone& | ilestone&ma | p=milestone |
| ax=0&col=id | ne&max=0&co | max=0&col=i | x=0&col=id& | &max=0&col= |
| &col=resolu | l=id&col=re | d&col=resol | col=resolut | id&col=reso |
| tion&col=su | solution&co | ution&col=s | ion&col=sum | lution&col= |
| mmary&col=o | l=summary&c | ummary&col= | mary&col=ow | summary&col |
| wner&col=re | ol=owner&co | owner&col=r | ner&col=rep | =owner&col= |
| porter&orde | l=reporter& | eporter&ord | orter&order | reporter&or |
| r=id "Sort  | order=resol | er=summary  | =owner "Sor | der=reporte |
| by Ticket ( | ution "Sort | "Sort by Su | t by Owner  | r "Sort by  |
| ascending)" |  by Resolut | mmary (asce | (ascending) | Reporter (a |
| )           | ion (ascend | nding)")    | ")          | scending)") |
|             | ing)")      |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#239](/ti |             | [Need to    | butler      | butler      |
| cket/239 "V |             | verify UTK  |             |             |
| iew ticket" |             | vs. Caltech |             |             |
| )           |             | License     |             |             |
|             |             | ownership]( |             |             |
|             |             | /ticket/239 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#227](/ti | fixed       | [Need       | butler      | butler      |
| cket/227 "V |             | onboarding  |             |             |
| iew ticket" |             | list](/tick |             |             |
| )           |             | et/227 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#224](/ti | fixed       | [Build      | Tobias      | butler      |
| cket/224 "V |             | System      | Richter     |             |
| iew ticket" |             | consistency |             |             |
| )           |             | and         |             |             |
|             |             | robustness  |             |             |
|             |             | - scripts   |             |             |
|             |             | in          |             |             |
|             |             | repo](/tick |             |             |
|             |             | et/224 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#223](/ti | obsolete    | [Build      | Jackson/Krz | butler      |
| cket/223 "V |             | System      | ywon/Doucet |             |
| iew ticket" |             | consistency | /Torben     |             |
| )           |             | and         |             |             |
|             |             | robustness  |             |             |
|             |             | -           |             |             |
|             |             | packages](/ |             |             |
|             |             | ticket/223  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#222](/ti | fixed       | [Build      | Jackson     | butler      |
| cket/222 "V |             | System      |             |             |
| iew ticket" |             | consistency |             |             |
| )           |             | and         |             |             |
|             |             | robustness- |             |             |
|             |             | wiki        |             |             |
|             |             | pages](/tic |             |             |
|             |             | ket/222 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#219](/ti | obsolete    | [easy       | Parker      | butler      |
| cket/219 "V |             | developer   |             |             |
| iew ticket" |             | setup](/tic |             |             |
| )           |             | ket/219 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#217](/ti | invalid     | [Verify     | gonzales/bu | butler      |
| cket/217 "V |             | Correctness | tler/ajj/he |             |
| iew ticket" |             | of Shulz    | enan        |             |
| )           |             | Zimm        |             |             |
|             |             | Distributio |             |             |
|             |             | n](/ticket/ |             |             |
|             |             | 217 "View t |             |             |
|             |             | icket")     |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#211](/ti |             | [Reorganize | butler      | butler      |
| cket/211 "V |             | users on    |             |             |
| iew ticket" |             | danse.chem. |             |             |
| )           |             | utk.edu](/t |             |             |
|             |             | icket/211 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#201](/ti | fixed       | [Mac build  | Peter       | ajj         |
| cket/201 "V |             | failures](/ | Parker      |             |
| iew ticket" |             | ticket/201  |             |             |
| )           |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#200](/ti | fixed       | [License    | butler      | ajj         |
| cket/200 "V |             | Survey](/ti |             |             |
| iew ticket" |             | cket/200 "V |             |             |
| )           |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView 5.1 |             |             |             |             |
| .0 (1 match |             |             |             |             |
| )           |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| -           |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2014-03-30. | ime=2014-03 | =2014-03-30 | 014-03-30.. | e=2014-03-3 |
| .2014-04-07 | -30..2014-0 | ..2014-04-0 | 2014-04-07& | 0..2014-04- |
| &or&changet | 4-07&or&cha | 7&or&change | or&changeti | 07&or&chang |
| ime=2014-03 | ngetime=201 | time=2014-0 | me=2014-03- | etime=2014- |
| -30..2014-0 | 4-03-30..20 | 3-30..2014- | 30..2014-04 | 03-30..2014 |
| 4-07&group= | 14-04-07&gr | 04-07&group | -07&group=m | -04-07&grou |
| milestone&m | oup=milesto | =milestone& | ilestone&ma | p=milestone |
| ax=0&col=id | ne&max=0&co | max=0&col=i | x=0&col=id& | &max=0&col= |
| &col=resolu | l=id&col=re | d&col=resol | col=resolut | id&col=reso |
| tion&col=su | solution&co | ution&col=s | ion&col=sum | lution&col= |
| mmary&col=o | l=summary&c | ummary&col= | mary&col=ow | summary&col |
| wner&col=re | ol=owner&co | owner&col=r | ner&col=rep | =owner&col= |
| porter&orde | l=reporter& | eporter&ord | orter&order | reporter&or |
| r=id "Sort  | order=resol | er=summary  | =owner "Sor | der=reporte |
| by Ticket ( | ution "Sort | "Sort by Su | t by Owner  | r "Sort by  |
| ascending)" |  by Resolut | mmary (asce | (ascending) | Reporter (a |
| )           | ion (ascend | nding)")    | ")          | scending)") |
|             | ing)")      |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#231](/ti |             | [Option to  |             | ajj         |
| cket/231 "V |             | send data   |             |             |
| iew ticket" |             | to fit      |             |             |
| )           |             | panel       |             |             |
|             |             | cloned from |             |             |
|             |             | existing    |             |             |
|             |             | one](/ticke |             |             |
|             |             | t/231 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView Nex |             |             |             |             |
| t Release + |             |             |             |             |
| 1 (3 matche |             |             |             |             |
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
| query?time= | org/query?t | /query?time | uery?time=2 | g/query?tim |
| 2014-03-30. | ime=2014-03 | =2014-03-30 | 014-03-30.. | e=2014-03-3 |
| .2014-04-07 | -30..2014-0 | ..2014-04-0 | 2014-04-07& | 0..2014-04- |
| &or&changet | 4-07&or&cha | 7&or&change | or&changeti | 07&or&chang |
| ime=2014-03 | ngetime=201 | time=2014-0 | me=2014-03- | etime=2014- |
| -30..2014-0 | 4-03-30..20 | 3-30..2014- | 30..2014-04 | 03-30..2014 |
| 4-07&group= | 14-04-07&gr | 04-07&group | -07&group=m | -04-07&grou |
| milestone&m | oup=milesto | =milestone& | ilestone&ma | p=milestone |
| ax=0&col=id | ne&max=0&co | max=0&col=i | x=0&col=id& | &max=0&col= |
| &col=resolu | l=id&col=re | d&col=resol | col=resolut | id&col=reso |
| tion&col=su | solution&co | ution&col=s | ion&col=sum | lution&col= |
| mmary&col=o | l=summary&c | ummary&col= | mary&col=ow | summary&col |
| wner&col=re | ol=owner&co | owner&col=r | ner&col=rep | =owner&col= |
| porter&orde | l=reporter& | eporter&ord | orter&order | reporter&or |
| r=id "Sort  | order=resol | er=summary  | =owner "Sor | der=reporte |
| by Ticket ( | ution "Sort | "Sort by Su | t by Owner  | r "Sort by  |
| ascending)" |  by Resolut | mmary (asce | (ascending) | Reporter (a |
| )           | ion (ascend | nding)")    | ")          | scending)") |
|             | ing)")      |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#243](/ti |             | [Add        | Gonzalez    | butler      |
| cket/243 "V |             | Pegylated   |             |             |
| iew ticket" |             | Vesicle     |             |             |
| )           |             | Model](/tic |             |             |
|             |             | ket/243 "Vi |             |             |
|             |             | ew ticket") |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#236](/ti | invalid     | [Add Method | krzywon     | krzywon     |
| cket/236 "V |             | to Save and |             |             |
| iew ticket" |             | Load        |             |             |
| )           |             | Fitting     |             |             |
|             |             | Parameters  |             |             |
|             |             | When        |             |             |
|             |             | Saving/Load |             |             |
|             |             | ing         |             |             |
|             |             | Fits](/tick |             |             |
|             |             | et/236 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#230](/ti | fixed       | [Default    |             | ajj         |
| cket/230 "V |             | \"load      |             |             |
| iew ticket" |             | data\"      |             |             |
| )           |             | directory   |             |             |
|             |             | to the last |             |             |
|             |             | one         |             |             |
|             |             | used](/tick |             |             |
|             |             | et/230 "Vie |             |             |
|             |             | w ticket")  |             |             |
+-------------+-------------+-------------+-------------+-------------+
