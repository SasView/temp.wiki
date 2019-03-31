\<html\>\<body\>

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

\<div xmlns=\"http://www.w3.org/1999/xhtml\"\>

Milestone: SasView 4.2.0 \<span class=\"numrows\"\>(1 match)\</span\>
---------------------------------------------------------------------

\<thead\> \</thead\> \<tbody\> \</tbody\> \<tbody\> \</tbody\> \<tbody\>
\</tbody\> \<tbody\> \</tbody\> \<tbody\> \</tbody\> \<tbody\>
\</tbody\> \<tbody\> \</tbody\> \<tbody\> \</tbody\> \<tbody\>
\</tbody\> \<tbody\> \</tbody\> \<tbody\> \</tbody\> \<tbody\>
\</tbody\> \<tbody\> \</tbody\>

\<tbody\>

[Ticket](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#1173](/ticket/1173 "View ticket")

fixed

[more problems with math in plugins](/ticket/1173 "View ticket")

pkienzle

butler

Milestone: SasView 4.2.1 \<span class=\"numrows\"\>(1 match)\</span\>
---------------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#1206](/ticket/1206 "View ticket")

fixed

[Incorrect (and confusing) presentation of dQ from data in instrumental
smearing section](/ticket/1206 "View ticket")

GitHub \<noreply\@github.com\>

butler

Milestone: SasView 5.0.0 \<span class=\"numrows\"\>(2 matches)\</span\>
-----------------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#1182](/ticket/1182 "View ticket")

[python old buffer interface deprecated in python
3](/ticket/1182 "View ticket")

pkienzle

[\#1171](/ticket/1171 "View ticket")

[Expose volume calculation in SasModels](/ticket/1171 "View ticket")

pkienzle

toqduj

Milestone: SasView 4.3.0 \<span class=\"numrows\"\>(7 matches)\</span\>
-----------------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#1230](/ticket/1230 "View ticket")

[parallelize polydispersity loops](/ticket/1230 "View ticket")

pkienzle

[\#1224](/ticket/1224 "View ticket")

[Add warning to smearing sizer in fitpage when dq is too
large](/ticket/1224 "View ticket")

butler

[\#1220](/ticket/1220 "View ticket")

fixed

[log scale 2D data with zeros and negative values not plotted
correctly](/ticket/1220 "View ticket")

GitHub \<noreply\@github.com\>

pkienzle

[\#1219](/ticket/1219 "View ticket")

[custom\_config.py and categories.json are overwriten when running from
run.py](/ticket/1219 "View ticket")

wojciech

[\#1207](/ticket/1207 "View ticket")

[don\'t create .pyc files in \~/.sasview](/ticket/1207 "View ticket")

pkienzle

[\#1186](/ticket/1186 "View ticket")

[be\_polyelectrolyte model needs proper validation
check](/ticket/1186 "View ticket")

butler

[\#1169](/ticket/1169 "View ticket")

[Limit of core\_shell\_cylinder should be exactly the same as
hollow\_cylinder](/ticket/1169 "View ticket")

butler

Milestone: SasView 5.1.0 \<span class=\"numrows\"\>(5 matches)\</span\>
-----------------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#1270](/ticket/1270 "View ticket")

[Add McSAS as optimizer](/ticket/1270 "View ticket")

ibressler

ibressler

[\#1269](/ticket/1269 "View ticket")

[build fitting options from optimizer defaults
automatically](/ticket/1269 "View ticket")

ibressler

ibressler

[\#1268](/ticket/1268 "View ticket")

[abstract optimizer handling](/ticket/1268 "View ticket")

ibressler

ibressler

[\#1172](/ticket/1172 "View ticket")

[Allow \"polydispersity\" to be defined by series/sets of uncorrelated,
discrete points](/ticket/1172 "View ticket")

toqduj

[\#17](/ticket/17 "View ticket")

fixed

[Ability to plot the distribution functions from
polydispersity](/ticket/17 "View ticket")

ajjackson

Milestone: SasView Next Release +1 \<span class=\"numrows\"\>(1 match)\</span\>
-------------------------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#1177](/ticket/1177 "View ticket")

[array distribution not respecting hard limits on
parameter](/ticket/1177 "View ticket")

pkienzle

Milestone: sasmodels 1.0 \<span class=\"numrows\"\>(1 match)\</span\>
---------------------------------------------------------------------

[Ticket](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)")

[Resolution](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)")

[Summary](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)")

[Owner](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)")

[Reporter](http://trac.sasview.org/query?workpackage=McSAS+Integration+Project&group=milestone&max=0&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)")

[\#1193](/ticket/1193 "View ticket")

[improve implementation of Si and JN](/ticket/1193 "View ticket")

pkienzle

\</tbody\>

\</div\>

\</body\>\</html\>
