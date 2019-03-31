\<html\>\<body\>\<h1 id=\"UsingRSSwithTrac\"\>Using RSS with Trac\</h1\>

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

Several of the Trac modules support content syndication using the RSS
(Really Simple Syndication) XML format. Using the RSS subscription
feature in Trac, you can easily monitor progress of the project, a set
of issues or even changes to a single file.

Trac supports RSS feeds in:

-   [TracTimeline](TracTimeline) --- Use the RSS feed to **subscribe to
    project events** .\<br /\>Monitor overall project progress in your
    favorite RSS reader.
-   [TracTickets](TracTickets) , [TracReports](TracReports) , and
    [TracQuery](TracQuery) --- Allows syndication of report and ticket
    query results.\<br /\>Be notified about important and relevant issue
    tickets.
-   [TracBrowser](TracBrowser) and [TracRevisionLog](TracRevisionLog)
    --- Syndication of file changes.\<br /\>Stay up to date with changes
    to a specific file or directory.

\<h2 id=\"HowtoaccessRSSdata\"\>How to access RSS data\</h2\>

Anywhere in Trac where RSS is available, you should find a small orange
**XML** icon, typically placed at the bottom of the page. Clicking the
icon will access the RSS feed for that specific resource.

**Note:** Different modules provide different data in their RSS feeds.
Usually, the syndicated information corresponds to the current view. For
example, if you click the RSS link on a report page, the feed will be
based on that report. It might be explained by thinking of the RSS feeds
as an *alternate view of the data currently displayed* .

\<h2 id=\"Links\"\>Links\</h2\>

-   *Specifications:*
    -   [\<span
        class=\"icon\"\>​\</span\>http://blogs.law.harvard.edu/tech/rss](http://blogs.law.harvard.edu/tech/rss)
        --- RSS 2.0 Specification

<!-- -->

-   *Multi-platform RSS readers:*
    -   [\<span
        class=\"icon\"\>​\</span\>http://www.rssowl.org/](http://www.rssowl.org/)
        --- Open source, Eclipse-based, RSS reader for Linux, Mac and
        Windows systems that supports https and authenticated feeds.

<!-- -->

-   *Linux/BSD/\*n\*x systems:*
    -   [\<span
        class=\"icon\"\>​\</span\>http://liferea.sourceforge.net/](http://liferea.sourceforge.net/)
        --- Open source GTK2 RSS Reader for Linux
    -   [\<span
        class=\"icon\"\>​\</span\>Akregator](http://akregator.sourceforge.net/)
        --- Open source KDE RSS Reader (part of KDE-PIM)

<!-- -->

-   *Mac OS X systems:*
    -   [\<span
        class=\"icon\"\>​\</span\>http://ranchero.com/netnewswire/](http://ranchero.com/netnewswire/)
        --- An excellent RSS reader for Mac OS X (has both free and pay
        versions)
    -   [\<span
        class=\"icon\"\>​\</span\>http://www.utsire.com/shrook/](http://www.utsire.com/shrook/)
        --- An RSS reader for Max OS X that supports https (even with
        self signed certificates) and authenticated feeds.
    -   [\<span
        class=\"icon\"\>​\</span\>http://vienna-rss.sourceforge.net/](http://vienna-rss.sourceforge.net/)
        --- Open source Feed Reader for Mac OS X with smart folders
        support
    -   [\<span
        class=\"icon\"\>​\</span\>http://www.mesadynamics.com/Tickershock.html](http://www.mesadynamics.com/Tickershock.html)
        --- Non-intrusive \"news ticker\" style RSS reader for Mac OS X

<!-- -->

-   *Windows systems:*
    -   [\<span
        class=\"icon\"\>​\</span\>http://www.rssreader.com/](http://www.rssreader.com/)
        --- Free and powerful RSS Reader for Windows
    -   [\<span
        class=\"icon\"\>​\</span\>http://www.sharpreader.net/](http://www.sharpreader.net/)
        --- A free RSS Reader written in .NET for Windows

<!-- -->

-   *Firefox:*
    -   [\<span
        class=\"icon\"\>​\</span\>http://www.mozilla.org/products/firefox/](http://www.mozilla.org/products/firefox/)
        --- Mozilla Firefox features plenty [\<span
        class=\"icon\"\>​\</span\>add-ons](https://addons.mozilla.org/en-US/firefox/search/?q=rss&appver=&platform=)
        for supporting RSS

\<hr /\>

See also: [TracGuide](TracGuide) , [TracTimeline](TracTimeline) ,
[TracReports](TracReports) , [TracBrowser](TracBrowser)

\</body\>\</html\>
