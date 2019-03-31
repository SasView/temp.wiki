\<html\>\<body\>\<h1 id=\"Tracandmod\_python\"\>Trac and
mod\_python\</h1\>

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

Trac supports [\<span
class=\"icon\"\>​\</span\>mod\_python](http://www.modpython.org/) ,
which speeds up Trac\'s response times considerably, especially compared
to [CGI](TracCgi) , and permits use of many Apache features not possible
with [tracd](TracStandalone) /mod\_proxy.

\<div class=\"important\"\>

**A Word of Warning**

As of 16\<sup\>th\</sup\> June 2010, the mod\_python project is
officially dead. If you are considering using mod\_python for a new
installation, **please don\'t** ! There are known issues which will not
be fixed and there are now better alternatives. Check out the main
[TracInstall](TracInstall) pages for your target version for more
information.

\</div\>

These instructions are for Apache 2; if you are still using Apache 1.3,
you may have some luck with [\<span
class=\"icon\"\>​\</span\>TracModPython2.7](http://trac.edgewall.org/intertrac/wiki%3ATracModPython2.7 "wiki:TracModPython2.7 in Trac project trac")
, but you\'ll be totally on your own.

\<h4\>Overview\</h4\>

1.  [Simple configuration: single project](#Simpleconfiguration)
    1.  [Python Egg Cache](#PythonEggCache)
    2.  [Configuring Authentication](#ConfiguringAuthentication)
2.  [Advanced Configuration](#AdvancedConfiguration)
    1.  [Setting the Python Egg Cache](#SettingthePythonEggCache)
    2.  [Setting the PythonPath](#SettingthePythonPath)
    3.  [Setting up multiple projects](#Settingupmultipleprojects)
    4.  [Virtual Host Configuration](#VirtualHostConfiguration)
3.  [Troubleshooting](#Troubleshooting)
    1.  [Login Not Working](#LoginNotWorking)
    2.  [Expat-related segmentation faults](#expat)
    3.  [Form submission problems](#Formsubmissionproblems)
    4.  [Problem with virtual host
        configuration](#Problemwithvirtualhostconfiguration)
    5.  [Problem with zipped egg](#Problemwithzippedegg)
    6.  [Using .htaccess](#Using.htaccess)
    7.  [Additional .htaccess help](#Additional.htaccesshelp)
    8.  [Platform specific issues](#Platformspecificissues)
    9.  [Subversion issues](#Subversionissues)
    10. [Page layout issues](#Pagelayoutissues)
    11. [HTTPS issues](#HTTPSissues)
    12. [Segmentation fault with php5-mhash or other php5
        modules](#Segmentationfaultwithphp5-mhashorotherphp5modules)

\<h2 id=\"Simpleconfiguration\"\>Simple configuration: single
project\</h2\>

If you just installed mod\_python, you may have to add a line to load
the module in the Apache configuration:

    LoadModule python_module modules/mod_python.so

*Note: The exact path to the module depends on how the HTTPD
installation is laid out.*

On Debian using apt-get

    apt-get install libapache2-mod-python libapache2-mod-python-doc

(Still on Debian) after you have installed mod\_python, you must enable
the modules in apache2 (equivalent of the above Load Module directive):

    a2enmod python

On Fedora use, using yum:

    yum install mod_python

You can test your mod\_python installation by adding the following to
your httpd.conf. You should remove this when you are done testing for
security reasons. Note: mod\_python.testhandler is only available in
mod\_python 3.2+.

\<div class=\"code\"\>

    <span class="nt"><Location</span> <span class="err">/mpinfo</span><span class="nt">></span>
       SetHandler mod_python
       PythonInterpreter main_interpreter
       PythonHandler mod_python.testhandler
       Order allow,deny
       Allow from all
    <span class="nt"></Location></span>

\</div\>

A simple setup of Trac on mod\_python looks like this:

\<div class=\"code\"\>

    <span class="nt"><Location</span> <span class="err">/projects/myproject</span><span class="nt">></span>
       SetHandler mod_python
       PythonInterpreter main_interpreter
       PythonHandler trac.web.modpython_frontend 
       PythonOption TracEnv /var/trac/myproject
       PythonOption TracUriRoot /projects/myproject
       Order allow,deny
       Allow from all
    <span class="nt"></Location></span>

\</div\>

The option **\<tt\>TracUriRoot\</tt\>** may or may not be necessary in
your setup. Try your configuration without it; if the URLs produced by
Trac look wrong, if Trac does not seem to recognize URLs correctly, or
you get an odd \"No handler matched request to...\" error, add the
**\<tt\>TracUriRoot\</tt\>** option. You will notice that the
\<tt\>Location\</tt\> and **\<tt\>TracUriRoot\</tt\>** have the same
path.

The options available are

        # For a single project
        PythonOption TracEnv /var/trac/myproject

        # For multiple projects
        PythonOption TracEnvParentDir /var/trac/myprojects

        # For the index of multiple projects
        PythonOption TracEnvIndexTemplate /srv/www/htdocs/trac/project_list_template.html

        # A space delimitted list, with a "," between key and value pairs.
        PythonOption TracTemplateVars key1,val1 key2,val2

        # Useful to get the date in the wanted order
        PythonOption TracLocale en_GB.UTF8

        # See description above        
        PythonOption TracUriRoot /projects/myproject

\<h3 id=\"PythonEggCache\"\>Python Egg Cache\</h3\>

Compressed python eggs like Genshi are normally extracted into a
directory named \<tt\>.python-eggs\</tt\> in the users home directory.
Since apache\'s home usually is not writable an alternate egg cache
directory can be specified like this:

    PythonOption PYTHON_EGG_CACHE /var/trac/myprojects/egg-cache

or you can uncompress the Genshi egg to resolve problems extracting from
it.

\<h3 id=\"ConfiguringAuthentication\"\>Configuring Authentication\</h3\>

See corresponding section in the
[TracModWSGI](TracModWSGI#ConfiguringAuthentication) page.

\<h2 id=\"AdvancedConfiguration\"\>Advanced Configuration\</h2\> \<h3
id=\"SettingthePythonEggCache\"\>Setting the Python Egg Cache\</h3\>

If the Egg Cache isn\'t writeable by your Web server, you\'ll either
have to change the permissions, or point Python to a location where
Apache can write. This can manifest itself as a *500 internal server
error* and/or a complaint in the syslog.

\<div class=\"code\"\>

    <span class="nt"><Location</span> <span class="err">/projects/myproject</span><span class="nt">></span>
      ...
      PythonOption PYTHON_EGG_CACHE /tmp 
      ...
    <span class="nt"></Location></span>

\</div\>\<h3 id=\"SettingthePythonPath\"\>Setting the PythonPath\</h3\>

If the Trac installation isn\'t installed in your Python path, you\'ll
have to tell Apache where to find the Trac mod\_python handler using the
\<tt\>PythonPath\</tt\> directive:

\<div class=\"code\"\>

    <span class="nt"><Location</span> <span class="err">/projects/myproject</span><span class="nt">></span>
      ...
      PythonPath "sys.path + ['/path/to/trac']"
      ...
    <span class="nt"></Location></span>

\</div\>

Be careful about using the PythonPath directive, and *not* \<tt\>SetEnv
PYTHONPATH\</tt\>, as the latter won\'t work.

\<h3 id=\"Settingupmultipleprojects\"\>Setting up multiple
projects\</h3\>

The Trac mod\_python handler supports a configuration option similar to
Subversion\'s \<tt\>SvnParentPath\</tt\>, called
\<tt\>TracEnvParentDir\</tt\>:

\<div class=\"code\"\>

    <span class="nt"><Location</span> <span class="err">/projects</span><span class="nt">></span>
      SetHandler mod_python
      PythonInterpreter main_interpreter
      PythonHandler trac.web.modpython_frontend 
      PythonOption TracEnvParentDir /var/trac
      PythonOption TracUriRoot /projects
    <span class="nt"></Location></span>

\</div\>

When you request the \<tt\>/projects\</tt\> URL, you will get a listing
of all subdirectories of the directory you set as
\<tt\>TracEnvParentDir\</tt\> that look like Trac environment
directories. Selecting any project in the list will bring you to the
corresponding Trac environment.

If you don\'t want to have the subdirectory listing as your projects
home page you can use a

\<div class=\"code\"\>

    <span class="nt"><LocationMatch</span> <span class="err">"/.+/"</span><span class="nt">></span>

\</div\>

This will instruct Apache to use mod\_python for all locations different
from root while having the possibility of placing a custom home page for
root in your DocumentRoot folder.

You can also use the same authentication realm for all of the projects
using a \<tt\>\<LocationMatch\>\</tt\> directive:

\<div class=\"code\"\>

    <span class="nt"><LocationMatch</span> <span class="err">"/projects/[^/]+/login"</span><span class="nt">></span>
      AuthType Basic
      AuthName "Trac"
      AuthUserFile /var/trac/.htpasswd
      Require valid-user
    <span class="nt"></LocationMatch></span>

\</div\>\<h3 id=\"VirtualHostConfiguration\"\>Virtual Host
Configuration\</h3\>

Below is the sample configuration required to set up your trac as a
virtual server (i.e. when you access it at the URLs like
http://trac.mycompany.com):

\<div class=\"code\"\>

    <span class="nt"><VirtualHost</span> <span class="err">*</span> <span class="nt">></span>
        DocumentRoot /var/www/myproject
        ServerName trac.mycompany.com
        <span class="nt"><Location</span> <span class="nt">/></span>
            SetHandler mod_python
            PythonInterpreter main_interpreter
            PythonHandler trac.web.modpython_frontend
            PythonOption TracEnv /var/trac/myproject
            PythonOption TracUriRoot /
        <span class="nt"></Location></span>
        <span class="nt"><Location</span> <span class="err">/login</span><span class="nt">></span>
            AuthType Basic
            AuthName "MyCompany Trac Server"
            AuthUserFile /var/trac/myproject/.htpasswd
            Require valid-user
        <span class="nt"></Location></span>
    <span class="nt"></VirtualHost></span>

\</div\>

This does not seem to work in all cases. What you can do if it does not:

-   Try using \<tt\>\<LocationMatch\>\</tt\> instead of
    \<tt\>\<Location\>\</tt\>
-   \<Location /\> may, in your server setup, refer to the complete host
    instead of simple the root of the server. This means that everything
    (including the login directory referenced below) will be sent to
    python and authentication does not work (i.e. you get the infamous
    Authentication information missing error). If this applies to you,
    try using a sub-directory for trac instead of the root (i.e. /web/
    and /web/login instead of / and /login).
-   Depending on apache\'s \<tt\>NameVirtualHost\</tt\> configuration,
    you may need to use \<tt\>\<VirtualHost \*:80\>\</tt\> instead of
    \<tt\>\<VirtualHost \*\>\</tt\>.

For a virtual host that supports multiple projects replace
\"\<tt\>TracEnv\</tt\>\" /var/trac/myproject with
\"\<tt\>TracEnvParentDir\</tt\>\" /var/trac/

Note: DocumentRoot should not point to your Trac project env. As Asmodai
wrote on \#trac: \"suppose there\'s a webserver bug that allows
disclosure of DocumentRoot they could then leech the entire Trac
environment\".

\<h2 id=\"Troubleshooting\"\>Troubleshooting\</h2\>

In general, if you get server error pages, you can either check the
Apache error log, or enable the \<tt\>PythonDebug\</tt\> option:

\<div class=\"code\"\>

    <span class="nt"><Location</span> <span class="err">/projects/myproject</span><span class="nt">></span>
      ...
      PythonDebug on
    <span class="nt"></Location></span>

\</div\>

For multiple projects, try restarting the server as well.

\<h3 id=\"LoginNotWorking\"\>Login Not Working\</h3\>

If you\'ve used \<tt\>\<Location /\>\</tt\> directive, it will override
any other directives, as well as \<tt\>\<Location /login\>\</tt\>. The
workaround is to use negation expression as follows (for multi project
setups):

\<div class=\"code\"\>

    #this one for other pages
    <span class="nt"><Location</span> <span class="err">~</span> <span class="err">"/*(?!login)"</span><span class="nt">></span>
       SetHandler mod_python
       PythonHandler trac.web.modpython_frontend
       PythonOption TracEnvParentDir /projects
       PythonOption TracUriRoot /

    <span class="nt"></Location></span>
    #this one for login page
    <span class="nt"><Location</span> <span class="err">~</span> <span class="err">"/[^/]+/login"</span><span class="nt">></span>
       SetHandler mod_python
       PythonHandler trac.web.modpython_frontend
       PythonOption TracEnvParentDir /projects
       PythonOption TracUriRoot /

       #remove these if you don't want to force SSL
       RewriteEngine On 
       RewriteCond %{HTTPS} off
       RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI}

       AuthType Basic
       AuthName "Trac"
       AuthUserFile /projects/.htpasswd
       Require valid-user
    <span class="nt"></Location></span>

\</div\>\<h3 id=\"expat\"\>Expat-related segmentation faults\</h3\>

This problem will most certainly hit you on Unix when using Python 2.4.
In Python 2.4, some version of Expat (an XML parser library written in
C) is used, and if Apache is using another version, this results in
segmentation faults. As Trac 0.11 is using Genshi, which will indirectly
use Expat, that problem can now hit you even if everything was working
fine before with Trac 0.10.

See Graham Dumpleton\'s detailed [\<span
class=\"icon\"\>​\</span\>explanation and
workarounds](http://www.dscpl.com.au/wiki/ModPython/Articles/ExpatCausingApacheCrash)
for the issue.

\<h3 id=\"Formsubmissionproblems\"\>Form submission problems\</h3\>

If you\'re experiencing problems submitting some of the forms in Trac (a
common problem is that you get redirected to the start page after
submission), check whether your \<tt\>DocumentRoot\</tt\> contains a
folder or file with the same path that you mapped the mod\_python
handler to. For some reason, mod\_python gets confused when it is mapped
to a location that also matches a static resource.

\<h3 id=\"Problemwithvirtualhostconfiguration\"\>Problem with virtual
host configuration\</h3\>

If the \<Location /\> directive is used, setting the
\<tt\>DocumentRoot\</tt\> may result in a *403 (Forbidden)* error.
Either remove the \<tt\>DocumentRoot\</tt\> directive, or make sure that
accessing the directory it points is allowed (in a corresponding
\<tt\>\<Directory\>\</tt\> block).

Using \<Location /\> together with \<tt\>SetHandler\</tt\> resulted in
having everything handled by mod\_python, which leads to not being able
download any CSS or images/icons. I used \<Location /trac\>
\<tt\>SetHandler None\</tt\> \</Location\> to circumvent the problem,
though I do not know if this is the most elegant solution.

\<h3 id=\"Problemwithzippedegg\"\>Problem with zipped egg\</h3\>

It\'s possible that your version of mod\_python will not import modules
from zipped eggs. If you encounter an \<tt\>ImportError: No module named
trac\</tt\> in your Apache logs but you think everything is where it
should be, this might be your problem. Look in your site-packages
directory; if the Trac module appears as a *file* rather than a
*directory* , then this might be your problem. To rectify, try
installing Trac using the \<tt\>\--always-unzip\</tt\> option, like
this:

    easy_install --always-unzip Trac-0.12b1.zip

\<h3 id=\"Using.htaccess\"\>Using .htaccess\</h3\>

Although it may seem trivial to rewrite the above configuration as a
directory in your document root with a \<tt\>.htaccess\</tt\> file, this
does not work. Apache will append a \"/\" to any Trac URLs, which
interferes with its correct operation.

It may be possible to work around this with mod\_rewrite, but I failed
to get this working. In all, it is more hassle than it is worth. Stick
to the provided instructions. \<img
src=\"http://trac.sasview.org/chrome/wikiextras-icons-16/smiley.png\"
style=\"vertical-align: text-bottom\" alt=\":)\" /\>

A success story: For me it worked out-of-box, with following trivial
config:

\<div class=\"code\"\>

    SetHandler mod_python
    PythonInterpreter main_interpreter
    PythonHandler trac.web.modpython_frontend 
    PythonOption TracEnv /system/path/to/this/directory
    PythonOption TracUriRoot /path/on/apache

    AuthType Basic
    AuthName "ProjectName"
    AuthUserFile /path/to/.htpasswd
    Require valid-user

\</div\>

The \<tt\>TracUriRoot\</tt\> is obviously the path you need to enter to
the browser to get to the trac (e.g. domain.tld/projects/trac)

\<h3 id=\"Additional.htaccesshelp\"\>Additional .htaccess help\</h3\>

If you are using the .htaccess method you may have additional problems
if your trac directory is inheriting .htaccess directives from another.
This may also help to add to your .htaccess file:

    <IfModule mod_rewrite.c>
      RewriteEngine Off
    </IfModule>

\<h3 id=\"Platformspecificissues\"\>Platform specific issues\</h3\> \<h4
id=\"Win32Issues\"\>Win32 Issues\</h4\>

If you run trac with mod\_python \< 3.2 on Windows, uploading
attachments will **not** work. This problem is resolved in mod\_python
3.1.4 or later, so please upgrade mod\_python to fix this.

\<h4 id=\"OSXissues\"\>OS X issues\</h4\>

When using mod\_python on OS X you will not be able to restart Apache
using \<tt\>apachectl restart\</tt\>. This is apparently fixed in
mod\_python 3.2, but there\'s also a patch available for earlier
versions [\<span
class=\"icon\"\>​\</span\>here](http://www.dscpl.com.au/projects/vampire/patches.html)
.

\<h4 id=\"SELinuxissues\"\>SELinux issues\</h4\>

If Trac reports something like: *Cannot get shared lock on db.lock* The
security context on the repository may need to be set:

    chcon -R -h -t httpd_sys_content_t PATH_TO_REPOSITORY

See also [\<span
class=\"icon\"\>​\</span\>http://subversion.tigris.org/faq.html\#reposperms](http://subversion.tigris.org/faq.html#reposperms)

\<h4 id=\"FreeBSDissues\"\>FreeBSD issues\</h4\>

Pay attention to the version of the installed mod\_python and sqlite
packages. Ports have both the new and old ones, but earlier versions of
pysqlite and mod\_python won\'t integrate as the former requires
threaded support in python, and the latter requires a threadless
install.

If you compiled and installed apache2, apache wouldn´t support threads
(cause it doesn´t work very well on FreeBSD). You could force thread
support when running ./configure for apache, using ---enable-threads,
but this isn´t recommendable. The best option [\<span
class=\"icon\"\>​\</span\>seems to
be](http://modpython.org/pipermail/mod_python/2006-September/021983.html)
adding to /usr/local/apache2/bin/ennvars the line

    export LD_PRELOAD=/usr/lib/libc_r.so

\<h4 id=\"Fedora7Issues\"\>Fedora 7 Issues\</h4\>

Make sure you install the \'python-sqlite2\' package as it seems to be
required for [TracModPython](TracModPython) but not for tracd

\<h3 id=\"Subversionissues\"\>Subversion issues\</h3\>

If you get the following Trac Error \<tt\>Unsupported version control
system \"svn\"\</tt\> only under mod\_python, though it works well on
the command-line and even with [TracStandalone](TracStandalone) ,
chances are that you forgot to add the path to the Python bindings with
the [PythonPath](TracModPython#ConfiguringPythonPath) directive. (The
better way is to add a link to the bindings in the Python
\<tt\>site-packages\</tt\> directory, or create a \<tt\>.pth\</tt\> file
in that directory.)

If this is not the case, it\'s possible that you\'re using Subversion
libraries that are binary incompatible with the apache ones (an
incompatibility of the \<tt\>apr\</tt\> libraries is usually the cause).
In that case, you also won\'t be able to use the svn modules for Apache
(\<tt\>mod\_dav\_svn\</tt\>).

You also need a recent version of \<tt\>mod\_python\</tt\> in order to
avoid a runtime error (\<tt\>argument number 2: a \'apr\_pool\_t \*\' is
expected\</tt\>) due to the default usage of multiple sub-interpreters.
3.2.8 *should* work, though it\'s probably better to use the workaround
described in [\<span
class=\"icon\"\>​\</span\>\#3371](http://trac.edgewall.org/intertrac/%233371 "#3371 in Trac project trac")
, in order to force the use of the main interpreter:

    PythonInterpreter main_interpreter

This is anyway the recommended workaround for other well-known issues
seen when using the Python bindings for Subversion within mod\_python (
[\<span
class=\"icon\"\>​\</span\>\#2611](http://trac.edgewall.org/intertrac/%232611 "#2611 in Trac project trac")
, [\<span
class=\"icon\"\>​\</span\>\#3455](http://trac.edgewall.org/intertrac/%233455 "#3455 in Trac project trac")
). See in particular Graham Dumpleton\'s comment in [\<span
class=\"icon\"\>​\</span\>\#3455](http://trac.edgewall.org/intertrac/comment%3A9%3Aticket%3A3455 "comment:9:ticket:3455 in Trac project trac")
explaining the issue.

\<h3 id=\"Pagelayoutissues\"\>Page layout issues\</h3\>

If the formatting of the Trac pages look weird chances are that the
style sheets governing the page layout are not handled properly by the
web server. Try adding the following lines to your apache configuration:

\<div class=\"code\"\>

    Alias /myproject/css "/usr/share/trac/htdocs/css"
    <span class="nt"><Location</span> <span class="err">/myproject/css</span><span class="nt">></span>
        SetHandler None
    <span class="nt"></Location></span>

\</div\>

Note: For the above configuration to have any effect it must be put
after the configuration of your project root location, i.e.
\<tt\>\<Location /myproject /\>\</tt\>.

Also, setting \<tt\>PythonOptimize On\</tt\> seems to mess up the page
headers and footers, in addition to hiding the documentation for macros
and plugins (see \#Trac8956). Considering how little effect the option
has, it is probably a good idea to leave it \<tt\>Off\</tt\>.

\<h3 id=\"HTTPSissues\"\>HTTPS issues\</h3\>

If you want to run Trac fully under https you might find that it tries
to redirect to plain http. In this case just add the following line to
your apache configuration:

\<div class=\"code\"\>

    <span class="nt"><VirtualHost</span> <span class="err">*</span> <span class="nt">></span>
        DocumentRoot /var/www/myproject
        ServerName trac.mycompany.com
        SetEnv HTTPS 1
        ....
    <span class="nt"></VirtualHost></span>

\</div\>\<h3
id=\"Segmentationfaultwithphp5-mhashorotherphp5modules\"\>Segmentation
fault with php5-mhash or other php5 modules\</h3\>

You may encounter segfaults (reported on debian etch) if php5-mhash
module is installed. Try to remove it to see if this solves the problem.
See debian bug report [\<span
class=\"icon\"\>​\</span\>http://bugs.debian.org/cgi-bin/bugreport.cgi?bug=411487](http://bugs.debian.org/cgi-bin/bugreport.cgi?bug=411487)

Some people also have troubles when using php5 compiled with its own 3rd
party libraries instead of system libraries. Check here [\<span
class=\"icon\"\>​\</span\>http://www.djangoproject.com/documentation/modpython/\#if-you-get-a-segmentation-fault](http://www.djangoproject.com/documentation/modpython/#if-you-get-a-segmentation-fault)

\<hr /\>

See also: [TracGuide](TracGuide) , [TracInstall](TracInstall) ,
[ModWSGI](TracModWSGI) , [FastCGI](TracFastCgi) , [\<span
class=\"icon\"\>​\</span\>TracNginxRecipe](http://trac.edgewall.org/intertrac/TracNginxRecipe "TracNginxRecipe in Trac project trac")

\</body\>\</html\>
