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

+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?workp | org/query?w | /query?work | uery?workpa | g/query?wor |
| ackage=McSA | orkpackage= | package=McS | ckage=McSAS | kpackage=Mc |
| S+Integrati | McSAS+Integ | AS+Integrat | +Integratio | SAS+Integra |
| on+Project& | ration+Proj | ion+Project | n+Project&g | tion+Projec |
| group=miles | ect&group=m | &group=mile | roup=milest | t&group=mil |
| tone&max=0& | ilestone&ma | stone&max=0 | one&max=0&c | estone&max= |
| col=id&col= | x=0&col=id& | &col=id&col | ol=id&col=r | 0&col=id&co |
| resolution& | col=resolut | =resolution | esolution&c | l=resolutio |
| col=summary | ion&col=sum | &col=summar | ol=summary& | n&col=summa |
| &col=owner& | mary&col=ow | y&col=owner | col=owner&c | ry&col=owne |
| col=reporte | ner&col=rep | &col=report | ol=reporter | r&col=repor |
| r&order=id  | orter&order | er&order=su | &order=owne | ter&order=r |
| "Sort by Ti | =resolution | mmary "Sort | r "Sort by  | eporter "So |
| cket (ascen |  "Sort by R |  by Summary | Owner (asce | rt by Repor |
| ding)")     | esolution ( |  (ascending | nding)")    | ter (ascend |
|             | ascending)" | )")         |             | ing)")      |
|             | )           |             |             |             |
+=============+=============+=============+=============+=============+
| [\#1173](/t | fixed       | [more       | pkienzle    | butler      |
| icket/1173  |             | problems    |             |             |
| "View ticke |             | with math   |             |             |
| t")         |             | in          |             |             |
|             |             | plugins](/t |             |             |
|             |             | icket/1173  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView 4.2 |             |             |             |             |
| .1 (1 match |             |             |             |             |
| )           |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| -           |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?workp | org/query?w | /query?work | uery?workpa | g/query?wor |
| ackage=McSA | orkpackage= | package=McS | ckage=McSAS | kpackage=Mc |
| S+Integrati | McSAS+Integ | AS+Integrat | +Integratio | SAS+Integra |
| on+Project& | ration+Proj | ion+Project | n+Project&g | tion+Projec |
| group=miles | ect&group=m | &group=mile | roup=milest | t&group=mil |
| tone&max=0& | ilestone&ma | stone&max=0 | one&max=0&c | estone&max= |
| col=id&col= | x=0&col=id& | &col=id&col | ol=id&col=r | 0&col=id&co |
| resolution& | col=resolut | =resolution | esolution&c | l=resolutio |
| col=summary | ion&col=sum | &col=summar | ol=summary& | n&col=summa |
| &col=owner& | mary&col=ow | y&col=owner | col=owner&c | ry&col=owne |
| col=reporte | ner&col=rep | &col=report | ol=reporter | r&col=repor |
| r&order=id  | orter&order | er&order=su | &order=owne | ter&order=r |
| "Sort by Ti | =resolution | mmary "Sort | r "Sort by  | eporter "So |
| cket (ascen |  "Sort by R |  by Summary | Owner (asce | rt by Repor |
| ding)")     | esolution ( |  (ascending | nding)")    | ter (ascend |
|             | ascending)" | )")         |             | ing)")      |
|             | )           |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1206](/t | fixed       | [Incorrect  | GitHub      | butler      |
| icket/1206  |             | (and        | \<noreply\@ |             |
| "View ticke |             | confusing)  | github.com\ |             |
| t")         |             | presentatio | >           |             |
|             |             | n           |             |             |
|             |             | of dQ from  |             |             |
|             |             | data in     |             |             |
|             |             | instrumenta |             |             |
|             |             | l           |             |             |
|             |             | smearing    |             |             |
|             |             | section](/t |             |             |
|             |             | icket/1206  |             |             |
|             |             | "View ticke |             |             |
|             |             | t")         |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView 5.0 |             |             |             |             |
| .0 (2 match |             |             |             |             |
| es)         |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ---         |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?workp | org/query?w | /query?work | uery?workpa | g/query?wor |
| ackage=McSA | orkpackage= | package=McS | ckage=McSAS | kpackage=Mc |
| S+Integrati | McSAS+Integ | AS+Integrat | +Integratio | SAS+Integra |
| on+Project& | ration+Proj | ion+Project | n+Project&g | tion+Projec |
| group=miles | ect&group=m | &group=mile | roup=milest | t&group=mil |
| tone&max=0& | ilestone&ma | stone&max=0 | one&max=0&c | estone&max= |
| col=id&col= | x=0&col=id& | &col=id&col | ol=id&col=r | 0&col=id&co |
| resolution& | col=resolut | =resolution | esolution&c | l=resolutio |
| col=summary | ion&col=sum | &col=summar | ol=summary& | n&col=summa |
| &col=owner& | mary&col=ow | y&col=owner | col=owner&c | ry&col=owne |
| col=reporte | ner&col=rep | &col=report | ol=reporter | r&col=repor |
| r&order=id  | orter&order | er&order=su | &order=owne | ter&order=r |
| "Sort by Ti | =resolution | mmary "Sort | r "Sort by  | eporter "So |
| cket (ascen |  "Sort by R |  by Summary | Owner (asce | rt by Repor |
| ding)")     | esolution ( |  (ascending | nding)")    | ter (ascend |
|             | ascending)" | )")         |             | ing)")      |
|             | )           |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1182](/t |             | [python old |             | pkienzle    |
| icket/1182  |             | buffer      |             |             |
| "View ticke |             | interface   |             |             |
| t")         |             | deprecated  |             |             |
|             |             | in python   |             |             |
|             |             | 3](/ticket/ |             |             |
|             |             | 1182 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1171](/t |             | [Expose     | pkienzle    | toqduj      |
| icket/1171  |             | volume      |             |             |
| "View ticke |             | calculation |             |             |
| t")         |             | in          |             |             |
|             |             | SasModels]( |             |             |
|             |             | /ticket/117 |             |             |
|             |             | 1 "View tic |             |             |
|             |             | ket")       |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView 4.3 |             |             |             |             |
| .0 (7 match |             |             |             |             |
| es)         |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ---         |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?workp | org/query?w | /query?work | uery?workpa | g/query?wor |
| ackage=McSA | orkpackage= | package=McS | ckage=McSAS | kpackage=Mc |
| S+Integrati | McSAS+Integ | AS+Integrat | +Integratio | SAS+Integra |
| on+Project& | ration+Proj | ion+Project | n+Project&g | tion+Projec |
| group=miles | ect&group=m | &group=mile | roup=milest | t&group=mil |
| tone&max=0& | ilestone&ma | stone&max=0 | one&max=0&c | estone&max= |
| col=id&col= | x=0&col=id& | &col=id&col | ol=id&col=r | 0&col=id&co |
| resolution& | col=resolut | =resolution | esolution&c | l=resolutio |
| col=summary | ion&col=sum | &col=summar | ol=summary& | n&col=summa |
| &col=owner& | mary&col=ow | y&col=owner | col=owner&c | ry&col=owne |
| col=reporte | ner&col=rep | &col=report | ol=reporter | r&col=repor |
| r&order=id  | orter&order | er&order=su | &order=owne | ter&order=r |
| "Sort by Ti | =resolution | mmary "Sort | r "Sort by  | eporter "So |
| cket (ascen |  "Sort by R |  by Summary | Owner (asce | rt by Repor |
| ding)")     | esolution ( |  (ascending | nding)")    | ter (ascend |
|             | ascending)" | )")         |             | ing)")      |
|             | )           |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1230](/t |             | [paralleliz |             | pkienzle    |
| icket/1230  |             | e           |             |             |
| "View ticke |             | polydispers |             |             |
| t")         |             | ity         |             |             |
|             |             | loops](/tic |             |             |
|             |             | ket/1230 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1224](/t |             | [Add        |             | butler      |
| icket/1224  |             | warning to  |             |             |
| "View ticke |             | smearing    |             |             |
| t")         |             | sizer in    |             |             |
|             |             | fitpage     |             |             |
|             |             | when dq is  |             |             |
|             |             | too         |             |             |
|             |             | large](/tic |             |             |
|             |             | ket/1224 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1220](/t | fixed       | [log scale  | GitHub      | pkienzle    |
| icket/1220  |             | 2D data     | \<noreply\@ |             |
| "View ticke |             | with zeros  | github.com\ |             |
| t")         |             | and         | >           |             |
|             |             | negative    |             |             |
|             |             | values not  |             |             |
|             |             | plotted     |             |             |
|             |             | correctly]( |             |             |
|             |             | /ticket/122 |             |             |
|             |             | 0 "View tic |             |             |
|             |             | ket")       |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1219](/t |             | [custom\_co |             | wojciech    |
| icket/1219  |             | nfig.py     |             |             |
| "View ticke |             | and         |             |             |
| t")         |             | categories. |             |             |
|             |             | json        |             |             |
|             |             | are         |             |             |
|             |             | overwriten  |             |             |
|             |             | when        |             |             |
|             |             | running     |             |             |
|             |             | from        |             |             |
|             |             | run.py](/ti |             |             |
|             |             | cket/1219 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1207](/t |             | [don\'t     |             | pkienzle    |
| icket/1207  |             | create .pyc |             |             |
| "View ticke |             | files in    |             |             |
| t")         |             | \~/.sasview |             |             |
|             |             | ](/ticket/1 |             |             |
|             |             | 207 "View t |             |             |
|             |             | icket")     |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1186](/t |             | [be\_polyel |             | butler      |
| icket/1186  |             | ectrolyte   |             |             |
| "View ticke |             | model needs |             |             |
| t")         |             | proper      |             |             |
|             |             | validation  |             |             |
|             |             | check](/tic |             |             |
|             |             | ket/1186 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1169](/t |             | [Limit of   |             | butler      |
| icket/1169  |             | core\_shell |             |             |
| "View ticke |             | \_cylinder  |             |             |
| t")         |             | should be   |             |             |
|             |             | exactly the |             |             |
|             |             | same as     |             |             |
|             |             | hollow\_cyl |             |             |
|             |             | inder](/tic |             |             |
|             |             | ket/1169 "V |             |             |
|             |             | iew ticket" |             |             |
|             |             | )           |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView 5.1 |             |             |             |             |
| .0 (5 match |             |             |             |             |
| es)         |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ---         |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?workp | org/query?w | /query?work | uery?workpa | g/query?wor |
| ackage=McSA | orkpackage= | package=McS | ckage=McSAS | kpackage=Mc |
| S+Integrati | McSAS+Integ | AS+Integrat | +Integratio | SAS+Integra |
| on+Project& | ration+Proj | ion+Project | n+Project&g | tion+Projec |
| group=miles | ect&group=m | &group=mile | roup=milest | t&group=mil |
| tone&max=0& | ilestone&ma | stone&max=0 | one&max=0&c | estone&max= |
| col=id&col= | x=0&col=id& | &col=id&col | ol=id&col=r | 0&col=id&co |
| resolution& | col=resolut | =resolution | esolution&c | l=resolutio |
| col=summary | ion&col=sum | &col=summar | ol=summary& | n&col=summa |
| &col=owner& | mary&col=ow | y&col=owner | col=owner&c | ry&col=owne |
| col=reporte | ner&col=rep | &col=report | ol=reporter | r&col=repor |
| r&order=id  | orter&order | er&order=su | &order=owne | ter&order=r |
| "Sort by Ti | =resolution | mmary "Sort | r "Sort by  | eporter "So |
| cket (ascen |  "Sort by R |  by Summary | Owner (asce | rt by Repor |
| ding)")     | esolution ( |  (ascending | nding)")    | ter (ascend |
|             | ascending)" | )")         |             | ing)")      |
|             | )           |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1270](/t |             | [Add McSAS  | ibressler   | ibressler   |
| icket/1270  |             | as          |             |             |
| "View ticke |             | optimizer]( |             |             |
| t")         |             | /ticket/127 |             |             |
|             |             | 0 "View tic |             |             |
|             |             | ket")       |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1269](/t |             | [build      | ibressler   | ibressler   |
| icket/1269  |             | fitting     |             |             |
| "View ticke |             | options     |             |             |
| t")         |             | from        |             |             |
|             |             | optimizer   |             |             |
|             |             | defaults    |             |             |
|             |             | automatical |             |             |
|             |             | ly](/ticket |             |             |
|             |             | /1269 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1268](/t |             | [abstract   | ibressler   | ibressler   |
| icket/1268  |             | optimizer   |             |             |
| "View ticke |             | handling](/ |             |             |
| t")         |             | ticket/1268 |             |             |
|             |             |  "View tick |             |             |
|             |             | et")        |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1172](/t |             | [Allow      |             | toqduj      |
| icket/1172  |             | \"polydispe |             |             |
| "View ticke |             | rsity\"     |             |             |
| t")         |             | to be       |             |             |
|             |             | defined by  |             |             |
|             |             | series/sets |             |             |
|             |             | of          |             |             |
|             |             | uncorrelate |             |             |
|             |             | d,          |             |             |
|             |             | discrete    |             |             |
|             |             | points](/ti |             |             |
|             |             | cket/1172 " |             |             |
|             |             | View ticket |             |             |
|             |             | ")          |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#17](/tic | fixed       | [Ability to |             | ajjackson   |
| ket/17 "Vie |             | plot the    |             |             |
| w ticket")  |             | distributio |             |             |
|             |             | n           |             |             |
|             |             | functions   |             |             |
|             |             | from        |             |             |
|             |             | polydispers |             |             |
|             |             | ity](/ticke |             |             |
|             |             | t/17 "View  |             |             |
|             |             | ticket")    |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| SasView Nex |             |             |             |             |
| t Release + |             |             |             |             |
| 1 (1 match) |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
| ----------- |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [Ticket](ht | [Resolution | [Summary](h | [Owner](htt | [Reporter]( |
| tp://trac.s | ](http://tr | ttp://trac. | p://trac.sa | http://trac |
| asview.org/ | ac.sasview. | sasview.org | sview.org/q | .sasview.or |
| query?workp | org/query?w | /query?work | uery?workpa | g/query?wor |
| ackage=McSA | orkpackage= | package=McS | ckage=McSAS | kpackage=Mc |
| S+Integrati | McSAS+Integ | AS+Integrat | +Integratio | SAS+Integra |
| on+Project& | ration+Proj | ion+Project | n+Project&g | tion+Projec |
| group=miles | ect&group=m | &group=mile | roup=milest | t&group=mil |
| tone&max=0& | ilestone&ma | stone&max=0 | one&max=0&c | estone&max= |
| col=id&col= | x=0&col=id& | &col=id&col | ol=id&col=r | 0&col=id&co |
| resolution& | col=resolut | =resolution | esolution&c | l=resolutio |
| col=summary | ion&col=sum | &col=summar | ol=summary& | n&col=summa |
| &col=owner& | mary&col=ow | y&col=owner | col=owner&c | ry&col=owne |
| col=reporte | ner&col=rep | &col=report | ol=reporter | r&col=repor |
| r&order=id  | orter&order | er&order=su | &order=owne | ter&order=r |
| "Sort by Ti | =resolution | mmary "Sort | r "Sort by  | eporter "So |
| cket (ascen |  "Sort by R |  by Summary | Owner (asce | rt by Repor |
| ding)")     | esolution ( |  (ascending | nding)")    | ter (ascend |
|             | ascending)" | )")         |             | ing)")      |
|             | )           |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1177](/t |             | [array      |             | pkienzle    |
| icket/1177  |             | distributio |             |             |
| "View ticke |             | n           |             |             |
| t")         |             | not         |             |             |
|             |             | respecting  |             |             |
|             |             | hard limits |             |             |
|             |             | on          |             |             |
|             |             | parameter]( |             |             |
|             |             | /ticket/117 |             |             |
|             |             | 7 "View tic |             |             |
|             |             | ket")       |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Milestone:  |             |             |             |             |
| sasmodels 1 |             |             |             |             |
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
| query?workp | org/query?w | /query?work | uery?workpa | g/query?wor |
| ackage=McSA | orkpackage= | package=McS | ckage=McSAS | kpackage=Mc |
| S+Integrati | McSAS+Integ | AS+Integrat | +Integratio | SAS+Integra |
| on+Project& | ration+Proj | ion+Project | n+Project&g | tion+Projec |
| group=miles | ect&group=m | &group=mile | roup=milest | t&group=mil |
| tone&max=0& | ilestone&ma | stone&max=0 | one&max=0&c | estone&max= |
| col=id&col= | x=0&col=id& | &col=id&col | ol=id&col=r | 0&col=id&co |
| resolution& | col=resolut | =resolution | esolution&c | l=resolutio |
| col=summary | ion&col=sum | &col=summar | ol=summary& | n&col=summa |
| &col=owner& | mary&col=ow | y&col=owner | col=owner&c | ry&col=owne |
| col=reporte | ner&col=rep | &col=report | ol=reporter | r&col=repor |
| r&order=id  | orter&order | er&order=su | &order=owne | ter&order=r |
| "Sort by Ti | =resolution | mmary "Sort | r "Sort by  | eporter "So |
| cket (ascen |  "Sort by R |  by Summary | Owner (asce | rt by Repor |
| ding)")     | esolution ( |  (ascending | nding)")    | ter (ascend |
|             | ascending)" | )")         |             | ing)")      |
|             | )           |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| [\#1193](/t |             | [improve    |             | pkienzle    |
| icket/1193  |             | implementat |             |             |
| "View ticke |             | ion         |             |             |
| t")         |             | of Si and   |             |             |
|             |             | JN](/ticket |             |             |
|             |             | /1193 "View |             |             |
|             |             |  ticket")   |             |             |
+-------------+-------------+-------------+-------------+-------------+
