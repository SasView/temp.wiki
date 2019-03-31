\<html\>\<body\>\<h1 id=\"RepositoryAdministration\"\>Repository
Administration\</h1\>

\<div class=\"wiki-toc\"\>

1.  [Quick start](#QuickStart)
2.  [Specifying repositories](#Repositories)
    1.  [In \<tt\>trac.ini\</tt\>](#ReposTracIni)
    2.  [In the database](#ReposDatabase)
3.  [Repository synchronization](#Synchronization)
    1.  [Mercurial Repositories](#MercurialRepositories)
    2.  [Explicit synchronization](#ExplicitSync)
    3.  [Per-request synchronization](#PerRequestSync)
4.  [Migration from a single-repository setup (Subversion)](#Migration)
5.  [Migration from a single-repository setup
    (Mercurial)](#MigrationMercurial)
6.  [Troubleshooting](#Troubleshooting)
    1.  [My trac-post-commit-hook doesn\'t work
        anymore](#trac-post-commit-hook)

\</div\>

\<h2 id=\"QuickStart\"\>Quick start\</h2\>

-   Manage repositories in the \"Repository\" admin panel, with
    \<tt\>trac-admin\</tt\> or in the \<tt\>\[repositories\]\</tt\>
    section of
    [trac.ini](http://trac.sasview.org/wiki/TracIni#repositories-section)
    .
-   Set up a call to \<tt\>trac-admin \$ENV changeset added \$REPO
    \$REV\</tt\> in the post-commit hook of each repository.
    Additionally, add a call to \<tt\>trac-admin \$ENV changeset
    modified \$REPO \$REV\</tt\> in the post-revprop-change hook of
    repositories allowing revision property changes.
-   Set the \<tt\>\[trac\] repository\_sync\_per\_request\</tt\> option
    to an empty value to disable per-request syncing.
-   Make sure the user under which your Subversion hooks are run has
    write access to the Trac environment, or use a tool like
    \<tt\>sudo\</tt\> to temporarily elevate privileges.

\<h2 id=\"Repositories\"\>Specifying repositories\</h2\>

Starting with 0.12, Trac can handle more than one repository per
environment. The pre-0.12 way of specifying the repository with the
\<tt\>repository\_dir\</tt\> and \<tt\>repository\_type\</tt\> options
in the \<tt\>\[trac\]\</tt\> section of [trac.ini](TracIni) is still
supported, but two new mechanisms allow including additional
repositories into an environment.

It is also possible to define aliases of repositories, that act as
\"pointers\" to real repositories. This can be useful when renaming a
repository, to avoid breaking all the links to the old name.

A number of attributes can be associated with each repository, which
define the repository\'s location, type, name and how it is displayed in
the source browser. The following attributes are supported:

\<tbody\>

**Attribute**

**Description**

\<tt\>alias\</tt\>

A repository having an \<tt\>alias\</tt\> attribute is an alias to a
real repository. All [TracLinks](TracLinks) referencing the alias
resolve to the aliased repository. Note that multiple indirection is not
supported, so an alias must always point to a real repository. The
\<tt\>alias\</tt\> and \<tt\>dir\</tt\> attributes are mutually
exclusive.

\<tt\>description\</tt\>

The text specified in the \<tt\>description\</tt\> attribute is
displayed below the top-level entry for the repository in the source
browser. It supports [WikiFormatting](WikiFormatting) .

\<tt\>dir\</tt\>

The \<tt\>dir\</tt\> attribute specifies the location of the repository
in the filesystem. It corresponds to the value previously specified in
the option \<tt\>\[trac\] repository\_dir\</tt\>. The \<tt\>alias\</tt\>
and \<tt\>dir\</tt\> attributes are mutually exclusive.

\<tt\>hidden\</tt\>

When set to \<tt\>true\</tt\>, the repository is hidden from the
repository index page in the source browser. Browsing the repository is
still possible, and links referencing the repository remain valid.

\<tt\>type\</tt\>

The \<tt\>type\</tt\> attribute sets the type of version control system
used by the repository. Trac supports Subversion and Git out-of-the-box,
and plugins add support for many other systems. If \<tt\>type\</tt\> is
not specified, it defaults to the value of the \<tt\>\[trac\]
repository\_type\</tt\> option.

\<tt\>url\</tt\>

The \<tt\>url\</tt\> attribute specifies the root URL to be used for
checking out from the repository. When specified, a \"Repository URL\"
link is added to the context navigation links in the source browser,
that can be copied into the tool used for creating the working copy.

\</tbody\>

A repository \<tt\>name\</tt\> and one of \<tt\>alias\</tt\> or
\<tt\>dir\</tt\> attributes are mandatory. All others are optional.

After adding a repository, the cache for that repository must be
re-synchronized once with the \<tt\>trac-admin \$ENV repository
resync\</tt\> command.

\<dl class=\"wiki\"\>\<dt\>\<tt\>repository resync
\<repos\>\</tt\>\</dt\>\<dd\> Re-synchronize Trac with a repository.
\</dd\>\</dl\> \<h3 id=\"ReposTracIni\"\>In \<tt\>trac.ini\</tt\>\</h3\>

Repositories and repository attributes can be specified in the
\<tt\>\[repositories\]\</tt\> section of
[trac.ini](http://trac.sasview.org/wiki/TracIni#repositories-section) .
Every attribute consists of a key structured as
\<tt\>{name}.{attribute}\</tt\> and the corresponding value separated
with an equal sign (\<tt\>=\</tt\>). The name of the default repository
is empty.

The main advantage of specifying repositories in \<tt\>trac.ini\</tt\>
is that they can be inherited from a global configuration (see the
[global configuration](TracIni#GlobalConfiguration) section of
[TracIni](TracIni) ). One drawback is that, due to limitations in the
\<tt\>ConfigParser\</tt\> class used to parse \<tt\>trac.ini\</tt\>, the
repository name is always all-lowercase.

The following example defines two Subversion repositories named
\<tt\>project\</tt\> and \<tt\>lib\</tt\>, and an alias to
\<tt\>project\</tt\> as the default repository. This is a typical use
case where a Trac environment previously had a single repository (the
\<tt\>project\</tt\> repository), and was converted to multiple
repositories. The alias ensures that links predating the change continue
to resolve to the \<tt\>project\</tt\> repository.

\<div class=\"code\"\>

    <span class="k">[repositories]</span>
    <span class="na">project.dir</span> <span class="o">=</span> <span class="s">/var/repos/project</span>
    <span class="na">project.description</span> <span class="o">=</span> <span class="s">This is the ''main'' project repository.</span>
    <span class="na">project.type</span> <span class="o">=</span> <span class="s">svn</span>
    <span class="na">project.url</span> <span class="o">=</span> <span class="s">http://example.com/svn/project</span>
    <span class="na">project.hidden</span> <span class="o">=</span> <span class="s">true</span>

    <span class="na">lib.dir</span> <span class="o">=</span> <span class="s">/var/repos/lib</span>
    <span class="na">lib.description</span> <span class="o">=</span> <span class="s">This is the secondary library code.</span>
    <span class="na">lib.type</span> <span class="o">=</span> <span class="s">svn</span>
    <span class="na">lib.url</span> <span class="o">=</span> <span class="s">http://example.com/svn/lib</span>

    <span class="na">.alias</span> <span class="o">=</span> <span class="s">project</span>

\</div\>

Note that \<tt\>name.alias = target\</tt\> makes \<tt\>name\</tt\> an
alias for the \<tt\>target\</tt\> repo, not the other way around.

\<h3 id=\"ReposDatabase\"\>In the database\</h3\>

Repositories can also be specified in the database, using either the
\"Repositories\" admin panel under \"Version Control\", or the
\<tt\>trac-admin \$ENV repository\</tt\> commands.

The admin panel shows the list of all repositories defined in the Trac
environment. It allows adding repositories and aliases, editing
repository attributes and removing repositories. Note that repositories
defined in \<tt\>trac.ini\</tt\> are displayed but cannot be edited.

The following [trac-admin](TracAdmin) commands can be used to perform
repository operations from the command line.

\<dl class=\"wiki\"\>\<dt\>\<tt\>repository add \<repos\> \<dir\>
\[type\]\</tt\>\</dt\>\<dd\> Add a repository \<tt\>\<repos\>\</tt\>
located at \<tt\>\<dir\>\</tt\>, and optionally specify its type.
\</dd\>\</dl\> \<dl class=\"wiki\"\>\<dt\>\<tt\>repository alias
\<name\> \<target\>\</tt\>\</dt\>\<dd\> Create an alias
\<tt\>\<name\>\</tt\> for the repository \<tt\>\<target\>\</tt\>.
\</dd\>\</dl\> \<dl class=\"wiki\"\>\<dt\>\<tt\>repository remove
\<repos\>\</tt\>\</dt\>\<dd\> Remove the repository
\<tt\>\<repos\>\</tt\>. \</dd\>\</dl\> \<dl
class=\"wiki\"\>\<dt\>\<tt\>repository set \<repos\> \<key\>
\<value\>\</tt\>\</dt\>\<dd\> Set the attribute \<tt\>\<key\>\</tt\> to
\<tt\>\<value\>\</tt\> for the repository \<tt\>\<repos\>\</tt\>.
\</dd\>\</dl\>

Note that the default repository has an empty name, so it will likely
need to be quoted when running \<tt\>trac-admin\</tt\> from a shell.
Alternatively, the name \"\<tt\>(default)\</tt\>\" can be used instead,
for example when running \<tt\>trac-admin\</tt\> in interactive mode.

\<h2 id=\"Synchronization\"\>Repository synchronization\</h2\>

Prior to 0.12, Trac synchronized its cache with the repository on every
HTTP request. This approach is not very efficient and not practical
anymore with multiple repositories. For this reason, explicit
synchronization through post-commit hooks was added.

There is also new functionality in the form of a repository listener
extension point *(IRepositoryChangeListener)* that is triggered by the
post-commit hook when a changeset is added or modified, and can be used
by plugins to perform actions on commit.

\<h3 id=\"MercurialRepositories\"\>Mercurial Repositories\</h3\>

Please note that at the time of writing, no initial resynchronization or
any hooks are necessary for Mercurial repositories - see [\<span
class=\"icon\"\>​\</span\>\#9485](http://trac.edgewall.org/intertrac/%239485 "#9485 in Trac project trac")
for more information.

\<h3 id=\"ExplicitSync\"\>Explicit synchronization\</h3\>

This is the preferred method of repository synchronization. It requires
setting the \<tt\>\[trac\] repository\_sync\_per\_request\</tt\> option
in [trac.ini](http://trac.sasview.org/wiki/TracIni#trac-section) to an
empty value, and adding a call to \<tt\>trac-admin\</tt\> in the
post-commit hook of each repository. Additionally, if a repository
allows changing revision metadata, a call to \<tt\>trac-admin\</tt\>
must be added to the post-revprop-change hook as well.

\<dl class=\"wiki\"\>\<dt\>\<tt\>changeset added \<repos\> \<rev\>
\[...\]\</tt\>\</dt\>\<dd\> Notify Trac that one or more changesets have
been added to a repository. \</dd\>\</dl\> \<dl
class=\"wiki\"\>\<dt\>\<tt\>changeset modified \<repos\> \<rev\>
\[...\]\</tt\>\</dt\>\<dd\> Notify Trac that metadata on one or more
changesets in a repository has been modified. \</dd\>\</dl\>

The \<tt\>\<repos\>\</tt\> argument can be either a repository name (use
\"\<tt\>(default)\</tt\>\" for the default repository) or the path to
the repository.

Note that you may have to set the environment variable
PYTHON\_EGG\_CACHE to the same value as was used for the web server
configuration before calling trac-admin, if you changed it from its
default location. See [Trac Plugins](TracPlugins) for more information.

The following examples are complete post-commit and post-revprop-change
scripts for Subversion. They should be edited for the specific
environment, marked executable (where applicable) and placed in the
\<tt\>hooks\</tt\> directory of each repository. On Unix
(\<tt\>post-commit\</tt\>):

\<div class=\"code\"\>

    <span class="c">#!/bin/sh
    </span><span class="nb">export </span><span class="nv">PYTHON_EGG_CACHE</span><span class="o">=</span><span class="s2">"/path/to/dir"</span>
    /usr/bin/trac-admin /path/to/env changeset added <span class="s2">"$1"</span> <span class="s2">"$2"</span>

\</div\>

Note: Ubuntu doesn\'t seem to like /usr/bin/trac-admin, so just use:

\<div class=\"code\"\>

    <span class="c">#!/bin/sh
    </span><span class="nb">export </span><span class="nv">PYTHON_EGG_CACHE</span><span class="o">=</span><span class="s2">"/path/to/dir"</span>
    trac-admin /path/to/env/ changeset added <span class="s2">"$1"</span> <span class="s2">"$2"</span>

\</div\>

On Windows (\<tt\>post-commit.cmd\</tt\>):

\<div class=\"code\"\>

    <span class="p">@</span>C:\Python<span class="m">26</span>\Scripts\trac-admin.exe C:\path\to\env change<span class="k">set</span> <span class="nv">added</span> <span class="s2">"%1"</span> <span class="s2">"%2"</span>

\</div\>

The post-revprop-change hook for Subversion is very similar. On Unix
(\<tt\>post-revprop-change\</tt\>):

\<div class=\"code\"\>

    <span class="c">#!/bin/sh
    </span><span class="nb">export </span><span class="nv">PYTHON_EGG_CACHE</span><span class="o">=</span><span class="s2">"/path/to/dir"</span>
    /usr/bin/trac-admin /path/to/env changeset modified <span class="s2">"$1"</span> <span class="s2">"$2"</span>

\</div\>

On Windows (\<tt\>post-revprop-change.cmd\</tt\>):

\<div class=\"code\"\>

    <span class="p">@</span>C:\Python<span class="m">26</span>\Scripts\trac-admin.exe C:\path\to\env change<span class="k">set</span> <span class="nv">modified</span> <span class="s2">"%1"</span> <span class="s2">"%2"</span>

\</div\>

The Unix variants above assume that the user running the Subversion
commit has write access to the Trac environment, which is the case in
the standard configuration where both the repository and Trac are served
by the web server. If you access the repository through another means,
for example \<tt\>svn+ssh://\</tt\>, you may have to run
\<tt\>trac-admin\</tt\> with different privileges, for example by using
\<tt\>sudo\</tt\>.

Note that calling \<tt\>trac-admin\</tt\> in your Subversion hooks can
slow down the commit and log editing operations on the client side. You
might want to use the [\<span
class=\"icon\"\>​\</span\>contrib/trac-svn-hook](http://trac.edgewall.org/intertrac/source%3Atrunk/contrib/trac-svn-hook "source:trunk/contrib/trac-svn-hook in Trac project trac")
script which starts \<tt\>trac-admin\</tt\> in an asynchronous way. The
script also comes with a number of safety checks and usage advices which
should make it easier to set up and test your hooks. There\'s no
equivalent \<tt\>trac-svn-hook.bat\</tt\> for Windows yet, but the
script can be run by Cygwin\'s bash.

See the [\<span class=\"icon\"\>​\</span\>section about
hooks](http://svnbook.red-bean.com/en/1.5/svn.reposadmin.create.html#svn.reposadmin.create.hooks)
in the Subversion book for more information. Other repository types will
require different hook setups.

Git hooks can be used in the same way for explicit syncing of git
repositories. Add the following to \<tt\>.git/hooks/post-commit\</tt\>:

\<div class=\"code\"\>

    <span class="nv">REV</span><span class="o">=</span><span class="k">$(</span>git rev-parse HEAD<span class="k">)</span>
    trac-admin /path/to/env changeset added <my-repository> <span class="nv">$REV</span>

\</div\>

For Mercurial, add the following entries to the \<tt\>.hgrc\</tt\> file
of each repository accessed by Trac (if [\<span
class=\"icon\"\>​\</span\>TracMercurial](http://trac.edgewall.org/intertrac/TracMercurial "TracMercurial in Trac project trac")
is installed in a Trac \<tt\>plugins\</tt\> directory, download [\<span
class=\"icon\"\>​\</span\>hooks.py](http://trac.edgewall.org/intertrac/source%3Amercurial-plugin/tracext/hg/hooks.py "source:mercurial-plugin/tracext/hg/hooks.py in Trac project trac")
and place it somewhere accessible):

\<div class=\"code\"\>

    <span class="k">[hooks]</span>
    <span class="c1">; If mercurial-plugin is installed globally</span>
    <span class="na">commit</span> <span class="o">=</span> <span class="s">python:tracext.hg.hooks.add_changesets</span>
    <span class="na">changegroup</span> <span class="o">=</span> <span class="s">python:tracext.hg.hooks.add_changesets</span>

    <span class="c1">; If mercurial-plugin is installed in a Trac plugins directory</span>
    <span class="na">commit</span> <span class="o">=</span> <span class="s">python:/path/to/hooks.py:add_changesets</span>
    <span class="na">changegroup</span> <span class="o">=</span> <span class="s">python:/path/to/hooks.py:add_changesets</span>

    <span class="k">[trac]</span>
    <span class="na">env</span> <span class="o">=</span> <span class="s">/path/to/env</span>
    <span class="na">trac-admin</span> <span class="o">=</span> <span class="s">/path/to/trac-admin</span>

\</div\>\<h3 id=\"PerRequestSync\"\>Per-request synchronization\</h3\>

If the post-commit hooks are not available, the environment can be set
up for per-request synchronization. In that case, the \<tt\>\[trac\]
repository\_sync\_per\_request\</tt\> option in
[trac.ini](http://trac.sasview.org/wiki/TracIni#trac-section) must be
set to a comma-separated list of repository names to be synchronized.

Note that in this case, the changeset listener extension point is not
called, and therefore plugins using it will not work correctly.

\<h2 id=\"Migration\"\>Migration from a single-repository setup
(Subversion)\</h2\>

The following procedure illustrates a typical migration from a
Subversion single-repository setup to multiple repositories.

1.  Remove the default repository specification from the \<tt\>\[trac\]
    repository\_dir\</tt\> option.
2.  Add the main repository as a named repository.
3.  Re-synchronize the main repository.
4.  Set up post-commit and post-revprop-change hooks on the \"main\"
    repository, and set \<tt\>\[trac\]
    repository\_sync\_per\_request\</tt\> to an empty value.
5.  Add an alias to the main repository as the default repository (by
    leaving out the the \<tt\>name\</tt\>, e.g. \<tt\>.alias =
    main\</tt\>). This ensures that all links predating the migration
    still resolve to the main repository.
6.  Repeat steps 2, 3 and 4 to add other \"named\" repositories as
    needed.

\<h2 id=\"MigrationMercurial\"\>Migration from a single-repository setup
(Mercurial)\</h2\>

The following procedure illustrates a typical migration from a Mercurial
single-repository setup to multiple repositories. Please note that at
the time of writing, no initial resynchronization or any hooks are
necessary for Mercurial repositories - see [\<span
class=\"icon\"\>​\</span\>\#9485](http://trac.edgewall.org/intertrac/ticket%3A9485 "ticket:9485 in Trac project trac")
for more information.

1.  Upgrade to the latest version of the [TracMercurial?](TracMercurial)
    plugin.
2.  Remove the default repository specification from the \<tt\>\[trac\]
    repository\_dir\</tt\> option.
3.  Add the main repository as a named repository.
4.  Add an alias to the main repository as the default repository (by
    leaving out the the \<tt\>name\</tt\>, e.g. \<tt\>.alias =
    main\</tt\>). This ensures that all links predating the migration
    still resolve to the main repository.
5.  Repeat step 3 to add other \"named\" repositories as needed.

\<h2 id=\"Troubleshooting\"\>Troubleshooting\</h2\> \<h3
id=\"trac-post-commit-hook\"\>My trac-post-commit-hook doesn\'t work
anymore\</h3\>

You must now use the optional components from
\<tt\>tracopt.ticket.commit\_updater.\*\</tt\>, which you can activate
through the Plugins panel in the Administrative part of the web
interface, or by directly modifying the
[\[components\]](http://trac.sasview.org/wiki/TracIni#components-section)
section in the trac.ini. Be sure to use [explicit
synchronization](TracRepositoryAdmin#ExplicitSync) as explained above.

\</body\>\</html\>
