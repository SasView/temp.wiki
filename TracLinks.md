\<html\>\<body\>\<h1 id=\"TracLinks\"\>Trac Links\</h1\>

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

[TracLinks](TracLinks) are a fundamental feature of Trac, because they
allow easy hyperlinking between the various entities in the
system---such as tickets, reports, changesets, Wiki pages, milestones,
and source files---from anywhere [WikiFormatting](WikiFormatting) is
used.

[TracLinks](TracLinks) are generally of the form **type:id** (where *id*
represents the number, name or path of the item) though some frequently
used kinds of items also have short-hand notations.

\<h2 id=\"WheretouseTracLinks\"\>Where to use [TracLinks](TracLinks)
\</h2\>

You can use [TracLinks](TracLinks) in:

-   Source code (Subversion) commit messages
-   Wiki pages
-   Full descriptions for tickets, reports and milestones

and any other text fields explicitly marked as supporting
[WikiFormatting](WikiFormatting) .

\<h2 id=\"Overview\"\>Overview\</h2\>

\<tbody\>

Wiki Markup

Display

\<dl class=\"wiki\"\>\<dt\>Wiki pages\</dt\>\<dd\>\<tt\>CamelCase\</tt\>
or \<tt\>wiki:CamelCase\</tt\> \</dd\>\<dt\>Parent
page\</dt\>\<dd\>\<tt\>\[..\]\</tt\>
\</dd\>\<dt\>Tickets\</dt\>\<dd\>\<tt\>\#1\</tt\> or
\<tt\>ticket:1\</tt\> \</dd\>\<dt\>Ticket
comments\</dt\>\<dd\>\<tt\>comment:1:ticket:2\</tt\>
\</dd\>\<dt\>Reports\</dt\>\<dd\>\<tt\>{1}\</tt\> or
\<tt\>report:1\</tt\>
\</dd\>\<dt\>Milestones\</dt\>\<dd\>\<tt\>milestone:1.0\</tt\>
\</dd\>\<dt\>Attachment\</dt\>\<dd\>\<tt\>attachment:example.tgz\</tt\>
(for current page attachment),
\<tt\>attachment:attachment.1073.diff:ticket:944\</tt\> (absolute path)
\</dd\>\<dt\>Changesets\</dt\>\<dd\>\<tt\>r1\</tt\>, \<tt\>\[1\]\</tt\>,
\<tt\>changeset:1\</tt\> or (restricted) \<tt\>\[1/trunk\]\</tt\>,
\<tt\>changeset:1/trunk\</tt\> \</dd\>\<dt\>Revision
log\</dt\>\<dd\>\<tt\>r1:3\</tt\>, \<tt\>\[1:3\]\</tt\> or
\<tt\>log:\@1:3\</tt\>, \<tt\>log:trunk\@1:3\</tt\>,
\<tt\>\[2:5/trunk\]\</tt\>
\</dd\>\<dt\>Diffs\</dt\>\<dd\>\<tt\>diff:\@1:3\</tt\>,
\<tt\>diff:plugins/0.12/mercurial-plugin\@9128:9953\</tt\>,
\<tt\>diff:tags/trac-0.9.2/wiki-default//tags/trac-0.9.3/wiki-default\</tt\>
or \<tt\>diff:trunk/trac\@3538//sandbox/vc-refactoring\@3539\</tt\>
\</dd\>\<dt\>Files\</dt\>\<dd\>\<tt\>source:trunk/COPYING\</tt\>,
\<tt\>source:/trunk/COPYING\@200\</tt\> (at version 200),
\<tt\>source:/trunk/COPYING\@200\#L25\</tt\> (at version 200, line 25)
\</dd\>\</dl\>

\<dl class=\"wiki\"\>\<dt\>Wiki pages\</dt\>\<dd\>
[CamelCase](CamelCase) or [wiki:CamelCase](CamelCase)
\</dd\>\<dt\>Parent page\</dt\>\<dd\> [..](http://trac.sasview.org/wiki)
\</dd\>\<dt\>Tickets\</dt\>\<dd\>
[\#1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")
or
[ticket:1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")
\</dd\>\<dt\>Ticket comments\</dt\>\<dd\>
[comment:1:ticket:2](http://trac.sasview.org/ticket/2#comment:1 "Comment 1 for Ticket #2")
\</dd\>\<dt\>Reports\</dt\>\<dd\>
[{1}](http://trac.sasview.org/report/1) or
[report:1](http://trac.sasview.org/report/1)
\</dd\>\<dt\>Milestones\</dt\>\<dd\>
[milestone:1.0](http://trac.sasview.org/milestone/1.0)
\</dd\>\<dt\>Attachment\</dt\>\<dd\> attachment:example.tgz (for current
page attachment), attachment:attachment.1073.diff:ticket:944 (absolute
path) \</dd\>\<dt\>Changesets\</dt\>\<dd\> r1 , \[1\] , changeset:1 or
(restricted) \[1/trunk\] , changeset:1/trunk \</dd\>\<dt\>Revision
log\</dt\>\<dd\> [r1:3](http://trac.sasview.org/log/sasview/?revs=1-3) ,
[\[1:3\]](http://trac.sasview.org/log/sasview/?revs=1-3) or
[log:\@1:3](http://trac.sasview.org/log/sasview/?revs=1-3) ,
[log:trunk\@1:3](http://trac.sasview.org/log/sasview/trunk?revs=1-3) ,
[\[2:5/trunk\]](http://trac.sasview.org/log/sasview/trunk?revs=2-5)
\</dd\>\<dt\>Diffs\</dt\>\<dd\>
[diff:\@1:3](http://trac.sasview.org/changeset?new=3&old=1 "Diff [1:3] for /")
,
[diff:plugins/0.12/mercurial-plugin\@9128:9953](http://trac.sasview.org/changeset?new=9953&new_path=plugins%2F0.12%2Fmercurial-plugin&old=9128&old_path=plugins%2F0.12%2Fmercurial-plugin "Diff [9128:9953] for plugins/0.12/mercurial-plugin")
,
[diff:tags/trac-0.9.2/wiki-default//tags/trac-0.9.3/wiki-default](http://trac.sasview.org/changeset?new_path=tags%2Ftrac-0.9.3%2Fwiki-default&old_path=tags%2Ftrac-0.9.2%2Fwiki-default "Diff from tags/trac-0.9.2/wiki-default@latest to tags/trac-0.9.3/wiki-default@latest")
or
[diff:trunk/trac\@3538//sandbox/vc-refactoring\@3539](http://trac.sasview.org/changeset?new=3539&new_path=sandbox%2Fvc-refactoring&old=3538&old_path=trunk%2Ftrac "Diff from trunk/trac@3538 to sandbox/vc-refactoring@3539")
\</dd\>\<dt\>Files\</dt\>\<dd\> source:trunk/COPYING ,
source:/trunk/COPYING\@200 (at version 200),
source:/trunk/COPYING\@200\#L25 (at version 200, line 25) \</dd\>\</dl\>

\</tbody\>

**Note:** The [wiki:CamelCase](CamelCase) form is rarely used, but it
can be convenient to refer to pages whose names do not follow
[WikiPageNames](WikiPageNames) rules, i.e., single words, non-alphabetic
characters, etc. See [WikiPageNames](WikiPageNames) for more about
features specific to links to Wiki page names.

\<tbody\>

Trac links using the full (non-shorthand) notation can also be given a
custom link title like this:

    [ticket:1 This is a link to ticket number one] or
    [[ticket:1|This is another link to ticket number one]].

[This is a link to ticket number
one](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")
or [This is another link to ticket number
one](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")
.

If the title is omitted, only the id (the part after the colon) is
displayed:

    [ticket:1] or [[ticket:2]]

[1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")
or
[2](http://trac.sasview.org/ticket/2 "defect: Make egg distribution for SansView (closed: fixed)")

\<tt\>wiki\</tt\> is the default if the namespace part of a full link is
omitted:

    [SandBox the sandbox] or
    [[SandBox|the sandbox]]

[the sandbox](SandBox) or [the sandbox](SandBox)

The short form *realm:target* can also be wrapped within a \<...\> pair,
\<br /\> which allow for arbitrary characters (i.e. anything but \>)

    <wiki:Strange(page@!)>

\<
[wiki:Strange(page@!)?](http://trac.sasview.org/wiki/Strange(page?version=!))
\>

\</tbody\>

[TracLinks](TracLinks) are a very simple idea, but actually allow quite
a complex network of information. In practice, it\'s very intuitive and
simple to use, and we\'ve found the \"link trail\" extremely helpful to
better understand what\'s happening in a project or why a particular
change was made.

\<h2 id=\"AdvanceduseofTracLinks\"\>Advanced use of
[TracLinks](TracLinks) \</h2\> \<h3 id=\"Relativelinks\"\>Relative
links\</h3\>

To create a link to a [\<span
class=\"icon\"\>​\</span\>SubWiki](http://trac.edgewall.org/intertrac/SubWiki "SubWiki in Trac project trac")
-page just use a \'/\':

     WikiPage/SubWikiPage or ./SubWikiPage

To link from a [\<span
class=\"icon\"\>​\</span\>SubWiki](http://trac.edgewall.org/intertrac/SubWiki "SubWiki in Trac project trac")
page to a parent, simply use a \'..\':

      [..] or [[..]]

> [..](http://trac.sasview.org/wiki) or
> [..](http://trac.sasview.org/wiki)

To link from a [\<span
class=\"icon\"\>​\</span\>SubWiki](http://trac.edgewall.org/intertrac/SubWiki "SubWiki in Trac project trac")
page to a \<span class=\"wikianchor\" id=\"sibling\"\>sibling\</span\>
page, use a \'../\':

      [../Sibling see next sibling] or [[../Sibling|see next sibling]]

> [see next sibling?](Sibling) or [see next sibling?](Sibling)

But in practice you often won\'t need to add the \<tt\>../\</tt\> prefix
to link to a sibling page. For resolving the location of a wiki link,
it\'s the target page closest in the hierarchy to the page where the
link is written which will be selected. So for example, within a
sub-hierarchy, a sibling page will be targeted in preference to a
toplevel page. This makes it easy to copy or move pages to a
sub-hierarchy by [renaming](WikiNewPage#renaming) without having to
adapt the links.

In order to link explicitly to a \<span class=\"wikianchor\"
id=\"toplevel\"\>toplevel\</span\> Wiki page, use the
\<tt\>wiki:/\</tt\> prefix. Be careful **not** to use the \<tt\>/\</tt\>
prefix alone, as this corresponds to the
[\#Server-relativelinks](http://trac.sasview.org/wiki/TracLinks#Server-relativelinks)
syntax and with such a link you will lack the \<tt\>/wiki/\</tt\> part
in the resulting URL.

*(Changed in 0.11)* Note that in Trac 0.10, using e.g.
\<tt\>\[../newticket\]\</tt\> may have worked for linking to the
\<tt\>/newticket\</tt\> top-level URL, but since 0.11, such a link will
stay in the wiki namespace and therefore link to a sibling page. See
[\#Server-relativelinks](http://trac.sasview.org/wiki/TracLinks#Server-relativelinks)
for the new syntax.

\<h3 id=\"Linkanchors\"\>Link anchors\</h3\>

To create a link to a specific anchor in a page, use \'\#\':

     [#Linkanchors Link anchors] or [[#Linkanchors|Link anchors]]

> [Link anchors](TracLinks#Linkanchors) or [Link
> anchors](TracLinks#Linkanchors)

Hint: when you move your mouse over the title of a section, a \'¶\'
character will be displayed. This is a link to that specific section and
you can use this to copy the \<tt\>\#\...\</tt\> part inside a relative
link to an anchor.

To create a link to the first or last occurrence of a term on a page,
use a *pseudo anchor* starting with \'\#/\' or \'\#?\':

     [#/Milestone first occurrence of Milestone] or
     [#?Milestone last occurrence of Milestone]

> [first occurrence of
> Milestone](http://trac.sasview.org/wiki/TracLinks#/Milestone) or [last
> occurrence of
> Milestone](http://trac.sasview.org/wiki/TracLinks#?Milestone)

This will also highlight all other matches on the linked page. By
default only case sensitive matches are considered. To include case
insensitive matches append \'/i\':

     [#/Milestone/i first occurrence of Milestone or milestone] or
     [#?Milestone/i last occurrence of Milestone or milestone]

> [first occurrence of Milestone or
> milestone](http://trac.sasview.org/wiki/TracLinks#/Milestone/i) or
> [last occurrence of Milestone or
> milestone](http://trac.sasview.org/wiki/TracLinks#?Milestone/i)

*(since Trac 1.0)*

Such anchors can be very useful for linking to specific lines in a file
in the source browser:

     [trac:source:tags/trac-0.12/trac/wiki/api.py#L127 Line 127] or
     [trac:source:tags/trac-0.12/trac/ticket/roadmap.py#L47 Line 47]

> [\<span class=\"icon\"\>​\</span\>Line
> 127](http://trac.edgewall.org/intertrac/source%3Atags/trac-0.12/trac/wiki/api.py%23L127 "source:tags/trac-0.12/trac/wiki/api.py#L127 in Trac project trac")
> or [\<span class=\"icon\"\>​\</span\>Line
> 47](http://trac.edgewall.org/intertrac/source%3Atags/trac-0.12/trac/ticket/roadmap.py%23L47 "source:tags/trac-0.12/trac/ticket/roadmap.py#L47 in Trac project trac")

(Hint: The line numbers displayed in the source browser are links to
anchors on the respective lines.)

Since such links become outdated when the file changes, it can be useful
to link using a \'\#/\' pseudo anchor instead:

     [trac:source:trunk/trac/wiki/api.py#/IWikiSyntaxProvider IWikiSyntaxProvider] or
     [trac:source:trunk/trac/env.py#/ISystemInfoProvider ISystemInfoProvider]

> [\<span
> class=\"icon\"\>​\</span\>IWikiSyntaxProvider](http://trac.edgewall.org/intertrac/source%3Atrunk/trac/wiki/api.py%23/IWikiSyntaxProvider "source:trunk/trac/wiki/api.py#/IWikiSyntaxProvider in Trac project trac")
> or [\<span
> class=\"icon\"\>​\</span\>ISystemInfoProvider](http://trac.edgewall.org/intertrac/source%3Atrunk/trac/env.py%23/ISystemInfoProvider "source:trunk/trac/env.py#/ISystemInfoProvider in Trac project trac")

\<h3 id=\"InterWikilinks\"\> [InterWiki](InterWiki) links\</h3\>

Other prefixes can be defined freely and made to point to resources in
other Web applications. The definition of those prefixes as well as the
URLs of the corresponding Web applications is defined in a special Wiki
page, the [InterMapTxt](InterMapTxt) page. Note that while this could be
used to create links to other Trac environments, there\'s a more
specialized way to register other Trac environments which offers greater
flexibility.

\<h3 id=\"InterTraclinks\"\> [InterTrac](InterTrac) links\</h3\>

This can be seen as a kind of [InterWiki](InterWiki) link specialized
for targeting other Trac projects.

Any type of Trac link can be written in one Trac environment and
actually refer to resources in another Trac environment. All that is
required is to prefix the Trac link with the name of the other Trac
environment followed by a colon. The other Trac environment must be
registered on the [InterTrac](InterTrac) page.

A distinctive advantage of [InterTrac](InterTrac) links over
[InterWiki](InterWiki) links is that the shorthand form of Trac links
(e.g. \<tt\>{}\</tt\>, \<tt\>r\</tt\>, \<tt\>\#\</tt\>) can also be
used. For example if T was set as an alias for Trac, links to Trac
tickets can be written \#T234, links to Trac changesets can be written
[\<span class=\"icon\"\>​\</span\>\[trac
1508\]](http://trac.edgewall.org/intertrac/changeset%3A1508 "changeset:1508 in Trac project trac")
. See [InterTrac](InterTrac) for the complete details.

\<h3 id=\"Server-relativelinks\"\>Server-relative links\</h3\>

It is often useful to be able to link to objects in your project that
have no built-in Trac linking mechanism, such as static resources,
\<tt\>newticket\</tt\>, a shared \<tt\>/register\</tt\> page on the
server, etc.

To link to resources inside the project, use either an absolute path
from the project root, or a relative link from the URL of the current
page ( *Changed in 0.11* ):

    [/newticket Create a new ticket] or [[//newticket|Create a new ticket]]
    [/ home] or [[/|home]]

Display: [Create a new ticket](http://trac.sasview.org/newticket) or
[Create a new ticket](/newticket) [home](http://trac.sasview.org/) or
[home](http://trac.sasview.org/)

To link to another location on the server (possibly outside the project
but on the same host), use the \<tt\>//\</tt\> prefix ( *Changed in
0.11* ):

    [//register Register Here] or [[//register|Register Here]]

Display: [Register Here](/register) or [Register Here](/register)

\<h3 id=\"QuotingspaceinTracLinks\"\>Quoting space in
[TracLinks](TracLinks) \</h3\>

Immediately after a [TracLinks](TracLinks) prefix, targets containing
space characters should be enclosed in a pair of quotes or double
quotes. Examples:

-   wiki:\"The whitespace convention\"
-   attachment:\'the file.txt\' or
-   attachment:\"the file.txt\"
-   attachment:\"the file.txt:ticket:123\"

Note that by using [\<span
class=\"icon\"\>​\</span\>WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac")
style links, it\'s quite natural to write links containing spaces:

-   \[\[The whitespace convention\]\]
-   \[\[attachment:the file.txt\]\]

\<h3 id=\"EscapingLinks\"\>Escaping Links\</h3\>

To prevent parsing of a TracLink, you can escape it by preceding it with
a \'!\' (exclamation mark).

     !NoLinkHere.
     ![42] is not a link either.

Display:

> NoLinkHere. \[42\] is not a link either.

\<h3 id=\"ParameterizedTraclinks\"\>Parameterized Trac links\</h3\>

Many Trac resources have more than one way to be rendered, depending on
some extra parameters. For example, a Wiki page can accept a
\<tt\>version\</tt\> or a \<tt\>format\</tt\> parameter, a report can
make use of dynamic variables, etc.

Trac links can support an arbitrary set of parameters, written in the
same way as they would be for the corresponding URL. Some examples:

-   \<tt\>wiki:WikiStart?format=txt\</tt\>
-   \<tt\>ticket:1?version=1\</tt\>
-   \<tt\>\[/newticket?component=module1 create a ticket for
    module1\]\</tt\>
-   \<tt\>\[/newticket?summary=Add+short+description+here create a
    ticket with URL with spaces\]\</tt\>

\<h2 id=\"TracLinksReference\"\> [TracLinks](TracLinks) Reference\</h2\>

The following sections describe the individual link types in detail, as
well as notes on advanced usage of links.

\<h3 id=\"attachment:links\"\>attachment: links\</h3\>

The link syntax for attachments is as follows:

-   attachment:the\_file.txt creates a link to the attachment
    the\_file.txt of the current object
-   attachment:the\_file.txt:wiki:MyPage creates a link to the
    attachment the\_file.txt of the MyPage wiki page
-   attachment:the\_file.txt:ticket:753 creates a link to the attachment
    the\_file.txt of the ticket 753

Note that the older way, putting the filename at the end, is still
supported: attachment:ticket:753:the\_file.txt.

If you\'d like to create a direct link to the content of the attached
file instead of a link to the attachment page, simply use
\<tt\>raw-attachment:\</tt\> instead of \<tt\>attachment:\</tt\>.

This can be useful for pointing directly to an HTML document, for
example. Note that for this use case, you\'d have to allow the web
browser to render the content by setting \<tt\>\[attachment\]
render\_unsafe\_content = yes\</tt\> (see
[TracIni\#attachment-section](http://trac.sasview.org/wiki/TracIni#attachment-section)
). Caveat: only do that in environments for which you\'re 100% confident
you can trust the people who are able to attach files, as otherwise this
would open up your site to [\<span class=\"icon\"\>​\</span\>cross-site
scripting](http://en.wikipedia.org/wiki/Cross-site_scripting "Cross-site_scripting in WikiPedia")
attacks.

See also
[\#export:links](http://trac.sasview.org/wiki/TracLinks#export:links) .

\<h3 id=\"comment:links\"\>comment: links\</h3\>

When you\'re inside a given ticket, you can simply write e.g. comment:3
to link to the third change comment. It is possible to link to a comment
of a specific ticket from anywhere using one of the following syntax:

-   \<tt\>comment:3:ticket:123\</tt\>
-   \<tt\>ticket:123\#comment:3\</tt\> (note that you can\'t write
    \<tt\>\#123\#!comment:3\</tt\>!)

It is also possible to link to the ticket\'s description using one of
the following syntax:

-   \<tt\>comment:description\</tt\> (within the ticket)
-   \<tt\>comment:description:ticket:123\</tt\>
-   \<tt\>ticket:123\#comment:description\</tt\>

\<h3 id=\"htdocs:links\"\>htdocs: links\</h3\>

Use \<tt\>htdocs:path/to/file\</tt\> to reference files in the
\<tt\>htdocs\</tt\> directory of the Trac environment, the [web resource
directory](TracEnvironment#DirectoryStructure) .

\<h3 id=\"query:links\"\>query: links\</h3\>

See [TracQuery\#UsingTracLinks](TracQuery#UsingTracLinks) and
[\#ticket:links](http://trac.sasview.org/wiki/TracLinks#ticket:links) .

\<h3 id=\"search:links\"\>search: links\</h3\>

See [TracSearch\#SearchLinks](TracSearch#SearchLinks)

\<h3 id=\"ticket:links\"\>ticket: links\</h3\>

> *alias:* \<tt\>bug:\</tt\>

Besides the obvious \<tt\>ticket:id\</tt\> form, it is also possible to
specify a list of tickets or even a range of tickets instead of the
\<tt\>id\</tt\>. This generates a link to a custom query view containing
this fixed set of tickets.

Example:

-   \<tt\>ticket:5000-6000\</tt\>
-   \<tt\>ticket:1,150\</tt\>

*(since Trac 0.11)*

\<h3 id=\"timeline:links\"\>timeline: links\</h3\>

Links to the timeline can be created by specifying a date in the [\<span
class=\"icon\"\>​\</span\>ISO:8601](http://en.wikipedia.org/wiki/ISO_8601 "ISO Standard 8601 in Wikipedia")
format. The date can be optionally followed by a time specification. The
time is interpreted as being UTC time, but alternatively you can specify
your local time, followed by your timezone if you don\'t want to compute
the UTC time.

Examples:

-   \<tt\>timeline:2008-01-29\</tt\>
-   \<tt\>timeline:2008-01-29T15:48\</tt\>
-   \<tt\>timeline:2008-01-29T15:48Z\</tt\>
-   \<tt\>timeline:2008-01-29T16:48+01\</tt\>

*(since Trac 0.11)*

\<h3 id=\"wiki:links\"\>wiki: links\</h3\>

See [WikiPageNames](WikiPageNames) and [quoting space in
TracLinks](TracLinks#QuotingspaceinTracLinks) above. It is possible to
create a link to a specific page revision using the syntax
[WikiStart\@1](http://trac.sasview.org/wiki/WikiStart?version=1) .

\<h3 id=\"VersionControlrelatedlinks\"\>Version Control related
links\</h3\>

It should be noted that multiple repository support works by creating a
kind of virtual namespace for versioned files in which the toplevel
folders correspond to the repository names. Therefore, in presence of
multiple repositories, a */path* specification in the syntax of links
detailed below should start with the name of the repository. If omitted,
the default repository is used. In case a toplevel folder of the default
repository has the same name as a repository, the latter \"wins\". One
can always access such folder by fully qualifying it (the default
repository can be an alias of a named repository, or conversely, it is
always possible to create an alias for the default repository, ask your
Trac administrator).

For example, \<tt\>source:/trunk/COPYING\</tt\> targets the path
\<tt\>/trunk/COPYING\</tt\> in the default repository, whereas
\<tt\>source:/projectA/trunk/COPYING\</tt\> targets the path
\<tt\>/trunk/COPYING\</tt\> in the repository named
\<tt\>projectA\</tt\>. This can be the same file if
\<tt\>\'projectA\'\</tt\> is an alias to the default repository or if
\<tt\>\'\'\</tt\> (the default repository) is an alias to
\<tt\>\'projectA\'\</tt\>.

\<h4 id=\"source:links\"\>source: links\</h4\>

> *aliases:* \<tt\>browser:\</tt\>, \<tt\>repos:\</tt\>

The default behavior for a source:/some/path link is to open the browser
in that directory directory if the path points to a directory or to show
the latest content of the file.

It\'s also possible to link directly to a specific revision of a file
like this:

-   \<tt\>source:/some/file\@123\</tt\> - link to the file\'s revision
    123
-   \<tt\>source:/some/file\@head\</tt\> - link explicitly to the latest
    revision of the file

If the revision is specified, one can even link to a specific line
number:

-   \<tt\>source:/some/file\@123\#L10\</tt\>
-   \<tt\>source:/tag/0.10\@head\#L10\</tt\>

Finally, one can also highlight an arbitrary set of lines:

-   \<tt\>source:/some/file\@123:10-20,100,103\#L99\</tt\> - highlight
    lines 10 to 20, and lines 100 and 103. *(since 0.11)*

Note that in presence of multiple repositories, the name of the
repository is simply integrated in the path you specify for
\<tt\>source:\</tt\> (e.g. \<tt\>source:reponame/trunk/README\</tt\>).
*(since 0.12)*

\<h4 id=\"export:links\"\>export: links\</h4\>

To force the download of a file in the repository, as opposed to
displaying it in the browser, use the \<tt\>export\</tt\> link. Several
forms are available:

-   \<tt\>export:/some/file\</tt\> - get the HEAD revision of the
    specified file
-   \<tt\>export:123:/some/file\</tt\> - get revision 123 of the
    specified file
-   \<tt\>export:/some/file\@123\</tt\> - get revision 123 of the
    specified file

This can be very useful for displaying XML or HTML documentation with
correct stylesheets and images, in case that has been checked in into
the repository. Note that for this use case, you\'d have to allow the
web browser to render the content by setting \<tt\>\[browser\]
render\_unsafe\_content = yes\</tt\> (see
[TracIni\#browser-section](http://trac.sasview.org/wiki/TracIni#browser-section)
), otherwise Trac will force the files to be downloaded as attachments
for security concerns.

If the path is to a directory in the repository instead of a specific
file, the source browser will be used to display the directory
(identical to the result of \<tt\>source:/some/dir\</tt\>).

\<h4 id=\"log:links\"\>log: links\</h4\>

The \<tt\>log:\</tt\> links are used to display revision ranges. In its
simplest form, it can link to the latest revisions of the specified
path, but it can also support displaying an arbitrary set of revisions.

-   \<tt\>log:/\</tt\> - the latest revisions starting at the root of
    the repository
-   \<tt\>log:/trunk/tools\</tt\> - the latest revisions in
    \<tt\>trunk/tools\</tt\>
-   \<tt\>log:/trunk/tools\@10000\</tt\> - the revisions in
    \<tt\>trunk/tools\</tt\> starting from revision 10000
-   \<tt\>log:\@20788,20791:20795\</tt\> - list revision 20788 and the
    revisions from 20791 to 20795
-   \<tt\>log:/trunk/tools\@20788,20791:20795\</tt\> - list revision
    20788 and the revisions from 20791 to 20795 which affect the given
    path

There are short forms for revision ranges as well:

-   \<tt\>\[20788,20791:20795\]\</tt\>
-   \<tt\>\[20788,20791:20795/trunk/tools\]\</tt\>
-   \<tt\>r20791:20795\</tt\> (but not \<tt\>r20788,20791:20795\</tt\>
    nor \<tt\>r20791:20795/trunk\</tt\>)

Finally, note that in all of the above, a revision range can be written
either as \<tt\>x:y\</tt\> or \<tt\>x-y\</tt\>.

In the presence of multiple repositories, the name of the repository
should be specified as the first part of the path, e.g.
\<tt\>log:repos/branches\</tt\> or \<tt\>\[20-40/repos\]\</tt\>.

\<hr /\>

See also: [WikiFormatting](WikiFormatting) , [TracWiki](TracWiki) ,
[WikiPageNames](WikiPageNames) , [InterTrac](InterTrac) ,
[InterWiki](InterWiki)

\</body\>\</html\>
