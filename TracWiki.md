The Trac Wiki System {#TheTracWikiSystem}
====================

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

Trac has a built-in wiki system which you can use for organizing
knowledge and information in a very flexible way by [creating
pages](WikiNewPage){.wiki} containing an intuitive and easy to learn
textual markup. This text markup is also used in all other parts of the
system, not only in [wiki pages](TitleIndex){.wiki} , but also in
[ticket](TracTickets){.wiki} description and comments, [check-in log
messages](TracChangeset){.wiki} , [milestone](TracRoadmap){.wiki}
descriptions and [report](TracReports){.wiki} descriptions, even in
third-party extensions. It allows for formatted text and hyperlinks in
and between all Trac modules.

Editing wiki text is easy, using any web browser and a simple
[formatting system](WikiFormatting){.wiki} , rather than more complex
markup languages like HTML. The reasoning behind its design is that
HTML, with its large collection of nestable tags, is too complicated to
allow fast-paced editing, and distracts from the actual content of the
pages. Note though that Trac also supports [HTML](WikiHtml){.wiki} ,
[reStructuredText](WikiRestructuredText){.wiki} and [[ ​ ]{.icon}
Textile](http://www.textism.com/tools/textile/){.ext-link} as
alternative markup formats, which can eventually be used in parts of a
page (so called wiki "blocks").

The main goal of the wiki is to make editing text easier and *encourage*
people to contribute and annotate text content for a project. Trac also
provides a simple toolbar to make formatting text even easier, and
supports the [[ ​ ]{.icon} universal edit
button](http://universaleditbutton.org/Universal_Edit_Button){.ext-link}
of your browser.

The wiki itself does not enforce any structure, but rather resembles a
stack of empty sheets of paper, where you can organize information and
documentation as you see fit, and later reorganize if necessary. As
contributing to a wiki is essentially building hypertext, general advice
regarding HTML authoring apply here as well. For example, the *[[ ​
]{.icon} Style Guide for online
hypertext](http://www.w3.org/Provider/Style){.ext-link}* explains how to
think about the [[ ​ ]{.icon} overall structure of a
work](http://www.w3.org/Provider/Style/Structure.html){.ext-link} and
how to organize information [[ ​ ]{.icon} within each
document](http://www.w3.org/Provider/Style/WithinDocument.html){.ext-link}
. One of the most important tip is "make your HTML page such that you
can read it even if you don\'t follow any links."

Learn more about:

-   [WikiFormatting](WikiFormatting){.wiki} rules, including advanced
    topics like [WikiMacros](WikiMacros){.wiki} and
    [WikiProcessors](WikiProcessors){.wiki}
-   How to use [WikiPageNames](WikiPageNames){.wiki} and other forms of
    [TracLinks](TracLinks){.wiki} which are used to refer in a precise
    way to any resource within Trac

If you want to practice editing, please use the
[SandBox](SandBox){.wiki} . Note that not all Trac wikis are editable by
anyone, this depends on the local policy; check with your Trac
administrators.

Before saving your changes, you can *Preview* the page or *Review the
Changes* you\'ve made. You can get an automatic preview of the
formatting as you type when you activate the *Edit Side-by-side* mode
(you have to Preview the page for the setting to take effect). *There is
a [configurable
delay](http://trac.sasview.org/wiki/TracIni#trac-section){.wiki} between
when you make your edit and when the automatic preview will update.*

Some more information about wikis on the web:

-   A definition of [[ ​ ]{.icon}
    Wiki](http://wikipedia.org/wiki/Wiki){.ext-link} , in a famous wiki
    encyclopedia
-   The [[ ​ ]{.icon}
    History](http://c2.com/cgi/wiki?WikiHistory){.ext-link} of the
    original wiki
-   A wiki page explaining [[ ​ ]{.icon} why wiki
    works](http://www.usemod.com/cgi-bin/mb.pl?WhyWikiWorks){.ext-link}

------------------------------------------------------------------------

See also: [TracGuide](TracGuide){.wiki}
