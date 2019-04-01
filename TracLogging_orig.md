Trac Logging {#TracLogging}
============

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

Trac supports logging of system messages using the standard [[​]{.icon}logging module](http://docs.python.org/library/logging.html){.ext-link} that comes with Python.

Logging is configured in the `[logging]` section in [trac.ini](http://trac.sasview.org/wiki/TracIni#logging-section){.wiki}.

Supported Logging Methods {#SupportedLoggingMethods}
-------------------------

The log method is set using the `log_type` option in [trac.ini](http://trac.sasview.org/wiki/TracIni#logging-section){.wiki}, which takes any of the following values:

**none**
:   Suppress all log messages.

**file**
:   Log messages to a file, specified with the `log_file` option in [trac.ini](http://trac.sasview.org/wiki/TracIni#logging-section){.wiki}. Relative paths in `log_file` are resolved relative to the `log` directory of the environment.

**stderr**
:   Output all log entries to console ([tracd](http://trac.sasview.org/wiki/TracStandalone){.wiki} only).

**syslog**
:   (UNIX) Send all log messages to the local syslogd via named pipe `/dev/log`. By default, syslog will write them to the file /var/log/messages.

**eventlog**
:   (Windows) Use the system\'s NT Event Log for Trac logging.

Log Levels {#LogLevels}
----------

The verbosity level of logged messages can be set using the `log_level` option in [trac.ini](http://trac.sasview.org/wiki/TracIni#logging-section){.wiki}. The log level defines the minimum level of urgency required for a message to be logged, and those levels are:

**CRITICAL**
:   Log only the most critical (typically fatal) errors.

**ERROR**
:   Log failures, bugs and errors.

**WARN**
:   Log warnings, non-interrupting events.

**INFO**
:   Diagnostic information, log information about all processing.

**DEBUG**
:   Trace messages, profiling, etc.

Note that starting with Trac 0.11.5 you can in addition enable logging of SQL statements, at debug level. This is turned off by default, as it\'s very verbose (set `[trac] debug_sql = yes` in [TracIni](http://trac.sasview.org/wiki/TracIni){.wiki} to activate).

Log Format {#LogFormat}
----------

Starting with Trac 0.10.4 (see [[​]{.icon}\#2844](http://trac.edgewall.org/intertrac/%232844 "#2844 in Trac project trac"){.ext-link}), it is possible to set the output format for log entries. This can be done through the `log_format` option in [trac.ini](http://trac.sasview.org/wiki/TracIni#logging-section){.wiki}. The format is a string which can contain any of the [[​]{.icon}Python logging Formatter variables](http://docs.python.org/library/logging.html#logrecord-attributes){.ext-link}. Additonally, the following Trac-specific variables can be used:

**\$(basename)s**
:   The last path component of the current environment.

**\$(path)s**
:   The absolute path for the current environment.

**\$(project)s**
:   The originating project\'s name.

Note that variables are identified using a dollar sign (`$(...)s`) instead of percent sign (`%(...)s`).

The default format is:

``` {.wiki}
log_format = Trac[$(module)s] $(levelname)s: $(message)s
```

In a multi-project environment where all logs are sent to the same place (e.g. `syslog`), it makes sense to add the project name. In this example we use `basename` since that can generally be used to identify a project:

``` {.wiki}
log_format = Trac[$(basename)s:$(module)s] $(levelname)s: $(message)s
```

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [TracIni](http://trac.sasview.org/wiki/TracIni){.wiki}, [TracGuide](http://trac.sasview.org/wiki/TracGuide){.wiki}, [TracEnvironment](http://trac.sasview.org/wiki/TracEnvironment){.wiki}
