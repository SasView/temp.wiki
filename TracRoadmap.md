\<html\>\<body\>\<h1 id=\"TheTracRoadmap\"\>The Trac Roadmap\</h1\>

\<div class=\"wiki-toc\"\>\<h4\>Table of Contents\</h4\>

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

\</div\>

The roadmap provides a view on the [ticket system](TracTickets) that
helps planning and managing the future development of a project.

\<h2 id=\"TheRoadmapView\"\>The Roadmap View\</h2\>

Basically, the roadmap is just a list of future milestones. You can add
a description to milestones (using [WikiFormatting](WikiFormatting) )
describing main objectives, for example. In addition, tickets targeted
for a milestone are aggregated, and the ratio between active and
resolved tickets is displayed as a milestone progress bar. It is
possible to further [\<span class=\"icon\"\>​\</span\>customise the
ticket
grouping](http://trac.edgewall.org/intertrac/TracRoadmapCustomGroups "TracRoadmapCustomGroups in Trac project trac")
and have multiple ticket statuses shown on the progress bar.

The roadmap can be filtered to show or hide *completed milestones* and
*milestones with no due date* . In the case that both *show completed
milestones* and *hide milestones with no due date* are selected,
*completed* milestones with no due date \<span
class=\"underline\"\>will\</span\> be shown.

\<h2 id=\"TheMilestoneView\"\>The Milestone View\</h2\>

You can add a description for each milestone (using
[WikiFormatting](WikiFormatting) ) describing main objectives, for
example. In addition, tickets targeted for a milestone are aggregated,
and the ratio between active and resolved tickets is displayed as a
milestone progress bar. It is possible to further [\<span
class=\"icon\"\>​\</span\>customise the ticket
grouping](http://trac.edgewall.org/intertrac/TracRoadmapCustomGroups "TracRoadmapCustomGroups in Trac project trac")
and have multiple ticket statuses shown on the progress bar.

It is possible to drill down into this simple statistic by viewing the
individual milestone pages. By default, the active/resolved ratio will
be grouped and displayed by component. You can also regroup the status
by other criteria, such as ticket owner or severity. Ticket numbers are
linked to [custom queries](TracQuery) listing corresponding tickets.

\<h2 id=\"RoadmapAdministration\"\>Roadmap Administration\</h2\>

With appropriate permissions it is possible to add, modify and remove
milestones using either the web interface (roadmap and milestone pages),
web administration interface or by using \<tt\>trac-admin\</tt\>.

**Note:** Milestone descriptions can not currently be edited using
\'trac-admin\'.

\<h2 id=\"iCalendarSupport\"\>iCalendar Support\</h2\>

The Roadmap supports the [\<span
class=\"icon\"\>​\</span\>iCalendar](http://www.ietf.org/rfc/rfc2445.txt)
format to keep track of planned milestones and related tickets from your
favorite calendar software. Many calendar applications support the
iCalendar specification including

-   [\<span class=\"icon\"\>​\</span\>Apple
    iCal](http://www.apple.com/ical/) for Mac OS X
-   the cross-platform [\<span class=\"icon\"\>​\</span\>Mozilla
    Calendar](http://www.mozilla.org/projects/calendar/)
-   [\<span
    class=\"icon\"\>​\</span\>Chandler](http://chandlerproject.org)
-   [\<span
    class=\"icon\"\>​\</span\>Korganizer](http://kontact.kde.org/korganizer/)
    (the calendar application of the [\<span
    class=\"icon\"\>​\</span\>KDE](http://www.kde.org/) project)
-   [\<span
    class=\"icon\"\>​\</span\>Evolution](http://www.novell.com/de-de/products/desktop/features/evolution.html)
    also support iCalendar
-   [\<span class=\"icon\"\>​\</span\>Microsoft
    Outlook](http://office.microsoft.com/en-us/outlook/) can also read
    iCalendar files (it appears as a new static calendar in Outlook)
-   [\<span class=\"icon\"\>​\</span\>Google
    Calendar](https://www.google.com/calendar/)

To subscribe to the roadmap, copy the iCalendar link from the roadmap
(found at the bottom of the page) and choose the \"Subscribe to remote
calendar\" action (or similar) of your calendar application, and insert
the URL just copied.

**Note:** For tickets to be included in the calendar as tasks, you need
to be logged in when copying the link. You will only see tickets
assigned to yourself, and associated with a milestone.

**Note:** To include the milestones in Google Calendar you might need to
rewrite the URL.

    RewriteEngine on
    RewriteRule ([^/.]+)/roadmap/([^/.]+)/ics /$1/roadmap?user=$2&format=ics

More information about iCalendar can be found at [\<span
class=\"icon\"\>​\</span\>Wikipedia](http://en.wikipedia.org/wiki/ICalendar)
.

\<hr /\>

See also: [TracTickets](TracTickets) , [TracReports](TracReports) ,
[TracQuery](TracQuery) , [\<span
class=\"icon\"\>​\</span\>TracRoadmapCustomGroups](http://trac.edgewall.org/intertrac/TracRoadmapCustomGroups "TracRoadmapCustomGroups in Trac project trac")

\</body\>\</html\>
