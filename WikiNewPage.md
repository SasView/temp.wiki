Steps to Add a New Wiki Page
============================

Table of Contents

-   [Index](TracGuide.html)
-   [Installation](TracInstall.html)
-   [Customization](TracInterfaceCustomization.html)
-   [Plugins](TracPlugins.html)
-   [Upgrading](TracUpgrade.html)
-   [Configuration](TracIni.html)
-   [Administration](TracAdmin.html)
-   [Backup](TracBackup.html)
-   [Logging](TracLogging.html)
-   [Permissions](TracPermissions.html)
-   [The Wiki](TracWiki.html)
-   [Wiki Formatting](WikiFormatting.html)
-   [Timeline](TracTimeline.html)
-   [Repository Browser](TracBrowser.html)
-   [Revision Log](TracRevisionLog.html)
-   [Changesets](TracChangeset.html)
-   [Tickets](TracTickets.html)
-   [Workflow](TracWorkflow.html)
-   [Roadmap](TracRoadmap.html)
-   [Ticket Queries](TracQuery.html)
-   [Batch Modify](TracBatchModify.html)
-   [Reports](TracReports.html)
-   [RSS Support](TracRss.html)
-   [Notification](TracNotification.html)

Note: make sure you actually have the rights to edit wiki pages. If you
don\'t see the **Edit this page** button, read the information relative
to the editing policy for your Trac installation (usually on the front
page [WikiStart](WikiStart.html) ), or contact your local Trac
administrator.

1.  Choose a name for your new page. See
    [WikiPageNames](WikiPageNames.html) for naming conventions.
2.  Edit an existing page (or any other resources that support
    [WikiFormatting](WikiFormatting.html) and add a
    [link](TracLinks.html) to your new page. Save your changes.
3.  Follow the link you created to take you to the new page. Trac will
    display a \"describe PageName here\" message.
4.  Click the \"Edit this page\" button to edit and add content to your
    new page. Save your changes.
5.  All done. Your new page is published.

You can skip the second step by entering the [CamelCase](CamelCase.html)
name of the page in the quick-search field at the top of the page. But
note that the page will effectively be \"orphaned\" unless you link to
it from somewhere else.

Rename a page
-------------

While picking up good [WikiPageNames](WikiPageNames.html) is important,
you can always change your mind and rename the page later.

You\'ll need to ask for the WIKI\_RENAME permission in order to be
allowed to do this. When renaming a page, you\'ll be offered the
possibility to create a redirection page, so that links pointing to the
old location will not be left dangling.

------------------------------------------------------------------------

See also: [TracWiki](TracWiki.html) ,
[PageTemplates](PageTemplates.html) ,
[WikiFormatting](WikiFormatting.html) , [TracLinks](TracLinks.html) ,
[WikiDeletePage](WikiDeletePage.html)
