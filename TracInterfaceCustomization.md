\<html\>\<body\>\<h1 id=\"CustomizingtheTracInterface\"\>Customizing the
Trac Interface\</h1\>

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

\<div class=\"wiki-toc\"\>

1.  [Customizing the Trac Interface](#CustomizingtheTracInterface)
    1.  [Introduction](#Introduction)
    2.  [Project Logo and Icon](#ProjectLogoandIcon)
        1.  [Logo](#Logo)
        2.  [Icon](#Icon)
    3.  [Custom Navigation Entries](#CustomNavigationEntries)
    4.  [Site Appearance](#SiteAppearance)
    5.  [Project List](#ProjectList)
    6.  [Project Templates](#ProjectTemplates)

\</div\>

\<h2 id=\"Introduction\"\>Introduction\</h2\>

This page is meant to give users suggestions on how they can customize
the look of Trac. Topics on this page cover editing the HTML templates
and CSS files, but not the program code itself. The topics are intended
to show users how they can modify the look of Trac to meet their
specific needs. Suggestions for changes to Trac\'s interface applicable
to all users should be filed as tickets, not listed on this page.

\<h2 id=\"ProjectLogoandIcon\"\>Project Logo and Icon\</h2\>

The easiest parts of the Trac interface to customize are the logo and
the site icon. Both of these can be configured with settings in
[trac.ini](TracIni) .

The logo or icon image should be put in a folder named \"htdocs\" in
your project\'s environment folder. ( *Note: in projects created with a
Trac version prior to 0.9 you will need to create this folder* )

> *Note: you can actually put the logo and icon anywhere on your server
> (as long as it\'s accessible through the web server), and use their
> absolute or server-relative URLs in the configuration.*

Now configure the appropriate section of your [trac.ini](TracIni) :

\<h3 id=\"Logo\"\>Logo\</h3\>

Change the \<tt\>src\</tt\> setting to \<tt\>site/\</tt\> followed by
the name of your image file. The \<tt\>width\</tt\> and
\<tt\>height\</tt\> settings should be modified to match your image\'s
dimensions (the Trac chrome handler uses \"\<tt\>site/\</tt\>\" for
files within the project directory \<tt\>htdocs\</tt\>, and
\"\<tt\>common/\</tt\>\" for the common \<tt\>htdocs\</tt\> directory
belonging to a Trac installation). Note that \'site/\' is not a
placeholder for your project name, it is the actual prefix that should
be used (literally). For example, if your project is named \'sandbox\',
and the image file is \'red\_logo.gif\' then the \'src\' setting would
be \'site/red\_logo.gif\', not \'sandbox/red\_logo.gif\'.

    [header_logo]
    src = site/my_logo.gif
    alt = My Project
    width = 300
    height = 100

\<h3 id=\"Icon\"\>Icon\</h3\>

Icons should be a 32x32 image in \<tt\>.gif\</tt\> or \<tt\>.ico\</tt\>
format. Change the \<tt\>icon\</tt\> setting to \<tt\>site/\</tt\>
followed by the name of your icon file. Icons will typically be
displayed by your web browser next to the site\'s URL and in the
\<tt\>Bookmarks\</tt\> menu.

    [project]
    icon = site/my_icon.ico

Note though that this icon is ignored by Internet Explorer, which only
accepts a file named \<tt\>\</tt\>favicon.ico\<tt\>\</tt\> at the root
of the host. To make the project icon work in both IE and other
browsers, you can store the icon in the document root of the host, and
reference it from \<tt\>\</tt\>trac.ini\<tt\>\</tt\> as follows:

    [project]
    icon = /favicon.ico

Should your browser have issues with your favicon showing up in the
address bar, you may put a \"?\" (less the quotation marks) after your
favicon file extension.

    [project]
    icon = /favicon.ico?

\<h2 id=\"CustomNavigationEntries\"\>Custom Navigation Entries\</h2\>

The new \[mainnav\] and \[metanav\] can now be used to customize the
text and link used for the navigation items, or even to disable them
(but not for adding new ones).

In the following example, we rename the link to the Wiki start \"Home\",
and hide the \"Help/Guide\". We also make the \"View Tickets\" entry
link to a specific report .

    [mainnav]
    wiki.label = Home
    tickets.href = /report/24

    [metanav]
    help = disabled

See also [TracNavigation](TracNavigation) for a more detailed
explanation of the mainnav and metanav terms.

\<h2 id=\"SiteAppearance\"\>Site Appearance\</h2\>

Trac is using [\<span
class=\"icon\"\>​\</span\>Genshi](http://genshi.edgewall.org) as the
templating engine. Documentation is yet to be written, in the meantime
the following tip should work.

Say you want to add a link to a custom stylesheet, and then your own
header and footer. Save the following content as \<tt\>site.html\</tt\>
inside your projects \<tt\>templates/\</tt\> directory (each Trac
project can have their own \<tt\>site.html\</tt\>), e.g.
\<tt\>/path/to/env/templates/site.html\</tt\>:

\<div class=\"code\"\>

    <span class="nt"><html</span> <span class="na">xmlns=</span><span class="s">"http://www.w3.org/1999/xhtml"</span>
          <span class="na">xmlns:py=</span><span class="s">"http://genshi.edgewall.org/"</span>
          <span class="na">py:strip=</span><span class="s">""</span><span class="nt">></span>

      <span class="c"><!--! Add site-specific style sheet --></span>
      <span class="nt"><head</span> <span class="na">py:match=</span><span class="s">"head"</span> <span class="na">py:attrs=</span><span class="s">"select('@*')"</span><span class="nt">></span>
        ${select('*|comment()|text()')}
        <span class="nt"><link</span> <span class="na">rel=</span><span class="s">"stylesheet"</span> <span class="na">type=</span><span class="s">"text/css"</span>
              <span class="na">href=</span><span class="s">"${href.chrome('site/style.css')}"</span> <span class="nt">/></span>
      <span class="nt"></head></span>

      <span class="nt"><body</span> <span class="na">py:match=</span><span class="s">"body"</span> <span class="na">py:attrs=</span><span class="s">"select('@*')"</span><span class="nt">></span>
        <span class="c"><!--! Add site-specific header --></span>
        <span class="nt"><div</span> <span class="na">id=</span><span class="s">"siteheader"</span><span class="nt">></span>
          <span class="c"><!--! Place your header content here... --></span>
        <span class="nt"></div></span>

        ${select('*|text()')}

        <span class="c"><!--! Add site-specific footer --></span>
        <span class="nt"><div</span> <span class="na">id=</span><span class="s">"sitefooter"</span><span class="nt">></span>
          <span class="c"><!--! Place your footer content here... --></span>
        <span class="nt"></div></span>
      <span class="nt"></body></span>
    <span class="nt"></html></span>

\</div\>

Those who are familiar with XSLT may notice that Genshi templates bear
some similarities. However, there are some Trac specific features - for
example \<tt\>\${href.chrome(\'site/style.css\')}\</tt\> attribute
references a CSS file placed into environment\'s \<tt\>htdocs/\</tt\>
directory. In a similar fashion \<tt\>\${chrome.htdocs\_location}\</tt\>
is used to specify the common \<tt\>htdocs/\</tt\> directory belonging
to a Trac installation. That latter location can however be overriden
using the [\[trac\]
htdocs\_location](http://trac.sasview.org/wiki/TracIni#trac-config)
configuration setting.

\<tt\>site.html\</tt\> is one file to contain all your modifications. It
usually works using the \<tt\>py:match\</tt\> directive (element or
attribute), and it allows you to modify the page as it renders - the
matches hook onto specific sections depending on what it tries to find
and modify them. See [\<span class=\"icon\"\>​\</span\>this
thread](http://groups.google.com/group/trac-users/browse_thread/thread/70487fb2c406c937/)
for a detailed explanation of the above example \<tt\>site.html\</tt\>.
A \<tt\>site.html\</tt\> can contain any number of such
\<tt\>py:match\</tt\> sections for whatever you need to modify. This is
all Genshi, so the [\<span class=\"icon\"\>​\</span\>docs on the exact
syntax](http://genshi.edgewall.org/wiki/Documentation/xml-templates.html)
can be found there.

Example snippet of adding introduction text to the new ticket form (but
not shown during preview):

\<div class=\"code\"\>

    <span class="nt"><form</span> <span class="na">py:match=</span><span class="s">"div[@id='content' and @class='ticket']/form"</span> <span class="na">py:attrs=</span><span class="s">"select('@*')"</span><span class="nt">></span>
      <span class="nt"><py:if</span> <span class="na">test=</span><span class="s">"req.environ['PATH_INFO'] == '/newticket' and (not 'preview' in req.args)"</span><span class="nt">></span>
        <span class="nt"><p></span>Please make sure to search for existing tickets before reporting a new one!<span class="nt"></p></span>
      <span class="nt"></py:if></span>
      ${select('*')} 
    <span class="nt"></form></span>

\</div\>

This example illustrates a technique of using
\<tt\>req.environ\[\'PATH\_INFO\'\]\</tt\> to limit scope of changes to
one view only. For instance, to make changes in \<tt\>site.html\</tt\>
only for timeline and avoid modifying other sections - use
\<tt\>req.environ\[\'PATH\_INFO\'\] == \'/timeline\'\</tt\> condition in
\<tt\>\<py:if\>\</tt\> test.

More examples snippets for \<tt\>site.html\</tt\> can be found at
[\<span
class=\"icon\"\>​\</span\>CookBook/SiteHtml](http://trac.edgewall.org/intertrac/wiki%3ACookBook/SiteHtml "wiki:CookBook/SiteHtml in Trac project trac")
.

Example snippets for \<tt\>style.css\</tt\> can be found at [\<span
class=\"icon\"\>​\</span\>CookBook/SiteStyleCss](http://trac.edgewall.org/intertrac/wiki%3ACookBook/SiteStyleCss "wiki:CookBook/SiteStyleCss in Trac project trac")
.

If the environment is upgraded from 0.10 and a
\<tt\>site\_newticket.cs\</tt\> file already exists, it can actually be
loaded by using a workaround - providing it contains no
[ClearSilver?](ClearSilver) processing. In addition, as only one element
can be imported, the content needs some sort of wrapper such as a
\<tt\>\<div\>\</tt\> block or other similar parent container. The
XInclude namespace must be specified to allow includes, but that can be
moved to document root along with the others:

\<div class=\"code\"\>

    <span class="nt"><form</span> <span class="na">py:match=</span><span class="s">"div[@id='content' and @class='ticket']/form"</span> <span class="na">py:attrs=</span><span class="s">"select('@*')"</span>
            <span class="na">xmlns:xi=</span><span class="s">"http://www.w3.org/2001/XInclude"</span><span class="nt">></span>
      <span class="nt"><py:if</span> <span class="na">test=</span><span class="s">"req.environ['PATH_INFO'] == '/newticket' and (not 'preview' in req.args)"</span><span class="nt">></span> 
        <span class="nt"><xi:include</span> <span class="na">href=</span><span class="s">"site_newticket.cs"</span><span class="nt">><xi:fallback</span> <span class="nt">/></xi:include></span>
      <span class="nt"></py:if></span>
      ${select('*')} 
    <span class="nt"></form></span>

\</div\>

Also note that the \<tt\>site.html\</tt\> (despite its name) can be put
in a common templates directory - see the [\[inherit\]
templates\_dir](http://trac.sasview.org/wiki/TracIni#inherit-section)
option. This could provide easier maintainence (and a migration path
from 0.10 for larger installations) as one new global
\<tt\>site.html\</tt\> file can be made to include any existing header,
footer and newticket snippets.

\<h2 id=\"ProjectList\"\>Project List\</h2\>

You can use a custom Genshi template to display the list of projects if
you are using Trac with multiple projects.

The following is the basic template used by Trac to display a list of
links to the projects. For projects that could not be loaded it displays
an error message. You can use this as a starting point for your own
index template.

\<div class=\"code\"\>

    <span class="cp"><!DOCTYPE html
        PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
        "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd"></span>
    <span class="nt"><html</span> <span class="na">xmlns=</span><span class="s">"http://www.w3.org/1999/xhtml"</span>
          <span class="na">xmlns:py=</span><span class="s">"http://genshi.edgewall.org/"</span>
          <span class="na">xmlns:xi=</span><span class="s">"http://www.w3.org/2001/XInclude"</span><span class="nt">></span>
      <span class="nt"><head></span>
        <span class="nt"><title></span>Available Projects<span class="nt"></title></span>
      <span class="nt"></head></span>
      <span class="nt"><body></span>
        <span class="nt"><h1></span>Available Projects<span class="nt"></h1></span>
        <span class="nt"><ul></span>
          <span class="nt"><li</span> <span class="na">py:for=</span><span class="s">"project in projects"</span> <span class="na">py:choose=</span><span class="s">""</span><span class="nt">></span>
            <span class="nt"><a</span> <span class="na">py:when=</span><span class="s">"project.href"</span> <span class="na">href=</span><span class="s">"$project.href"</span>
               <span class="na">title=</span><span class="s">"$project.description"</span><span class="nt">></span>$project.name<span class="nt"></a></span>
            <span class="nt"><py:otherwise></span>
              <span class="nt"><small></span>$project.name: <span class="nt"><em></span>Error<span class="nt"></em></span> <span class="nt"><br</span> <span class="nt">/></span> ($project.description)<span class="nt"></small></span>
            <span class="nt"></py:otherwise></span>
          <span class="nt"></li></span>
        <span class="nt"></ul></span>
      <span class="nt"></body></span>
    <span class="nt"></html></span>

\</div\>

Once you\'ve created your custom template you will need to configure the
webserver to tell Trac where the template is located (pls verify ... not
yet changed to 0.11):

For [mod\_wsgi](TracModWSGI) :

    os.environ['TRAC_ENV_INDEX_TEMPLATE'] = '/path/to/template.html'

For [FastCGI](TracFastCgi) :

    FastCgiConfig -initial-env TRAC_ENV_PARENT_DIR=/parent/dir/of/projects \
                  -initial-env TRAC_ENV_INDEX_TEMPLATE=/path/to/template

For [mod\_python](TracModPython) :

    PythonOption TracEnvParentDir /parent/dir/of/projects
    PythonOption TracEnvIndexTemplate /path/to/template

For [CGI](TracCgi) :

    SetEnv TRAC_ENV_INDEX_TEMPLATE /path/to/template

For [TracStandalone](TracStandalone) , you\'ll need to set up the
\<tt\>TRAC\_ENV\_INDEX\_TEMPLATE\</tt\> environment variable in the
shell used to launch tracd:

-   Unix \<div class=\"code\"\>

        <span class="nv">$ </span><span class="nb">export </span><span class="nv">TRAC_ENV_INDEX_TEMPLATE</span><span class="o">=</span>/path/to/template

    \</div\>

-   Windows \<div class=\"code\"\>

        <span class="nv">$ </span><span class="nb">set </span><span class="nv">TRAC_ENV_INDEX_TEMPLATE</span><span class="o">=</span>/path/to/template

    \</div\>

\<h2 id=\"ProjectTemplates\"\>Project Templates\</h2\>

The appearance of each individual Trac environment (that is, instance of
a project) can be customized independently of other projects, even those
hosted by the same server. The recommended way is to use a
\<tt\>site.html\</tt\> template (see
[\#SiteAppearance](TracInterfaceCustomization#SiteAppearance) ) whenever
possible. Using \<tt\>site.html\</tt\> means changes are made to the
original templates as they are rendered, and you should not normally
need to redo modifications whenever Trac is upgraded. If you do make a
copy of \<tt\>theme.html\</tt\> or any other Trac template, you need to
migrate your modifiations to the newer version - if not, new Trac
features or bug fixes may not work as expected.

With that word of caution, any Trac template may be copied and
customized. The default Trac templates are located inside the installed
Trac egg
(\<tt\>/usr/lib/pythonVERSION/site-packages/Trac-VERSION.egg/trac/templates,
\.../trac/ticket/templates, \.../trac/wiki/templates, ++\</tt\>). The
[\#ProjectList](TracInterfaceCustomization#ProjectList) template file is
called \<tt\>index.html\</tt\>, while the template responsible for main
layout is called \<tt\>theme.html\</tt\>. Page assets such as images and
CSS style sheets are located in the egg\'s \<tt\>trac/htdocs\</tt\>
directory.

However, do not edit templates or site resources inside the Trac egg -
installing Trac again can completely delete your modifications. Instead
use one of two alternatives:

-   For a modification to one project only, copy the template to project
    \<tt\>templates\</tt\> directory.
-   For a modification shared by several projects, copy the template to
    a shared location and have each project point to this location using
    the \<tt\>\[inherit\] templates\_dir =\</tt\> trac.ini option.

Trac resolves requests for a template by first looking inside the
project, then in any inherited templates location, and finally inside
the Trac egg.

Trac caches templates in memory by default to improve performance. To
apply a template you need to restart the server.

\<hr /\>

See also [TracGuide](TracGuide) , [TracIni](TracIni)

\</body\>\</html\>
