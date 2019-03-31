\<html\>\<body\>\<h1 id=\"TracBackup\"\>Trac Backup\</h1\>

\<div class=\"wiki-toc\"\>\<h4\>Table of Contents\</h4\>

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

\</div\>

Since Trac uses a database backend, some extra care is required to
safely create a backup of a [project environment](TracEnvironment) .
Luckily, [trac-admin](TracAdmin) has a command to make backups easier:
\<tt\>hotcopy\</tt\>.

> *Note: Trac uses the \<tt\>hotcopy\</tt\> nomenclature to match that
> of [\<span
> class=\"icon\"\>​\</span\>Subversion](http://subversion.tigris.org/) ,
> to make it easier to remember when managing both Trac and Subversion
> servers.*

\<h2 id=\"CreatingaBackup\"\>Creating a Backup\</h2\>

To create a backup of a live [TracEnvironment](TracEnvironment) , simply
run:

      $ trac-admin /path/to/projenv hotcopy /path/to/backupdir

[trac-admin](TracAdmin) will lock the database while copying.

The resulting backup directory is safe to handle using standard
file-based backup tools like \<tt\>tar\</tt\> or
\<tt\>dump\</tt\>/\<tt\>restore\</tt\>.

Please, note, that hotcopy command does not overwrite target directory
and when such exists, hotcopy ends with error: \<tt\>Command failed:
\[Errno 17\] File exists:\</tt\> This is discussed in [\<span
class=\"icon\"\>​\</span\>\#3198](http://trac.edgewall.org/intertrac/ticket%3A3198 "ticket:3198 in Trac project trac")
.

\<h3 id=\"RestoringaBackup\"\>Restoring a Backup\</h3\>

Backups are simply a copied snapshot of the entire [project
environment](TracEnvironment) directory, including the SQLite database.

To restore an environment from a backup, stop the process running Trac
(i.e. the Web server or [tracd](TracStandalone) ), restore the contents
of your backup (path/to/backupdir) to your [project
environment](TracEnvironment) directory and restart the service.

\<hr /\>

See also: [TracAdmin](TracAdmin) , [TracEnvironment](TracEnvironment) ,
[TracGuide](TracGuide) , [\<span
class=\"icon\"\>​\</span\>TracMigrate](http://trac.edgewall.org/intertrac/TracMigrate "TracMigrate in Trac project trac")

\</body\>\</html\>
