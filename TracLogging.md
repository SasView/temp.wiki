Trac Logging
============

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

Trac supports logging of system messages using the standard [​logging
module](http://docs.python.org/library/logging.html) that comes with
Python.

Logging is configured in the \[logging\] section in
[trac.ini](http://trac.sasview.org/wiki/TracIni#logging-section) .

Supported Logging Methods
-------------------------

The log method is set using the log\_type option in
[trac.ini](http://trac.sasview.org/wiki/TracIni#logging-section) , which
takes any of the following values:

**none** Suppress all log messages. **file** Log messages to a file,
specified with the log\_file option in
[trac.ini](http://trac.sasview.org/wiki/TracIni#logging-section) .
Relative paths in log\_file are resolved relative to the log directory
of the environment. **stderr** Output all log entries to console (
[tracd](TracStandalone.html) only). **syslog** (UNIX) Send all log
messages to the local syslogd via named pipe /dev/log. By default,
syslog will write them to the file /var/log/messages. **eventlog**
(Windows) Use the system\'s NT Event Log for Trac logging.

Log Levels
----------

The verbosity level of logged messages can be set using the log\_level
option in
[trac.ini](http://trac.sasview.org/wiki/TracIni#logging-section) . The
log level defines the minimum level of urgency required for a message to
be logged, and those levels are:

**CRITICAL** Log only the most critical (typically fatal) errors.
**ERROR** Log failures, bugs and errors. **WARN** Log warnings,
non-interrupting events. **INFO** Diagnostic information, log
information about all processing. **DEBUG** Trace messages, profiling,
etc.

Note that starting with Trac 0.11.5 you can in addition enable logging
of SQL statements, at debug level. This is turned off by default, as
it\'s very verbose (set \[trac\] debug\_sql = yes in
[TracIni](TracIni.html) to activate).

Log Format
----------

Starting with Trac 0.10.4 (see
[​\#2844](http://trac.edgewall.org/intertrac/%232844 "#2844 in Trac project trac")
), it is possible to set the output format for log entries. This can be
done through the log\_format option in
[trac.ini](http://trac.sasview.org/wiki/TracIni#logging-section) . The
format is a string which can contain any of the [​Python logging
Formatter
variables](http://docs.python.org/library/logging.html#logrecord-attributes)
. Additonally, the following Trac-specific variables can be used:

**\$(basename)s** The last path component of the current environment.
**\$(path)s** The absolute path for the current environment.
**\$(project)s** The originating project\'s name.

Note that variables are identified using a dollar sign (\$(\...)s)
instead of percent sign (%(\...)s).

The default format is:

log\_format = Trac\[\$(module)s\] \$(levelname)s: \$(message)s

In a multi-project environment where all logs are sent to the same place
(e.g. syslog), it makes sense to add the project name. In this example
we use basename since that can generally be used to identify a project:

log\_format = Trac\[\$(basename)s:\$(module)s\] \$(levelname)s:
\$(message)s

------------------------------------------------------------------------

See also: [TracIni](TracIni.html) , [TracGuide](TracGuide.html) ,
[TracEnvironment](TracEnvironment.html)
