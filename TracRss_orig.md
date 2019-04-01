Using RSS with Trac {#UsingRSSwithTrac}
===================

::: {.wiki-toc}
#### Table of Contents

-   [Index](http://trac.sasview.org/wiki/TracGuide){.False}
-   [Installation](http://trac.sasview.org/wiki/TracInstall){.False}
-   [Customization](http://trac.sasview.org/wiki/TracInterfaceCustomization){.False}
-   [Plugins](http://trac.sasview.org/wiki/TracPlugins){.False}
-   [Upgrading](http://trac.sasview.org/wiki/TracUpgrade){.False}
-   [Configuration](http://trac.sasview.org/wiki/TracIni){.False}
-   [Administration](http://trac.sasview.org/wiki/TracAdmin){.False}
-   [Backup](http://trac.sasview.org/wiki/TracBackup){.False}
-   [Logging](http://trac.sasview.org/wiki/TracLogging){.False}
-   [Permissions](http://trac.sasview.org/wiki/TracPermissions){.False}
-   [The Wiki](http://trac.sasview.org/wiki/TracWiki){.False}
-   [Wiki Formatting](http://trac.sasview.org/wiki/WikiFormatting){.False}
-   [Timeline](http://trac.sasview.org/wiki/TracTimeline){.False}
-   [Repository Browser](http://trac.sasview.org/wiki/TracBrowser){.False}
-   [Revision Log](http://trac.sasview.org/wiki/TracRevisionLog){.False}
-   [Changesets](http://trac.sasview.org/wiki/TracChangeset){.False}
-   [Tickets](http://trac.sasview.org/wiki/TracTickets){.False}
-   [Workflow](http://trac.sasview.org/wiki/TracWorkflow){.False}
-   [Roadmap](http://trac.sasview.org/wiki/TracRoadmap){.False}
-   [Ticket Queries](http://trac.sasview.org/wiki/TracQuery){.False}
-   [Batch Modify](http://trac.sasview.org/wiki/TracBatchModify){.False}
-   [Reports](http://trac.sasview.org/wiki/TracReports){.False}
-   [RSS Support](http://trac.sasview.org/wiki/TracRss){.False}
-   [Notification](http://trac.sasview.org/wiki/TracNotification){.False}
:::

Several of the Trac modules support content syndication using the RSS (Really Simple Syndication) XML format. Using the RSS subscription feature in Trac, you can easily monitor progress of the project, a set of issues or even changes to a single file.

Trac supports RSS feeds in:

-   [TracTimeline](http://trac.sasview.org/wiki/TracTimeline){.wiki} --- Use the RSS feed to **subscribe to project events**.\
    Monitor overall project progress in your favorite RSS reader.
-   [TracTickets](http://trac.sasview.org/wiki/TracTickets){.wiki}, [TracReports](http://trac.sasview.org/wiki/TracReports){.wiki}, and [TracQuery](http://trac.sasview.org/wiki/TracQuery){.wiki} --- Allows syndication of report and ticket query results.\
    Be notified about important and relevant issue tickets.
-   [TracBrowser](http://trac.sasview.org/wiki/TracBrowser){.wiki} and [TracRevisionLog](http://trac.sasview.org/wiki/TracRevisionLog){.wiki} --- Syndication of file changes.\
    Stay up to date with changes to a specific file or directory.

How to access RSS data {#HowtoaccessRSSdata}
----------------------

Anywhere in Trac where RSS is available, you should find a small orange **XML** icon, typically placed at the bottom of the page. Clicking the icon will access the RSS feed for that specific resource.

**Note:** Different modules provide different data in their RSS feeds. Usually, the syndicated information corresponds to the current view. For example, if you click the RSS link on a report page, the feed will be based on that report. It might be explained by thinking of the RSS feeds as an *alternate view of the data currently displayed*.

Links {#Links}
-----

-   *Specifications:*
    -   [[​]{.icon}http://blogs.law.harvard.edu/tech/rss](http://blogs.law.harvard.edu/tech/rss){.ext-link} --- RSS 2.0 Specification

<!-- -->

-   *Multi-platform RSS readers:*
    -   [[​]{.icon}http://www.rssowl.org/](http://www.rssowl.org/){.ext-link} --- Open source, Eclipse-based, RSS reader for Linux, Mac and Windows systems that supports https and authenticated feeds.

<!-- -->

-   *Linux/BSD/\*n\*x systems:*
    -   [[​]{.icon}http://liferea.sourceforge.net/](http://liferea.sourceforge.net/){.ext-link} --- Open source GTK2 RSS Reader for Linux
    -   [[​]{.icon}Akregator](http://akregator.sourceforge.net/){.ext-link} --- Open source KDE RSS Reader (part of KDE-PIM)

<!-- -->

-   *Mac OS X systems:*
    -   [[​]{.icon}http://ranchero.com/netnewswire/](http://ranchero.com/netnewswire/){.ext-link} --- An excellent RSS reader for Mac OS X (has both free and pay versions)
    -   [[​]{.icon}http://www.utsire.com/shrook/](http://www.utsire.com/shrook/){.ext-link} --- An RSS reader for Max OS X that supports https (even with self signed certificates) and authenticated feeds.
    -   [[​]{.icon}http://vienna-rss.sourceforge.net/](http://vienna-rss.sourceforge.net/){.ext-link} --- Open source Feed Reader for Mac OS X with smart folders support
    -   [[​]{.icon}http://www.mesadynamics.com/Tickershock.html](http://www.mesadynamics.com/Tickershock.html){.ext-link} --- Non-intrusive \"news ticker\" style RSS reader for Mac OS X

<!-- -->

-   *Windows systems:*
    -   [[​]{.icon}http://www.rssreader.com/](http://www.rssreader.com/){.ext-link} --- Free and powerful RSS Reader for Windows
    -   [[​]{.icon}http://www.sharpreader.net/](http://www.sharpreader.net/){.ext-link} --- A free RSS Reader written in .NET for Windows

<!-- -->

-   *Firefox:*
    -   [[​]{.icon}http://www.mozilla.org/products/firefox/](http://www.mozilla.org/products/firefox/){.ext-link} --- Mozilla Firefox features plenty [[​]{.icon}add-ons](https://addons.mozilla.org/en-US/firefox/search/?q=rss&appver=&platform=){.ext-link} for supporting RSS

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [TracGuide](http://trac.sasview.org/wiki/TracGuide){.wiki}, [TracTimeline](http://trac.sasview.org/wiki/TracTimeline){.wiki}, [TracReports](http://trac.sasview.org/wiki/TracReports){.wiki}, [TracBrowser](http://trac.sasview.org/wiki/TracBrowser){.wiki}
