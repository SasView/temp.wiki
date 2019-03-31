\<html\>\<body\>\<h1 id=\"Tracandmod\_wsgi\"\>Trac and mod\_wsgi\</h1\>

[\<span
class=\"icon\"\>​\</span\>mod\_wsgi](http://code.google.com/p/modwsgi/)
is an Apache module for running WSGI-compatible Python applications
directly on top of the Apache webserver. The mod\_wsgi adapter is
written completely in C and provides very good performances.

\<h4\>Overview\</h4\>

1.  [The \<tt\>trac.wsgi\</tt\> script](#Thetrac.wsgiscript)
    1.  [A very basic script](#Averybasicscript)
    2.  [A more elaborate script](#Amoreelaboratescript)
    3.  [Recommended \<tt\>trac.wsgi\</tt\>
        script](#Recommendedtrac.wsgiscript)
2.  [Mapping requests to the script](#Mappingrequeststothescript)
3.  [Configuring Authentication](#ConfiguringAuthentication)
    1.  [Using Basic Authentication](#UsingBasicAuthentication)
    2.  [Using Digest Authentication](#UsingDigestAuthentication)
    3.  [Using LDAP Authentication](#UsingLDAPAuthentication)
    4.  [Using SSPI Authentication](#UsingSSPIAuthentication)
    5.  [Using Apache authentication with the Account Manager plugin\'s
        Login
        form](#UsingApacheauthenticationwiththeAccountManagerpluginsLoginform)
    6.  [Example: Apache/mod\_wsgi with Basic Authentication, Trac being
        at the root of a virtual
        host](#Example:Apachemod_wsgiwithBasicAuthenticationTracbeingattherootofavirtualhost)
4.  [Troubleshooting](#Troubleshooting)
    1.  [Use a recent version](#Usearecentversion)
    2.  [Getting Trac to work nicely with SSPI and \'Require
        Group\'](#GettingTractoworknicelywithSSPIandRequireGroup)
    3.  [Trac with PostgreSQL](#TracwithPostgreSQL)
    4.  [Other resources](#Otherresources)

\<h2 id=\"Thetrac.wsgiscript\"\>The \<tt\>trac.wsgi\</tt\> script\</h2\>

Trac can be run on top of mod\_wsgi with the help of the following
application script, which is just a Python file, though usually saved
with a \<tt\>.wsgi\</tt\> extension).

\<h3 id=\"Averybasicscript\"\>A very basic script\</h3\>

In its simplest form, the script could be:

\<div class=\"code\"\>

    <span class="kn">import</span> <span class="nn">os</span>

    os<span class="o">.</span>environ<span class="p">[</span><span class="s">'TRAC_ENV'</span><span class="p">]</span> <span class="o">=</span> <span class="s">'/usr/local/trac/mysite'</span>
    os<span class="o">.</span>environ<span class="p">[</span><span class="s">'PYTHON_EGG_CACHE'</span><span class="p">]</span> <span class="o">=</span> <span class="s">'/usr/local/trac/mysite/eggs'</span>

    <span class="kn">import</span> <span class="nn">trac.web.main</span>
    application <span class="o">=</span> trac<span class="o">.</span>web<span class="o">.</span>main<span class="o">.</span>dispatch_request

\</div\>

The \<tt\>TRAC\_ENV\</tt\> variable should naturally be the directory
for your Trac environment (if you have several Trac environments in a
directory, you can also use \<tt\>TRAC\_ENV\_PARENT\_DIR\</tt\>
instead), while the \<tt\>PYTHON\_EGG\_CACHE\</tt\> should be a
directory where Python can temporarily extract Python eggs.

\<h3 id=\"Amoreelaboratescript\"\>A more elaborate script\</h3\>

If you\'re using multiple \<tt\>.wsgi\</tt\> files (for example one per
Trac environment) you must *not* use
\<tt\>os.environ\[\'TRAC\_ENV\'\]\</tt\> to set the path to the Trac
environment. Using this method may lead to Trac delivering the content
of another Trac environment, as the variable may be filled with the path
of a previously viewed Trac environment.

To solve this problem, use the following \<tt\>.wsgi\</tt\> file
instead:

\<div class=\"code\"\>

    <span class="kn">import</span> <span class="nn">os</span>

    os<span class="o">.</span>environ<span class="p">[</span><span class="s">'PYTHON_EGG_CACHE'</span><span class="p">]</span> <span class="o">=</span> <span class="s">'/usr/local/trac/mysite/eggs'</span>

    <span class="kn">import</span> <span class="nn">trac.web.main</span>
    <span class="k">def</span> <span class="nf">application</span><span class="p">(</span>environ<span class="p">,</span> start_response<span class="p">):</span>
      environ<span class="p">[</span><span class="s">'trac.env_path'</span><span class="p">]</span> <span class="o">=</span> <span class="s">'/usr/local/trac/mysite'</span> 
      <span class="k">return</span> trac<span class="o">.</span>web<span class="o">.</span>main<span class="o">.</span>dispatch_request<span class="p">(</span>environ<span class="p">,</span> start_response<span class="p">)</span>

\</div\>

For clarity, you should give this file a \<tt\>.wsgi\</tt\> extension.
You should probably put the file in its own directory, since you will
expose it to Apache.

If you have installed Trac and eggs in a path different from the
standard one you should add that path by adding the following code at
the top of the wsgi script:

\<div class=\"code\"\>

    <span class="kn">import</span> <span class="nn">site</span>
    site<span class="o">.</span>addsitedir<span class="p">(</span><span class="s">'/usr/local/trac/lib/python2.4/site-packages'</span><span class="p">)</span>

\</div\>

Change it according to the path you installed the Trac libs at.

\<h3 id=\"Recommendedtrac.wsgiscript\"\>Recommended
\<tt\>trac.wsgi\</tt\> script\</h3\>

A somewhat robust and generic version of this file can be created using
the \<tt\>trac-admin \<env\> deploy \<dir\>\</tt\> command which
automatically substitutes the required paths (see
[TracInstall\#cgi-bin](http://trac.sasview.org/wiki/TracInstall#cgi-bin)
).

\<h2 id=\"Mappingrequeststothescript\"\>Mapping requests to the
script\</h2\>

After you\'ve done preparing your .wsgi script, add the following to
your Apache configuration file (\<tt\>httpd.conf\</tt\> for example).

    WSGIScriptAlias /trac /usr/local/trac/mysite/apache/mysite.wsgi

    <Directory /usr/local/trac/mysite/apache>
        WSGIApplicationGroup %{GLOBAL}
        Order deny,allow
        Allow from all
    </Directory>

Here, the script is in a subdirectory of the Trac environment.

If you followed the directions [\<span
class=\"icon\"\>​\</span\>Generating the Trac cgi-bin
directory](http://trac.edgewall.org/wiki/TracInstall#cgi-bin) , your
Apache configuration file should look like following:

    WSGIScriptAlias /trac /usr/share/trac/cgi-bin/trac.wsgi

    <Directory /usr/share/trac/cgi-bin>
        WSGIApplicationGroup %{GLOBAL}
        Order deny,allow
        Allow from all
    </Directory>

In order to let Apache run the script, access to the directory in which
the script resides is opened up to all of Apache. Additionally, the
\<tt\>WSGIApplicationGroup\</tt\> directive ensures that Trac is always
run in the first Python interpreter created by mod\_wsgi; this is
necessary because the Subversion Python bindings, which are used by
Trac, don\'t always work in other sub-interpreters and may cause
requests to hang or cause Apache to crash as a result. After adding this
configuration, restart Apache, and then it should work.

To test the setup of Apache, mod\_wsgi and Python itself (ie. without
involving Trac and dependencies), this simple wsgi application can be
used to make sure that requests gets served (use as only content in your
\<tt\>.wsgi\</tt\> script):

\<div class=\"code\"\>

    <span class="k">def</span> <span class="nf">application</span><span class="p">(</span>environ<span class="p">,</span> start_response<span class="p">):</span>
            start_response<span class="p">(</span><span class="s">'200 OK'</span><span class="p">,[(</span><span class="s">'Content-type'</span><span class="p">,</span><span class="s">'text/html'</span><span class="p">)])</span>
            <span class="k">return</span> <span class="p">[</span><span class="s">'<html><body>Hello World!</body></html>'</span><span class="p">]</span>

\</div\>

For more information about using the mod\_wsgi specific directives, see
the [\<span class=\"icon\"\>​\</span\>mod\_wsgi\'s
wiki](http://code.google.com/p/modwsgi/wiki/) and more specifically the
[\<span
class=\"icon\"\>​\</span\>IntegrationWithTrac](http://code.google.com/p/modwsgi/wiki/IntegrationWithTrac)
page.

\<h2 id=\"ConfiguringAuthentication\"\>Configuring Authentication\</h2\>

We describe in the the following sections different methods for setting
up authentication.

See also [\<span class=\"icon\"\>​\</span\>Authentication, Authorization
and Access Control](http://httpd.apache.org/docs/2.2/howto/auth.html) in
the Apache guide.

\<h3 id=\"UsingBasicAuthentication\"\>Using Basic Authentication\</h3\>

The simplest way to enable authentication with Apache is to create a
password file. Use the \<tt\>htpasswd\</tt\> program to create the
password file:

    $ htpasswd -c /somewhere/trac.htpasswd admin
    New password: <type password>
    Re-type new password: <type password again>
    Adding password for user admin

After the first user, you dont need the \"-c\" option anymore:

    $ htpasswd /somewhere/trac.htpasswd john
    New password: <type password>
    Re-type new password: <type password again>
    Adding password for user john

> *See the man page for \<tt\>htpasswd\</tt\> for full documentation.*

After you\'ve created the users, you can set their permissions using
[TracPermissions](TracPermissions) .

Now, you\'ll need to enable authentication against the password file in
the Apache configuration:

    <Location "/trac/login">
      AuthType Basic
      AuthName "Trac"
      AuthUserFile /somewhere/trac.htpasswd
      Require valid-user
    </Location>

If you\'re hosting multiple projects you can use the same password file
for all of them:

    <LocationMatch "/trac/[^/]+/login">
      AuthType Basic
      AuthName "Trac"
      AuthUserFile /somewhere/trac.htpasswd
      Require valid-user
    </LocationMatch>

Note that neither a file nor a directory named \'login\' needs to
exist.\<br /\> See also the [\<span
class=\"icon\"\>​\</span\>mod\_auth\_basic](http://httpd.apache.org/docs/2.2/mod/mod_auth_basic.html)
documentation.

\<h3 id=\"UsingDigestAuthentication\"\>Using Digest
Authentication\</h3\>

For better security, it is recommended that you either enable SSL or at
least use the "digest" authentication scheme instead of "Basic".

You\'ll have to create your \<tt\>.htpasswd\</tt\> file with the
\<tt\>htdigest\</tt\> command instead of \<tt\>htpasswd\</tt\>, as
follows:

    # htdigest -c /somewhere/trac.htpasswd trac admin

The \"trac\" parameter above is the \"realm\", and will have to be
reused in the Apache configuration in the AuthName directive:

    <Location "/trac/login">

        AuthType Digest
        AuthName "trac"
        AuthDigestDomain /trac
        AuthUserFile /somewhere/trac.htpasswd
        Require valid-user
    </Location>

For multiple environments, you can use the same
\<tt\>LocationMatch\</tt\> as described with the previous method.

Don\'t forget to activate the mod\_auth\_digest. For example, on a
Debian 4.0r1 (etch) system:

        LoadModule auth_digest_module /usr/lib/apache2/modules/mod_auth_digest.so

See also the [\<span
class=\"icon\"\>​\</span\>mod\_auth\_digest](http://httpd.apache.org/docs/2.2/mod/mod_auth_digest.html)
documentation.

\<h3 id=\"UsingLDAPAuthentication\"\>Using LDAP Authentication\</h3\>

Configuration for [\<span
class=\"icon\"\>​\</span\>mod\_ldap](http://httpd.apache.org/docs/2.2/mod/mod_ldap.html)
authentication in Apache is a bit tricky (httpd 2.2.x and OpenLDAP:
slapd 2.3.19)

1.  You need to load the following modules in Apache httpd.conf

        LoadModule ldap_module modules/mod_ldap.so
        LoadModule authnz_ldap_module modules/mod_authnz_ldap.so

<!-- -->

1.  Your httpd.conf also needs to look something like:

<!-- -->

    <Location /trac/>
      # (if you're using it, mod_python specific settings go here)
      Order deny,allow
      Deny from all
      Allow from 192.168.11.0/24
      AuthType Basic
      AuthName "Trac"
      AuthBasicProvider "ldap"
      AuthLDAPURL "ldap://127.0.0.1/dc=example,dc=co,dc=ke?uid?sub?(objectClass=inetOrgPerson)"
      authzldapauthoritative Off
      Require valid-user
    </Location>

1.  You can use the LDAP interface as a way to authenticate to a
    Microsoft Active Directory:

Use the following as your LDAP URL:

        AuthLDAPURL "ldap://directory.example.com:3268/DC=example,DC=com?sAMAccountName?sub?(objectClass=user)"

You will also need to provide an account for Apache to use when checking
credentials. As this password will be listed in plaintext in the config,
you should be sure to use an account specifically for this task:

        AuthLDAPBindDN ldap-auth-user@example.com
        AuthLDAPBindPassword "password"

The whole section looks like:

    <Location /trac/>
      # (if you're using it, mod_python specific settings go here)
      Order deny,allow
      Deny from all
      Allow from 192.168.11.0/24
      AuthType Basic
      AuthName "Trac"
      AuthBasicProvider "ldap"
      AuthLDAPURL "ldap://adserver.company.com:3268/DC=company,DC=com?sAMAccountName?sub?(objectClass=user)"
      AuthLDAPBindDN       ldap-auth-user@company.com
      AuthLDAPBindPassword "the_password"
      authzldapauthoritative Off
      # require valid-user
      require ldap-group CN=Trac Users,CN=Users,DC=company,DC=com
    </Location>

Note 1: This is the case where the LDAP search will get around the
multiple OUs, conecting to Global Catalog Server portion of AD (Notice
the port is 3268, not the normal LDAP 389). The GCS is basically a
\"flattened\" tree which allows searching for a user without knowing to
which OU they belong.

Note 2: You can also require the user be a member of a certain LDAP
group, instead of just having a valid login:

        Require ldap-group CN=Trac Users,CN=Users,DC=example,DC=com

See also:

-   [\<span
    class=\"icon\"\>​\</span\>mod\_authnz\_ldap](http://httpd.apache.org/docs/2.2/mod/mod_authnz_ldap.html)
    , documentation for mod\_authnz\_ldap

<!-- -->

-   [\<span
    class=\"icon\"\>​\</span\>mod\_ldap](http://httpd.apache.org/docs/2.2/mod/mod_ldap.html)
    , documentation for mod\_ldap, which provides connection pooling and
    a shared cache.
-   [\<span
    class=\"icon\"\>​\</span\>TracHacks:LdapPlugin](http://trac-hacks.org/wiki/LdapPlugin)
    for storing [TracPermissions](TracPermissions) in LDAP.

\<h3 id=\"UsingSSPIAuthentication\"\>Using SSPI Authentication\</h3\>

If you are using Apache on Windows, you can use mod\_auth\_sspi to
provide single-sign-on. Download the module from the SourceForge [\<span
class=\"icon\"\>​\</span\>mod-auth-sspi
project](http://sourceforge.net/projects/mod-auth-sspi/) and then add
the following to your VirtualHost:

        <Location /trac/login>
            AuthType SSPI
            AuthName "Trac Login"
            SSPIAuth On
            SSPIAuthoritative On
            SSPIDomain MyLocalDomain
            SSPIOfferBasic On
            SSPIOmitDomain Off
            SSPIBasicPreferred On
            Require valid-user
        </Location>

Using the above, usernames in Trac will be of the form
\<tt\>DOMAIN\\username\</tt\>, so you may have to re-add permissions and
such. If you do not want the domain to be part of the username, set
\<tt\>SSPIOmitDomain On\</tt\> instead.

Some common problems with SSPI authentication: [\<span
class=\"icon\"\>​\</span\>\#1055](http://trac.edgewall.org/intertrac/%231055 "#1055 in Trac project trac")
, [\<span
class=\"icon\"\>​\</span\>\#1168](http://trac.edgewall.org/intertrac/%231168 "#1168 in Trac project trac")
and [\<span
class=\"icon\"\>​\</span\>\#3338](http://trac.edgewall.org/intertrac/%233338 "#3338 in Trac project trac")
.

See also [\<span
class=\"icon\"\>​\</span\>TracOnWindows/Advanced](http://trac.edgewall.org/intertrac/TracOnWindows/Advanced "TracOnWindows/Advanced in Trac project trac")
.

\<h3
id=\"UsingApacheauthenticationwiththeAccountManagerpluginsLoginform\"\>Using
Apache authentication with the Account Manager plugin\'s Login
form\</h3\>

To begin with, see the basic instructions for using the Account Manager
plugin\'s [\<span class=\"icon\"\>​\</span\>Login
module](http://trac-hacks.org/wiki/AccountManagerPlugin/Modules#LoginModule)
and its [\<span class=\"icon\"\>​\</span\>HttpAuthStore authentication
module](http://trac-hacks.org/wiki/AccountManagerPlugin/AuthStores#HttpAuthStore)
.

**Note:** If is difficult to get HttpAuthStore to work with WSGI when
using any Account Manager version prior to acct\_mgr-0.4. Upgrading is
recommended.

Here is an example (from the HttpAuthStore link) using acct\_mgr-0.4 for
hosting a single project:

    [components]
    ; be sure to enable the component
    acct_mgr.http.HttpAuthStore = enabled

    [account-manager]
    ; configure the plugin to use a page that is secured with http authentication
    authentication_url = /authFile
    password_store = HttpAuthStore

This will generally be matched with an Apache config like:

    <Location /authFile>
       …HTTP authentication configuration…
       Require valid-user
    </Location>

Note that **authFile** need not exist. See the HttpAuthStore link above
for examples where multiple Trac projects are hosted on a server.

\<h3
id=\"Example:Apachemod\_wsgiwithBasicAuthenticationTracbeingattherootofavirtualhost\"\>Example:
Apache/mod\_wsgi with Basic Authentication, Trac being at the root of a
virtual host\</h3\>

Per the mod\_wsgi documentation linked to above, here is an example
Apache configuration that a) serves the Trac instance from a virtualhost
subdomain and b) uses Apache basic authentication for Trac
authentication.

If you want your Trac to be served from e.g.
http://trac.my-proj.my-site.org, then from the folder e.g.
\<tt\>/home/trac-for-my-proj\</tt\>, if you used the command
\<tt\>trac-admin the-env initenv\</tt\> to create a folder
\<tt\>the-env\</tt\>, and you used \<tt\>trac-admin the-env deploy
the-deploy\</tt\> to create a folder \<tt\>the-deploy\</tt\>, then
first:

Create the htpasswd file:

    cd /home/trac-for-my-proj/the-env
    htpasswd -c htpasswd firstuser
    ### and add more users to it as needed:
    htpasswd htpasswd seconduser

(keep the file above your document root for security reasons)

Create this file e.g. (ubuntu)
\<tt\>/etc/apache2/sites-enabled/trac.my-proj.my-site.org.conf\</tt\>
with the following contents:

    <Directory /home/trac-for-my-proj/the-deploy/cgi-bin/trac.wsgi>
      WSGIApplicationGroup %{GLOBAL}
      Order deny,allow
      Allow from all
    </Directory>

    <VirtualHost *:80>
      ServerName trac.my-proj.my-site.org
      DocumentRoot /home/trac-for-my-proj/the-env/htdocs/
      WSGIScriptAlias / /home/trac-for-my-proj/the-deploy/cgi-bin/trac.wsgi
      <Location '/'>
        AuthType Basic
        AuthName "Trac"
        AuthUserFile /home/trac-for-my-proj/the-env/htpasswd
        Require valid-user
      </Location>
    </VirtualHost>

Note: for subdomains to work you would probably also need to alter
\<tt\>/etc/hosts\</tt\> and add A-Records to your host\'s DNS.

\<h2 id=\"Troubleshooting\"\>Troubleshooting\</h2\> \<h3
id=\"Usearecentversion\"\>Use a recent version\</h3\>

Please use either version 1.6, 2.4 or later of \<tt\>mod\_wsgi\</tt\>.
Versions prior to 2.4 in the 2.X branch have problems with some Apache
configurations that use WSGI file wrapper extension. This extension is
used in Trac to serve up attachments and static media files such as
style sheets. If you are affected by this problem attachments will
appear to be empty and formatting of HTML pages will appear not to work
due to style sheet files not loading properly. Another frequent symptom
is that binary attachment downloads are truncated. See mod\_wsgi tickets
[\<span
class=\"icon\"\>​\</span\>\#100](http://code.google.com/p/modwsgi/issues/detail?id=100)
and [\<span
class=\"icon\"\>​\</span\>\#132](http://code.google.com/p/modwsgi/issues/detail?id=132)
.

*Note: using mod\_wsgi 2.5 and Python 2.6.1 gave an Internal Server
Error on my system (Apache 2.2.11 and Trac 0.11.2.1). Upgrading to
Python 2.6.2 (as suggested [\<span
class=\"icon\"\>​\</span\>here](http://www.mail-archive.com/modwsgi@googlegroups.com/msg01917.html)
) solved this for me\<br /\>--- Graham Shanks*

If you plan to use \<tt\>mod\_wsgi\</tt\> in embedded mode on Windows or
with the MPM worker on Linux, then you\'ll even need version 0.3.4 or
greater (see [\<span
class=\"icon\"\>​\</span\>\#10675](http://trac.edgewall.org/intertrac/%2310675 "#10675 in Trac project trac")
for details).

\<h3 id=\"GettingTractoworknicelywithSSPIandRequireGroup\"\>Getting Trac
to work nicely with SSPI and \'Require Group\'\</h3\>

If like me you\'ve set Trac up on Apache, Win32 and configured SSPI, but
added a \'Require group\' option to your apache configuration, then the
SSPIOmitDomain option is probably not working. If its not working your
usernames in trac are probably looking like \'DOMAIN\\user\' rather than
\'user\'.

This WSGI script \'fixes\' things, hope it helps:

\<div class=\"code\"\>

    <span class="kn">import</span> <span class="nn">os</span>
    <span class="kn">import</span> <span class="nn">trac.web.main</span>

    os<span class="o">.</span>environ<span class="p">[</span><span class="s">'TRAC_ENV'</span><span class="p">]</span> <span class="o">=</span> <span class="s">'/usr/local/trac/mysite'</span>
    os<span class="o">.</span>environ<span class="p">[</span><span class="s">'PYTHON_EGG_CACHE'</span><span class="p">]</span> <span class="o">=</span> <span class="s">'/usr/local/trac/mysite/eggs'</span>

    <span class="k">def</span> <span class="nf">application</span><span class="p">(</span>environ<span class="p">,</span> start_response<span class="p">):</span>
        <span class="k">if</span> <span class="s">"</span><span class="se">\\</span><span class="s">"</span> <span class="ow">in</span> environ<span class="p">[</span><span class="s">'REMOTE_USER'</span><span class="p">]:</span>
            environ<span class="p">[</span><span class="s">'REMOTE_USER'</span><span class="p">]</span> <span class="o">=</span> environ<span class="p">[</span><span class="s">'REMOTE_USER'</span><span class="p">]</span><span class="o">.</span>split<span class="p">(</span><span class="s">"</span><span class="se">\\</span><span class="s">"</span><span class="p">,</span> <span class="mi">1</span><span class="p">)[</span><span class="mi">1</span><span class="p">]</span>
        <span class="k">return</span> trac<span class="o">.</span>web<span class="o">.</span>main<span class="o">.</span>dispatch_request<span class="p">(</span>environ<span class="p">,</span> start_response<span class="p">)</span>

\</div\>\<h3 id=\"TracwithPostgreSQL\"\>Trac with PostgreSQL\</h3\>

When using the mod\_wsgi adapter with multiple Trac instances and
PostgreSQL (or MySQL?) as a database back-end, the server *may* create a
lot of open database connections and thus PostgreSQL processes.

A somewhat brutal workaround is to disabled connection pooling in Trac.
This is done by setting \<tt\>poolable = False\</tt\> in
\<tt\>trac.db.postgres\_backend\</tt\> on the
\<tt\>PostgreSQLConnection\</tt\> class.

But it\'s not necessary to edit the source of Trac, the following lines
in \<tt\>trac.wsgi\</tt\> will also work:

    import trac.db.postgres_backend
    trac.db.postgres_backend.PostgreSQLConnection.poolable = False

or

    import trac.db.mysql_backend
    trac.db.mysql_backend.MySQLConnection.poolable = False

Now Trac drops the connection after serving a page and the connection
count on the database will be kept minimal.

*This is not a recommended approach though. See also the notes at the
bottom of the [\<span class=\"icon\"\>​\</span\>mod\_wsgi\'s
IntegrationWithTrac](http://code.google.com/p/modwsgi/wiki/IntegrationWithTrac)
wiki page.*

\<h3 id=\"Otherresources\"\>Other resources\</h3\>

For more troubleshooting tips, see also the [mod\_python
troubleshooting](TracModPython#Troubleshooting) section, as most
Apache-related issues are quite similar, plus discussion of potential
[\<span class=\"icon\"\>​\</span\>application
issues](http://code.google.com/p/modwsgi/wiki/ApplicationIssues) when
using mod\_wsgi. The wsgi page also has a [\<span
class=\"icon\"\>​\</span\>Integration With
Trac](http://code.google.com/p/modwsgi/wiki/IntegrationWithTrac)
document.

\<hr /\>

See also: [TracGuide](TracGuide) , [TracInstall](TracInstall) ,
[FastCGI](TracFastCgi) , [ModPython](TracModPython) , [\<span
class=\"icon\"\>​\</span\>TracNginxRecipe](http://trac.edgewall.org/intertrac/TracNginxRecipe "TracNginxRecipe in Trac project trac")

\</body\>\</html\>
