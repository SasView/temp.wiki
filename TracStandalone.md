\<html\>\<body\>\<h1 id=\"Tracd\"\>Tracd\</h1\>

Tracd is a lightweight standalone Trac web server. It can be used in a
variety of situations, from a test or development server to a
multiprocess setup behind another web server used as a load balancer.

\<h2 id=\"Pros\"\>Pros\</h2\>

-   Fewer dependencies: You don\'t need to install apache or any other
    web-server.
-   Fast: Should be almost as fast as the [mod\_python](TracModPython)
    version (and much faster than the [CGI](TracCgi) ), even more so
    since version 0.12 where the HTTP/1.1 version of the protocol is
    enabled by default
-   Automatic reloading: For development, Tracd can be used in
    *auto\_reload* mode, which will automatically restart the server
    whenever you make a change to the code (in Trac itself or in a
    plugin).

\<h2 id=\"Cons\"\>Cons\</h2\>

-   Fewer features: Tracd implements a very simple web-server and is not
    as configurable or as scalable as Apache httpd.
-   No native HTTPS support: [\<span
    class=\"icon\"\>​\</span\>sslwrap](http://www.rickk.com/sslwrap/)
    can be used instead, or [\<span class=\"icon\"\>​\</span\>stunnel
    \-- a tutorial on how to use stunnel with
    tracd](http://trac.edgewall.org/wiki/STunnelTracd) or Apache with
    mod\_proxy.

\<h2 id=\"Usageexamples\"\>Usage examples\</h2\>

A single project on port 8080. ( [\<span
class=\"icon\"\>​\</span\>http://localhost:8080/](http://localhost:8080/)
)

     $ tracd -p 8080 /path/to/project

Stricly speaking this will make your Trac accessible to everybody from
your network rather than *localhost only* . To truly limit it use
*---hostname* option.

     $ tracd --hostname=localhost -p 8080 /path/to/project

With more than one project. ( [\<span
class=\"icon\"\>​\</span\>http://localhost:8080/project1/](http://localhost:8080/project1/)
and [\<span
class=\"icon\"\>​\</span\>http://localhost:8080/project2/](http://localhost:8080/project2/)
)

     $ tracd -p 8080 /path/to/project1 /path/to/project2

You can\'t have the last portion of the path identical between the
projects since Trac uses that name to keep the URLs of the different
projects unique. So if you use \<tt\>/project1/path/to\</tt\> and
\<tt\>/project2/path/to\</tt\>, you will only see the second project.

An alternative way to serve multiple projects is to specify a parent
directory in which each subdirectory is a Trac project, using the
\<tt\>-e\</tt\> option. The example above could be rewritten:

     $ tracd -p 8080 -e /path/to

To exit the server on Windows, be sure to use \<tt\>CTRL-BREAK\</tt\>
--- using \<tt\>CTRL-C\</tt\> will leave a Python process running in the
background.

\<h2 id=\"InstallingasaWindowsService\"\>Installing as a Windows
Service\</h2\> \<h3 id=\"Option1\"\>Option 1\</h3\>

To install as a Windows service, get the [\<span
class=\"icon\"\>​\</span\>SRVANY](http://www.google.com/search?q=srvany.exe)
utility and run:

     C:\path\to\instsrv.exe tracd C:\path\to\srvany.exe
     reg add HKLM\SYSTEM\CurrentControlSet\Services\tracd\Parameters /v Application /d "\"C:\path\to\python.exe\" \"C:\path\to\python\scripts\tracd-script.py\" <your tracd parameters>"
     net start tracd

**DO NOT** use \<tt\>tracd.exe\</tt\>. Instead register
\<tt\>python.exe\</tt\> directly with \<tt\>tracd-script.py\</tt\> as a
parameter. If you use \<tt\>tracd.exe\</tt\>, it will spawn the python
process without SRVANY\'s knowledge. This python process will survive a
\<tt\>net stop tracd\</tt\>.

If you want tracd to start automatically when you boot Windows, do:

     sc config tracd start= auto

The spacing here is important.

\<div class=\"wikipage\"\>

Once the service is installed, it might be simpler to run the Registry
Editor rather than use the \<tt\>reg add\</tt\> command documented
above. Navigate to:\<br /\>
\<tt\>HKEY\_LOCAL\_MACHINE\\SYSTEM\\CurrentControlSet\\Services\\tracd\\Parameters\</tt\>

Three (string) parameters are provided:

\<tbody\>

AppDirectory

C:\\Python26\\

Application

python.exe

AppParameters

scripts\\tracd-script.py -p 8080 ...

\</tbody\>

Note that, if the AppDirectory is set as above, the paths of the
executable *and* of the script name and parameter values are relative to
the directory. This makes updating Python a little simpler because the
change can be limited, here, to a single point. (This is true for the
path to the .htpasswd file, as well, despite the documentation calling
out the /full/path/to/htpasswd; however, you may not wish to store that
file under the Python directory.)

\</div\>

For Windows 7 User, srvany.exe may not be an option, so you can use
[\<span
class=\"icon\"\>​\</span\>WINSERV](http://www.google.com/search?q=winserv.exe)
utility and run:

    "C:\path\to\winserv.exe" install tracd -displayname "tracd" -start auto "C:\path\to\python.exe" c:\path\to\python\scripts\tracd-script.py <your tracd parameters>"

    net start tracd

\<h3 id=\"Option2\"\>Option 2\</h3\>

Use [\<span
class=\"icon\"\>​\</span\>WindowsServiceScript](http://trac-hacks.org/wiki/WindowsServiceScript)
, available at [\<span class=\"icon\"\>​\</span\>Trac
Hacks](http://trac-hacks.org/) . Installs, removes, starts, stops, etc.
your Trac service.

\<h3 id=\"Option3\"\>Option 3\</h3\>

also cygwin\'s cygrunsrv.exe can be used:

    $ cygrunsrv --install tracd --path /cygdrive/c/Python27/Scripts/tracd.exe --args '--port 8000 --env-parent-dir E:\IssueTrackers\Trac\Projects'
    $ net start tracd

\<h2 id=\"UsingAuthentication\"\>Using Authentication\</h2\>

Tracd allows you to run Trac without the need for Apache, but you can
take advantage of Apache\'s password tools (htpasswd and htdigest) to
easily create a password file in the proper format for tracd to use in
authentication. (It is also possible to create the password file without
htpasswd or htdigest; see below for alternatives)

Tracd provides support for both Basic and Digest authentication. Digest
is considered more secure. The examples below use Digest; to use Basic
authentication, replace \<tt\>\--auth\</tt\> with
\<tt\>\--basic-auth\</tt\> in the command line.

The general format for using authentication is:

     $ tracd -p port --auth="base_project_dir,password_file_path,realm" project_path

where:

-   **base\_project\_dir** : the base directory of the project specified
    as follows:
    -   when serving multiple projects: *relative* to the
        \<tt\>project\_path\</tt\>
    -   when serving only a single project (\<tt\>-s\</tt\>): the name
        of the project directory

> Don\'t use an absolute path here as this won\'t work. *Note:* This
> parameter is case-sensitive even for environments on Windows.

-   **password\_file\_path** : path to the password file
-   **realm** : the realm name (can be anything)
-   **project\_path** : path of the project

<!-- -->

-   **\<tt\>\--auth\</tt\>** in the above means use Digest
    authentication, replace \<tt\>\--auth\</tt\> with
    \<tt\>\--basic-auth\</tt\> if you want to use Basic auth. Although
    Basic authentication does not require a \"realm\", the command
    parser does, so the second comma is required, followed directly by
    the closing quote for an empty realm name.

Examples:

     $ tracd -p 8080 \
       --auth="project1,/path/to/passwordfile,mycompany.com" /path/to/project1

Of course, the password file can be be shared so that it is used for
more than one project:

     $ tracd -p 8080 \
       --auth="project1,/path/to/passwordfile,mycompany.com" \
       --auth="project2,/path/to/passwordfile,mycompany.com" \
       /path/to/project1 /path/to/project2

Another way to share the password file is to specify \"\*\" for the
project name:

     $ tracd -p 8080 \
       --auth="*,/path/to/users.htdigest,mycompany.com" \
       /path/to/project1 /path/to/project2

\<h3 id=\"BasicAuthorization:Usingahtpasswdpasswordfile\"\>Basic
Authorization: Using a htpasswd password file\</h3\>

This section describes how to use \<tt\>tracd\</tt\> with Apache
.htpasswd files.

> Note: It is necessary (at least with Python 2.6) to install the fcrypt
> package in order to decode some htpasswd formats. Trac source code
> attempt an \<tt\>import crypt\</tt\> first, but there is no such
> package for Python 2.6. Only \<tt\>SHA-1\</tt\> passwords (since Trac
> 1.0) work without this module.

To create a .htpasswd file use Apache\'s \<tt\>htpasswd\</tt\> command
(see [below](TracStandalone#GeneratingPasswordsWithoutApache) for a
method to create these files without using Apache):

     $ sudo htpasswd -c /path/to/env/.htpasswd username

then for additional users:

     $ sudo htpasswd /path/to/env/.htpasswd username2

Then to start \<tt\>tracd\</tt\> run something like this:

     $ tracd -p 8080 --basic-auth="projectdirname,/fullpath/environmentname/.htpasswd,realmname" /fullpath/environmentname

For example:

     $ tracd -p 8080 --basic-auth="testenv,/srv/tracenv/testenv/.htpasswd,My Test Env" /srv/tracenv/testenv

*Note:* You might need to pass \"-m\" as a parameter to htpasswd on some
platforms (OpenBSD).

\<h3 id=\"Digestauthentication:Usingahtdigestpasswordfile\"\>Digest
authentication: Using a htdigest password file\</h3\>

If you have Apache available, you can use the htdigest command to
generate the password file. Type \'htdigest\' to get some usage
instructions, or read [\<span class=\"icon\"\>​\</span\>this
page](http://httpd.apache.org/docs/2.0/programs/htdigest.html) from the
Apache manual to get precise instructions. You\'ll be prompted for a
password to enter for each user that you create. For the name of the
password file, you can use whatever you like, but if you use something
like \<tt\>users.htdigest\</tt\> it will remind you what the file
contains. As a suggestion, put it in your \<projectname\>/conf folder
along with the [trac.ini](TracIni) file.

Note that you can start tracd without the \<tt\>\--auth\</tt\> argument,
but if you click on the *Login* link you will get an error.

\<h3 id=\"GeneratingPasswordsWithoutApache\"\>Generating Passwords
Without Apache\</h3\>

Basic Authorization can be accomplished via this [\<span
class=\"icon\"\>​\</span\>online HTTP Password
generator](http://aspirine.org/htpasswd_en.html) which also supports
\<tt\>SHA-1\</tt\>. Copy the generated password-hash line to the
.htpasswd file on your system. Note that Windows Python lacks the
\"crypt\" module that is the default hash type for htpasswd ; Windows
Python can grok MD5 password hashes just fine and you should use MD5.

You can use this simple Python script to generate a **digest** password
file:

\<div class=\"code\"\>

    <span class="kn">from</span> <span class="nn">optparse</span> <span class="kn">import</span> OptionParser
    <span class="c"># The md5 module is deprecated in Python 2.5</span>
    <span class="k">try</span><span class="p">:</span>
        <span class="kn">from</span> <span class="nn">hashlib</span> <span class="kn">import</span> md5
    <span class="k">except</span> <span class="ne">ImportError</span><span class="p">:</span>
        <span class="kn">from</span> <span class="nn">md5</span> <span class="kn">import</span> md5
    realm <span class="o">=</span> <span class="s">'trac'</span>

    <span class="c"># build the options</span>
    usage <span class="o">=</span> <span class="s">"usage: %prog [options]"</span>
    parser <span class="o">=</span> OptionParser<span class="p">(</span>usage<span class="o">=</span>usage<span class="p">)</span>
    parser<span class="o">.</span>add_option<span class="p">(</span><span class="s">"-u"</span><span class="p">,</span> <span class="s">"--username"</span><span class="p">,</span>action<span class="o">=</span><span class="s">"store"</span><span class="p">,</span> dest<span class="o">=</span><span class="s">"username"</span><span class="p">,</span> <span class="nb">type</span> <span class="o">=</span> <span class="s">"string"</span><span class="p">,</span>
                      help<span class="o">=</span><span class="s">"the username for whom to generate a password"</span><span class="p">)</span>
    parser<span class="o">.</span>add_option<span class="p">(</span><span class="s">"-p"</span><span class="p">,</span> <span class="s">"--password"</span><span class="p">,</span>action<span class="o">=</span><span class="s">"store"</span><span class="p">,</span> dest<span class="o">=</span><span class="s">"password"</span><span class="p">,</span> <span class="nb">type</span> <span class="o">=</span> <span class="s">"string"</span><span class="p">,</span>
                      help<span class="o">=</span><span class="s">"the password to use"</span><span class="p">)</span>
    parser<span class="o">.</span>add_option<span class="p">(</span><span class="s">"-r"</span><span class="p">,</span> <span class="s">"--realm"</span><span class="p">,</span>action<span class="o">=</span><span class="s">"store"</span><span class="p">,</span> dest<span class="o">=</span><span class="s">"realm"</span><span class="p">,</span> <span class="nb">type</span> <span class="o">=</span> <span class="s">"string"</span><span class="p">,</span>
                      help<span class="o">=</span><span class="s">"the realm in which to create the digest"</span><span class="p">)</span>
    <span class="p">(</span>options<span class="p">,</span> args<span class="p">)</span> <span class="o">=</span> parser<span class="o">.</span>parse_args<span class="p">()</span>

    <span class="c"># check options</span>
    <span class="k">if</span> <span class="p">(</span>options<span class="o">.</span>username <span class="ow">is</span> <span class="bp">None</span><span class="p">)</span> <span class="ow">or</span> <span class="p">(</span>options<span class="o">.</span>password <span class="ow">is</span> <span class="bp">None</span><span class="p">):</span>
       parser<span class="o">.</span>error<span class="p">(</span><span class="s">"You must supply both the username and password"</span><span class="p">)</span>
    <span class="k">if</span> <span class="p">(</span>options<span class="o">.</span>realm <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span><span class="p">):</span>
       realm <span class="o">=</span> options<span class="o">.</span>realm
       
    <span class="c"># Generate the string to enter into the htdigest file</span>
    kd <span class="o">=</span> <span class="k">lambda</span> x<span class="p">:</span> md5<span class="p">(</span><span class="s">':'</span><span class="o">.</span>join<span class="p">(</span>x<span class="p">))</span><span class="o">.</span>hexdigest<span class="p">()</span>
    <span class="k">print</span> <span class="s">':'</span><span class="o">.</span>join<span class="p">((</span>options<span class="o">.</span>username<span class="p">,</span> realm<span class="p">,</span> kd<span class="p">([</span>options<span class="o">.</span>username<span class="p">,</span> realm<span class="p">,</span> options<span class="o">.</span>password<span class="p">])))</span>

\</div\>

Note: If you use the above script you must set the realm in the
\<tt\>\--auth\</tt\> argument to **\<tt\>trac\</tt\>** . Example usage
(assuming you saved the script as trac-digest.py):

     $ python trac-digest.py -u username -p password >> c:\digest.txt
     $ tracd --port 8000 --auth=proj_name,c:\digest.txt,trac c:\path\to\proj_name

\<h4 id=\"Usingmd5sum\"\>Using \<tt\>md5sum\</tt\>\</h4\>

It is possible to use \<tt\>md5sum\</tt\> utility to generate
digest-password file:

    user=
    realm=
    password=
    path_to_file=
    echo ${user}:${realm}:$(printf "${user}:${realm}:${password}" | md5sum - | sed -e 's/\s\+-//') > ${path_to_file}

\<h2 id=\"Reference\"\>Reference\</h2\>

Here\'s the online help, as a reminder (\<tt\>tracd \--help\</tt\>):

    Usage: tracd [options] [projenv] ...

    Options:
      --version             show program's version number and exit
      -h, --help            show this help message and exit
      -a DIGESTAUTH, --auth=DIGESTAUTH
                            [projectdir],[htdigest_file],[realm]
      --basic-auth=BASICAUTH
                            [projectdir],[htpasswd_file],[realm]
      -p PORT, --port=PORT  the port number to bind to
      -b HOSTNAME, --hostname=HOSTNAME
                            the host name or IP address to bind to
      --protocol=PROTOCOL   http|scgi|ajp|fcgi
      -q, --unquote         unquote PATH_INFO (may be needed when using ajp)
      --http10              use HTTP/1.0 protocol version instead of HTTP/1.1
      --http11              use HTTP/1.1 protocol version (default)
      -e PARENTDIR, --env-parent-dir=PARENTDIR
                            parent directory of the project environments
      --base-path=BASE_PATH
                            the initial portion of the request URL's "path"
      -r, --auto-reload     restart automatically when sources are modified
      -s, --single-env      only serve a single project without the project list
      -d, --daemonize       run in the background as a daemon
      --pidfile=PIDFILE     when daemonizing, file to which to write pid
      --umask=MASK          when daemonizing, file mode creation mask to use, in
                            octal notation (default 022)
      --group=GROUP         the group to run as
      --user=USER           the user to run as

Use the -d option so that tracd doesn\'t hang if you close the terminal
window where tracd was started.

\<h2 id=\"Tips\"\>Tips\</h2\> \<h3 id=\"Servingstaticcontent\"\>Serving
static content\</h3\>

If \<tt\>tracd\</tt\> is the only web server used for the project, it
can also be used to distribute static content (tarballs, Doxygen
documentation, etc.)

This static content should be put in the \<tt\>\$TRAC\_ENV/htdocs\</tt\>
folder, and is accessed by URLs like
\<tt\>\<project\_URL\>/chrome/site/\...\</tt\>.

Example: given a \<tt\>\$TRAC\_ENV/htdocs/software-0.1.tar.gz\</tt\>
file, the corresponding relative URL would be
\<tt\>/\<project\_name\>/chrome/site/software-0.1.tar.gz\</tt\>, which
in turn can be written as \<tt\>htdocs:software-0.1.tar.gz\</tt\> (
[TracLinks](TracLinks) syntax) or
\<tt\>\[/\<project\_name\>/chrome/site/software-0.1.tar.gz\]\</tt\>
(relative link syntax).

> *Support for \<tt\>htdocs:\</tt\> [TracLinks](TracLinks) syntax was
> added in version 0.10*

\<h3 id=\"Usingtracdbehindaproxy\"\>Using tracd behind a proxy\</h3\>

In some situations when you choose to use tracd behind Apache or another
web server.

In this situation, you might experience issues with redirects, like
being redirected to URLs with the wrong host or protocol. In this case
(and only in this case), setting the \<tt\>\[trac\]
use\_base\_url\_for\_redirect\</tt\> to \<tt\>true\</tt\> can help, as
this will force Trac to use the value of \<tt\>\[trac\] base\_url\</tt\>
for doing the redirects.

If you\'re using the AJP protocol to connect with \<tt\>tracd\</tt\>
(which is possible if you have flup installed), then you might
experience problems with double quoting. Consider adding the
\<tt\>\--unquote\</tt\> parameter.

See also [\<span
class=\"icon\"\>​\</span\>TracOnWindowsIisAjp](http://trac.edgewall.org/intertrac/TracOnWindowsIisAjp "TracOnWindowsIisAjp in Trac project trac")
, [\<span
class=\"icon\"\>​\</span\>TracNginxRecipe](http://trac.edgewall.org/intertrac/TracNginxRecipe "TracNginxRecipe in Trac project trac")
.

\<h3 id=\"Authenticationfortracdbehindaproxy\"\>Authentication for tracd
behind a proxy\</h3\>

It is convenient to provide central external authentication to your
tracd instances, instead of using \<tt\>\--basic-auth\</tt\>. There is
some discussion about this in \#9206 .

Below is example configuration based on Apache 2.2, mod\_proxy,
mod\_authnz\_ldap.

First we bring tracd into Apache\'s location namespace.

    <Location /project/proxified>
            Require ldap-group cn=somegroup, ou=Groups,dc=domain.com
            Require ldap-user somespecificusertoo
            ProxyPass http://localhost:8101/project/proxified/
            # Turns out we don't really need complicated RewriteRules here at all
            RequestHeader set REMOTE_USER %{REMOTE_USER}s
    </Location>

Then we need a single file plugin to recognize HTTP\_REMOTE\_USER header
as valid authentication source. HTTP headers like **HTTP\_FOO\_BAR**
will get converted to **Foo-Bar** during processing. Name it something
like **remote-user-auth.py** and drop it into **proxified/plugins**
directory:

\<div class=\"code\"\>

    <span class="kn">from</span> <span class="nn">trac.core</span> <span class="kn">import</span> <span class="o">*</span>
    <span class="kn">from</span> <span class="nn">trac.config</span> <span class="kn">import</span> BoolOption
    <span class="kn">from</span> <span class="nn">trac.web.api</span> <span class="kn">import</span> IAuthenticator

    <span class="k">class</span> <span class="nc">MyRemoteUserAuthenticator</span><span class="p">(</span>Component<span class="p">):</span>

        implements<span class="p">(</span>IAuthenticator<span class="p">)</span>

        obey_remote_user_header <span class="o">=</span> BoolOption<span class="p">(</span><span class="s">'trac'</span><span class="p">,</span> <span class="s">'obey_remote_user_header'</span><span class="p">,</span> <span class="s">'false'</span><span class="p">,</span> 
                   <span class="sd">"""Whether the 'Remote-User:' HTTP header is to be trusted for user logins 
                    (''since ??.??')."""</span><span class="p">)</span> 

        <span class="k">def</span> <span class="nf">authenticate</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> req<span class="p">):</span>
            <span class="k">if</span> <span class="bp">self</span><span class="o">.</span>obey_remote_user_header <span class="ow">and</span> req<span class="o">.</span>get_header<span class="p">(</span><span class="s">'Remote-User'</span><span class="p">):</span> 
                <span class="k">return</span> req<span class="o">.</span>get_header<span class="p">(</span><span class="s">'Remote-User'</span><span class="p">)</span> 
            <span class="k">return</span> <span class="bp">None</span>

\</div\>

Add this new parameter to your [TracIni](TracIni) :

    ...
    [trac]
    ...
    obey_remote_user_header = true
    ...

Run tracd:

    tracd -p 8101 -r -s proxified --base-path=/project/proxified

Note that if you want to install this plugin for all projects, you have
to put it in your [global plugins\_dir](TracPlugins#Plugindiscovery) and
enable it in your global trac.ini.

Global config (e.g. \<tt\>/srv/trac/conf/trac.ini\</tt\>):

    [components]
    remote-user-auth.* = enabled
    [inherit]
    plugins_dir = /srv/trac/plugins
    [trac]
    obey_remote_user_header = true

Environment config (e.g. \<tt\>/srv/trac/envs/myenv\</tt\>):

    [inherit]
    file = /srv/trac/conf/trac.ini

\<h3 id=\"Servingadifferentbasepaththan\"\>Serving a different base path
than /\</h3\>

Tracd supports serving projects with different base urls than
/\<project\>. The parameter name to change this is

     $ tracd --base-path=/some/path

\<hr /\>

See also: [TracInstall](TracInstall) , [TracCgi](TracCgi) ,
[TracModPython](TracModPython) , [TracGuide](TracGuide) , [\<span
class=\"icon\"\>​\</span\>Running tracd.exe as a Windows
service](http://trac.edgewall.org/intertrac/TracOnWindowsStandalone%23RunningTracdasservice "TracOnWindowsStandalone#RunningTracdasservice in Trac project trac")

\</body\>\</html\>
