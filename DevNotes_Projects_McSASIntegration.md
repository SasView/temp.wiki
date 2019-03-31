McSAS Integration Project
-------------------------

There is a desire to incorporate McSAS into SasView as another
optimization tool for the users without having to install and run a
separate package. From the development and maintenance perspective this
should also simplify keeping all the features working and updated in a
consistent manner.

McSAS fits data using an MC algorithm to extract a parameter
distribution. For example for a system of spheres, it will return a
distribution of sphere sizes with minimal a priori information. As such
it most resembles an optimizer in SasView which optimized the center and
polydispersity of a parameter. The integration thus probably should
involve changing the optimization framework in SasView to allow a
different optimization engine per FitPage and provide McSAS as an
optimizer. Care needs to be taken with how the parameters are presented
in this case as McSAS always optimizes scale and background and
otherwise always fits a polydispersity --- so there may need to be a
switching of GUI for parameter set ups. Finally the output needs to be
fed back so that a fit can continue using a different optimizer but
maintaining the McSAS distribution output as a fixed array
polydispersity on that parameter. Of course the primary output of McSAS
would be the plots of the distribution of the parameters which actually
should use the underlying infrastructure created for ticket
[\#17](http://trac.sasview.org/ticket/17 "enhancement: Ability to plot the distribution functions from polydispersity (closed: fixed)")
.

### Tasks

We can take a stepwise approach where each part could be worked on
independently. For example number 2 and 4 would be useful independently
of integrating or not McSAS.

1.  Get McSAS running as an optimizer within SasView
2.  Build infrastructure to plot distribution of a parameter
3.  Output McSAS \"population\" to work as an array distribution
4.  Change UI to allow separate optimizer choice in each fit page
5.  Refine UI for ease of use of McSAS fitting and switching between
    regular fitting vs McSAS fitting.

Tickets
-------

Milestone: SasView 4.2.0 (1 match)
----------------------------------

+-----------------------------------------------------------------------+
| [Ticket](http://trac.sasview.org/query?workpackage=McSAS+Integration+ |
| Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=o |
| wner&col=reporter&order=id "Sort by Ticket (ascending)")              |
| [Resolution](http://trac.sasview.org/query?workpackage=McSAS+Integrat |
| ion+Project&group=milestone&max=0&col=id&col=resolution&col=summary&c |
| ol=owner&col=reporter&order=resolution "Sort by Resolution (ascending |
| )")                                                                   |
| [Summary](http://trac.sasview.org/query?workpackage=McSAS+Integration |
| +Project&group=milestone&max=0&col=id&col=resolution&col=summary&col= |
| owner&col=reporter&order=summary "Sort by Summary (ascending)")       |
| [Owner](http://trac.sasview.org/query?workpackage=McSAS+Integration+P |
| roject&group=milestone&max=0&col=id&col=resolution&col=summary&col=ow |
| ner&col=reporter&order=owner "Sort by Owner (ascending)")             |
| [Reporter](http://trac.sasview.org/query?workpackage=McSAS+Integratio |
| n+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col |
| =owner&col=reporter&order=reporter "Sort by Reporter (ascending)")    |
+=======================================================================+
| [\#1173](/ticket/1173 "View ticket") fixed [more problems with math   |
| in plugins](/ticket/1173 "View ticket") pkienzle butler               |
+-----------------------------------------------------------------------+
| Milestone: SasView 4.2.1 (1 match)                                    |
| ----------------------------------                                    |
+-----------------------------------------------------------------------+
| [\#1206](/ticket/1206 "View ticket") fixed [Incorrect (and confusing) |
| presentation of dQ from data in instrumental smearing                 |
| section](/ticket/1206 "View ticket") GitHub \<noreply\@github.com\>   |
| butler                                                                |
+-----------------------------------------------------------------------+
| Milestone: SasView 5.0.0 (2 matches)                                  |
| ------------------------------------                                  |
+-----------------------------------------------------------------------+
| [\#1182](/ticket/1182 "View ticket") [python old buffer interface     |
| deprecated in python 3](/ticket/1182 "View ticket") pkienzle          |
+-----------------------------------------------------------------------+
| Milestone: SasView 4.3.0 (7 matches)                                  |
| ------------------------------------                                  |
+-----------------------------------------------------------------------+
| [\#1230](/ticket/1230 "View ticket") [parallelize polydispersity      |
| loops](/ticket/1230 "View ticket") pkienzle                           |
+-----------------------------------------------------------------------+
| Milestone: SasView 5.1.0 (5 matches)                                  |
| ------------------------------------                                  |
+-----------------------------------------------------------------------+
| [\#1270](/ticket/1270 "View ticket") [Add McSAS as                    |
| optimizer](/ticket/1270 "View ticket") ibressler ibressler            |
+-----------------------------------------------------------------------+
| Milestone: SasView Next Release +1 (1 match)                          |
| --------------------------------------------                          |
+-----------------------------------------------------------------------+
| [\#1177](/ticket/1177 "View ticket") [array distribution not          |
| respecting hard limits on parameter](/ticket/1177 "View ticket")      |
| pkienzle                                                              |
+-----------------------------------------------------------------------+
| Milestone: sasmodels 1.0 (1 match)                                    |
| ----------------------------------                                    |
+-----------------------------------------------------------------------+
| [\#1193](/ticket/1193 "View ticket") [improve implementation of Si    |
| and JN](/ticket/1193 "View ticket") pkienzle                          |
+-----------------------------------------------------------------------+
