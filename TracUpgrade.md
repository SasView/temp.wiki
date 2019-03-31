\<html\>\<body\>\<h1 id=\"UpgradeInstructions\"\>Upgrade
Instructions\</h1\>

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

\<div class=\"wiki-toc-un\"\>

1.  [Instructions](#Instructions)
    1.  [1. Bring your server off-line](#a1.Bringyourserveroff-line)
    2.  [2. Update the Trac Code](#UpdatetheTracCode)
    3.  [3. Upgrade the Trac Environment](#UpgradetheTracEnvironment)
    4.  [4. Update the Trac Documentation](#UpdatetheTracDocumentation)
    5.  [5. Refresh static resources](#a5.Refreshstaticresources)
    6.  [6. Steps specific to a given Trac
        version](#a6.StepsspecifictoagivenTracversion)
        1.  [Upgrading from Trac 0.12 to Trac 1.0](#to1.0)
        2.  [Upgrading from Trac 0.11 to Trac
            0.12](#UpgradingfromTrac0.11toTrac0.12)
        3.  [Upgrading from Trac 0.10 to Trac
            0.11](#UpgradingfromTrac0.10toTrac0.11)
    7.  [7. Restart the Web Server](#RestarttheWebServer)
2.  [Known Issues](#KnownIssues)
    1.  [Customized Templates](#CustomizedTemplates)
    2.  [ZipImportError](#ZipImportError)
    3.  [Wiki Upgrade](#WikiUpgrade)
    4.  [Trac database upgrade](#Tracdatabaseupgrade)
    5.  [parent dir](#parentdir)
3.  [Related topics](#Relatedtopics)
    1.  [Upgrading Python](#UpgradingPython)
        1.  [Windows and Python 2.6](#WindowsandPython2.6)
    2.  [Changing Database Backend](#ChangingDatabaseBackend)
        1.  [SQLite to PostgreSQL](#SQLitetoPostgreSQL)
    3.  [Upgrading from older versions of Trac](#OlderVersions)

\</div\>

\<h2 id=\"Instructions\"\>Instructions\</h2\>

Typically, there are seven steps involved in upgrading to a newer
version of Trac:

\<h3 id=\"a1.Bringyourserveroff-line\"\>1. Bring your server
off-line\</h3\>

It is not a good idea to update a running server: the server processes
may have parts of the current packages cached in memory, and updating
the code will likely trigger [internal
errors](TracUpgrade#ZipImportError) .

\<h3 id=\"UpdatetheTracCode\"\>2. Update the Trac Code\</h3\>

Get the new version as described in [TracInstall](TracInstall) , or your
operating system specific procedure.

If you already have a 0.11 version of Trac installed via
\<tt\>easy\_install\</tt\>, it might be easiest to also use
\<tt\>easy\_install\</tt\> to upgrade your Trac installation:

    # easy_install --upgrade Trac==0.12

If you do a manual (not operating system-specific) upgrade, you should
also stop any running Trac servers before the installation. Doing
\"hot\" upgrades is not advised, especially on Windows ( [\<span
class=\"icon\"\>​\</span\>\#7265](http://trac.edgewall.org/intertrac/%237265 "#7265 in Trac project trac")
).

You may also want to remove the pre-existing Trac code by deleting the
\<tt\>trac\</tt\> directory from the Python
\<tt\>lib/site-packages\</tt\> directory, or remove Trac
\<tt\>.egg\</tt\> files from former versions. The location of the
site-packages directory depends on the operating system and the location
in which Python was installed. However, the following locations are
typical:

-   on Linux: \<tt\>/usr/lib/python2.X/site-packages\</tt\>
-   on Windows: \<tt\>C:\\Python2.X\\lib\\site-packages\</tt\>
-   on MacOSX: \<tt\>/Library/Python/2.X/site-packages\</tt\>

You may also want to remove the Trac \<tt\>cgi-bin\</tt\>,
\<tt\>htdocs\</tt\>, \<tt\>templates\</tt\> and
\<tt\>wiki-default\</tt\> directories that are commonly found in a
directory called \<tt\>share/trac\</tt\>. (The exact location depends on
your platform.)

This cleanup is not mandatory, but makes it easier to troubleshoot
issues later on, as you won\'t waste your time looking at code or
templates from a previous release that are not being used anymore... As
usual, make a backup before actually deleting things.

\<h3 id=\"UpgradetheTracEnvironment\"\>3. Upgrade the Trac
Environment\</h3\>

Environment upgrades are not necessary for minor version releases unless
otherwise noted.

After restarting, Trac should show the instances which need a manual
upgrade via the automated upgrade scripts to ease the pain. These
scripts are run via [trac-admin](TracAdmin) :

    trac-admin /path/to/projenv upgrade

This command will do nothing if the environment is already up-to-date.

Note that a backup of your database will be performed automatically
prior to the upgrade. This feature is relatively new for the PostgreSQL
or MySQL database backends, so if it fails, you will have to backup the
database manually. Then, to perform the actual upgrade, run:

    trac-admin /path/to/projenv upgrade --no-backup

\<h3 id=\"UpdatetheTracDocumentation\"\>4. Update the Trac
Documentation\</h3\>

Every [Trac environment](TracEnvironment) includes a copy of the Trac
documentation for the installed version. As you probably want to keep
the included documentation in sync with the installed version of Trac,
[trac-admin](TracAdmin) provides a command to upgrade the documentation:

    trac-admin /path/to/projenv wiki upgrade

Note that this procedure will leave your \<tt\>WikiStart\</tt\> page
intact.

\<h3 id=\"a5.Refreshstaticresources\"\>5. Refresh static
resources\</h3\>

If you have set up a web server to give out static resources directly
(accessed using the \<tt\>/chrome/\</tt\> URL) then you will need to
refresh them using the same command:

    trac-admin /path/to/env deploy /deploy/path

this will extract static resources and CGI scripts
(\<tt\>trac.wsgi\</tt\>, etc) from new Trac version and its plugins into
\<tt\>/deploy/path\</tt\>.

Some web browsers (IE, Opera) cache CSS and Javascript files
aggressively, so you may need to instruct your users to manually erase
the contents of their browser\'s cache, a forced refreshed
(\<tt\>\<F5\>\</tt\>) should be enough.

\<h3 id=\"a6.StepsspecifictoagivenTracversion\"\>6. Steps specific to a
given Trac version\</h3\> \<h4 id=\"to1.0\"\>Upgrading from Trac 0.12 to
Trac 1.0\</h4\>

The Trac components for Subversion support are no longer enabled by
default. To enable the svn support, you need to make sure the
\<tt\>tracopt.versioncontrol.svn\</tt\> components are enabled, for
example by setting the following in the [TracIni](TracIni) :

    [components]
    tracopt.versioncontrol.svn.* = enabled

The upgrade procedure should take care of this and change the
[TracIni](TracIni) appropriately, unless you already had the svn
components explicitly disabled.

Another step in the automatic upgrade will change the way the
attachments are stored. If you\'re a bit paranoid, you might want to
take a backup of the \<tt\>attachments\</tt\> directory before upgrading
(but if you are, you already did a full copy of the environment, no?).
In case the \<tt\>attachments\</tt\> directory contains some files which
are *not* attachments, the last step of the migration to the new layout
will fail: the deletion of the now unused \<tt\>attachments\</tt\>
directory can\'t be done if there are still files and folders in it. You
may ignore this error, but better go have a look to these files, move
them elsewhere and remove the \<tt\>attachments\</tt\> directory
manually to cleanup the environment. The attachments themselves are now
all located in your environment below the \<tt\>files/attachments\</tt\>
directory.

\<h4 id=\"UpgradingfromTrac0.11toTrac0.12\"\>Upgrading from Trac 0.11 to
Trac 0.12\</h4\> \<h5 id=\"Python2.3nolongersupported\"\>Python 2.3 no
longer supported\</h5\>

The minimum supported version of python is now 2.4

\<h5 id=\"SQLitev3.xrequired\"\>SQLite v3.x required\</h5\>

SQLite v2.x is no longer supported. If you still use a Trac database of
this format, you\'ll need to convert it to SQLite v3.x first. See
[\<span
class=\"icon\"\>​\</span\>PySqlite\#UpgradingSQLitefrom2.xto3.x](http://trac.edgewall.org/intertrac/PySqlite%23UpgradingSQLitefrom2.xto3.x "PySqlite#UpgradingSQLitefrom2.xto3.x in Trac project trac")
for details.

\<h5 id=\"PySqlite2required\"\> [PySqlite?](PySqlite) 2 required\</h5\>

[PySqlite?](PySqlite) 1.1.x is no longer supported. Please install 2.5.5
or later if possible (see [Trac database
upgrade](TracUpgrade#Tracdatabaseupgrade) below).

\<h5 id=\"MultipleRepositorySupport\"\>Multiple Repository
Support\</h5\>

The latest version includes support for multiple repositories. If you
plan to add more repositories to your Trac instance, please refer to
[TracRepositoryAdmin\#Migration](TracRepositoryAdmin#Migration) .

This may be of interest to users with only one repository, since
there\'s now a way to avoid the potentially costly resync check at every
request.

\<h5
id=\"ResynchronizetheTracEnvironmentAgainsttheSourceCodeRepository\"\>Resynchronize
the Trac Environment Against the Source Code Repository\</h5\>

Each [Trac environment](TracEnvironment) must be resynchronized against
the source code repository in order to avoid errors such as \" [\<span
class=\"icon\"\>​\</span\>No changeset ??? in the
repository](http://trac.edgewall.org/ticket/6120) \" while browsing the
source through the Trac interface:

    trac-admin /path/to/projenv repository resync '*'

\<h5 id=\"Improvedrepositorysynchronization\"\>Improved repository
synchronization\</h5\>

In addition to supporting multiple repositories, there is now a more
efficient method for synchronizing Trac and your repositories.

While you can keep the same synchronization as in 0.11 adding the
post-commit hook as outlined in
[TracRepositoryAdmin\#Synchronization](TracRepositoryAdmin#Synchronization)
and
[TracRepositoryAdmin\#ExplicitSync](TracRepositoryAdmin#ExplicitSync)
will allow more efficient synchronization and is more or less required
for multiple repositories.

Note that if you were using the \<tt\>trac-post-commit-hook\</tt\>,
*you\'re strongly advised to upgrade it* to the new hook documented in
the above references and
[here](http://trac.sasview.org/wiki/TracWorkflow#Howtocombinethetracopt.ticket.commit_updaterwiththetestingworkflow)
, as the old hook will not work with anything else than the default
repository and even for this case, it won\'t trigger the appropriate
notifications.

\<h5 id=\"Authzpermissionchecking\"\>Authz permission checking\</h5\>

The authz permission checking has been migrated to a fine-grained
permission policy. If you use authz permissions (aka \<tt\>\[trac\]
authz\_file\</tt\> and \<tt\>authz\_module\_name\</tt\>), you must add
\<tt\>AuthzSourcePolicy\</tt\> in front of your permission policies in
\<tt\>\[trac\] permission\_policies\</tt\>. You must also remove
\<tt\>BROWSER\_VIEW\</tt\>, \<tt\>CHANGESET\_VIEW\</tt\>,
\<tt\>FILE\_VIEW\</tt\> and \<tt\>LOG\_VIEW\</tt\> from your global
permissions (with \<tt\>trac-admin \$ENV permission remove\</tt\> or the
\"Permissions\" admin panel).

\<h5 id=\"Microsecondtimestamps\"\>Microsecond timestamps\</h5\>

All timestamps in database tables (except the \<tt\>session\</tt\>
table) have been changed from \"seconds since epoch\" to \"microseconds
since epoch\" values. This change should be transparent to most users,
except for custom reports. If any of your reports use date/time columns
in calculations (e.g. to pass them to \<tt\>datetime()\</tt\>), you must
divide the values retrieved from the database by 1\'000\'000. Similarly,
if a report provides a calculated value to be displayed as a date/time
(i.e. with a column named \"time\", \"datetime\", \"changetime\",
\"date\", \"created\" or \"modified\"), you must provide a microsecond
timestamp, that is, multiply your previous calculation with 1\'000\'000.

\<h4 id=\"UpgradingfromTrac0.10toTrac0.11\"\>Upgrading from Trac 0.10 to
Trac 0.11\</h4\> \<h5 id=\"SiteTemplatesandStyles\"\>Site Templates and
Styles\</h5\>

The templating engine has changed in 0.11 to Genshi, please look at
[TracInterfaceCustomization](TracInterfaceCustomization) for more
information.

If you are using custom CSS styles or modified templates in the
\<tt\>templates\</tt\> directory of the
[TracEnvironment](TracEnvironment) , you will need to convert them to
the Genshi way of doing things. To continue to use your style sheet,
follow the instructions at
[TracInterfaceCustomization\#SiteAppearance](TracInterfaceCustomization#SiteAppearance)
.

\<h5 id=\"TracMacrosPlugins\"\>Trac Macros, Plugins\</h5\>

The Trac macros will need to be adapted, as the old-style wiki-macros
are not supported anymore (due to the drop of [\<span
class=\"icon\"\>​\</span\>ClearSilver](http://trac.edgewall.org/intertrac/ClearSilver "ClearSilver in Trac project trac")
and the HDF); they need to be converted to the new-style macros, see
[WikiMacros](WikiMacros) . When they are converted to the new style,
they need to be placed into the plugins directory instead and not
wiki-macros, which is no longer scanned for macros or plugins.

\<h5 id=\"ForFCGIWSGICGIusers\"\>For FCGI/WSGI/CGI users\</h5\>

For those who run Trac under the CGI environment, run this command in
order to obtain the trac.\*gi file:

    trac-admin /path/to/env deploy /deploy/directory/path

This will create a deploy directory with the following two
subdirectories: \<tt\>cgi-bin\</tt\> and \<tt\>htdocs\</tt\>. Then
update your Apache configuration file \<tt\>httpd.conf\</tt\> with this
new \<tt\>trac.cgi\</tt\> location and \<tt\>htdocs\</tt\> location.

\<h5 id=\"WebAdminpluginintegrated\"\>Web Admin plugin integrated\</h5\>

If you had the webadmin plugin installed, you can uninstall it as it is
part of the Trac code base since 0.11.

\<h3 id=\"RestarttheWebServer\"\>7. Restart the Web Server\</h3\>

If you are not running [CGI](TracCgi) , reload the new Trac code by
restarting your web server.

\<h2 id=\"KnownIssues\"\>Known Issues\</h2\>

Things you should pay attention to, while upgrading.

\<h3 id=\"CustomizedTemplates\"\>Customized Templates\</h3\>

Trac supports customization of its Genshi templates by placing copies of
the templates in the \<tt\>\<env\>/templates\</tt\> folder of your
[environment](TracEnvironment) or in a common location specified in the
[\[inherit\] templates\_dir](TracIni#GlobalConfiguration) configuration
setting. If you choose to do so, be wary that you will need to repeat
your changes manually on a copy of the new templates when you upgrade to
a new release of Trac (even a minor one), as the templates will likely
evolve. So keep a diff around \<img
src=\"http://trac.sasview.org/chrome/wikiextras-icons-16/smiley-wink.png\"
style=\"vertical-align: text-bottom\" alt=\";-)\" /\>

The preferred way to perform
[TracInterfaceCustomization](TracInterfaceCustomization) is to write a
custom plugin doing an appropriate \<tt\>ITemplateStreamFilter\</tt\>
transformation, as this is more robust in case of changes: we usually
won\'t modify element \<tt\>id\</tt\>s or change CSS
\<tt\>class\</tt\>es, and if we have to do so, this will be documented
in the [TracDev/ApiChanges?](TracDev_ApiChanges) pages.

\<h3 id=\"ZipImportError\"\>ZipImportError\</h3\>

Due to internal caching of zipped packages, whenever the content of the
packages change on disk, the in-memory zip index will no longer match
and you\'ll get irrecoverable ZipImportError errors. Better anticipate
and bring your server down for maintenance before upgrading. See [\<span
class=\"icon\"\>​\</span\>\#7014](http://trac.edgewall.org/intertrac/%237014 "#7014 in Trac project trac")
for details.

\<h3 id=\"WikiUpgrade\"\>Wiki Upgrade\</h3\>

\<tt\>trac-admin\</tt\> will not delete or remove default wiki pages
that were present in a previous version but are no longer in the new
version.

\<h3 id=\"Tracdatabaseupgrade\"\>Trac database upgrade\</h3\>

A known issue in some versions of [PySqlite?](PySqlite) (2.5.2-2.5.4)
prevents the trac-admin upgrade script from successfully upgrading the
database format. It is advised to use either a newer or older version of
the sqlite python bindings to avoid this error. For more details see
ticket [\<span
class=\"icon\"\>​\</span\>\#9434](http://trac.edgewall.org/intertrac/%239434 "#9434 in Trac project trac")
.

\<h3 id=\"parentdir\"\>parent dir\</h3\>

If you use a trac parent env configuration and one of the plugins in one
child does not work, none of the children work.

\<h2 id=\"Relatedtopics\"\>Related topics\</h2\> \<h3
id=\"UpgradingPython\"\>Upgrading Python\</h3\>

Upgrading Python to a newer version will require reinstallation of
Python packages: Trac of course; also [\<span
class=\"icon\"\>​\</span\>easy\_install](http://pypi.python.org/pypi/setuptools)
, if you\'ve been using that. Assuming you\'re using Subversion, you\'ll
also need to upgrade the Python bindings for svn.

\<h4 id=\"WindowsandPython2.6\"\>Windows and Python 2.6\</h4\>

If you\'ve been using CollabNet\'s Subversion package, you may need to
uninstall that in favor of [\<span
class=\"icon\"\>​\</span\>Alagazam](http://alagazam.net/) , which has
the Python bindings readily available (see
[TracSubversion?](TracSubversion) ). The good news is, that works with
no tweaking.

\<h3 id=\"ChangingDatabaseBackend\"\>Changing Database Backend\</h3\>
\<h4 id=\"SQLitetoPostgreSQL\"\>SQLite to PostgreSQL\</h4\>

The [\<span
class=\"icon\"\>​\</span\>sqlite2pg](http://trac-hacks.org/wiki/SqliteToPgScript)
script on [\<span
class=\"icon\"\>​\</span\>trac-hacks.org](http://trac-hacks.org) has
been written to assist in migrating a SQLite database to a PostgreSQL
database

\<h3 id=\"OlderVersions\"\>Upgrading from older versions of Trac\</h3\>

For upgrades from versions older than Trac 0.10, refer first to [\<span
class=\"icon\"\>​\</span\>wiki:0.10/TracUpgrade\#SpecificVersions](http://trac.edgewall.org/intertrac/wiki%3A0.10/TracUpgrade%23SpecificVersions "wiki:0.10/TracUpgrade#SpecificVersions in Trac project trac")
.

\<hr /\>

See also: [TracGuide](TracGuide) , [TracInstall](TracInstall)

\</body\>\</html\>
