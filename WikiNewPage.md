Steps to Add a New Wiki Page {#StepstoAddaNewWikiPage}
============================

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

Note: make sure you actually have the rights to edit wiki pages. If you
don\'t see the **Edit this page** button, read the information relative
to the editing policy for your Trac installation (usually on the front
page [WikiStart](WikiStart){.wiki} ), or contact your local Trac
administrator.

1.  Choose a name for your new page. See
    [WikiPageNames](WikiPageNames){.wiki} for naming conventions.
2.  Edit an existing page (or any other resources that support
    [WikiFormatting](WikiFormatting){.wiki} and add a
    [link](TracLinks){.wiki} to your new page. Save your changes.
3.  Follow the link you created to take you to the new page. Trac will
    display a \"describe PageName here\" message.
4.  Click the \"Edit this page\" button to edit and add content to your
    new page. Save your changes.
5.  All done. Your new page is published.

You can skip the second step by entering the
[CamelCase](CamelCase){.wiki} name of the page in the quick-search field
at the top of the page. But note that the page will effectively be
\"orphaned\" unless you link to it from somewhere else.

Rename a page {#renaming}
-------------

While picking up good [WikiPageNames](WikiPageNames){.wiki} is
important, you can always change your mind and rename the page later.

You\'ll need to ask for the WIKI\_RENAME permission in order to be
allowed to do this. When renaming a page, you\'ll be offered the
possibility to create a redirection page, so that links pointing to the
old location will not be left dangling.

------------------------------------------------------------------------

See also: [TracWiki](TracWiki){.wiki} ,
[PageTemplates](PageTemplates){.wiki} ,
[WikiFormatting](WikiFormatting){.wiki} , [TracLinks](TracLinks){.wiki}
, [WikiDeletePage](WikiDeletePage){.wiki}
