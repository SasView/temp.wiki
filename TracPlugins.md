\<html\>\<body\>\<h1 id=\"Tracplugins\"\>Trac plugins\</h1\>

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

From version 0.9 onwards, Trac is extensible with [\<span
class=\"icon\"\>​\</span\>plugins](http://trac.edgewall.org/intertrac/PluginList "PluginList in Trac project trac")
. Plugin functionality is based on the [\<span
class=\"icon\"\>​\</span\>component
architecture](http://trac.edgewall.org/intertrac/TracDev/ComponentArchitecture "TracDev/ComponentArchitecture in Trac project trac")
, with peculiarities described in the [plugin
development?](TracDev_PluginDevelopment) page.

\<h2 id=\"Plugindiscovery\"\>Plugin discovery\</h2\>

From the user\'s point of view, a plugin is either a standalone .py file
or an .egg package. Trac looks for plugins in the global shared plugins
directory (see [Global Configuration](TracIni#GlobalConfiguration) ) and
in the \<tt\>plugins\</tt\> directory of the local
[TracEnvironment](TracEnvironment) . Components defined in
globally-installed plugins should be explicitly enabled in the
[\[components\]](http://trac.sasview.org/wiki/TracIni#components-section)
section of the trac.ini file.

\<h2 id=\"RequirementsforTraceggs\"\>Requirements for Trac eggs\</h2\>

To use egg-based plugins in Trac, you need to have [\<span
class=\"icon\"\>​\</span\>setuptools](http://peak.telecommunity.com/DevCenter/setuptools)
(version 0.6) installed.

To install \<tt\>setuptools\</tt\>, download the bootstrap module
[\<span
class=\"icon\"\>​\</span\>ez\_setup.py](http://peak.telecommunity.com/dist/ez_setup.py)
and execute it as follows:

    $ python ez_setup.py

If the \<tt\>ez\_setup.py\</tt\> script fails to install the setuptools
release, you can download it from [\<span
class=\"icon\"\>​\</span\>PyPI](http://www.python.org/pypi/setuptools)
and install it manually.

Plugins can also consist of a single \<tt\>.py\</tt\> file dropped
directly into either the project\'s or the shared \<tt\>plugins\</tt\>
directory.

\<h2 id=\"InstallingaTracplugin\"\>Installing a Trac plugin\</h2\> \<h3
id=\"Forasingleproject\"\>For a single project\</h3\>

Plugins are typically packaged as [\<span
class=\"icon\"\>​\</span\>Python
eggs](http://peak.telecommunity.com/DevCenter/PythonEggs) . That means
they are .zip archives with the file extension \<tt\>.egg\</tt\>.

If you have downloaded a source distribution of a plugin, and want to
build the \<tt\>.egg\</tt\> file:

-   Unpack the source. It should provide \<tt\>setup.py\</tt\>.
-   Run:

<!-- -->

    $ python setup.py bdist_egg

You should have a \*.egg file. Examine the output of running python to
find where this was created.

Once you have the plugin archive, copy it into the \<tt\>plugins\</tt\>
directory of the [project environment](TracEnvironment) . Also, make
sure that the web server has sufficient permissions to read the plugin
egg. Then restart the web server. If you are running as a [\"tracd\"
standalone server](TracStandalone) , restart tracd (kill and run again).

To uninstall a plugin installed this way, remove the egg from the
\<tt\>plugins\</tt\> directory and restart the web server.

Note: the Python version that the egg is built with *must* match the
Python version with which Trac is run. For example, if you\'re running
Trac under Python 2.5, but have upgraded your standalone Python to 2.6,
the eggs won\'t be recognized.

Note also: in a multi-project setup, a pool of Python interpreter
instances will be dynamically allocated to projects based on need; since
plugins occupy a place in Python\'s module system, the first version of
any given plugin to be loaded will be used for all projects. In other
words, you cannot use different versions of a single plugin in two
projects of a multi-project setup. It may be safer to install plugins
for all projects (see below), and then enable them selectively on a
project-by-project basis.

\<h3 id=\"Forallprojects\"\>For all projects\</h3\> \<h4
id=\"Withan.eggfile\"\>With an .egg file\</h4\>

Some plugins (such as [\<span
class=\"icon\"\>​\</span\>SpamFilter](http://trac.edgewall.org/intertrac/SpamFilter "SpamFilter in Trac project trac")
) are downloadable as an \<tt\>.egg\</tt\> file that can be installed
with the \<tt\>easy\_install\</tt\> program:

    easy_install TracSpamFilter

If \<tt\>easy\_install\</tt\> is not on your system, see the
Requirements section above to install it. Windows users will need to add
the \<tt\>Scripts\</tt\> directory of their Python installation (for
example, \<tt\>C:\\Python24\\Scripts\</tt\>) to their \<tt\>PATH\</tt\>
environment variable (see [\<span
class=\"icon\"\>​\</span\>easy\_install Windows
notes](http://peak.telecommunity.com/DevCenter/EasyInstall#windows-notes)
for more information).

If Trac reports permission errors after installing a zipped egg, and you
would rather not bother providing a egg cache directory writable by the
web server, you can get around it by simply unzipping the egg. Just pass
\<tt\>\--always-unzip\</tt\> to \<tt\>easy\_install\</tt\>:

    easy_install --always-unzip TracSpamFilter-0.4.1_r10106-py2.6.egg

You should end up with a directory having the same name as the zipped
egg (complete with \<tt\>.egg\</tt\> extension) and containing its
uncompressed contents.

Trac also searches for plugins installed in the shared plugins directory
*(since 0.10)* ; see
[TracIni\#GlobalConfiguration](TracIni#GlobalConfiguration) . This is a
convenient way to share the installation of plugins across several, but
not all, environments.

\<h4 id=\"Fromsource\"\>From source\</h4\>

\<tt\>easy\_install\</tt\> makes installing from source a snap. Just
give it the URL to either a Subversion repository or a tarball/zip of
the source:

    easy_install http://svn.edgewall.com/repos/trac/plugins/0.12/spam-filter-captcha

\<h4 id=\"Enablingtheplugin\"\>Enabling the plugin\</h4\>

Unlike plugins installed per-environment, you\'ll have to explicitly
enable globally installed plugins via [trac.ini](TracIni) . This also
applies to plugins installed in the shared plugins directory, i.e. the
path specified in the \<tt\>\[inherit\] plugins\_dir\</tt\>
configuration option.

This is done in the \<tt\>\[components\]\</tt\> section of the
configuration file. For example:

    [components]
    tracspamfilter.* = enabled

The name of the option is the Python package of the plugin. This should
be specified in the documentation of the plugin, but can also be easily
discovered by looking at the source (look for a top-level directory that
contains a file named \<tt\>\_\_init\_\_.py\</tt\>).

Note: After installing the plugin, you must restart your web server.

\<h4 id=\"Uninstalling\"\>Uninstalling\</h4\>

\<tt\>easy\_install\</tt\> or \<tt\>python setup.py\</tt\> does not have
an uninstall feature. Hower, it is usually quite trivial to remove a
globally-installed egg and reference:

1.  Do \<tt\>easy\_install -m \[plugin name\]\</tt\> to remove
    references from
    \<tt\>\$PYTHONLIB/site-packages/easy-install.pth\</tt\> when the
    plugin installed by setuptools.
2.  Delete executables from \<tt\>/usr/bin\</tt\>,
    \<tt\>/usr/local/bin\</tt\>, or
    \<tt\>C:\\\\Python\*\\Scripts\</tt\>. To find what executables are
    involved, refer to the \<tt\>\[console-script\]\</tt\> section of
    \<tt\>setup.py\</tt\>.
3.  Delete the .egg file or folder from where it\'s installed (usually
    inside \<tt\>\$PYTHONLIB/site-packages/\</tt\>).
4.  Restart the web server.

If you are uncertain about the location of the egg, here\'s a small tip
to help locate an egg (or any package). Just replace
\<tt\>myplugin\</tt\> with whatever namespace the plugin uses (as used
when enabling the plugin):

    >>> import myplugin
    >>> print myplugin.__file__
    /opt/local/python24/lib/site-packages/myplugin-0.4.2-py2.4.egg/myplugin/__init__.pyc

\<h2 id=\"Settinguptheplugincache\"\>Setting up the plugin cache\</h2\>

Some plugins will need to be extracted by the Python eggs runtime
(\<tt\>pkg\_resources\</tt\>), so that their contents are actual files
on the file system. The directory in which they are extracted defaults
to \<tt\>.python-eggs\</tt\> in the home directory of the current user,
which may or may not be a problem. You can, however, override the
default location using the \<tt\>PYTHON\_EGG\_CACHE\</tt\> environment
variable.

To do this from the Apache configuration, use the \<tt\>SetEnv\</tt\>
directive:

    SetEnv PYTHON_EGG_CACHE /path/to/dir

This works whether you\'re using the [CGI](TracCgi) or the
[mod\_python](TracModPython) front-end. Put this directive next to where
you set the path to the [Trac environment](TracEnvironment) , i.e. in
the same \<tt\>\<Location\>\</tt\> block.

For example (for CGI):

     <Location /trac>
       SetEnv TRAC_ENV /path/to/projenv
       SetEnv PYTHON_EGG_CACHE /path/to/dir
     </Location>

Or (for mod\_python):

     <Location /trac>
       SetHandler mod_python
       ...
       SetEnv PYTHON_EGG_CACHE /path/to/dir
     </Location>

> *Note: SetEnv requires the \<tt\>mod\_env\</tt\> module which needs to
> be activated for Apache. In this case the SetEnv directive can also be
> used in the \<tt\>mod\_python\</tt\> Location block.*

For [FastCGI](TracFastCgi) , you\'ll need to \<tt\>-initial-env\</tt\>
option, or whatever is provided by your web server for setting
environment variables.

> *Note: that if you already use -initial-env to set the project
> directory for either a single project or parent you will need to add
> an additional -initial-env directive to the FastCgiConfig directive.
> I.e.*

    FastCgiConfig -initial-env TRAC_ENV=/var/lib/trac -initial-env PYTHON_EGG_CACHE=/var/lib/trac/plugin-cache

\<h3 id=\"Abouthookscripts\"\>About hook scripts\</h3\>

If you\'ve set up some subversion hook scripts that call the Trac
engine, such as the post-commit hook script provided in the
\<tt\>/contrib\</tt\> directory, make sure you define the
\<tt\>PYTHON\_EGG\_CACHE\</tt\> environment variable within these
scripts as well.

\<h2 id=\"Troubleshooting\"\>Troubleshooting\</h2\> \<h3
id=\"Issetuptoolsproperlyinstalled\"\>Is setuptools properly
installed?\</h3\>

Try this from the command line:

    $ python -c "import pkg_resources"

If you get **no output** , setuptools **is** installed. Otherwise,
you\'ll need to install it before plugins will work in Trac.

\<h3 id=\"DidyougetthecorrectversionofthePythonegg\"\>Did you get the
correct version of the Python egg?\</h3\>

Python eggs have the Python version encoded in their filename. For
example, \<tt\>MyPlugin-1.0-py2.5.egg\</tt\> is an egg for Python 2.5,
and will **not** be loaded if you\'re running a different Python version
(such as 2.4 or 2.6).

Also, verify that the egg file you downloaded is indeed a .zip archive.
If you downloaded it from a Trac site, chances are you downloaded the
HTML preview page instead.

\<h3 id=\"Isthepluginenabled\"\>Is the plugin enabled?\</h3\>

If you install a plugin globally (i.e., *not* inside the
\<tt\>plugins\</tt\> directory of the Trac project environment), you
must explicitly enable it in [trac.ini](TracIni) . Make sure that:

-   ...you actually added the necessary line(s) to the
    \<tt\>\[components\]\</tt\> section.
-   ...the package/module names are correct.
-   ...the value is \"enabled\", not \"enable\" or \"Enable\".

\<h3 id=\"Checkthepermissionsonthe.eggfile\"\>Check the permissions on
the .egg file\</h3\>

Trac must be able to read the .egg file.

\<h3 id=\"Checkthelogfiles\"\>Check the log files\</h3\>

Enable [logging](TracLogging) and set the log level to
\<tt\>DEBUG\</tt\>, then watch the log file for messages about loading
plugins.

\<h3 id=\"Verifyyouhaveproperpermissions\"\>Verify you have proper
permissions\</h3\>

Some plugins require you have special permissions in order to use them.
[\<span
class=\"icon\"\>​\</span\>WebAdmin](http://trac.edgewall.org/intertrac/WebAdmin "WebAdmin in Trac project trac")
, for example, requires the user to have TRAC\_ADMIN permissions for it
to show up on the navigation bar.

\<h3 id=\"Isthewrongversionofthepluginloading\"\>Is the wrong version of
the plugin loading?\</h3\>

If you put your plugins inside plugins directories, and certainly if you
have more than one project, you need to make sure that the correct
version of the plugin is loading. Here are some basic rules:

-   Only one version of the plugin can be loaded for each running Trac
    server (i.e., each Python process). The Python namespaces and module
    list will be shared, and it cannot handle duplicates. Whether a
    plugin is \<tt\>enabled\</tt\> or \<tt\>disabled\</tt\> makes no
    difference.
-   A globally-installed plugin (typically \<tt\>setup.py
    install\</tt\>) will override any version in the global or project
    plugins directories. A plugin from the global plugins directory will
    be located *before* any project plugins directory.
-   If your Trac server hosts more than one project (as with
    \<tt\>TRAC\_ENV\_PARENT\_DIR\</tt\> setups), having two versions of
    a plugin in two different projects will give uncertain results. Only
    one of them will load, and the one loaded will be shared by both
    projects. Trac will load the first plugin found, usually from the
    project that receives the first request.
-   Having more than one version listed inside Python site-packages is
    fine (i.e., installed with \<tt\>setup.py install\</tt\>) ---
    setuptools will make sure you get the version installed most
    recently. However, don\'t store more than one version inside a
    global or project plugins directory --- neither version number nor
    installed date will matter at all. There is no way to determine
    which one will be located first when Trac searches the directory for
    plugins.

\<h3 id=\"Ifalloftheabovefailed\"\>If all of the above failed\</h3\>

Okay, so the logs don\'t mention plugins, the egg is readable, the
Python version is correct, *and* the egg has been installed globally
(and is enabled in trac.ini)... and it *still* doesn\'t work or give any
error messages or any other indication as to why. Hop on the [\<span
class=\"icon\"\>​\</span\>IrcChannel](http://trac.edgewall.org/intertrac/IrcChannel "IrcChannel in Trac project trac")
and ask away!

\<h2 id=\"Web-basedpluginadministration\"\>Web-based plugin
administration\</h2\>

The [WebAdmin?](WebAdmin) plugin (part of the core since 0.11) offers
limited support for plugin configuration through the web to users with
\<tt\>TRAC\_ADMIN\</tt\> permission:

-   en/disabling installed plugins
-   installing plugins by uploading them as eggs

You probably want to disable the second function for security reasons:
in \<tt\>trac.ini\</tt\>, in the \<tt\>\[components\]\</tt\> section,
add the line

    trac.admin.web_ui.PluginAdminPanel = disabled

This disables the whole panel, so the first function will no longer be
available either.

\<hr /\>

See also [TracGuide](TracGuide) , [\<span
class=\"icon\"\>​\</span\>plugin
list](http://trac.edgewall.org/intertrac/PluginList "PluginList in Trac project trac")
, [\<span class=\"icon\"\>​\</span\>component
architecture](http://trac.edgewall.org/intertrac/TracDev/ComponentArchitecture "TracDev/ComponentArchitecture in Trac project trac")
.

\</body\>\</html\>
