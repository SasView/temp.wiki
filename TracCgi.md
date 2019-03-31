\<html\>\<body\>\<h1 id=\"InstallingTracasCGI\"\>Installing Trac as
CGI\</h1\> \<div class=\"important\"\>

> *Please note that using Trac via CGI is the slowest deployment method
> available. It is slower than [mod\_python](TracModPython) ,
> [FastCGI](TracFastCgi) and even [\<span
> class=\"icon\"\>​\</span\>IIS/AJP](http://trac.edgewall.org/intertrac/TracOnWindowsIisAjp "TracOnWindowsIisAjp in Trac project trac")
> on Windows.*

\</div\>

CGI script is the entrypoint that web-server calls when a web-request to
an application is made. To generate the \<tt\>trac.cgi\</tt\> script
run:

    trac-admin /path/to/env deploy /path/to/www/trac

\<tt\>trac.cgi\</tt\> will be in the \<tt\>cgi-bin\</tt\> folder inside
the given path. *Make sure it is executable by your web server* . This
command also copies \<tt\>static resource\</tt\> files to a
\<tt\>htdocs\</tt\> directory of a given destination.

\<h2 id=\"Apacheweb-serverconfiguration\"\>Apache web-server
configuration\</h2\>

In [\<span class=\"icon\"\>​\</span\>Apache](http://httpd.apache.org/)
there are two ways to run Trac as CGI:

1.  Use a \<tt\>ScriptAlias\</tt\> directive that maps an URL to the
    \<tt\>trac.cgi\</tt\> script (recommended)
2.  Copy the \<tt\>trac.cgi\</tt\> file into the directory for CGI
    executables used by your web server (commonly named
    \<tt\>cgi-bin\</tt\>). You can also create a symbolic link, but in
    that case make sure that the \<tt\>FollowSymLinks\</tt\> option is
    enabled for the \<tt\>cgi-bin\</tt\> directory.

To make Trac available at \<tt\>http://yourhost.example.org/trac\</tt\>
add \<tt\>ScriptAlias\</tt\> directive to Apache configuration file,
changing \<tt\>trac.cgi\</tt\> path to match your installation:

    ScriptAlias /trac /path/to/www/trac/cgi-bin/trac.cgi

> *Note that this directive requires enabled \<tt\>mod\_alias\</tt\>
> module.*

If you\'re using Trac with a single project you need to set its location
using the \<tt\>TRAC\_ENV\</tt\> environment variable:

    <Location "/trac">
      SetEnv TRAC_ENV "/path/to/projectenv"
    </Location>

Or to use multiple projects you can specify their common parent
directory using the \<tt\>TRAC\_ENV\_PARENT\_DIR\</tt\> variable:

    <Location "/trac">
      SetEnv TRAC_ENV_PARENT_DIR "/path/to/project/parent/dir"
    </Location>

> *Note that the \<tt\>SetEnv\</tt\> directive requires enabled
> \<tt\>mod\_env\</tt\> module. It is also possible to set TRAC\_ENV in
> trac.cgi. Just add the following code between \"try:\" and \"from
> trac.web ...\":*

        import os
        os.environ['TRAC_ENV'] = "/path/to/projectenv"

> *Or for TRAC\_ENV\_PARENT\_DIR:*

        import os
        os.environ['TRAC_ENV_PARENT_DIR'] = "/path/to/project/parent/dir"

If you are using the [\<span class=\"icon\"\>​\</span\>Apache
suEXEC](http://httpd.apache.org/docs/suexec.html) feature please see
[\<span
class=\"icon\"\>​\</span\>http://trac.edgewall.org/wiki/ApacheSuexec](http://trac.edgewall.org/wiki/ApacheSuexec)
.

On some systems, you *may* need to edit the shebang line in the
\<tt\>trac.cgi\</tt\> file to point to your real Python installation
path. On a Windows system you may need to configure Windows to know how
to execute a .cgi file (Explorer → Tools → Folder Options → File Types →
CGI).

\<h3 id=\"UsingWSGI\"\>Using WSGI\</h3\>

You can run a [\<span class=\"icon\"\>​\</span\>WSGI
handler](http://henry.precheur.org/python/how_to_serve_cgi) [\<span
class=\"icon\"\>​\</span\>under
CGI](http://pythonweb.org/projects/webmodules/doc/0.5.3/html_multipage/lib/example-webserver-web-wsgi-simple-cgi.html)
. You can [write your own application
function](http://trac.sasview.org/wiki/TracModWSGI#Thetrac.wsgiscript) ,
or use the deployed trac.wsgi\'s application.

\<h2 id=\"MappingStaticResources\"\>Mapping Static Resources\</h2\>

See
[TracInstall\#MappingStaticResources](TracInstall#MappingStaticResources)
.

\<h2 id=\"AddingAuthentication\"\>Adding Authentication\</h2\>

See
[TracInstall\#ConfiguringAuthentication](TracInstall#ConfiguringAuthentication)
.

\<hr /\>

See also: [TracGuide](TracGuide) , [TracInstall](TracInstall) ,
[TracModWSGI](TracModWSGI) , [TracFastCgi](TracFastCgi) ,
[TracModPython](TracModPython)

\</body\>\</html\>
