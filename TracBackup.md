Trac Backup {#TracBackup}
===========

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

Since Trac uses a database backend, some extra care is required to
safely create a backup of a [project
environment](TracEnvironment){.wiki} . Luckily,
[trac-admin](TracAdmin){.wiki} has a command to make backups easier:
`     hotcopy    ` .

> *Note: Trac uses the `       hotcopy      ` nomenclature to match that
> of [[ ​ ]{.icon} Subversion](http://subversion.tigris.org/){.ext-link}
> , to make it easier to remember when managing both Trac and Subversion
> servers.*

Creating a Backup {#CreatingaBackup}
-----------------

To create a backup of a live [TracEnvironment](TracEnvironment){.wiki} ,
simply run:

``` {.wiki}
  $ trac-admin /path/to/projenv hotcopy /path/to/backupdir
```

[trac-admin](TracAdmin){.wiki} will lock the database while copying.

The resulting backup directory is safe to handle using standard
file-based backup tools like `     tar    ` or `     dump    ` /
`     restore    ` .

Please, note, that hotcopy command does not overwrite target directory
and when such exists, hotcopy ends with error:
`     Command failed: [Errno 17] File exists:    ` This is discussed in
[[ ​ ]{.icon}
\#3198](http://trac.edgewall.org/intertrac/ticket%3A3198 "ticket:3198 in Trac project trac"){.ext-link}
.

### Restoring a Backup {#RestoringaBackup}

Backups are simply a copied snapshot of the entire [project
environment](TracEnvironment){.wiki} directory, including the SQLite
database.

To restore an environment from a backup, stop the process running Trac
(i.e. the Web server or [tracd](TracStandalone){.wiki} ), restore the
contents of your backup (path/to/backupdir) to your [project
environment](TracEnvironment){.wiki} directory and restart the service.

------------------------------------------------------------------------

See also: [TracAdmin](TracAdmin){.wiki} ,
[TracEnvironment](TracEnvironment){.wiki} ,
[TracGuide](TracGuide){.wiki} , [[ ​ ]{.icon}
TracMigrate](http://trac.edgewall.org/intertrac/TracMigrate "TracMigrate in Trac project trac"){.ext-link}
