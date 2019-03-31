Trac Backup
===========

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

Since Trac uses a database backend, some extra care is required to
safely create a backup of a [project environment](TracEnvironment.html)
. Luckily, [trac-admin](TracAdmin.html) has a command to make backups
easier: hotcopy.

*Note: Trac uses the hotcopy nomenclature to match that of
[​Subversion](http://subversion.tigris.org/) , to make it easier to
remember when managing both Trac and Subversion servers.*

Creating a Backup
-----------------

To create a backup of a live [TracEnvironment](TracEnvironment.html) ,
simply run:

\$ trac-admin /path/to/projenv hotcopy /path/to/backupdir

[trac-admin](TracAdmin.html) will lock the database while copying.

The resulting backup directory is safe to handle using standard
file-based backup tools like tar or dump/restore.

Please, note, that hotcopy command does not overwrite target directory
and when such exists, hotcopy ends with error: Command failed: \[Errno
17\] File exists: This is discussed in
[​\#3198](http://trac.edgewall.org/intertrac/ticket%3A3198 "ticket:3198 in Trac project trac")
.

### Restoring a Backup

Backups are simply a copied snapshot of the entire [project
environment](TracEnvironment.html) directory, including the SQLite
database.

To restore an environment from a backup, stop the process running Trac
(i.e. the Web server or [tracd](TracStandalone.html) ), restore the
contents of your backup (path/to/backupdir) to your [project
environment](TracEnvironment.html) directory and restart the service.

------------------------------------------------------------------------

See also: [TracAdmin](TracAdmin.html) ,
[TracEnvironment](TracEnvironment.html) , [TracGuide](TracGuide.html) ,
[​TracMigrate](http://trac.edgewall.org/intertrac/TracMigrate "TracMigrate in Trac project trac")
