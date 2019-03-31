Trac Backup
===========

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

Since Trac uses a database backend, some extra care is required to
safely create a backup of a [project environment](TracEnvironment.md) .
Luckily, [trac-admin](TracAdmin.md) has a command to make backups
easier: hotcopy.

*Note: Trac uses the hotcopy nomenclature to match that of
[​Subversion](http://subversion.tigris.org/) , to make it easier to
remember when managing both Trac and Subversion servers.*

Creating a Backup
-----------------

To create a backup of a live [TracEnvironment](TracEnvironment.md) ,
simply run:

\$ trac-admin /path/to/projenv hotcopy /path/to/backupdir

[trac-admin](TracAdmin.md) will lock the database while copying.

The resulting backup directory is safe to handle using standard
file-based backup tools like tar or dump/restore.

Please, note, that hotcopy command does not overwrite target directory
and when such exists, hotcopy ends with error: Command failed: \[Errno
17\] File exists: This is discussed in
[​\#3198](http://trac.edgewall.org/intertrac/ticket%3A3198 "ticket:3198 in Trac project trac")
.

### Restoring a Backup

Backups are simply a copied snapshot of the entire [project
environment](TracEnvironment.md) directory, including the SQLite
database.

To restore an environment from a backup, stop the process running Trac
(i.e. the Web server or [tracd](TracStandalone.md) ), restore the
contents of your backup (path/to/backupdir) to your [project
environment](TracEnvironment.md) directory and restart the service.

------------------------------------------------------------------------

See also: [TracAdmin](TracAdmin.md) ,
[TracEnvironment](TracEnvironment.md) , [TracGuide](TracGuide.md) ,
[​TracMigrate](http://trac.edgewall.org/intertrac/TracMigrate "TracMigrate in Trac project trac")
