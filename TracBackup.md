Trac Backup
===========

Table of Contents

-   [Index](TracGuide)
-   [Installation](TracInstall)
-   [Customization](TracInterfaceCustomization)
-   [Plugins](TracPlugins)
-   [Upgrading](TracUpgrade)
-   [Configuration](TracIni)
-   [Administration](TracAdmin)
-   [Backup](TracBackup)
-   [Logging](TracLogging)
-   [Permissions](TracPermissions)
-   [The Wiki](TracWiki)
-   [Wiki Formatting](WikiFormatting)
-   [Timeline](TracTimeline)
-   [Repository Browser](TracBrowser)
-   [Revision Log](TracRevisionLog)
-   [Changesets](TracChangeset)
-   [Tickets](TracTickets)
-   [Workflow](TracWorkflow)
-   [Roadmap](TracRoadmap)
-   [Ticket Queries](TracQuery)
-   [Batch Modify](TracBatchModify)
-   [Reports](TracReports)
-   [RSS Support](TracRss)
-   [Notification](TracNotification)

Since Trac uses a database backend, some extra care is required to safely create a backup of a [project environment](TracEnvironment) . Luckily, [trac-admin](TracAdmin) has a command to make backups easier: `     hotcopy    ` .

> *Note: Trac uses the `       hotcopy      ` nomenclature to match that of [​Subversion](http://subversion.tigris.org/) , to make it easier to remember when managing both Trac and Subversion servers.*

Creating a Backup
-----------------

To create a backup of a live [TracEnvironment](TracEnvironment) , simply run:

      $ trac-admin /path/to/projenv hotcopy /path/to/backupdir

[trac-admin](TracAdmin) will lock the database while copying.

The resulting backup directory is safe to handle using standard file-based backup tools like `     tar    ` or `     dump    ` / `     restore    ` .

Please, note, that hotcopy command does not overwrite target directory and when such exists, hotcopy ends with error: `     Command failed: [Errno 17] File exists:    ` This is discussed in [​\#3198](http://trac.edgewall.org/intertrac/ticket%3A3198 "ticket:3198 in Trac project trac") .

### Restoring a Backup

Backups are simply a copied snapshot of the entire [project environment](TracEnvironment) directory, including the SQLite database.

To restore an environment from a backup, stop the process running Trac (i.e. the Web server or [tracd](TracStandalone) ), restore the contents of your backup (path/to/backupdir) to your [project environment](TracEnvironment) directory and restart the service.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [TracAdmin](TracAdmin) , [TracEnvironment](TracEnvironment) , [TracGuide](TracGuide) , [​TracMigrate](http://trac.edgewall.org/intertrac/TracMigrate "TracMigrate in Trac project trac")
