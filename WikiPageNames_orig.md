Wiki Page Names {#WikiPageNames}
===============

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

Wiki page names commonly use the [CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki} convention. Within wiki text, any word in [CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki} automatically becomes a hyperlink to the wiki page with that name.

[CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki} page names must follow these rules:

1.  The name must consist of **alphabetic characters only**. No digits, spaces, punctuation, or underscores are allowed.
2.  A name must have at least two capital letters.
3.  The first character must be capitalized.
4.  Every capital letter must be followed by one or more lower-case letters.
5.  The use of slash ( / ) is permitted in page names (possibly representing a hierarchy).

If you want to create a wiki page that doesn\'t follow [CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki} rules you can use the following syntax:

``` {.wiki}
 * [wiki:Wiki_page], [wiki:ISO9000],
   and with a label: [wiki:ISO9000 ISO 9000 standard]
 * [wiki:"Space Matters"]
   and with a label: [wiki:"Space Matters" all about white space]
 * or simply: ["WikiPageName"]s
 * even better, the new [[WikiCreole link style]]
   and with a label: [[WikiCreole link style|WikiCreole style links]]
```

This will be rendered as:

-   [Wiki\_page?](http://trac.sasview.org/wiki/Wiki_page){.missing .wiki}, [ISO9000?](http://trac.sasview.org/wiki/ISO9000){.missing .wiki}, and with a label: [ISO 9000 standard?](http://trac.sasview.org/wiki/ISO9000){.missing .wiki}
-   [Space Matters?](http://trac.sasview.org/wiki/Space%20Matters){.missing .wiki} *(that page name embeds space characters)* and with a label: [all about white space?](http://trac.sasview.org/wiki/Space%20Matters){.missing .wiki}
-   or simply: [WikiPageName?](http://trac.sasview.org/wiki/WikiPageName){.missing .wiki}s *(old MoinMoin\'s internal free links style)*
-   even better, the new [WikiCreole link style?](http://trac.sasview.org/wiki/WikiCreole%20link%20style){.missing .wiki} and with a label: [WikiCreole style links?](http://trac.sasview.org/wiki/WikiCreole%20link%20style){.missing .wiki} *(since 0.12, also now adopted by MoinMoin)*

Starting with Trac 0.11, it\'s also possible to link to a specific *version* of a Wiki page, as you would do for a specific version of a file, for example: [WikiStart\@1](http://trac.sasview.org/wiki/WikiStart?version=1){.wiki}.

You can also prevent a [CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki} name to be interpreted as a [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki}, by quoting it. See [TracLinks\#EscapingLinks](http://trac.sasview.org/wiki/TracLinks#EscapingLinks){.wiki}.

As visible in the example above, one can also append an anchor to a Wiki page name, in order to link to a specific section within that page. The anchor can easily be seen by hovering the mouse over a section heading, then clicking on the ¶ sign that appears at its end. The anchor is usually generated automatically, but it\'s also possible to specify it explicitly: see [WikiFormatting\#using-explicit-id-in-heading](http://trac.sasview.org/wiki/WikiFormatting#using-explicit-id-in-heading){.wiki}.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [WikiNewPage](http://trac.sasview.org/wiki/WikiNewPage){.wiki}, [WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki}, [TracWiki](http://trac.sasview.org/wiki/TracWiki){.wiki}, [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki}
