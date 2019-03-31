Trac Ticket Batch Modification {#TracTicketBatchModification}
==============================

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

From [custom query](TracQuery){.wiki} results Trac provides support for
modifying a batch of tickets in one request.

To perform a batch modification select the tickets you wish to modify
and set the new field values using the section underneath the query
results.

List fields {#Listfields}
-----------

The `     Keywords    ` and `     Cc    ` fields are treated as lists,
where list items can be added and/or removed in addition of replacing
the entire list value. All list field controls accept multiple items
(i.e. multiple keywords or cc addresses).
