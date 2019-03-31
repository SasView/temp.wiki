Steps to Add a New Wiki Page
============================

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

Note: make sure you actually have the rights to edit wiki pages. If you
don\'t see the **Edit this page** button, read the information relative
to the editing policy for your Trac installation (usually on the front
page [WikiStart](WikiStart.md) ), or contact your local Trac
administrator.

1.  Choose a name for your new page. See
    [WikiPageNames](WikiPageNames.md) for naming conventions.
2.  Edit an existing page (or any other resources that support
    [WikiFormatting](WikiFormatting.md) and add a [link](TracLinks.md)
    to your new page. Save your changes.
3.  Follow the link you created to take you to the new page. Trac will
    display a \"describe PageName here\" message.
4.  Click the \"Edit this page\" button to edit and add content to your
    new page. Save your changes.
5.  All done. Your new page is published.

You can skip the second step by entering the [CamelCase](CamelCase.md)
name of the page in the quick-search field at the top of the page. But
note that the page will effectively be \"orphaned\" unless you link to
it from somewhere else.

Rename a page
-------------

While picking up good [WikiPageNames](WikiPageNames.md) is important,
you can always change your mind and rename the page later.

You\'ll need to ask for the WIKI\_RENAME permission in order to be
allowed to do this. When renaming a page, you\'ll be offered the
possibility to create a redirection page, so that links pointing to the
old location will not be left dangling.

------------------------------------------------------------------------

See also: [TracWiki](TracWiki.md) , [PageTemplates](PageTemplates.md) ,
[WikiFormatting](WikiFormatting.md) , [TracLinks](TracLinks.md) ,
[WikiDeletePage](WikiDeletePage.md)
