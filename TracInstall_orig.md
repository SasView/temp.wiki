Trac Installation Guide for 1.0 {#TracInstallationGuidefor1.0}
===============================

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

Trac is written in the Python programming language and needs a database, [[​]{.icon}SQLite](http://sqlite.org/){.ext-link}, [[​]{.icon}PostgreSQL](http://www.postgresql.org/){.ext-link}, or [[​]{.icon}MySQL](http://mysql.com/){.ext-link}. For HTML rendering, Trac uses the [[​]{.icon}Genshi](http://genshi.edgewall.org){.ext-link} templating system.

Since version 0.12, Trac can also be localized, and there\'s probably a translation available for your language. If you want to be able to use the Trac interface in other languages, then make sure you have installed the optional package [Babel](http://trac.sasview.org/wiki/TracInstall#OtherPythonPackages){.wiki}. Pay attention to the extra steps for localization support in the [Installing Trac](http://trac.sasview.org/wiki/TracInstall#InstallingTrac){.wiki} section below. Lacking Babel, you will only get the default english version, as usual.

If you\'re interested in contributing new translations for other languages or enhance the existing translations, then please have a look at [[​]{.icon}TracL10N](http://trac.edgewall.org/intertrac/TracL10N "TracL10N in Trac project trac"){.ext-link}.

What follows are generic instructions for installing and setting up Trac and its requirements. While you may find instructions for installing Trac on specific systems at [[​]{.icon}TracInstallPlatforms](http://trac.edgewall.org/intertrac/TracInstallPlatforms "TracInstallPlatforms in Trac project trac"){.ext-link} on the main Trac site, please be sure to **first read through these general instructions** to get a good understanding of the tasks involved.

#### Installation Steps

1.  [Dependencies](#Dependencies)
    1.  [Mandatory Dependencies](#MandatoryDependencies)
    2.  [Optional Dependencies](#OptionalDependencies)
2.  [Installing Trac](#InstallingTrac)
    1.  [Using `easy_install`](#Usingeasy_install)
    2.  [Using `pip`](#Usingpip)
    3.  [From source](#Fromsource)
    4.  [Advanced Options](#AdvancedOptions)
3.  [Creating a Project Environment](#CreatingaProjectEnvironment)
4.  [Deploying Trac](#DeployingTrac)
    1.  [Running the Standalone Server](#RunningtheStandaloneServer)
    2.  [Running Trac on a Web Server](#RunningTraconaWebServer)
5.  [Configuring Authentication](#ConfiguringAuthentication)
6.  [Granting admin rights to the admin user](#Grantingadminrightstotheadminuser)
7.  [Finishing the install](#Finishingtheinstall)
    1.  [Automatic reference to the SVN changesets in Trac tickets](#AutomaticreferencetotheSVNchangesetsinTractickets)
    2.  [Using Trac](#UsingTrac)

Dependencies {#Dependencies}
------------

### Mandatory Dependencies {#MandatoryDependencies}

To install Trac, the following software packages must be installed:

-   [[​]{.icon}Python](http://www.python.org/){.ext-link}, version ≥ 2.5 and \< 3.0 (note that we dropped the support for Python 2.4 in this release)
-   [[​]{.icon}setuptools](http://peak.telecommunity.com/DevCenter/setuptools){.ext-link}, version ≥ 0.6, or better yet, [[​]{.icon}distribute](http://pypi.python.org/pypi/distribute){.ext-link}
-   [[​]{.icon}Genshi](http://genshi.edgewall.org/wiki/Download){.ext-link}, version ≥ 0.6 (unreleased version 0.7dev should work as well)

You also need a database system and the corresponding python bindings. The database can be either SQLite, PostgreSQL or MySQL.

#### For the SQLite database {#ForSQLite}

As you must be using Python 2.5, 2.6 or 2.7, you already have the SQLite database bindings bundled with the standard distribution of Python (the `sqlite3` module).

However, if you\'d like, you can download the latest and greatest version of [[​]{.icon}Pysqlite](http://trac.edgewall.org/intertrac/Pysqlite "Pysqlite in Trac project trac"){.ext-link} from [[​]{.icon}google code](http://code.google.com/p/pysqlite/downloads/list){.ext-link}, where you\'ll find the Windows installers or the `tar.gz` archive for building from source:

``` {.wiki}
$ tar xvfz <version>.tar.gz 
$ cd <version> 
$ python setup.py build_static install 
```

This will download the latest SQLite code and build the bindings.

SQLite 2.x is no longer supported.

A known bug [PySqlite?](http://trac.sasview.org/wiki/PySqlite){.missing .wiki} versions 2.5.2-4 prohibits upgrade of trac databases from 0.11.x to 0.12. Please use versions 2.5.5 and newer or 2.5.1 and older. See [\#9434]{.missing .ticket} for more detail.

See additional information in [[​]{.icon}PySqlite](http://trac.edgewall.org/intertrac/PySqlite "PySqlite in Trac project trac"){.ext-link}.

#### For the PostgreSQL database {#ForPostgreSQL}

You need to install the database and its Python bindings:

-   [[​]{.icon}PostgreSQL](http://www.postgresql.org/){.ext-link}, version 8.0 or later
-   [[​]{.icon}psycopg2](http://pypi.python.org/pypi/psycopg2){.ext-link}

See [[​]{.icon}DatabaseBackend](http://trac.edgewall.org/intertrac/DatabaseBackend%23Postgresql "DatabaseBackend#Postgresql in Trac project trac"){.ext-link} for details.

#### For the MySQL database {#ForMySQL}

Trac can now work quite well with MySQL, provided you follow the guidelines.

-   [[​]{.icon}MySQL](http://mysql.com/){.ext-link}, version 5.0 or later
-   [[​]{.icon}MySQLdb](http://sf.net/projects/mysql-python){.ext-link}, version 1.2.2 or later

It is **very** important to read carefully the [[​]{.icon}MySqlDb](http://trac.edgewall.org/intertrac/MySqlDb "MySqlDb in Trac project trac"){.ext-link} page before creating the database.

### Optional Dependencies {#OptionalDependencies}

#### Version Control System {#VersionControlSystem}

##### Subversion {#Subversion}

-   [[​]{.icon}Subversion](http://subversion.apache.org/){.ext-link}, 1.5.x or 1.6.x and the ***corresponding*** Python bindings. Older versions starting from 1.0, like 1.2.4, 1.3.2 or 1.4.2, etc. should still work. For troubleshooting information, check the [[​]{.icon}TracSubversion](http://trac.edgewall.org/intertrac/TracSubversion%23Troubleshooting "TracSubversion#Troubleshooting in Trac project trac"){.ext-link} page.

There are [[​]{.icon}pre-compiled SWIG bindings](http://subversion.apache.org/packages.html){.ext-link} available for various platforms. (Good luck finding precompiled SWIG bindings for any Windows package at that listing. [TracSubversion?](http://trac.sasview.org/wiki/TracSubversion){.missing .wiki} points you to [[​]{.icon}Algazam](http://alagazam.net){.ext-link}, which works for me under Python 2.6.)

Note that Trac **doesn\'t** use [[​]{.icon}PySVN](http://pysvn.tigris.org/){.ext-link}, neither does it work yet with the newer `ctype`-style bindings.

**Please note:** if using Subversion, Trac must be installed on the **same machine**. Remote repositories are currently [[​]{.icon}not supported](http://trac.edgewall.org/intertrac/ticket%3A493 "ticket:493 in Trac project trac"){.ext-link}.

##### Others {#Others}

Support for other version control systems is provided via third-parties. See [[​]{.icon}PluginList](http://trac.edgewall.org/intertrac/PluginList "PluginList in Trac project trac"){.ext-link} and [[​]{.icon}VersionControlSystem](http://trac.edgewall.org/intertrac/VersionControlSystem "VersionControlSystem in Trac project trac"){.ext-link}.

#### Web Server {#WebServer}

A web server is optional because Trac is shipped with a server included, see the [Running the Standalone Server](http://trac.sasview.org/wiki/TracInstall#RunningtheStandaloneServer){.wiki} section below.

Alternatively you configure Trac to run in any of the following environments.

-   [[​]{.icon}Apache](http://httpd.apache.org/){.ext-link} with
    -   [[​]{.icon}mod\_wsgi](http://code.google.com/p/modwsgi/){.ext-link}, see [TracModWSGI](http://trac.sasview.org/wiki/TracModWSGI){.wiki} and [[​]{.icon}http://code.google.com/p/modwsgi/wiki/IntegrationWithTrac](http://code.google.com/p/modwsgi/wiki/IntegrationWithTrac){.ext-link}
    -   [[​]{.icon}mod\_python 3.3.1](http://modpython.org/){.ext-link}, deprecated: see [TracModPython](http://trac.sasview.org/wiki/TracModPython){.wiki})
-   a [[​]{.icon}FastCGI](http://www.fastcgi.com/){.ext-link}-capable web server (see [TracFastCgi](http://trac.sasview.org/wiki/TracFastCgi){.wiki})
-   an [[​]{.icon}AJP](http://tomcat.apache.org/connectors-doc/ajp/ajpv13a.html){.ext-link}-capable web server (see [[​]{.icon}TracOnWindowsIisAjp](http://trac.edgewall.org/intertrac/TracOnWindowsIisAjp "TracOnWindowsIisAjp in Trac project trac"){.ext-link})
-   a CGI-capable web server (see [TracCgi](http://trac.sasview.org/wiki/TracCgi){.wiki}), **but usage of Trac as a cgi script is highly discouraged**, better use one of the previous options.

#### Other Python Packages {#OtherPythonPackages}

-   [[​]{.icon}Babel](http://babel.edgewall.org){.ext-link}, version ≥ 0.9.5, needed for localization support (unreleased version 1.0dev should work as well)
-   [[​]{.icon}docutils](http://docutils.sourceforge.net/){.ext-link}, version ≥ 0.3.9 for [WikiRestructuredText](http://trac.sasview.org/wiki/WikiRestructuredText){.wiki}.
-   [[​]{.icon}Pygments](http://pygments.pocoo.org){.ext-link} for [syntax highlighting](http://trac.sasview.org/wiki/TracSyntaxColoring){.wiki}. [[​]{.icon}SilverCity](http://silvercity.sourceforge.net/){.ext-link} and/or [[​]{.icon}Enscript](http://gnu.org/software/enscript/enscript.html){.ext-link} may still be used but are deprecated and you really should be using Pygments.
-   [[​]{.icon}pytz](http://pytz.sf.net){.ext-link} to get a complete list of time zones, otherwise Trac will fall back on a shorter list from an internal time zone implementation.

**Attention**: The various available versions of these dependencies are not necessarily interchangable, so please pay attention to the version numbers above. If you are having trouble getting Trac to work please double-check all the dependencies before asking for help on the [[​]{.icon}MailingList](http://trac.edgewall.org/intertrac/MailingList "MailingList in Trac project trac"){.ext-link} or [[​]{.icon}IrcChannel](http://trac.edgewall.org/intertrac/IrcChannel "IrcChannel in Trac project trac"){.ext-link}.

Please refer to the documentation of these packages to find out how they are best installed. In addition, most of the [[​]{.icon}platform-specific instructions](http://trac.edgewall.org/intertrac/TracInstallPlatforms "TracInstallPlatforms in Trac project trac"){.ext-link} also describe the installation of the dependencies. Keep in mind however that the information there *probably concern older versions of Trac than the one you\'re installing* (there are even some pages that are still talking about Trac 0.8!).

Installing Trac {#InstallingTrac}
---------------

### Using `easy_install` {#Usingeasy_install}

One way to install Trac is using [[​]{.icon}setuptools](http://pypi.python.org/pypi/setuptools){.ext-link}. With setuptools you can install Trac from the subversion repository;

A few examples:

-   install Trac 1.0:

    ``` {.wiki}
    easy_install Trac==1.0
    ```

    (NOT YET ENABLED)

-   install latest development version 1.0dev:

    ``` {.wiki}
    easy_install Trac==dev
    ```

    Note that in this case you won\'t have the possibility to run a localized version of Trac; either use a released version or install from source

### Using `pip` {#Usingpip}

\'pip\' is an easy\_install replacement that is very useful to quickly install python packages. To get a trac installation up and running in less than 5 minutes:

Assuming you want to have your entire pip installation in `/opt/user/trac`

-   ``` {.wiki}
    pip -E /opt/user/trac install trac psycopg2 
    ```

or

-   ``` {.wiki}
    pip -E /opt/user/trac install trac mysql-python 
    ```

Make sure your OS specific headers are available for pip to automatically build PostgreSQL (libpq-dev) or MySQL (libmysqlclient-dev) bindings.

pip will automatically resolve all dependencies (like Genshi, pygments, etc.) and download the latest packages on pypi.python.org and create a self contained installation in `/opt/user/trac`.

All commands (`tracd`, `trac-admin`) are available in `/opt/user/trac/bin`. This can also be leveraged for `mod_python` (using `PythonHandler` directive) and `mod_wsgi` (using `WSGIDaemonProcess` directive)

Additionally, you can install several trac plugins (listed [[​]{.icon}here](http://pypi.python.org/pypi?:action=search&term=trac&submit=search){.ext-link}) through pip.

### From source {#Fromsource}

Of course, using the python-typical setup at the top of the source directory also works.

You can obtain the source for a .tar.gz or .zip file corresponding to a release (e.g. Trac-1.0.tar.gz), or you can get the source directly from the repository (see Trac:SubversionRepository for details).

``` {.wiki}
$ python ./setup.py install
```

*You\'ll need root permissions or equivalent for this step.*

This will byte-compile the python source code and install it as an .egg file or folder in the `site-packages` directory of your Python installation. The .egg will also contain all other resources needed by standard Trac, such as htdocs and templates.

The script will also install the [trac-admin](http://trac.sasview.org/wiki/TracAdmin){.wiki} command-line tool, used to create and maintain [project environments](http://trac.sasview.org/wiki/TracEnvironment){.wiki}, as well as the [tracd](http://trac.sasview.org/wiki/TracStandalone){.wiki} standalone server.

If you install from source and want to make Trac available in other languages, make sure Babel is installed. Only then, perform the `install` (or simply redo the `install` once again afterwards if you realize Babel was not yet installed):

``` {.wiki}
$ python ./setup.py install
```

Alternatively, you can do a `bdist_egg` and copy the .egg from dist/ to the place of your choice, or you can create a Windows installer (`bdist_wininst`).

### Advanced Options {#AdvancedOptions}

To install Trac to a custom location, or find out about other advanced installation options, run:

``` {.wiki}
easy_install --help
```

Also see [[​]{.icon}Installing Python Modules](http://docs.python.org/inst/inst.html){.ext-link} for detailed information.

Specifically, you might be interested in:

``` {.wiki}
easy_install --prefix=/path/to/installdir
```

or, if installing Trac to a Mac OS X system:

``` {.wiki}
easy_install --prefix=/usr/local --install-dir=/Library/Python/2.5/site-packages
```

Note: If installing on Mac OS X 10.6 running ` easy_install http://svn.edgewall.org/repos/trac/trunk ` will install into ` /usr/local ` and ` /Library/Python/2.6/site-packages ` by default

The above will place your `tracd` and `trac-admin` commands into `/usr/local/bin` and will install the Trac libraries and dependencies into `/Library/Python/2.5/site-packages`, which is Apple\'s preferred location for third-party Python application installations.

Creating a Project Environment {#CreatingaProjectEnvironment}
------------------------------

A [Trac environment](http://trac.sasview.org/wiki/TracEnvironment){.wiki} is the backend storage where Trac stores information like wiki pages, tickets, reports, settings, etc. An environment is basically a directory that contains a human-readable [configuration file](http://trac.sasview.org/wiki/TracIni){.wiki}, and various other files and directories.

A new environment is created using [trac-admin](http://trac.sasview.org/wiki/TracAdmin){.wiki}:

``` {.wiki}
$ trac-admin /path/to/myproject initenv
```

[trac-admin](http://trac.sasview.org/wiki/TracAdmin){.wiki} will prompt you for the information it needs to create the environment, such as the name of the project and the [database connection string](http://trac.sasview.org/wiki/TracEnvironment#DatabaseConnectionStrings){.wiki}. If you\'re not sure what to specify for one of these options, just press `<Enter>` to use the default value.

Using the default database connection string in particular will always work as long as you have SQLite installed. For the other [database backends?](http://trac.sasview.org/wiki/DatabaseBackend){.missing .wiki} you should plan ahead and already have a database ready to use at this point.

Since 0.12, Trac doesn\'t ask for a [source code repository](http://trac.sasview.org/wiki/TracEnvironment#SourceCodeRepository){.wiki} anymore when creating an environment. Repositories can be [added](http://trac.sasview.org/wiki/TracRepositoryAdmin){.wiki} afterward, or the version control support can be disabled completely if you don\'t need it.

Also note that the values you specify here can be changed later by directly editing the [conf/trac.ini](http://trac.sasview.org/wiki/TracIni){.wiki} configuration file.

Finally, make sure the user account under which the web front-end runs will have **write permissions** to the environment directory and all the files inside. This will be the case if you run `trac-admin ... initenv` as this user. If not, you should set the correct user afterwards. For example on Linux, with the web server running as user `apache` and group `apache`, enter:

``` {.wiki}
# chown -R apache.apache /path/to/myproject
```

::: {.important}
**Warning:** Please only use ASCII-characters for account name and project path, unicode characters are not supported there.
:::

Deploying Trac {#DeployingTrac}
--------------

### Running the Standalone Server {#RunningtheStandaloneServer}

After having created a Trac environment, you can easily try the web interface by running the standalone server [tracd](http://trac.sasview.org/wiki/TracStandalone){.wiki}:

``` {.wiki}
$ tracd --port 8000 /path/to/myproject
```

Then, fire up a browser and visit `http://localhost:8000/`. You should get a simple listing of all environments that `tracd` knows about. Follow the link to the environment you just created, and you should see Trac in action. If you only plan on managing a single project with Trac you can have the standalone server skip the environment list by starting it like this:

``` {.wiki}
$ tracd -s --port 8000 /path/to/myproject
```

### Running Trac on a Web Server {#RunningTraconaWebServer}

Trac provides various options for connecting to a \"real\" web server:

-   [FastCGI](http://trac.sasview.org/wiki/TracFastCgi){.wiki}
-   [mod\_wsgi](http://trac.sasview.org/wiki/TracModWSGI){.wiki}
-   *[mod\_python](http://trac.sasview.org/wiki/TracModPython){.wiki} (no longer recommended, as mod\_python is not actively maintained anymore)*
-   *[CGI](http://trac.sasview.org/wiki/TracCgi){.wiki} (should not be used, as the performance is far from optimal)*

Trac also supports [[​]{.icon}AJP](http://trac.edgewall.org/intertrac/TracOnWindowsIisAjp "TracOnWindowsIisAjp in Trac project trac"){.ext-link} which may be your choice if you want to connect to IIS. Other deployment scenarios are possible: [[​]{.icon}nginx](http://trac.edgewall.org/intertrac/TracNginxRecipe "TracNginxRecipe in Trac project trac"){.ext-link}, [[​]{.icon}uwsgi](http://projects.unbit.it/uwsgi/wiki/Example#Traconapacheinasub-uri){.ext-link}, [[​]{.icon}Isapi-wsgi](http://trac.edgewall.org/intertrac/TracOnWindowsIisIsapi "TracOnWindowsIisIsapi in Trac project trac"){.ext-link} etc.

#### Generating the Trac cgi-bin directory {#cgi-bin}

In order for Trac to function properly with FastCGI you need to have a `trac.fcgi` file and for mod\_wsgi a `trac.wsgi` file. These are Python scripts which load the appropriate Python code. They can be generated using the `deploy` option of [trac-admin](http://trac.sasview.org/wiki/TracAdmin){.wiki}.

There is, however, a bit of a chicken-and-egg problem. The [trac-admin](http://trac.sasview.org/wiki/TracAdmin){.wiki} command requires an existing environment to function, but complains if the deploy directory already exists. This is a problem, because environments are often stored in a subdirectory of the deploy. The solution is to do something like this:

``` {.wiki}
mkdir -p /usr/share/trac/projects/my-project
trac-admin /usr/share/trac/projects/my-project initenv
trac-admin /usr/share/trac/projects/my-project deploy /tmp/deploy
mv /tmp/deploy/* /usr/share/trac
```

#### Mapping Static Resources {#MappingStaticResources}

Out of the box, Trac will pass static resources such as style sheets or images through itself. For anything but a tracd only based deployment, this is far from optimal as the web server could be set up to directly serve those static resources (for CGI setup, this is **highly undesirable** and will cause abysmal performance).

Web servers such as [[​]{.icon}Apache](http://httpd.apache.org/){.ext-link} allow you to create "Aliases" to resources, giving them a virtual URL that doesn\'t necessarily reflect the layout of the servers file system. We also can map requests for static resources directly to the directory on the file system, avoiding processing these requests by Trac itself.

There are two primary URL paths for static resources - `/chrome/common` and `/chrome/site`. Plugins can add their own resources, usually accessible by `/chrome/<plugin>` path, so its important to override only known paths and not try to make universal `/chrome` alias for everything.

Note that in order to get those static resources on the filesystem, you need first to extract the relevant resources from Trac using the [trac-admin](http://trac.sasview.org/wiki/TracAdmin){.wiki}` <environment> deploy` command:

``` {.wiki}
deploy <directory>

    Extract static resources from Trac and all plugins
```

The target `<directory>` will then contain an `htdocs` directory with:

-   `site/` - a copy of the environment\'s directory `htdocs/`
-   `common/` - the static resources of Trac itself
-   `<plugins>/` - one directory for each resource directory managed by the plugins enabled for this environment

##### Example: Apache and `ScriptAlias` {#ScriptAlias-example}

Assuming the deployment has been done this way:

``` {.wiki}
$ trac-admin /var/trac/env deploy /path/to/trac/htdocs/common
```

Add the following snippet to Apache configuration *before* the `ScriptAlias` or `WSGIScriptAlias` (which map all the other requests to the Trac application), changing paths to match your deployment:

``` {.wiki}
Alias /trac/chrome/common /path/to/trac/htdocs/common
Alias /trac/chrome/site /path/to/trac/htdocs/site

<Directory "/path/to/www/trac/htdocs">
  Order allow,deny
  Allow from all
</Directory>
```

If using mod\_python, you might want to add this too (otherwise, the alias will be ignored):

``` {.wiki}
<Location "/trac/chrome/common/">
  SetHandler None
</Location>
```

Note that we mapped `/trac` part of the URL to the `trac.*cgi` script, and the path `/trac/chrome/common` is the path you have to append to that location to intercept requests to the static resources.

Similarly, if you have static resources in a project\'s `htdocs` directory (which is referenced by `/trac/chrome/site` URL in themes), you can configure Apache to serve those resources (again, put this *before* the `ScriptAlias` or `WSGIScriptAlias` for the .\*cgi scripts, and adjust names and locations to match your installation):

``` {.wiki}
Alias /trac/chrome/site /path/to/projectenv/htdocs

<Directory "/path/to/projectenv/htdocs">
  Order allow,deny
  Allow from all
</Directory>
```

Alternatively to aliasing `/trac/chrome/common`, you can tell Trac to generate direct links for those static resources (and only those), using the [\[trac\] htdocs\_location](http://trac.sasview.org/wiki/TracIni#trac-section){.wiki} configuration setting:

``` {.wiki}
[trac]
htdocs_location = http://static.example.org/trac-common/
```

Note that this makes it easy to have a dedicated domain serve those static resources (preferentially [[​]{.icon}cookie-less](http://code.google.com/speed/page-speed/docs/request.html#ServeFromCookielessDomain){.ext-link}).

Of course, you still need to make the Trac `htdocs/common` directory available through the web server at the specified URL, for example by copying (or linking) the directory into the document root of the web server:

``` {.wiki}
$ ln -s /path/to/trac/htdocs/common /var/www/static.example.org/trac-common
```

#### Setting up the Plugin Cache {#SettingupthePluginCache}

Some Python plugins need to be extracted to a cache directory. By default the cache resides in the home directory of the current user. When running Trac on a Web Server as a dedicated user (which is highly recommended) who has no home directory, this might prevent the plugins from starting. To override the cache location you can set the PYTHON\_EGG\_CACHE environment variable. Refer to your server documentation for detailed instructions on how to set environment variables.

Configuring Authentication {#ConfiguringAuthentication}
--------------------------

Trac uses HTTP authentication. You\'ll need to configure your webserver to request authentication when the `.../login` URL is hit (the virtual path of the \"login\" button). Trac will automatically pick the REMOTE\_USER variable up after you provide your credentials. Therefore, all user management goes through your web server configuration. Please consult the documentation of your web server for more info.

The process of adding, removing, and configuring user accounts for authentication depends on the specific way you run Trac.

Please refer to one of the following sections:

-   [TracStandalone\#UsingAuthentication](http://trac.sasview.org/wiki/TracStandalone#UsingAuthentication){.wiki} if you use the standalone server, `tracd`.
-   [TracModWSGI\#ConfiguringAuthentication](http://trac.sasview.org/wiki/TracModWSGI#ConfiguringAuthentication){.wiki} if you use the Apache web server, with any of its front end: `mod_wsgi` of course, but the same instructions applies also for `mod_python`, `mod_fcgi` or `mod_fastcgi`.
-   [TracFastCgi](http://trac.sasview.org/wiki/TracFastCgi){.wiki} if you\'re using another web server with FCGI support (Cherokee, Lighttpd, LiteSpeed, nginx)

Granting admin rights to the admin user {#Grantingadminrightstotheadminuser}
---------------------------------------

Grant admin rights to user admin:

``` {.wiki}
$ trac-admin /path/to/myproject permission add admin TRAC_ADMIN
```

This user will have an \"Admin\" entry menu that will allow you to admin your trac project.

Finishing the install {#Finishingtheinstall}
---------------------

### Automatic reference to the SVN changesets in Trac tickets {#AutomaticreferencetotheSVNchangesetsinTractickets}

You can configure SVN to automatically add a reference to the changeset into the ticket comments, whenever changes are committed to the repository. The description of the commit needs to contain one of the following formulas:

-   **`Refs #123`** - to reference this changeset in `#123` ticket
-   **`Fixes #123`** - to reference this changeset and close `#123` ticket with the default status *fixed*

This functionality requires a post-commit hook to be installed as described in [TracRepositoryAdmin](http://trac.sasview.org/wiki/TracRepositoryAdmin#ExplicitSync){.wiki}, and enabling the optional commit updater components by adding the following line to the `[components]` section of your [trac.ini](http://trac.sasview.org/wiki/TracIni#components-section){.wiki}, or enabling the components in the \"Plugins\" admin panel.

``` {.wiki}
tracopt.ticket.commit_updater.* = enabled
```

For more information, see the documentation of the `CommitTicketUpdater` component in the \"Plugins\" admin panel.

### Using Trac {#UsingTrac}

Once you have your Trac site up and running, you should be able to create tickets, view the timeline, browse your version control repository if configured, etc.

Keep in mind that *anonymous* (not logged in) users can by default access only a few of the features, in particular they will have a read-only access to the resources. You will need to configure authentication and grant additional [permissions](http://trac.sasview.org/wiki/TracPermissions){.wiki} to authenticated users to see the full set of features.

*Enjoy!*

[[​]{.icon}The Trac Team](http://trac.edgewall.org/intertrac/TracTeam "TracTeam in Trac project trac"){.ext-link}

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [[​]{.icon}TracInstallPlatforms](http://trac.edgewall.org/intertrac/TracInstallPlatforms "TracInstallPlatforms in Trac project trac"){.ext-link}, [TracGuide](http://trac.sasview.org/wiki/TracGuide){.wiki}, [TracUpgrade](http://trac.sasview.org/wiki/TracUpgrade){.wiki}, [TracPermissions](http://trac.sasview.org/wiki/TracPermissions){.wiki}
