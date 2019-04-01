Trac Backup {#TracBackup}
===========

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

Since Trac uses a database backend, some extra care is required to safely create a backup of a [project environment](http://trac.sasview.org/wiki/TracEnvironment){.wiki}. Luckily, [trac-admin](http://trac.sasview.org/wiki/TracAdmin){.wiki} has a command to make backups easier: `hotcopy`.

> *Note: Trac uses the `hotcopy` nomenclature to match that of [[​]{.icon}Subversion](http://subversion.tigris.org/){.ext-link}, to make it easier to remember when managing both Trac and Subversion servers.*

Creating a Backup {#CreatingaBackup}
-----------------

To create a backup of a live [TracEnvironment](http://trac.sasview.org/wiki/TracEnvironment){.wiki}, simply run:

``` {.wiki}
  $ trac-admin /path/to/projenv hotcopy /path/to/backupdir
```

[trac-admin](http://trac.sasview.org/wiki/TracAdmin){.wiki} will lock the database while copying.

The resulting backup directory is safe to handle using standard file-based backup tools like `tar` or `dump`/`restore`.

Please, note, that hotcopy command does not overwrite target directory and when such exists, hotcopy ends with error: `Command failed: [Errno 17] File exists:` This is discussed in [[​]{.icon}\#3198](http://trac.edgewall.org/intertrac/ticket%3A3198 "ticket:3198 in Trac project trac"){.ext-link}.

### Restoring a Backup {#RestoringaBackup}

Backups are simply a copied snapshot of the entire [project environment](http://trac.sasview.org/wiki/TracEnvironment){.wiki} directory, including the SQLite database.

To restore an environment from a backup, stop the process running Trac (i.e. the Web server or [tracd](http://trac.sasview.org/wiki/TracStandalone){.wiki}), restore the contents of your backup (path/to/backupdir) to your [project environment](http://trac.sasview.org/wiki/TracEnvironment){.wiki} directory and restart the service.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [TracAdmin](http://trac.sasview.org/wiki/TracAdmin){.wiki}, [TracEnvironment](http://trac.sasview.org/wiki/TracEnvironment){.wiki}, [TracGuide](http://trac.sasview.org/wiki/TracGuide){.wiki}, [[​]{.icon}TracMigrate](http://trac.edgewall.org/intertrac/TracMigrate "TracMigrate in Trac project trac"){.ext-link}
