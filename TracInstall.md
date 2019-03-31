\<html\>\<body\>\<h1 id=\"TracInstallationGuidefor1.0\"\>Trac
Installation Guide for 1.0\</h1\>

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

Trac is written in the Python programming language and needs a database,
[\<span class=\"icon\"\>​\</span\>SQLite](http://sqlite.org/) , [\<span
class=\"icon\"\>​\</span\>PostgreSQL](http://www.postgresql.org/) , or
[\<span class=\"icon\"\>​\</span\>MySQL](http://mysql.com/) . For HTML
rendering, Trac uses the [\<span
class=\"icon\"\>​\</span\>Genshi](http://genshi.edgewall.org) templating
system.

Since version 0.12, Trac can also be localized, and there\'s probably a
translation available for your language. If you want to be able to use
the Trac interface in other languages, then make sure you have installed
the optional package [Babel](TracInstall#OtherPythonPackages) . Pay
attention to the extra steps for localization support in the [Installing
Trac](TracInstall#InstallingTrac) section below. Lacking Babel, you will
only get the default english version, as usual.

If you\'re interested in contributing new translations for other
languages or enhance the existing translations, then please have a look
at [\<span
class=\"icon\"\>​\</span\>TracL10N](http://trac.edgewall.org/intertrac/TracL10N "TracL10N in Trac project trac")
.

What follows are generic instructions for installing and setting up Trac
and its requirements. While you may find instructions for installing
Trac on specific systems at [\<span
class=\"icon\"\>​\</span\>TracInstallPlatforms](http://trac.edgewall.org/intertrac/TracInstallPlatforms "TracInstallPlatforms in Trac project trac")
on the main Trac site, please be sure to **first read through these
general instructions** to get a good understanding of the tasks
involved.

\<h4\>Installation Steps\</h4\>

1.  [Dependencies](#Dependencies)
    1.  [Mandatory Dependencies](#MandatoryDependencies)
    2.  [Optional Dependencies](#OptionalDependencies)
2.  [Installing Trac](#InstallingTrac)
    1.  [Using \<tt\>easy\_install\</tt\>](#Usingeasy_install)
    2.  [Using \<tt\>pip\</tt\>](#Usingpip)
    3.  [From source](#Fromsource)
    4.  [Advanced Options](#AdvancedOptions)
3.  [Creating a Project Environment](#CreatingaProjectEnvironment)
4.  [Deploying Trac](#DeployingTrac)
    1.  [Running the Standalone Server](#RunningtheStandaloneServer)
    2.  [Running Trac on a Web Server](#RunningTraconaWebServer)
5.  [Configuring Authentication](#ConfiguringAuthentication)
6.  [Granting admin rights to the admin
    user](#Grantingadminrightstotheadminuser)
7.  [Finishing the install](#Finishingtheinstall)
    1.  [Automatic reference to the SVN changesets in Trac
        tickets](#AutomaticreferencetotheSVNchangesetsinTractickets)
    2.  [Using Trac](#UsingTrac)

\<h2 id=\"Dependencies\"\>Dependencies\</h2\> \<h3
id=\"MandatoryDependencies\"\>Mandatory Dependencies\</h3\>

To install Trac, the following software packages must be installed:

-   [\<span class=\"icon\"\>​\</span\>Python](http://www.python.org/) ,
    version ≥ 2.5 and \< 3.0 (note that we dropped the support for
    Python 2.4 in this release)
-   [\<span
    class=\"icon\"\>​\</span\>setuptools](http://peak.telecommunity.com/DevCenter/setuptools)
    , version ≥ 0.6, or better yet, [\<span
    class=\"icon\"\>​\</span\>distribute](http://pypi.python.org/pypi/distribute)
-   [\<span
    class=\"icon\"\>​\</span\>Genshi](http://genshi.edgewall.org/wiki/Download)
    , version ≥ 0.6 (unreleased version 0.7dev should work as well)

You also need a database system and the corresponding python bindings.
The database can be either SQLite, PostgreSQL or MySQL.

\<h4 id=\"ForSQLite\"\>For the SQLite database\</h4\>

As you must be using Python 2.5, 2.6 or 2.7, you already have the SQLite
database bindings bundled with the standard distribution of Python (the
\<tt\>sqlite3\</tt\> module).

However, if you\'d like, you can download the latest and greatest
version of [\<span
class=\"icon\"\>​\</span\>Pysqlite](http://trac.edgewall.org/intertrac/Pysqlite "Pysqlite in Trac project trac")
from [\<span class=\"icon\"\>​\</span\>google
code](http://code.google.com/p/pysqlite/downloads/list) , where you\'ll
find the Windows installers or the \<tt\>tar.gz\</tt\> archive for
building from source:

    $ tar xvfz <version>.tar.gz 
    $ cd <version> 
    $ python setup.py build_static install 

This will download the latest SQLite code and build the bindings.

SQLite 2.x is no longer supported.

A known bug [PySqlite?](PySqlite) versions 2.5.2-4 prohibits upgrade of
trac databases from 0.11.x to 0.12. Please use versions 2.5.5 and newer
or 2.5.1 and older. See \#9434 for more detail.

See additional information in [\<span
class=\"icon\"\>​\</span\>PySqlite](http://trac.edgewall.org/intertrac/PySqlite "PySqlite in Trac project trac")
.

\<h4 id=\"ForPostgreSQL\"\>For the PostgreSQL database\</h4\>

You need to install the database and its Python bindings:

-   [\<span
    class=\"icon\"\>​\</span\>PostgreSQL](http://www.postgresql.org/) ,
    version 8.0 or later
-   [\<span
    class=\"icon\"\>​\</span\>psycopg2](http://pypi.python.org/pypi/psycopg2)

See [\<span
class=\"icon\"\>​\</span\>DatabaseBackend](http://trac.edgewall.org/intertrac/DatabaseBackend%23Postgresql "DatabaseBackend#Postgresql in Trac project trac")
for details.

\<h4 id=\"ForMySQL\"\>For the MySQL database\</h4\>

Trac can now work quite well with MySQL, provided you follow the
guidelines.

-   [\<span class=\"icon\"\>​\</span\>MySQL](http://mysql.com/) ,
    version 5.0 or later
-   [\<span
    class=\"icon\"\>​\</span\>MySQLdb](http://sf.net/projects/mysql-python)
    , version 1.2.2 or later

It is **very** important to read carefully the [\<span
class=\"icon\"\>​\</span\>MySqlDb](http://trac.edgewall.org/intertrac/MySqlDb "MySqlDb in Trac project trac")
page before creating the database.

\<h3 id=\"OptionalDependencies\"\>Optional Dependencies\</h3\> \<h4
id=\"VersionControlSystem\"\>Version Control System\</h4\> \<h5
id=\"Subversion\"\>Subversion\</h5\>

-   [\<span
    class=\"icon\"\>​\</span\>Subversion](http://subversion.apache.org/)
    , 1.5.x or 1.6.x and the ***corresponding*** Python bindings. Older
    versions starting from 1.0, like 1.2.4, 1.3.2 or 1.4.2, etc. should
    still work. For troubleshooting information, check the [\<span
    class=\"icon\"\>​\</span\>TracSubversion](http://trac.edgewall.org/intertrac/TracSubversion%23Troubleshooting "TracSubversion#Troubleshooting in Trac project trac")
    page.

There are [\<span class=\"icon\"\>​\</span\>pre-compiled SWIG
bindings](http://subversion.apache.org/packages.html) available for
various platforms. (Good luck finding precompiled SWIG bindings for any
Windows package at that listing. [TracSubversion?](TracSubversion)
points you to [\<span
class=\"icon\"\>​\</span\>Algazam](http://alagazam.net) , which works
for me under Python 2.6.)

Note that Trac **doesn\'t** use [\<span
class=\"icon\"\>​\</span\>PySVN](http://pysvn.tigris.org/) , neither
does it work yet with the newer \<tt\>ctype\</tt\>-style bindings.

**Please note:** if using Subversion, Trac must be installed on the
**same machine** . Remote repositories are currently [\<span
class=\"icon\"\>​\</span\>not
supported](http://trac.edgewall.org/intertrac/ticket%3A493 "ticket:493 in Trac project trac")
.

\<h5 id=\"Others\"\>Others\</h5\>

Support for other version control systems is provided via third-parties.
See [\<span
class=\"icon\"\>​\</span\>PluginList](http://trac.edgewall.org/intertrac/PluginList "PluginList in Trac project trac")
and [\<span
class=\"icon\"\>​\</span\>VersionControlSystem](http://trac.edgewall.org/intertrac/VersionControlSystem "VersionControlSystem in Trac project trac")
.

\<h4 id=\"WebServer\"\>Web Server\</h4\>

A web server is optional because Trac is shipped with a server included,
see the [Running the Standalone
Server](TracInstall#RunningtheStandaloneServer) section below.

Alternatively you configure Trac to run in any of the following
environments.

-   [\<span class=\"icon\"\>​\</span\>Apache](http://httpd.apache.org/)
    with
    -   [\<span
        class=\"icon\"\>​\</span\>mod\_wsgi](http://code.google.com/p/modwsgi/)
        , see [TracModWSGI](TracModWSGI) and [\<span
        class=\"icon\"\>​\</span\>http://code.google.com/p/modwsgi/wiki/IntegrationWithTrac](http://code.google.com/p/modwsgi/wiki/IntegrationWithTrac)
    -   [\<span class=\"icon\"\>​\</span\>mod\_python
        3.3.1](http://modpython.org/) , deprecated: see
        [TracModPython](TracModPython) )
-   a [\<span
    class=\"icon\"\>​\</span\>FastCGI](http://www.fastcgi.com/) -capable
    web server (see [TracFastCgi](TracFastCgi) )
-   an [\<span
    class=\"icon\"\>​\</span\>AJP](http://tomcat.apache.org/connectors-doc/ajp/ajpv13a.html)
    -capable web server (see [\<span
    class=\"icon\"\>​\</span\>TracOnWindowsIisAjp](http://trac.edgewall.org/intertrac/TracOnWindowsIisAjp "TracOnWindowsIisAjp in Trac project trac")
    )
-   a CGI-capable web server (see [TracCgi](TracCgi) ), **but usage of
    Trac as a cgi script is highly discouraged** , better use one of the
    previous options.

\<h4 id=\"OtherPythonPackages\"\>Other Python Packages\</h4\>

-   [\<span class=\"icon\"\>​\</span\>Babel](http://babel.edgewall.org)
    , version ≥ 0.9.5, needed for localization support (unreleased
    version 1.0dev should work as well)
-   [\<span
    class=\"icon\"\>​\</span\>docutils](http://docutils.sourceforge.net/)
    , version ≥ 0.3.9 for [WikiRestructuredText](WikiRestructuredText) .
-   [\<span
    class=\"icon\"\>​\</span\>Pygments](http://pygments.pocoo.org) for
    [syntax highlighting](TracSyntaxColoring) . [\<span
    class=\"icon\"\>​\</span\>SilverCity](http://silvercity.sourceforge.net/)
    and/or [\<span
    class=\"icon\"\>​\</span\>Enscript](http://gnu.org/software/enscript/enscript.html)
    may still be used but are deprecated and you really should be using
    Pygments.
-   [\<span class=\"icon\"\>​\</span\>pytz](http://pytz.sf.net) to get a
    complete list of time zones, otherwise Trac will fall back on a
    shorter list from an internal time zone implementation.

**Attention** : The various available versions of these dependencies are
not necessarily interchangable, so please pay attention to the version
numbers above. If you are having trouble getting Trac to work please
double-check all the dependencies before asking for help on the [\<span
class=\"icon\"\>​\</span\>MailingList](http://trac.edgewall.org/intertrac/MailingList "MailingList in Trac project trac")
or [\<span
class=\"icon\"\>​\</span\>IrcChannel](http://trac.edgewall.org/intertrac/IrcChannel "IrcChannel in Trac project trac")
.

Please refer to the documentation of these packages to find out how they
are best installed. In addition, most of the [\<span
class=\"icon\"\>​\</span\>platform-specific
instructions](http://trac.edgewall.org/intertrac/TracInstallPlatforms "TracInstallPlatforms in Trac project trac")
also describe the installation of the dependencies. Keep in mind however
that the information there *probably concern older versions of Trac than
the one you\'re installing* (there are even some pages that are still
talking about Trac 0.8!).

\<h2 id=\"InstallingTrac\"\>Installing Trac\</h2\> \<h3
id=\"Usingeasy\_install\"\>Using \<tt\>easy\_install\</tt\>\</h3\>

One way to install Trac is using [\<span
class=\"icon\"\>​\</span\>setuptools](http://pypi.python.org/pypi/setuptools)
. With setuptools you can install Trac from the subversion repository;

A few examples:

-   install Trac 1.0:

        easy_install Trac==1.0

    (NOT YET ENABLED)

-   install latest development version 1.0dev:

        easy_install Trac==dev

    Note that in this case you won\'t have the possibility to run a
    localized version of Trac; either use a released version or install
    from source

\<h3 id=\"Usingpip\"\>Using \<tt\>pip\</tt\>\</h3\>

\'pip\' is an easy\_install replacement that is very useful to quickly
install python packages. To get a trac installation up and running in
less than 5 minutes:

Assuming you want to have your entire pip installation in
\<tt\>/opt/user/trac\</tt\>

-   pip -E /opt/user/trac install trac psycopg2 

or

-   pip -E /opt/user/trac install trac mysql-python 

Make sure your OS specific headers are available for pip to
automatically build PostgreSQL (libpq-dev) or MySQL (libmysqlclient-dev)
bindings.

pip will automatically resolve all dependencies (like Genshi, pygments,
etc.) and download the latest packages on pypi.python.org and create a
self contained installation in \<tt\>/opt/user/trac\</tt\>.

All commands (\<tt\>tracd\</tt\>, \<tt\>trac-admin\</tt\>) are available
in \<tt\>/opt/user/trac/bin\</tt\>. This can also be leveraged for
\<tt\>mod\_python\</tt\> (using \<tt\>PythonHandler\</tt\> directive)
and \<tt\>mod\_wsgi\</tt\> (using \<tt\>WSGIDaemonProcess\</tt\>
directive)

Additionally, you can install several trac plugins (listed [\<span
class=\"icon\"\>​\</span\>here](http://pypi.python.org/pypi?:action=search&term=trac&submit=search)
) through pip.

\<h3 id=\"Fromsource\"\>From source\</h3\>

Of course, using the python-typical setup at the top of the source
directory also works.

You can obtain the source for a .tar.gz or .zip file corresponding to a
release (e.g. Trac-1.0.tar.gz), or you can get the source directly from
the repository (see Trac:SubversionRepository for details).

    $ python ./setup.py install

*You\'ll need root permissions or equivalent for this step.*

This will byte-compile the python source code and install it as an .egg
file or folder in the \<tt\>site-packages\</tt\> directory of your
Python installation. The .egg will also contain all other resources
needed by standard Trac, such as htdocs and templates.

The script will also install the [trac-admin](TracAdmin) command-line
tool, used to create and maintain [project
environments](TracEnvironment) , as well as the [tracd](TracStandalone)
standalone server.

If you install from source and want to make Trac available in other
languages, make sure Babel is installed. Only then, perform the
\<tt\>install\</tt\> (or simply redo the \<tt\>install\</tt\> once again
afterwards if you realize Babel was not yet installed):

    $ python ./setup.py install

Alternatively, you can do a \<tt\>bdist\_egg\</tt\> and copy the .egg
from dist/ to the place of your choice, or you can create a Windows
installer (\<tt\>bdist\_wininst\</tt\>).

\<h3 id=\"AdvancedOptions\"\>Advanced Options\</h3\>

To install Trac to a custom location, or find out about other advanced
installation options, run:

    easy_install --help

Also see [\<span class=\"icon\"\>​\</span\>Installing Python
Modules](http://docs.python.org/inst/inst.html) for detailed
information.

Specifically, you might be interested in:

    easy_install --prefix=/path/to/installdir

or, if installing Trac to a Mac OS X system:

    easy_install --prefix=/usr/local --install-dir=/Library/Python/2.5/site-packages

Note: If installing on Mac OS X 10.6 running \<tt\> easy\_install
http://svn.edgewall.org/repos/trac/trunk \</tt\> will install into
\<tt\> /usr/local \</tt\> and \<tt\> /Library/Python/2.6/site-packages
\</tt\> by default

The above will place your \<tt\>tracd\</tt\> and \<tt\>trac-admin\</tt\>
commands into \<tt\>/usr/local/bin\</tt\> and will install the Trac
libraries and dependencies into
\<tt\>/Library/Python/2.5/site-packages\</tt\>, which is Apple\'s
preferred location for third-party Python application installations.

\<h2 id=\"CreatingaProjectEnvironment\"\>Creating a Project
Environment\</h2\>

A [Trac environment](TracEnvironment) is the backend storage where Trac
stores information like wiki pages, tickets, reports, settings, etc. An
environment is basically a directory that contains a human-readable
[configuration file](TracIni) , and various other files and directories.

A new environment is created using [trac-admin](TracAdmin) :

    $ trac-admin /path/to/myproject initenv

[trac-admin](TracAdmin) will prompt you for the information it needs to
create the environment, such as the name of the project and the
[database connection string](TracEnvironment#DatabaseConnectionStrings)
. If you\'re not sure what to specify for one of these options, just
press \<tt\>\<Enter\>\</tt\> to use the default value.

Using the default database connection string in particular will always
work as long as you have SQLite installed. For the other [database
backends?](DatabaseBackend) you should plan ahead and already have a
database ready to use at this point.

Since 0.12, Trac doesn\'t ask for a [source code
repository](TracEnvironment#SourceCodeRepository) anymore when creating
an environment. Repositories can be [added](TracRepositoryAdmin)
afterward, or the version control support can be disabled completely if
you don\'t need it.

Also note that the values you specify here can be changed later by
directly editing the [conf/trac.ini](TracIni) configuration file.

Finally, make sure the user account under which the web front-end runs
will have **write permissions** to the environment directory and all the
files inside. This will be the case if you run \<tt\>trac-admin \...
initenv\</tt\> as this user. If not, you should set the correct user
afterwards. For example on Linux, with the web server running as user
\<tt\>apache\</tt\> and group \<tt\>apache\</tt\>, enter:

    # chown -R apache.apache /path/to/myproject

\<div class=\"important\"\>

**Warning:** Please only use ASCII-characters for account name and
project path, unicode characters are not supported there.

\</div\>\<h2 id=\"DeployingTrac\"\>Deploying Trac\</h2\> \<h3
id=\"RunningtheStandaloneServer\"\>Running the Standalone Server\</h3\>

After having created a Trac environment, you can easily try the web
interface by running the standalone server [tracd](TracStandalone) :

    $ tracd --port 8000 /path/to/myproject

Then, fire up a browser and visit \<tt\>http://localhost:8000/\</tt\>.
You should get a simple listing of all environments that
\<tt\>tracd\</tt\> knows about. Follow the link to the environment you
just created, and you should see Trac in action. If you only plan on
managing a single project with Trac you can have the standalone server
skip the environment list by starting it like this:

    $ tracd -s --port 8000 /path/to/myproject

\<h3 id=\"RunningTraconaWebServer\"\>Running Trac on a Web Server\</h3\>

Trac provides various options for connecting to a \"real\" web server:

-   [FastCGI](TracFastCgi)
-   [mod\_wsgi](TracModWSGI)
-   *[mod\_python](TracModPython) (no longer recommended, as mod\_python
    is not actively maintained anymore)*
-   *[CGI](TracCgi) (should not be used, as the performance is far from
    optimal)*

Trac also supports [\<span
class=\"icon\"\>​\</span\>AJP](http://trac.edgewall.org/intertrac/TracOnWindowsIisAjp "TracOnWindowsIisAjp in Trac project trac")
which may be your choice if you want to connect to IIS. Other deployment
scenarios are possible: [\<span
class=\"icon\"\>​\</span\>nginx](http://trac.edgewall.org/intertrac/TracNginxRecipe "TracNginxRecipe in Trac project trac")
, [\<span
class=\"icon\"\>​\</span\>uwsgi](http://projects.unbit.it/uwsgi/wiki/Example#Traconapacheinasub-uri)
, [\<span
class=\"icon\"\>​\</span\>Isapi-wsgi](http://trac.edgewall.org/intertrac/TracOnWindowsIisIsapi "TracOnWindowsIisIsapi in Trac project trac")
etc.

\<h4 id=\"cgi-bin\"\>Generating the Trac cgi-bin directory\</h4\>

In order for Trac to function properly with FastCGI you need to have a
\<tt\>trac.fcgi\</tt\> file and for mod\_wsgi a \<tt\>trac.wsgi\</tt\>
file. These are Python scripts which load the appropriate Python code.
They can be generated using the \<tt\>deploy\</tt\> option of
[trac-admin](TracAdmin) .

There is, however, a bit of a chicken-and-egg problem. The
[trac-admin](TracAdmin) command requires an existing environment to
function, but complains if the deploy directory already exists. This is
a problem, because environments are often stored in a subdirectory of
the deploy. The solution is to do something like this:

    mkdir -p /usr/share/trac/projects/my-project
    trac-admin /usr/share/trac/projects/my-project initenv
    trac-admin /usr/share/trac/projects/my-project deploy /tmp/deploy
    mv /tmp/deploy/* /usr/share/trac

\<h4 id=\"MappingStaticResources\"\>Mapping Static Resources\</h4\>

Out of the box, Trac will pass static resources such as style sheets or
images through itself. For anything but a tracd only based deployment,
this is far from optimal as the web server could be set up to directly
serve those static resources (for CGI setup, this is **highly
undesirable** and will cause abysmal performance).

Web servers such as [\<span
class=\"icon\"\>​\</span\>Apache](http://httpd.apache.org/) allow you to
create "Aliases" to resources, giving them a virtual URL that doesn\'t
necessarily reflect the layout of the servers file system. We also can
map requests for static resources directly to the directory on the file
system, avoiding processing these requests by Trac itself.

There are two primary URL paths for static resources -
\<tt\>/chrome/common\</tt\> and \<tt\>/chrome/site\</tt\>. Plugins can
add their own resources, usually accessible by
\<tt\>/chrome/\<plugin\>\</tt\> path, so its important to override only
known paths and not try to make universal \<tt\>/chrome\</tt\> alias for
everything.

Note that in order to get those static resources on the filesystem, you
need first to extract the relevant resources from Trac using the
[trac-admin](TracAdmin) \<tt\> \<environment\> deploy\</tt\> command:

    deploy <directory>

        Extract static resources from Trac and all plugins

The target \<tt\>\<directory\>\</tt\> will then contain an
\<tt\>htdocs\</tt\> directory with:

-   \<tt\>site/\</tt\> - a copy of the environment\'s directory
    \<tt\>htdocs/\</tt\>
-   \<tt\>common/\</tt\> - the static resources of Trac itself
-   \<tt\>\<plugins\>/\</tt\> - one directory for each resource
    directory managed by the plugins enabled for this environment

\<h5 id=\"ScriptAlias-example\"\>Example: Apache and
\<tt\>ScriptAlias\</tt\>\</h5\>

Assuming the deployment has been done this way:

    $ trac-admin /var/trac/env deploy /path/to/trac/htdocs/common

Add the following snippet to Apache configuration *before* the
\<tt\>ScriptAlias\</tt\> or \<tt\>WSGIScriptAlias\</tt\> (which map all
the other requests to the Trac application), changing paths to match
your deployment:

    Alias /trac/chrome/common /path/to/trac/htdocs/common
    Alias /trac/chrome/site /path/to/trac/htdocs/site

    <Directory "/path/to/www/trac/htdocs">
      Order allow,deny
      Allow from all
    </Directory>

If using mod\_python, you might want to add this too (otherwise, the
alias will be ignored):

    <Location "/trac/chrome/common/">
      SetHandler None
    </Location>

Note that we mapped \<tt\>/trac\</tt\> part of the URL to the
\<tt\>trac.\*cgi\</tt\> script, and the path
\<tt\>/trac/chrome/common\</tt\> is the path you have to append to that
location to intercept requests to the static resources.

Similarly, if you have static resources in a project\'s
\<tt\>htdocs\</tt\> directory (which is referenced by
\<tt\>/trac/chrome/site\</tt\> URL in themes), you can configure Apache
to serve those resources (again, put this *before* the
\<tt\>ScriptAlias\</tt\> or \<tt\>WSGIScriptAlias\</tt\> for the .\*cgi
scripts, and adjust names and locations to match your installation):

    Alias /trac/chrome/site /path/to/projectenv/htdocs

    <Directory "/path/to/projectenv/htdocs">
      Order allow,deny
      Allow from all
    </Directory>

Alternatively to aliasing \<tt\>/trac/chrome/common\</tt\>, you can tell
Trac to generate direct links for those static resources (and only
those), using the [\[trac\]
htdocs\_location](http://trac.sasview.org/wiki/TracIni#trac-section)
configuration setting:

    [trac]
    htdocs_location = http://static.example.org/trac-common/

Note that this makes it easy to have a dedicated domain serve those
static resources (preferentially [\<span
class=\"icon\"\>​\</span\>cookie-less](http://code.google.com/speed/page-speed/docs/request.html#ServeFromCookielessDomain)
).

Of course, you still need to make the Trac \<tt\>htdocs/common\</tt\>
directory available through the web server at the specified URL, for
example by copying (or linking) the directory into the document root of
the web server:

    $ ln -s /path/to/trac/htdocs/common /var/www/static.example.org/trac-common

\<h4 id=\"SettingupthePluginCache\"\>Setting up the Plugin Cache\</h4\>

Some Python plugins need to be extracted to a cache directory. By
default the cache resides in the home directory of the current user.
When running Trac on a Web Server as a dedicated user (which is highly
recommended) who has no home directory, this might prevent the plugins
from starting. To override the cache location you can set the
PYTHON\_EGG\_CACHE environment variable. Refer to your server
documentation for detailed instructions on how to set environment
variables.

\<h2 id=\"ConfiguringAuthentication\"\>Configuring Authentication\</h2\>

Trac uses HTTP authentication. You\'ll need to configure your webserver
to request authentication when the \<tt\>\.../login\</tt\> URL is hit
(the virtual path of the \"login\" button). Trac will automatically pick
the REMOTE\_USER variable up after you provide your credentials.
Therefore, all user management goes through your web server
configuration. Please consult the documentation of your web server for
more info.

The process of adding, removing, and configuring user accounts for
authentication depends on the specific way you run Trac.

Please refer to one of the following sections:

-   [TracStandalone\#UsingAuthentication](TracStandalone#UsingAuthentication)
    if you use the standalone server, \<tt\>tracd\</tt\>.
-   [TracModWSGI\#ConfiguringAuthentication](TracModWSGI#ConfiguringAuthentication)
    if you use the Apache web server, with any of its front end:
    \<tt\>mod\_wsgi\</tt\> of course, but the same instructions applies
    also for \<tt\>mod\_python\</tt\>, \<tt\>mod\_fcgi\</tt\> or
    \<tt\>mod\_fastcgi\</tt\>.
-   [TracFastCgi](TracFastCgi) if you\'re using another web server with
    FCGI support (Cherokee, Lighttpd, LiteSpeed, nginx)

\<h2 id=\"Grantingadminrightstotheadminuser\"\>Granting admin rights to
the admin user\</h2\>

Grant admin rights to user admin:

    $ trac-admin /path/to/myproject permission add admin TRAC_ADMIN

This user will have an \"Admin\" entry menu that will allow you to admin
your trac project.

\<h2 id=\"Finishingtheinstall\"\>Finishing the install\</h2\> \<h3
id=\"AutomaticreferencetotheSVNchangesetsinTractickets\"\>Automatic
reference to the SVN changesets in Trac tickets\</h3\>

You can configure SVN to automatically add a reference to the changeset
into the ticket comments, whenever changes are committed to the
repository. The description of the commit needs to contain one of the
following formulas:

-   **\<tt\>Refs \#123\</tt\>** - to reference this changeset in
    \<tt\>\#123\</tt\> ticket
-   **\<tt\>Fixes \#123\</tt\>** - to reference this changeset and close
    \<tt\>\#123\</tt\> ticket with the default status *fixed*

This functionality requires a post-commit hook to be installed as
described in [TracRepositoryAdmin](TracRepositoryAdmin#ExplicitSync) ,
and enabling the optional commit updater components by adding the
following line to the \<tt\>\[components\]\</tt\> section of your
[trac.ini](http://trac.sasview.org/wiki/TracIni#components-section) , or
enabling the components in the \"Plugins\" admin panel.

    tracopt.ticket.commit_updater.* = enabled

For more information, see the documentation of the
\<tt\>CommitTicketUpdater\</tt\> component in the \"Plugins\" admin
panel.

\<h3 id=\"UsingTrac\"\>Using Trac\</h3\>

Once you have your Trac site up and running, you should be able to
create tickets, view the timeline, browse your version control
repository if configured, etc.

Keep in mind that *anonymous* (not logged in) users can by default
access only a few of the features, in particular they will have a
read-only access to the resources. You will need to configure
authentication and grant additional [permissions](TracPermissions) to
authenticated users to see the full set of features.

*Enjoy!*

[\<span class=\"icon\"\>​\</span\>The Trac
Team](http://trac.edgewall.org/intertrac/TracTeam "TracTeam in Trac project trac")

\<hr /\>

See also: [\<span
class=\"icon\"\>​\</span\>TracInstallPlatforms](http://trac.edgewall.org/intertrac/TracInstallPlatforms "TracInstallPlatforms in Trac project trac")
, [TracGuide](TracGuide) , [TracUpgrade](TracUpgrade) ,
[TracPermissions](TracPermissions)

\</body\>\</html\>
