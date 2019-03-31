Using RSS with Trac {#UsingRSSwithTrac}
===================

::: {.wiki-toc}
#### Table of Contents

-   [Index](TracGuide){.False}
-   [Installation](TracInstall){.False}
-   [Customization](TracInterfaceCustomization){.False}
-   [Plugins](TracPlugins){.False}
-   [Upgrading](TracUpgrade){.False}
-   [Configuration](TracIni){.False}
-   [Administration](TracAdmin){.False}
-   [Backup](TracBackup){.False}
-   [Logging](TracLogging){.False}
-   [Permissions](TracPermissions){.False}
-   [The Wiki](TracWiki){.False}
-   [Wiki Formatting](WikiFormatting){.False}
-   [Timeline](TracTimeline){.False}
-   [Repository Browser](TracBrowser){.False}
-   [Revision Log](TracRevisionLog){.False}
-   [Changesets](TracChangeset){.False}
-   [Tickets](TracTickets){.False}
-   [Workflow](TracWorkflow){.False}
-   [Roadmap](TracRoadmap){.False}
-   [Ticket Queries](TracQuery){.False}
-   [Batch Modify](TracBatchModify){.False}
-   [Reports](TracReports){.False}
-   [RSS Support](TracRss){.False}
-   [Notification](TracNotification){.False}
:::

Several of the Trac modules support content syndication using the RSS
(Really Simple Syndication) XML format. Using the RSS subscription
feature in Trac, you can easily monitor progress of the project, a set
of issues or even changes to a single file.

Trac supports RSS feeds in:

-   [TracTimeline](TracTimeline){.wiki} --- Use the RSS feed to
    **subscribe to project events** .\
    Monitor overall project progress in your favorite RSS reader.
-   [TracTickets](TracTickets){.wiki} ,
    [TracReports](TracReports){.wiki} , and
    [TracQuery](TracQuery){.wiki} --- Allows syndication of report and
    ticket query results.\
    Be notified about important and relevant issue tickets.
-   [TracBrowser](TracBrowser){.wiki} and
    [TracRevisionLog](TracRevisionLog){.wiki} --- Syndication of file
    changes.\
    Stay up to date with changes to a specific file or directory.

How to access RSS data {#HowtoaccessRSSdata}
----------------------

Anywhere in Trac where RSS is available, you should find a small orange
**XML** icon, typically placed at the bottom of the page. Clicking the
icon will access the RSS feed for that specific resource.

**Note:** Different modules provide different data in their RSS feeds.
Usually, the syndicated information corresponds to the current view. For
example, if you click the RSS link on a report page, the feed will be
based on that report. It might be explained by thinking of the RSS feeds
as an *alternate view of the data currently displayed* .

Links {#Links}
-----

-   *Specifications:*
    -   [[ ​ ]{.icon}
        http://blogs.law.harvard.edu/tech/rss](http://blogs.law.harvard.edu/tech/rss){.ext-link}
        --- RSS 2.0 Specification

<!-- -->

-   *Multi-platform RSS readers:*
    -   [[ ​ ]{.icon}
        http://www.rssowl.org/](http://www.rssowl.org/){.ext-link} ---
        Open source, Eclipse-based, RSS reader for Linux, Mac and
        Windows systems that supports https and authenticated feeds.

<!-- -->

-   *Linux/BSD/\*n\*x systems:*
    -   [[ ​ ]{.icon}
        http://liferea.sourceforge.net/](http://liferea.sourceforge.net/){.ext-link}
        --- Open source GTK2 RSS Reader for Linux
    -   [[ ​ ]{.icon}
        Akregator](http://akregator.sourceforge.net/){.ext-link} ---
        Open source KDE RSS Reader (part of KDE-PIM)

<!-- -->

-   *Mac OS X systems:*
    -   [[ ​ ]{.icon}
        http://ranchero.com/netnewswire/](http://ranchero.com/netnewswire/){.ext-link}
        --- An excellent RSS reader for Mac OS X (has both free and pay
        versions)
    -   [[ ​ ]{.icon}
        http://www.utsire.com/shrook/](http://www.utsire.com/shrook/){.ext-link}
        --- An RSS reader for Max OS X that supports https (even with
        self signed certificates) and authenticated feeds.
    -   [[ ​ ]{.icon}
        http://vienna-rss.sourceforge.net/](http://vienna-rss.sourceforge.net/){.ext-link}
        --- Open source Feed Reader for Mac OS X with smart folders
        support
    -   [[ ​ ]{.icon}
        http://www.mesadynamics.com/Tickershock.html](http://www.mesadynamics.com/Tickershock.html){.ext-link}
        --- Non-intrusive \"news ticker\" style RSS reader for Mac OS X

<!-- -->

-   *Windows systems:*
    -   [[ ​ ]{.icon}
        http://www.rssreader.com/](http://www.rssreader.com/){.ext-link}
        --- Free and powerful RSS Reader for Windows
    -   [[ ​ ]{.icon}
        http://www.sharpreader.net/](http://www.sharpreader.net/){.ext-link}
        --- A free RSS Reader written in .NET for Windows

<!-- -->

-   *Firefox:*
    -   [[ ​ ]{.icon}
        http://www.mozilla.org/products/firefox/](http://www.mozilla.org/products/firefox/){.ext-link}
        --- Mozilla Firefox features plenty [[ ​ ]{.icon}
        add-ons](https://addons.mozilla.org/en-US/firefox/search/?q=rss&appver=&platform=){.ext-link}
        for supporting RSS

------------------------------------------------------------------------

See also: [TracGuide](TracGuide){.wiki} ,
[TracTimeline](TracTimeline){.wiki} , [TracReports](TracReports){.wiki}
, [TracBrowser](TracBrowser){.wiki}
