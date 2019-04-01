Trac Ticket Queries
===================

Table of Contents

-   [Index](TracGuide)
-   [Installation](TracInstall)
-   [Customization](TracInterfaceCustomization)
-   [Plugins](TracPlugins)
-   [Upgrading](TracUpgrade)
-   [Configuration](TracIni)
-   [Administration](TracAdmin)
-   [Backup](TracBackup)
-   [Logging](TracLogging)
-   [Permissions](TracPermissions)
-   [The Wiki](TracWiki)
-   [Wiki Formatting](WikiFormatting)
-   [Timeline](TracTimeline)
-   [Repository Browser](TracBrowser)
-   [Revision Log](TracRevisionLog)
-   [Changesets](TracChangeset)
-   [Tickets](TracTickets)
-   [Workflow](TracWorkflow)
-   [Roadmap](TracRoadmap)
-   [Ticket Queries](TracQuery)
-   [Batch Modify](TracBatchModify)
-   [Reports](TracReports)
-   [RSS Support](TracRss)
-   [Notification](TracNotification)

In addition to [reports](TracReports) , Trac provides support for *custom ticket queries* , used to display lists of tickets meeting a specified set of criteria.

To configure and execute a custom query, switch to the *View Tickets* module from the navigation bar, and select the *Custom Query* link.

Filters
-------

When you first go to the query page the default filter will display tickets relevant to you:

-   If logged in then all open tickets it will display open tickets assigned to you.
-   If not logged in but you have specified a name or email address in the preferences then it will display all open tickets where your email (or name if email not defined) is in the CC list.
-   If not logged and no name/email defined in the preferences then all open issues are displayed.

Current filters can be removed by clicking the button to the left with the minus sign on the label. New filters are added from the pulldown lists at the bottom corners of the filters box (\'And\' conditions on the left, \'Or\' conditions on the right). Filters with either a text box or a pulldown menu of options can be added multiple times to perform an *or* of the criteria.

You can use the fields just below the filters box to group the results based on a field, or display the full description for each ticket.

Once you\'ve edited your filters click the *Update* button to refresh your results.

Navigating Tickets
------------------

Clicking on one of the query results will take you to that ticket. You can navigate through the results by clicking the *Next Ticket* or *Previous Ticket* links just below the main menu bar, or click the *Back to Query* link to return to the query page.

You can safely edit any of the tickets and continue to navigate through the results using the *Next/Previous/Back to Query* links after saving your results. When you return to the query *any tickets which were edited* will be displayed with italicized text. If one of the tickets was edited such that it no longer matches the query criteria the text will also be greyed. Lastly, if **a new ticket matching the query criteria has been created** , it will be shown in bold.

The query results can be refreshed and cleared of these status indicators by clicking the *Update* button again.

Saving Queries
--------------

Trac allows you to save the query as a named query accessible from the reports module. To save a query ensure that you have *Updated* the view and then click the *Save query* button displayed beneath the results. You can also save references to queries in Wiki content, as described below.

*Note:* one way to easily build queries like the ones below, you can build and test the queries in the Custom report module and when ready - click *Save query* . This will build the query string for you. All you need to do is remove the extra line breaks.

*Note:* you must have the **REPORT\_CREATE** permission in order to save queries to the list of default reports. The *Save query* button will only appear if you are logged in as a user that has been granted this permission. If your account does not have permission to create reports, you can still use the methods below to save a query.

### Using [TracLinks](TracLinks)

You may want to save some queries so that you can come back to them later. You can do this by making a link to the query from any Wiki page.

    [query:status=new|assigned|reopened&version=1.0 Active tickets against 1.0]

Which is displayed as:

> [Active tickets against 1.0](http://trac.sasview.org/query?status=new&status=assigned&status=reopened&order=priority)

This uses a very simple query language to specify the criteria (see [Query Language](TracQuery#QueryLanguage) ).

Alternatively, you can copy the query string of a query and paste that into the Wiki link, including the leading `     ?    ` character:

    [query:?status=new&status=assigned&status=reopened&group=owner Assigned tickets by owner]

Which is displayed as:

> [Assigned tickets by owner](http://trac.sasview.org/query?status=new&status=assigned&status=reopened&group=owner)

### Using the `     [[TicketQuery]]    ` Macro

The [​TicketQuery](http://trac.edgewall.org/intertrac/TicketQuery "TicketQuery in Trac project trac") macro lets you display lists of tickets matching certain criteria anywhere you can use [WikiFormatting](WikiFormatting) .

Example:

    [[TicketQuery(version=0.6|0.7&resolution=duplicate)]]

This is displayed as:

>  [\#69](/ticket/69 "Add orientation to 1D plots") 
> :   Add orientation to 1D plots
>
>  [\#202](/ticket/202 "Fix auto build of sphinx documentation") 
> :   Fix auto build of sphinx documentation
>
>  [\#207](/ticket/207 "Batch fitting does not display the correct data") 
> :   Batch fitting does not display the correct data
>
>  [\#258](/ticket/258 "Windows installer problems when previous versions are not uninstalled") 
> :   Windows installer problems when previous versions are not uninstalled
>
>  [\#343](/ticket/343 "SESANS data loader") 
> :   SESANS data loader
>
>  [\#369](/ticket/369 "clean up ImageViewer interface") 
> :   clean up ImageViewer interface
>
>  [\#380](/ticket/380 "Build number is still 1 in installer version") 
> :   Build number is still 1 in installer version
>
>  [\#388](/ticket/388 "Need BUMPS usage documentation") 
> :   Need BUMPS usage documentation
>
>  [\#403](/ticket/403 "Two "Fitting" menus") 
> :   Two \"Fitting\" menus
>
>  [\#415](/ticket/415 "Save Project and Save Analysis don't open on double clicking") 
> :   Save Project and Save Analysis don\'t open on double clicking
>
>  [\#537](/ticket/537 "Magnetic sld not implemented for python models") 
> :   Magnetic sld not implemented for python models
>
>  [\#630](/ticket/630 "rev-parse problem when running from non-git/unitilized directory") 
> :   rev-parse problem when running from non-git/unitilized directory
>
>  [\#655](/ticket/655 "Polydispersity array doesn't work") 
> :   Polydispersity array doesn\'t work
>
>  [\#739](/ticket/739 "Load project issues") 
> :   Load project issues
>
>  [\#748](/ticket/748 "plug-in model unit tests from python shell not always working?") 
> :   plug-in model unit tests from python shell not always working?
>
>  [\#752](/ticket/752 ""compute" button still not working") 
> :   \"compute\" button still not working
>
>  [\#755](/ticket/755 "S(q) models should not have scale and background parameters added") 
> :   S(q) models should not have scale and background parameters added
>
>  [\#781](/ticket/781 "blank fit page when selecting old style plugin after reload") 
> :   blank fit page when selecting old style plugin after reload
>
>  [\#831](/ticket/831 "only process ticket updates from checkin messages when merged to master") 
> :   only process ticket updates from checkin messages when merged to master
>
>  [\#863](/ticket/863 "Load Plugin error") 
> :   Load Plugin error
>
>  [\#899](/ticket/899 "Igor Reader q calculation") 
> :   Igor Reader q calculation
>
>  [\#904](/ticket/904 "Separated P(Q) and S(Q) not updated when model changes") 
> :   Separated P(Q) and S(Q) not updated when model changes
>
>  [\#944](/ticket/944 "non fitting or derived parameters in models") 
> :   non fitting or derived parameters in models
>
>  [\#954](/ticket/954 "cross check dll/opencl/python polydispersity and orientation results") 
> :   cross check dll/opencl/python polydispersity and orientation results
>
>  [\#964](/ticket/964 "use Si from cephes") 
> :   use Si from cephes
>
>  [\#1101](/ticket/1101 "Batch results page not displaying polydispersity values") 
> :   Batch results page not displaying polydispersity values
>
>  [\#1119](/ticket/1119 "external calls to sasmodels needing beta(Q)") 
> :   external calls to sasmodels needing beta(Q)
>
>  [\#1127](/ticket/1127 "File Loader is not loading valid NXcanSAS") 
> :   File Loader is not loading valid NXcanSAS
>
>  [\#1168](/ticket/1168 "Create a separate Teixeira Fractal Structure Factor") 
> :   Create a separate Teixeira Fractal Structure Factor
>
>  [\#1181](/ticket/1181 "Add FitPage name to Graph Title") 
> :   Add FitPage name to Graph Title
>
>  [\#1189](/ticket/1189 "some magnetic parameters need to be hidden for multiplicity models") 
> :   some magnetic parameters need to be hidden for multiplicity models
>
>  [\#1260](/ticket/1260 "Provide enhanced plugin testing in GUI") 
> :   Provide enhanced plugin testing in GUI
>
>  [\#1261](/ticket/1261 "Default parameters for RPA model are generating an invalid example plot") 
> :   Default parameters for RPA model are generating an invalid example plot

Just like the [query: wiki links](TracQuery#UsingTracLinks) , the parameter of this macro expects a query string formatted according to the rules of the simple [ticket query language](TracQuery#QueryLanguage) . This also allows displaying the link and description of a single ticket:

    [[TicketQuery(id=123)]]

This is displayed as:

> No results

A more compact representation without the ticket summaries is also available:

    [[TicketQuery(version=0.6|0.7&resolution=duplicate, compact)]]

This is displayed as:

> [\#69](/ticket/69 "Add orientation to 1D plots") , [\#202](/ticket/202 "Fix auto build of sphinx documentation") , [\#207](/ticket/207 "Batch fitting does not display the correct data") , [\#258](/ticket/258 "Windows installer problems when previous versions are not uninstalled") , [\#343](/ticket/343 "SESANS data loader") , [\#369](/ticket/369 "clean up ImageViewer interface") , [\#380](/ticket/380 "Build number is still 1 in installer version") , [\#388](/ticket/388 "Need BUMPS usage documentation") , [\#403](/ticket/403 "Two "Fitting" menus") , [\#415](/ticket/415 "Save Project and Save Analysis don't open on double clicking") , [\#537](/ticket/537 "Magnetic sld not implemented for python models") , [\#630](/ticket/630 "rev-parse problem when running from non-git/unitilized directory") , [\#655](/ticket/655 "Polydispersity array doesn't work") , [\#739](/ticket/739 "Load project issues") , [\#748](/ticket/748 "plug-in model unit tests from python shell not always working?") , [\#752](/ticket/752 ""compute" button still not working") , [\#755](/ticket/755 "S(q) models should not have scale and background parameters added") , [\#781](/ticket/781 "blank fit page when selecting old style plugin after reload") , [\#831](/ticket/831 "only process ticket updates from checkin messages when merged to master") , [\#863](/ticket/863 "Load Plugin error") , [\#899](/ticket/899 "Igor Reader q calculation") , [\#904](/ticket/904 "Separated P(Q) and S(Q) not updated when model changes") , [\#944](/ticket/944 "non fitting or derived parameters in models") , [\#954](/ticket/954 "cross check dll/opencl/python polydispersity and orientation results") , [\#964](/ticket/964 "use Si from cephes") , [\#1101](/ticket/1101 "Batch results page not displaying polydispersity values") , [\#1119](/ticket/1119 "external calls to sasmodels needing beta(Q)") , [\#1127](/ticket/1127 "File Loader is not loading valid NXcanSAS") , [\#1168](/ticket/1168 "Create a separate Teixeira Fractal Structure Factor") , [\#1181](/ticket/1181 "Add FitPage name to Graph Title") , [\#1189](/ticket/1189 "some magnetic parameters need to be hidden for multiplicity models") , [\#1260](/ticket/1260 "Provide enhanced plugin testing in GUI") , [\#1261](/ticket/1261 "Default parameters for RPA model are generating an invalid example plot")

Finally, if you wish to receive only the number of defects that match the query, use the `    ` count `    ` parameter.

    [[TicketQuery(version=0.6|0.7&resolution=duplicate, count)]]

This is displayed as:

> 33

### Customizing the *table* format

You can also customize the columns displayed in the table format ( *format=table* ) by using *col≤field\>* - you can specify multiple fields and what order they are displayed by placing pipes ( `     |    ` ) between the columns like below:

    [[TicketQuery(max=3,status=closed,order=id,desc=1,format=table,col=resolution|summary|owner|reporter)]]

This is displayed as:

Results (1 - 3 of 780)
----------------------

1 [2](http://trac.sasview.org/query?status=closed&max=3&page=2&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 2") [3](http://trac.sasview.org/query?status=closed&max=3&page=3&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 3") [4](http://trac.sasview.org/query?status=closed&max=3&page=4&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 4") [5](http://trac.sasview.org/query?status=closed&max=3&page=5&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 5") [6](http://trac.sasview.org/query?status=closed&max=3&page=6&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 6") [7](http://trac.sasview.org/query?status=closed&max=3&page=7&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 7") [8](http://trac.sasview.org/query?status=closed&max=3&page=8&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 8") [9](http://trac.sasview.org/query?status=closed&max=3&page=9&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 9") [10](http://trac.sasview.org/query?status=closed&max=3&page=10&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 10") [11](http://trac.sasview.org/query?status=closed&max=3&page=11&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 11") [→](/query?status=closed&max=3&page=2&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Next Page")

| [Ticket](http://trac.sasview.org/query?status=closed&max=3&col=id&col=resolution&col=summary&col=owner&col=reporter&order=id "Sort by Ticket (ascending)") | [Resolution](http://trac.sasview.org/query?status=closed&max=3&col=id&col=resolution&col=summary&col=owner&col=reporter&order=resolution "Sort by Resolution (ascending)") | [Summary](http://trac.sasview.org/query?status=closed&max=3&col=id&col=resolution&col=summary&col=owner&col=reporter&order=summary "Sort by Summary (ascending)") | [Owner](http://trac.sasview.org/query?status=closed&max=3&col=id&col=resolution&col=summary&col=owner&col=reporter&order=owner "Sort by Owner (ascending)") | [Reporter](http://trac.sasview.org/query?status=closed&max=3&col=id&col=resolution&col=summary&col=owner&col=reporter&order=reporter "Sort by Reporter (ascending)") |
|------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [\#1262](/ticket/1262 "View ticket")                                                                                                                       | fixed                                                                                                                                                                      | [Recreate missing mailing list archives from personal mailbox](/ticket/1262 "View ticket")                                                                        | ajj                                                                                                                                                         | ajj                                                                                                                                                                  |
| [\#1261](/ticket/1261 "View ticket")                                                                                                                       | duplicate                                                                                                                                                                  | [Default parameters for RPA model are generating an invalid example plot](/ticket/1261 "View ticket")                                                             |                                                                                                                                                             | smk78                                                                                                                                                                |
| [\#1260](/ticket/1260 "View ticket")                                                                                                                       | duplicate                                                                                                                                                                  | [Provide enhanced plugin testing in GUI](/ticket/1260 "View ticket")                                                                                              |                                                                                                                                                             | smk78                                                                                                                                                                |

1 [2](http://trac.sasview.org/query?status=closed&max=3&page=2&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 2") [3](http://trac.sasview.org/query?status=closed&max=3&page=3&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 3") [4](http://trac.sasview.org/query?status=closed&max=3&page=4&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 4") [5](http://trac.sasview.org/query?status=closed&max=3&page=5&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 5") [6](http://trac.sasview.org/query?status=closed&max=3&page=6&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 6") [7](http://trac.sasview.org/query?status=closed&max=3&page=7&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 7") [8](http://trac.sasview.org/query?status=closed&max=3&page=8&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 8") [9](http://trac.sasview.org/query?status=closed&max=3&page=9&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 9") [10](http://trac.sasview.org/query?status=closed&max=3&page=10&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 10") [11](http://trac.sasview.org/query?status=closed&max=3&page=11&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Page 11") [→](/query?status=closed&max=3&page=2&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Next Page")

Full rows

In *table* format you can also have full rows by using *rows≤field\>* like below:

    [[TicketQuery(max=3,status=closed,order=id,desc=1,format=table,col=resolution|summary|owner|reporter,rows=description)]]

This is displayed as:

Results (1 - 3 of 780)
----------------------

1 [2](http://trac.sasview.org/query?status=closed&max=3&page=2&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 2") [3](http://trac.sasview.org/query?status=closed&max=3&page=3&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 3") [4](http://trac.sasview.org/query?status=closed&max=3&page=4&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 4") [5](http://trac.sasview.org/query?status=closed&max=3&page=5&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 5") [6](http://trac.sasview.org/query?status=closed&max=3&page=6&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 6") [7](http://trac.sasview.org/query?status=closed&max=3&page=7&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 7") [8](http://trac.sasview.org/query?status=closed&max=3&page=8&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 8") [9](http://trac.sasview.org/query?status=closed&max=3&page=9&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 9") [10](http://trac.sasview.org/query?status=closed&max=3&page=10&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 10") [11](http://trac.sasview.org/query?status=closed&max=3&page=11&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 11") [→](/query?status=closed&max=3&page=2&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Next Page")

<table><colgroup><col style="width: 20%" /><col style="width: 20%" /><col style="width: 20%" /><col style="width: 20%" /><col style="width: 20%" /></colgroup><thead><tr class="header"><th><a href="http://trac.sasview.org/query?status=closed&amp;max=3&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=id&amp;row=description" title="Sort by Ticket (ascending)">Ticket</a></th><th><a href="http://trac.sasview.org/query?status=closed&amp;max=3&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=resolution&amp;row=description" title="Sort by Resolution (ascending)">Resolution</a></th><th><a href="http://trac.sasview.org/query?status=closed&amp;max=3&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=summary&amp;row=description" title="Sort by Summary (ascending)">Summary</a></th><th><a href="http://trac.sasview.org/query?status=closed&amp;max=3&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=owner&amp;row=description" title="Sort by Owner (ascending)">Owner</a></th><th><a href="http://trac.sasview.org/query?status=closed&amp;max=3&amp;col=id&amp;col=resolution&amp;col=summary&amp;col=owner&amp;col=reporter&amp;order=reporter&amp;row=description" title="Sort by Reporter (ascending)">Reporter</a></th></tr></thead><tbody><tr class="odd"><td><a href="/ticket/1262" title="View ticket">#1262</a></td><td>fixed</td><td><a href="/ticket/1262" title="View ticket">Recreate missing mailing list archives from personal mailbox</a></td><td>ajj</td><td>ajj</td></tr><tr class="even"><td>Description</td><td><p>Mail archives haven't been working since 2017. In order to recreate them, need to search/process personal mailbox to get all the messages into mbox format to then be uploaded and run through the mailman archiver.</p></td><td></td><td></td><td></td></tr><tr class="odd"><td><a href="/ticket/1261" title="View ticket">#1261</a></td><td>duplicate</td><td><a href="/ticket/1261" title="View ticket">Default parameters for RPA model are generating an invalid example plot</a></td><td></td><td>smk78</td></tr><tr class="even"><td>Description</td><td><p>The default parameters for the RPA model are generating an invalid example 1D plot in the model documentation.</p></td><td></td><td></td><td></td></tr><tr class="odd"><td><a href="/ticket/1260" title="View ticket">#1260</a></td><td>duplicate</td><td><a href="/ticket/1260" title="View ticket">Provide enhanced plugin testing in GUI</a></td><td></td><td>smk78</td></tr><tr class="even"><td>Description</td><td><p>Carried forward from <a href="http://trac.sasview.org/ticket/668" title="defect: Update plugin model documentation and testing (closed: fixed)">#668</a> :</p><p>The run_one() and compare.main() functions are currently only implemented in the developer version of SasView.</p><p>They could be implemented in the release version and provided as menu bar options (eg, &quot;Compare&quot;, &quot;Compare Random&quot; and &quot;Show Help&quot;) to augment the complicated command line usage described in the docs.</p></td><td></td><td></td><td></td></tr></tbody></table>

1 [2](http://trac.sasview.org/query?status=closed&max=3&page=2&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 2") [3](http://trac.sasview.org/query?status=closed&max=3&page=3&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 3") [4](http://trac.sasview.org/query?status=closed&max=3&page=4&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 4") [5](http://trac.sasview.org/query?status=closed&max=3&page=5&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 5") [6](http://trac.sasview.org/query?status=closed&max=3&page=6&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 6") [7](http://trac.sasview.org/query?status=closed&max=3&page=7&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 7") [8](http://trac.sasview.org/query?status=closed&max=3&page=8&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 8") [9](http://trac.sasview.org/query?status=closed&max=3&page=9&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 9") [10](http://trac.sasview.org/query?status=closed&max=3&page=10&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 10") [11](http://trac.sasview.org/query?status=closed&max=3&page=11&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id&row=description "Page 11") [→](/query?status=closed&max=3&page=2&col=id&col=resolution&col=summary&col=owner&col=reporter&desc=1&order=id "Next Page")

### Query Language

`     query:    ` [TracLinks](TracLinks) and the `     [[TicketQuery]]    ` macro both use a mini "query language" for specifying query filters. Basically, the filters are separated by ampersands ( `     &    ` ). Each filter then consists of the ticket field name, an operator, and one or more values. More than one value are separated by a pipe ( `     |    ` ), meaning that the filter matches any of the values. To include a literal `     &    ` or `     |    ` in a value, escape the character with a backslash ( `     \    ` ).

The available operators are:

|                         |                                                      |
|-------------------------|------------------------------------------------------|
| **`        =       `**  | the field content exactly matches one of the values  |
| **`        ~=       `** | the field content contains one or more of the values |
| **`        ^=       `** | the field content starts with one of the values      |
| **`        $=       `** | the field content ends with one of the values        |

All of these operators can also be negated:

|                          |                                                         |
|--------------------------|---------------------------------------------------------|
| **`        !=       `**  | the field content matches none of the values            |
| **`        !~=       `** | the field content does not contain any of the values    |
| **`        !^=       `** | the field content does not start with any of the values |
| **`        !$=       `** | the field content does not end with any of the values   |

The date fields `     created    ` and `     modified    ` can be constrained by using the `     =    ` operator and specifying a value containing two dates separated by two dots ( `     ..    ` ). Either end of the date range can be left empty, meaning that the corresponding end of the range is open. The date parser understands a few natural date specifications like \"3 weeks ago\", \"last month\" and \"now\", as well as Bugzilla-style date specifications like \"1d\", \"2w\", \"3m\" or \"4y\" for 1 day, 2 weeks, 3 months and 4 years, respectively. Spaces in date specifications can be left out to avoid having to quote the query string.

|                                                     |                                                            |
|-----------------------------------------------------|------------------------------------------------------------|
| **`        created=2007-01-01..2008-01-01       `** | query tickets created in 2007                              |
| **`        created=lastmonth..thismonth       `**   | query tickets created during the previous month            |
| **`        modified=1weekago..       `**            | query tickets that have been modified in the last week     |
| **`        modified=..30daysago       `**           | query tickets that have been inactive for the last 30 days |

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [TracTickets](TracTickets) , [TracReports](TracReports) , [TracGuide](TracGuide)
