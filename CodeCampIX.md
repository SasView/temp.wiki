Code Camp IX
============

The ninth SasView Code Camp was be held in Grenoble, France starting
March 25th 2019.

Planning details are on the [Planning Page](CodeCampIX_Planning)

Photos
------

All the photos from the code camp can be found on Flickr here: [​SasView
Code Camp
IX](https://www.flickr.com/photos/andrewjjackson/albums/72157707782093654)

Workgroups/Work topics
----------------------

The following is a list of proposed areas pulled from current tickets,
work packages, and recent discussions and feedback on major areas of
interest. Should you have requests please let the management team know!
These can serve as a starting point for organizing the workflow at Code
Camp but the participants ultimately will decide what they can/desire to
contribute. In that vein, here there is a list of suggestions and you
should look at the work and decide where your talents are best employed
if you don\'t already have a specific project you came to work on.

  ----------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Topic Owner Participants Relevant Tickets etc   Sasview 5.0 Package (check and close tickets, fix bugs, etc) Piotr Rozyczko Piotr, Miguel, Washington, Breßler, Heenan, Ford [5.0 Ticket](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&milestone=SasView+5.0.0&col=id&group=milestone&col=summary&col=status&col=type&col=priority&col=owner&order=priority)   Models Package (new, check, fix, docs etc) Paul Butler Paul, Miguel, Honecker, Dresen, Liu, Li, Cheng, Ford [Model Tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=SasModels+New+Model&workpackage=SasModels+Model+Issues&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=milestone)   Beta Approximation Package Richard Heenan Liu, Heenan, Ford [Beta Approximation Project Tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=Beta+Approximation+Project&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=milestone)   Tutorials & Documentation Package Steve King Steve, Paul B. [Documentation Tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=SasView+Documentation&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=milestone)   McSAS integration package Ingo Breßler Breßler, (Pauw) [McSAS tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=McSAS+Integration+Project&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=milestone)   SasView Publication Database Package Jeff Krzywon Krzywon(remotely) [\#483](http://trac.sasview.org/ticket/483 "task: Create web page / section with list of publications using SasView. (assigned)")   Magnetic Scattering/pol beam Package Honecker, Dresen, (Maranville) [Magnetic SANS](CodeCampIX_MagenticSANS)   SysAdmin Package (FIX mail archive, move to new DANSE machine, fix twitter and slack feeds, Trac→GitHub migration, etc) Andrew Jackson Jackson, Wojciech, Snow [Support Infrastructure Tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=Support+Infrastructure&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=priority)   Bug Fixing SPRINT? EVERYONE? [Bug Tickets](http://trac.sasview.org/query?status=accepted&status=assigned&status=new&status=reopened&workpackage=SasView+Bug+Fixing&group=workpackage&col=id&col=summary&col=status&col=type&col=priority&col=milestone&col=owner&report=12&order=priority)
  ----------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Work Done
---------

**Tickets Created and Addressed During the Code Camp**

Milestone: SasView 5.0.0 (5 matches)
------------------------------------

+-----------------------------------------------------------------------+
| [Ticket](http://trac.sasview.org/query?time=2019-03-23..2019-04-01&or |
| &changetime=2019-03-23..2019-04-01&group=milestone&max=0&col=id&col=r |
| esolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket |
|  (ascending)")                                                        |
| [Resolution](http://trac.sasview.org/query?time=2019-03-23..2019-04-0 |
| 1&or&changetime=2019-03-23..2019-04-01&group=milestone&max=0&col=id&c |
| ol=resolution&col=summary&col=owner&col=reporter&order=resolution "So |
| rt by Resolution (ascending)")                                        |
| [Summary](http://trac.sasview.org/query?time=2019-03-23..2019-04-01&o |
| r&changetime=2019-03-23..2019-04-01&group=milestone&max=0&col=id&col= |
| resolution&col=summary&col=owner&col=reporter&order=summary "Sort by  |
| Summary (ascending)")                                                 |
| [Owner](http://trac.sasview.org/query?time=2019-03-23..2019-04-01&or& |
| changetime=2019-03-23..2019-04-01&group=milestone&max=0&col=id&col=re |
| solution&col=summary&col=owner&col=reporter&order=owner "Sort by Owne |
| r (ascending)")                                                       |
| [Reporter](http://trac.sasview.org/query?time=2019-03-23..2019-04-01& |
| or&changetime=2019-03-23..2019-04-01&group=milestone&max=0&col=id&col |
| =resolution&col=summary&col=owner&col=reporter&order=reporter "Sort b |
| y Reporter (ascending)")                                              |
+=======================================================================+
| [\#1259](/ticket/1259 "View ticket") [Prefactor calculation when      |
| there are both P(Q) and S(Q)](/ticket/1259 "View ticket") yunliu      |
| yunliu                                                                |
+-----------------------------------------------------------------------+
| Milestone: SasView 4.2.2 (2 matches)                                  |
| ------------------------------------                                  |
+-----------------------------------------------------------------------+
| [\#1261](/ticket/1261 "View ticket") duplicate [Default parameters    |
| for RPA model are generating an invalid example                       |
| plot](/ticket/1261 "View ticket") smk78                               |
+-----------------------------------------------------------------------+
| Milestone: Admin Tasks (8 matches)                                    |
| ----------------------------------                                    |
+-----------------------------------------------------------------------+
| [\#1262](/ticket/1262 "View ticket") fixed [Recreate missing mailing  |
| list archives from personal mailbox](/ticket/1262 "View ticket") ajj  |
| ajj                                                                   |
+-----------------------------------------------------------------------+
| Milestone: SasView 4.3.0 (24 matches)                                 |
| -------------------------------------                                 |
+-----------------------------------------------------------------------+
| [\#1266](/ticket/1266 "View ticket") [matplotlib has remove hold()    |
| method](/ticket/1266 "View ticket") pkienzle                          |
+-----------------------------------------------------------------------+
| Milestone: SasView 5.1.0 (5 matches)                                  |
| ------------------------------------                                  |
+-----------------------------------------------------------------------+
| [\#1271](/ticket/1271 "View ticket") [Use resolution calculator to    |
| define dqx/dqy for fit page](/ticket/1271 "View ticket") pkienzle     |
+-----------------------------------------------------------------------+
| Milestone: SasView Next Release +1 (8 matches)                        |
| ----------------------------------------------                        |
+-----------------------------------------------------------------------+
| [\#1260](/ticket/1260 "View ticket") duplicate [Provide enhanced      |
| plugin testing in GUI](/ticket/1260 "View ticket") smk78              |
+-----------------------------------------------------------------------+
| Milestone: sasmodels 1.0 (3 matches)                                  |
| ------------------------------------                                  |
+-----------------------------------------------------------------------+
| [\#1267](/ticket/1267 "View ticket") [OpenCL driver null when running |
| GPU test](/ticket/1267 "View ticket") wojciech wojciech               |
+-----------------------------------------------------------------------+

SasView 5.0 Developer Tools Links
---------------------------------

FOR 5.0 GUI work ONLY:

-   JIRA :
    [​https://jira.esss.lu.se/secure/RapidBoard.jspa?rapidView=692&quickFilter=2252](https://jira.esss.lu.se/secure/RapidBoard.jspa?rapidView=692&quickFilter=2252)
-   Conda setup for 5.0:
    <http://trac.sasview.org/wiki/DevNotes/DevGuide/CondaDevSetup5.0> \]

OTHERWISE:

-   Conda setup 4.0
    <http://trac.sasview.org/wiki/DevNotes/DevGuide/CondaDevSetup4.x>

AND:

-   Jenkins:
    [​https://jenkins.esss.dk/sasview-beta/](https://jenkins.esss.dk/sasview-beta/)
-   Github: [​https://github.com/sasview](https://github.com/sasview)
-   Trac: [​http://trac.sasview.org](http://trac.sasview.org)

Agenda (tentative)
------------------

<table style="width:100%;">
<colgroup>
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
<col style="width: 7%" />
</colgroup>
<tbody>
<tr class="odd">
<td><h3 id="monday-march-25th">Monday March 25th</h3></td>
<td><ul>
<li>09:00 Arrival at ESRF/ILL site</li>
<li>09:15 Introduction to the site and computer setup</li>
<li>09:30 Code Camp Plan Discussion</li>
<li>10:10 Split
<ul>
<li>New developer orientation</li>
<li>Regulars - start working</li>
</ul></li>
<li>12:15 Lunch</li>
<li>13:30 Split
<ul>
<li>Regulars - work</li>
</ul></li>
<li>15:30 work</li>
<li>20:00 Dinner</li>
</ul>
<ul>
<li>Site entrance</li>
<li>MD-1-21 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Room/building split</li>
<li>SB-401 (Science Building)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Cafeteria</li>
<li>Room/building split</li>
<li>MD-1-21 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>La Brasserie/Hotel Restaurant</li>
</ul></td>
<td><h3 id="tuesday-march-26th">Tuesday March 26th</h3></td>
<td><ul>
<li>9:10 Arrival at ESRF/ILL site</li>
<li>9:15 start work</li>
<li>12:00 Lunch</li>
<li>13:00 Work</li>
<li>15:00 Split
<ul>
<li>Work</li>
<li><a href="CodeCampIX_BreakOut1">Discussion I:</a> From Roadmap - Next sasmodels enhancements discussion (reparametrize models, other structure factors, scatter 2D modeling, 1D oriented data, etc); New item - computational speeds - benchmarking, exploring integration options, etc</li>
</ul></li>
<li>17:30 Work</li>
<li>20:00 Dinner</li>
</ul>
<ul>
<li>MD-1-21 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Cafeteria</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Room/building split</li>
<li>MD-1-21 (ESRF ring)</li>
<li>SB-37 (Science Building)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>On your own</li>
</ul></td>
<td><h3 id="wednesday-march-27th">Wednesday March 27th</h3></td>
<td><ul>
<li>9:00 Arrival at ESRF/ILL site - start Work</li>
<li>9:05 Daily issues discussion</li>
<li>9:30 split
<ul>
<li>New developer orientation</li>
<li>Work</li>
</ul></li>
<li>12:15 Lunch</li>
<li>13:30 Split
<ul>
<li>New developer orientation</li>
<li>Work</li>
<li><a href="CodeCampIX_TOFResolutionBreakout">TOF resolution</a> : How to calculate/represent TOF resolution</li>
</ul></li>
<li>15:30 Work</li>
<li>20:00 Dinner</li>
</ul>
<ul>
<li>MD-1-21 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Room/building split</li>
<li>SB-401 (Science Building)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Cafeteria</li>
<li>Room/building split</li>
<li>MD-1-20 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>SB-401 (Science Building)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Cheese night at La Ferme a Dede</li>
</ul></td>
<td><h3 id="thursday-march-28th">Thursday March 28th</h3></td>
<td><ul>
<li>09:00 Arrival at ESRF/ILL site</li>
<li>9:15 start work</li>
<li>12:15 Lunch</li>
<li>13:30 Work</li>
<li>20:00 Dinner</li>
</ul>
<ul>
<li>MD-1-21 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Cafeteria</li>
<li>MD-1-21 (ESRF ring)</li>
<li>On your own</li>
</ul></td>
<td><h3 id="friday-march-29th">Friday March 29th</h3></td>
<td><ul>
<li>9:00 Arrival at ESRF/ILL site - start Work</li>
<li>9:15 start work</li>
<li>12:15 Lunch</li>
<li>13:30 <a href="CodeCampIX_RoadmapDiscuss">**General Discussion**</a>
<ul>
<li>From Roadmap: expanding and engaging a broader community</li>
<li>Roadmap assessment and updates</li>
</ul></li>
<li>15:30 work</li>
<li>20:00 Dinner</li>
</ul>
<ul>
<li>MD-1-21 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Cafeteria</li>
<li>MD-1-21 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>La Fortune du Pot</li>
</ul></td>
<td><h3 id="saturday-march-30th">Saturday March 30th</h3></td>
<td><ul>
<li>9:00 Arrival at ESRF/ILL site - start Work</li>
<li>9:15 start work</li>
<li>12:45 Lunch</li>
<li>13:00 Work</li>
<li>16:00 Knock off early</li>
</ul>
<ul>
<li>MD-1-21 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Sandwiches carried in</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Out and about on your own</li>
</ul></td>
<td><h3 id="sunday-march-31st">Sunday March 31st</h3></td>
<td><ul>
<li>9:30 Arrival at ESRF/ILL site - start Work</li>
<li>9:15 start work</li>
<li>12:15 Lunch</li>
<li>13:30 FINAL SPRINT</li>
</ul>
<ul>
<li>MD-1-21 (ESRF ring)</li>
<li>MD-1-21 (ESRF ring)</li>
<li>Pizza from Basilic brought in</li>
<li>MD-1-21 (ESRF ring)</li>
</ul></td>
</tr>
</tbody>
</table>

Participants (current list)
---------------------------

  ------------- ------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------- ----------------------------------------------------------------------------------- ---------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------- -------------------------------------------------------------------- ------------------------------------------------------------------------ ---------------------------------------------------- ---------------------------------------------------- ------------------------------------------------------------ ----------------------------------------------- --------------------------------------------------- ------------------------------
  Participant   Affiliation Arrival Departure Hotel Notes   Paul Butler NIST 2019-03-23 2019-04-01 Europole booked Arrive Geneva (GVA) Sat morning return from GVA Monday noon. Will return for simSAS but NOT staying for Mantid   Andrew Jackson ESS 2019-03-23 AirBnB booked Staying for Mantid and simSAS   Wojtek Potrzebowski ESS 2019-03-24 2019-03-31 Europole booked coming late on 24th   Piotr Rozyczko ESS 2019-03-24 2019-03-31 Europole booked   Ricardo Ferraz Leal ORNL 2019-03-24 2019-04-08 Airbnb Staying for Mantid. Traveling to Paris then TGV to Grenoble.   Steve King ISIS 2019-03-24 2019-04-05 Europole to Apr 1, then Le Grand Arrive BA358 16:00 LYS. Depart 17:35 Fri 5; staying for Mantid but *not* simSAS   Richard Heenan ISIS 2019-03-24 2019-03-31 Europole Arrive BA358 16:00 LYS. Depart 17:35 Sun 31   Adam Washington ISIS 2019-03-24 2019-04-05 Europole Arrive BA358 16:00 LYS. Depart 17:35 Sun 31   Tianfu Li CARR 2019-03-24 2019-04-06 Europole booked awaiting VISA   Dongfeng Chen CARR 2019-03-24 2019-04-06 Europole booked awaiting VISA   Yun Liu NIST 2019-03-24 2019-03-28 Europole booked   Miguel A. Gonzalez ILL 2019-03-25 2019-03-31 Local   Ingo Breßler BAM 2019-03-24 2019-03-30 Europole all booked   Dirk Honecker ILL 2019-03-25 2019-03-31 Local   Dominique Dresen U. Cologne 2019-03-27 2019-03-31   Rachel Ford Caltech Europole
  ------------- ------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------- ----------------------------------------------------------------------------------- ---------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------- -------------------------------------------------------------------- ------------------------------------------------------------------------ ---------------------------------------------------- ---------------------------------------------------- ------------------------------------------------------------ ----------------------------------------------- --------------------------------------------------- ------------------------------
