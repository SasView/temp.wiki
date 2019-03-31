The Trac Wiki System
====================

Table of Contents

-   [Index](TracGuide.md)
-   [Installation](TracInstall.md)
-   [Customization](TracInterfaceCustomization.md)
-   [Plugins](TracPlugins.md)
-   [Upgrading](TracUpgrade.md)
-   [Configuration](TracIni.md)
-   [Administration](TracAdmin.md)
-   [Backup](TracBackup.md)
-   [Logging](TracLogging.md)
-   [Permissions](TracPermissions.md)
-   [The Wiki](TracWiki.md)
-   [Wiki Formatting](WikiFormatting.md)
-   [Timeline](TracTimeline.md)
-   [Repository Browser](TracBrowser.md)
-   [Revision Log](TracRevisionLog.md)
-   [Changesets](TracChangeset.md)
-   [Tickets](TracTickets.md)
-   [Workflow](TracWorkflow.md)
-   [Roadmap](TracRoadmap.md)
-   [Ticket Queries](TracQuery.md)
-   [Batch Modify](TracBatchModify.md)
-   [Reports](TracReports.md)
-   [RSS Support](TracRss.md)
-   [Notification](TracNotification.md)

Trac has a built-in wiki system which you can use for organizing
knowledge and information in a very flexible way by [creating
pages](WikiNewPage.md) containing an intuitive and easy to learn textual
markup. This text markup is also used in all other parts of the system,
not only in [wiki pages](TitleIndex.md) , but also in
[ticket](TracTickets.md) description and comments, [check-in log
messages](TracChangeset.md) , [milestone](TracRoadmap.md) descriptions
and [report](TracReports.md) descriptions, even in third-party
extensions. It allows for formatted text and hyperlinks in and between
all Trac modules.

Editing wiki text is easy, using any web browser and a simple
[formatting system](WikiFormatting.md) , rather than more complex markup
languages like HTML. The reasoning behind its design is that HTML, with
its large collection of nestable tags, is too complicated to allow
fast-paced editing, and distracts from the actual content of the pages.
Note though that Trac also supports [HTML](WikiHtml.md) ,
[reStructuredText](WikiRestructuredText.md) and
[​Textile](http://www.textism.com/tools/textile/) as alternative markup
formats, which can eventually be used in parts of a page (so called wiki
"blocks").

The main goal of the wiki is to make editing text easier and *encourage*
people to contribute and annotate text content for a project. Trac also
provides a simple toolbar to make formatting text even easier, and
supports the [​universal edit
button](http://universaleditbutton.org/Universal_Edit_Button) of your
browser.

The wiki itself does not enforce any structure, but rather resembles a
stack of empty sheets of paper, where you can organize information and
documentation as you see fit, and later reorganize if necessary. As
contributing to a wiki is essentially building hypertext, general advice
regarding HTML authoring apply here as well. For example, the *[​Style
Guide for online hypertext](http://www.w3.org/Provider/Style)* explains
how to think about the [​overall structure of a
work](http://www.w3.org/Provider/Style/Structure.html) and how to
organize information [​within each
document](http://www.w3.org/Provider/Style/WithinDocument.html) . One of
the most important tip is "make your HTML page such that you can read it
even if you don\'t follow any links."

Learn more about:

-   [WikiFormatting](WikiFormatting.md) rules, including advanced topics
    like [WikiMacros](WikiMacros.md) and
    [WikiProcessors](WikiProcessors.md)
-   How to use [WikiPageNames](WikiPageNames.md) and other forms of
    [TracLinks](TracLinks.md) which are used to refer in a precise way
    to any resource within Trac

If you want to practice editing, please use the [SandBox](SandBox.md) .
Note that not all Trac wikis are editable by anyone, this depends on the
local policy; check with your Trac administrators.

Before saving your changes, you can *Preview* the page or *Review the
Changes* you\'ve made. You can get an automatic preview of the
formatting as you type when you activate the *Edit Side-by-side* mode
(you have to Preview the page for the setting to take effect). *There is
a [configurable
delay](http://trac.sasview.org/wiki/TracIni#trac-section) between when
you make your edit and when the automatic preview will update.*

Some more information about wikis on the web:

-   A definition of [​Wiki](http://wikipedia.org/wiki/Wiki) , in a
    famous wiki encyclopedia
-   The [​History](http://c2.com/cgi/wiki?WikiHistory) of the original
    wiki
-   A wiki page explaining [​why wiki
    works](http://www.usemod.com/cgi-bin/mb.pl?WhyWikiWorks)

------------------------------------------------------------------------

See also: [TracGuide](TracGuide.md)
