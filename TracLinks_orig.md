Trac Links {#TracLinks}
==========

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
-   [Wiki
    Formatting](http://trac.sasview.org/wiki/WikiFormatting){.False}
-   [Timeline](http://trac.sasview.org/wiki/TracTimeline){.False}
-   [Repository
    Browser](http://trac.sasview.org/wiki/TracBrowser){.False}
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

[TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} are a
fundamental feature of Trac, because they allow easy hyperlinking
between the various entities in the system---such as tickets, reports,
changesets, Wiki pages, milestones, and source files---from anywhere
[WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki} is
used.

[TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} are generally
of the form **type:id** (where *id* represents the number, name or path
of the item) though some frequently used kinds of items also have
short-hand notations.

Where to use [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} {#WheretouseTracLinks}
-----------------------------------------------------------------------

You can use [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki}
in:

-   Source code (Subversion) commit messages
-   Wiki pages
-   Full descriptions for tickets, reports and milestones

and any other text fields explicitly marked as supporting
[WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki}.

Overview {#Overview}
--------

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| Wiki pages                        | Wiki pages                        |
| :   `CamelCase` or                | :   [CamelCase](http://trac.sasvi |
|     `wiki:CamelCase`              | ew.org/wiki/CamelCase){.wiki}     |
|                                   |     or                            |
| Parent page                       |     [wiki:CamelCase](http://trac. |
| :   `[..]`                        | sasview.org/wiki/CamelCase){.wiki |
|                                   | }                                 |
| Tickets                           |                                   |
| :   `#1` or `ticket:1`            | Parent page                       |
|                                   | :   [..](http://trac.sasview.org/ |
| Ticket comments                   | wiki)                             |
| :   `comment:1:ticket:2`          |                                   |
|                                   | Tickets                           |
| Reports                           | :   [\#1](http://trac.sasview.org |
| :   `{1}` or `report:1`           | /ticket/1 "defect: fittingview: p |
|                                   | df should be disabled on linux (c |
| Milestones                        | losed: fixed)"){.closed           |
| :   `milestone:1.0`               |     .ticket} or                   |
|                                   |     [ticket:1](http://trac.sasvie |
| Attachment                        | w.org/ticket/1 "defect: fittingvi |
| :   `attachment:example.tgz` (for | ew: pdf should be disabled on lin |
|     current page attachment),     | ux (closed: fixed)"){.closed      |
|     `attachment:attachment.1073.d |     .ticket}                      |
| iff:ticket:944`                   |                                   |
|     (absolute path)               | Ticket comments                   |
|                                   | :   [comment:1:ticket:2](http://t |
| Changesets                        | rac.sasview.org/ticket/2#comment: |
| :   `r1`, `[1]`, `changeset:1` or | 1 "Comment 1 for Ticket #2"){.clo |
|     (restricted) `[1/trunk]`,     | sed}                              |
|     `changeset:1/trunk`           |                                   |
|                                   | Reports                           |
| Revision log                      | :   [{1}](http://trac.sasview.org |
| :   `r1:3`, `[1:3]` or            | /report/1){.report}               |
|     `log:@1:3`, `log:trunk@1:3`,  |     or                            |
|     `[2:5/trunk]`                 |     [report:1](http://trac.sasvie |
|                                   | w.org/report/1){.report}          |
| Diffs                             |                                   |
| :   `diff:@1:3`,                  | Milestones                        |
|     `diff:plugins/0.12/mercurial- | :   [milestone:1.0](http://trac.s |
| plugin@9128:9953`,                | asview.org/milestone/1.0){.missin |
|     `diff:tags/trac-0.9.2/wiki-de | g                                 |
| fault//tags/trac-0.9.3/wiki-defau |     .milestone}                   |
| lt`                               |                                   |
|     or                            | Attachment                        |
|     `diff:trunk/trac@3538//sandbo | :   [attachment:example.tgz]{.mis |
| x/vc-refactoring@3539`            | sing                              |
|                                   |     .attachment} (for current     |
| Files                             |     page attachment),             |
| :   `source:trunk/COPYING`,       |     [attachment:attachment.1073.d |
|     `source:/trunk/COPYING@200`   | iff:ticket:944]{.missing          |
|     (at version 200),             |     .attachment} (absolute path)  |
|     `source:/trunk/COPYING@200#L2 |                                   |
| 5`                                | Changesets                        |
|     (at version 200, line 25)     | :   [r1]{.missing .changeset},    |
|                                   |     [\[1\]]{.missing .changeset}, |
|                                   |     [changeset:1]{.missing        |
|                                   |     .changeset} or (restricted)   |
|                                   |     [\[1/trunk\]]{.missing        |
|                                   |     .changeset},                  |
|                                   |     [changeset:1/trunk]{.missing  |
|                                   |     .changeset}                   |
|                                   |                                   |
|                                   | Revision log                      |
|                                   | :   [r1:3](http://trac.sasview.or |
|                                   | g/log/sasview/?revs=1-3){.source} |
|                                   | ,                                 |
|                                   |     [\[1:3\]](http://trac.sasview |
|                                   | .org/log/sasview/?revs=1-3){.sour |
|                                   | ce}                               |
|                                   |     or                            |
|                                   |     [log:\@1:3](http://trac.sasvi |
|                                   | ew.org/log/sasview/?revs=1-3){.so |
|                                   | urce},                            |
|                                   |     [log:trunk\@1:3](http://trac. |
|                                   | sasview.org/log/sasview/trunk?rev |
|                                   | s=1-3){.source},                  |
|                                   |     [\[2:5/trunk\]](http://trac.s |
|                                   | asview.org/log/sasview/trunk?revs |
|                                   | =2-5){.source}                    |
|                                   |                                   |
|                                   | Diffs                             |
|                                   | :   [diff:\@1:3](http://trac.sasv |
|                                   | iew.org/changeset?new=3&old=1 "Di |
|                                   | ff [1:3] for /"){.changeset},     |
|                                   |     [diff:plugins/0.12/mercurial- |
|                                   | plugin\@9128:9953](http://trac.sa |
|                                   | sview.org/changeset?new=9953&new_ |
|                                   | path=plugins%2F0.12%2Fmercurial-p |
|                                   | lugin&old=9128&old_path=plugins%2 |
|                                   | F0.12%2Fmercurial-plugin "Diff [9 |
|                                   | 128:9953] for plugins/0.12/mercur |
|                                   | ial-plugin"){.changeset},         |
|                                   |     [diff:tags/trac-0.9.2/wiki-de |
|                                   | fault//tags/trac-0.9.3/wiki-defau |
|                                   | lt](http://trac.sasview.org/chang |
|                                   | eset?new_path=tags%2Ftrac-0.9.3%2 |
|                                   | Fwiki-default&old_path=tags%2Ftra |
|                                   | c-0.9.2%2Fwiki-default "Diff from |
|                                   |  tags/trac-0.9.2/wiki-default@lat |
|                                   | est to tags/trac-0.9.3/wiki-defau |
|                                   | lt@latest"){.changeset}           |
|                                   |     or                            |
|                                   |     [diff:trunk/trac\@3538//sandb |
|                                   | ox/vc-refactoring\@3539](http://t |
|                                   | rac.sasview.org/changeset?new=353 |
|                                   | 9&new_path=sandbox%2Fvc-refactori |
|                                   | ng&old=3538&old_path=trunk%2Ftrac |
|                                   |  "Diff from trunk/trac@3538 to sa |
|                                   | ndbox/vc-refactoring@3539"){.chan |
|                                   | geset}                            |
|                                   |                                   |
|                                   | Files                             |
|                                   | :   [source:trunk/COPYING]{.missi |
|                                   | ng                                |
|                                   |     .source},                     |
|                                   |     [source:/trunk/COPYING\@200]{ |
|                                   | .missing                          |
|                                   |     .source} (at version 200),    |
|                                   |     [source:/trunk/COPYING\@200\# |
|                                   | L25]{.missing                     |
|                                   |     .source} (at version 200,     |
|                                   |     line 25)                      |
+-----------------------------------+-----------------------------------+

**Note:** The
[wiki:CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki} form is
rarely used, but it can be convenient to refer to pages whose names do
not follow
[WikiPageNames](http://trac.sasview.org/wiki/WikiPageNames){.wiki}
rules, i.e., single words, non-alphabetic characters, etc. See
[WikiPageNames](http://trac.sasview.org/wiki/WikiPageNames){.wiki} for
more about features specific to links to Wiki page names.

Trac links using the full (non-shorthand) notation can also be given a
custom link title like this:

``` {.wiki}
[ticket:1 This is a link to ticket number one] or
[[ticket:1|This is another link to ticket number one]].
```

[This is a link to ticket number
one](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)"){.closed
.ticket} or [This is another link to ticket number
one](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)"){.closed
.ticket}.

If the title is omitted, only the id (the part after the colon) is
displayed:

``` {.wiki}
[ticket:1] or [[ticket:2]]
```

[1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)"){.closed
.ticket} or
[2](http://trac.sasview.org/ticket/2 "defect: Make egg distribution for SansView (closed: fixed)"){.closed
.ticket}

`wiki` is the default if the namespace part of a full link is omitted:

``` {.wiki}
[SandBox the sandbox] or
[[SandBox|the sandbox]]
```

[the sandbox](http://trac.sasview.org/wiki/SandBox){.wiki} or [the
sandbox](http://trac.sasview.org/wiki/SandBox){.wiki}

The short form *realm:target* can also be wrapped within a \<...\>
pair,\
which allow for arbitrary characters (i.e. anything but \>)

``` {.wiki}
<wiki:Strange(page@!)>
```

\<[wiki:Strange(page@!)?](http://trac.sasview.org/wiki/Strange(page?version=!)){.missing
.wiki}\>

[TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} are a very
simple idea, but actually allow quite a complex network of information.
In practice, it\'s very intuitive and simple to use, and we\'ve found
the \"link trail\" extremely helpful to better understand what\'s
happening in a project or why a particular change was made.

Advanced use of [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} {#AdvanceduseofTracLinks}
--------------------------------------------------------------------------

### Relative links {#Relativelinks}

To create a link to a
[[​]{.icon}SubWiki](http://trac.edgewall.org/intertrac/SubWiki "SubWiki in Trac project trac"){.ext-link}-page
just use a \'/\':

``` {.wiki}
 WikiPage/SubWikiPage or ./SubWikiPage
```

To link from a
[[​]{.icon}SubWiki](http://trac.edgewall.org/intertrac/SubWiki "SubWiki in Trac project trac"){.ext-link}
page to a parent, simply use a \'..\':

``` {.wiki}
  [..] or [[..]]
```

> [..](http://trac.sasview.org/wiki) or
> [..](http://trac.sasview.org/wiki)

To link from a
[[​]{.icon}SubWiki](http://trac.edgewall.org/intertrac/SubWiki "SubWiki in Trac project trac"){.ext-link}
page to a [sibling]{#sibling .wikianchor} page, use a \'../\':

``` {.wiki}
  [../Sibling see next sibling] or [[../Sibling|see next sibling]]
```

> [see next sibling?](http://trac.sasview.org/wiki/Sibling){.missing
> .wiki} or [see next
> sibling?](http://trac.sasview.org/wiki/Sibling){.missing .wiki}

But in practice you often won\'t need to add the `../` prefix to link to
a sibling page. For resolving the location of a wiki link, it\'s the
target page closest in the hierarchy to the page where the link is
written which will be selected. So for example, within a sub-hierarchy,
a sibling page will be targeted in preference to a toplevel page. This
makes it easy to copy or move pages to a sub-hierarchy by
[renaming](http://trac.sasview.org/wiki/WikiNewPage#renaming){.wiki}
without having to adapt the links.

In order to link explicitly to a [toplevel]{#toplevel .wikianchor} Wiki
page, use the `wiki:/` prefix. Be careful **not** to use the `/` prefix
alone, as this corresponds to the
[\#Server-relativelinks](http://trac.sasview.org/wiki/TracLinks#Server-relativelinks){.wiki}
syntax and with such a link you will lack the `/wiki/` part in the
resulting URL.

*(Changed in 0.11)* Note that in Trac 0.10, using e.g. `[../newticket]`
may have worked for linking to the `/newticket` top-level URL, but since
0.11, such a link will stay in the wiki namespace and therefore link to
a sibling page. See
[\#Server-relativelinks](http://trac.sasview.org/wiki/TracLinks#Server-relativelinks){.wiki}
for the new syntax.

### Link anchors {#Linkanchors}

To create a link to a specific anchor in a page, use \'\#\':

``` {.wiki}
 [#Linkanchors Link anchors] or [[#Linkanchors|Link anchors]]
```

> [Link
> anchors](http://trac.sasview.org/wiki/TracLinks#Linkanchors){.wiki} or
> [Link
> anchors](http://trac.sasview.org/wiki/TracLinks#Linkanchors){.wiki}

Hint: when you move your mouse over the title of a section, a \'¶\'
character will be displayed. This is a link to that specific section and
you can use this to copy the `#...` part inside a relative link to an
anchor.

To create a link to the first or last occurrence of a term on a page,
use a *pseudo anchor* starting with \'\#/\' or \'\#?\':

``` {.wiki}
 [#/Milestone first occurrence of Milestone] or
 [#?Milestone last occurrence of Milestone]
```

> [first occurrence of
> Milestone](http://trac.sasview.org/wiki/TracLinks#/Milestone){.wiki}
> or [last occurrence of
> Milestone](http://trac.sasview.org/wiki/TracLinks#?Milestone){.wiki}

This will also highlight all other matches on the linked page. By
default only case sensitive matches are considered. To include case
insensitive matches append \'/i\':

``` {.wiki}
 [#/Milestone/i first occurrence of Milestone or milestone] or
 [#?Milestone/i last occurrence of Milestone or milestone]
```

> [first occurrence of Milestone or
> milestone](http://trac.sasview.org/wiki/TracLinks#/Milestone/i){.wiki}
> or [last occurrence of Milestone or
> milestone](http://trac.sasview.org/wiki/TracLinks#?Milestone/i){.wiki}

*(since Trac 1.0)*

Such anchors can be very useful for linking to specific lines in a file
in the source browser:

``` {.wiki}
 [trac:source:tags/trac-0.12/trac/wiki/api.py#L127 Line 127] or
 [trac:source:tags/trac-0.12/trac/ticket/roadmap.py#L47 Line 47]
```

> [[​]{.icon}Line
> 127](http://trac.edgewall.org/intertrac/source%3Atags/trac-0.12/trac/wiki/api.py%23L127 "source:tags/trac-0.12/trac/wiki/api.py#L127 in Trac project trac"){.ext-link}
> or [[​]{.icon}Line
> 47](http://trac.edgewall.org/intertrac/source%3Atags/trac-0.12/trac/ticket/roadmap.py%23L47 "source:tags/trac-0.12/trac/ticket/roadmap.py#L47 in Trac project trac"){.ext-link}

(Hint: The line numbers displayed in the source browser are links to
anchors on the respective lines.)

Since such links become outdated when the file changes, it can be useful
to link using a \'\#/\' pseudo anchor instead:

``` {.wiki}
 [trac:source:trunk/trac/wiki/api.py#/IWikiSyntaxProvider IWikiSyntaxProvider] or
 [trac:source:trunk/trac/env.py#/ISystemInfoProvider ISystemInfoProvider]
```

> [[​]{.icon}IWikiSyntaxProvider](http://trac.edgewall.org/intertrac/source%3Atrunk/trac/wiki/api.py%23/IWikiSyntaxProvider "source:trunk/trac/wiki/api.py#/IWikiSyntaxProvider in Trac project trac"){.ext-link}
> or
> [[​]{.icon}ISystemInfoProvider](http://trac.edgewall.org/intertrac/source%3Atrunk/trac/env.py%23/ISystemInfoProvider "source:trunk/trac/env.py#/ISystemInfoProvider in Trac project trac"){.ext-link}

### [InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} links {#InterWikilinks}

Other prefixes can be defined freely and made to point to resources in
other Web applications. The definition of those prefixes as well as the
URLs of the corresponding Web applications is defined in a special Wiki
page, the [InterMapTxt](http://trac.sasview.org/wiki/InterMapTxt){.wiki}
page. Note that while this could be used to create links to other Trac
environments, there\'s a more specialized way to register other Trac
environments which offers greater flexibility.

### [InterTrac](http://trac.sasview.org/wiki/InterTrac){.wiki} links {#InterTraclinks}

This can be seen as a kind of
[InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} link
specialized for targeting other Trac projects.

Any type of Trac link can be written in one Trac environment and
actually refer to resources in another Trac environment. All that is
required is to prefix the Trac link with the name of the other Trac
environment followed by a colon. The other Trac environment must be
registered on the
[InterTrac](http://trac.sasview.org/wiki/InterTrac){.wiki} page.

A distinctive advantage of
[InterTrac](http://trac.sasview.org/wiki/InterTrac){.wiki} links over
[InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} links is that
the shorthand form of Trac links (e.g. `{}`, `r`, `#`) can also be used.
For example if T was set as an alias for Trac, links to Trac tickets can
be written \#T234, links to Trac changesets can be written
[[​]{.icon}\[trac
1508\]](http://trac.edgewall.org/intertrac/changeset%3A1508 "changeset:1508 in Trac project trac"){.ext-link}.
See [InterTrac](http://trac.sasview.org/wiki/InterTrac){.wiki} for the
complete details.

### Server-relative links {#Server-relativelinks}

It is often useful to be able to link to objects in your project that
have no built-in Trac linking mechanism, such as static resources,
`newticket`, a shared `/register` page on the server, etc.

To link to resources inside the project, use either an absolute path
from the project root, or a relative link from the URL of the current
page (*Changed in 0.11*):

``` {.wiki}
[/newticket Create a new ticket] or [[//newticket|Create a new ticket]]
[/ home] or [[/|home]]
```

Display: [Create a new ticket](http://trac.sasview.org/newticket) or
[Create a new ticket](/newticket) [home](http://trac.sasview.org/) or
[home](http://trac.sasview.org/)

To link to another location on the server (possibly outside the project
but on the same host), use the `//` prefix (*Changed in 0.11*):

``` {.wiki}
[//register Register Here] or [[//register|Register Here]]
```

Display: [Register Here](/register) or [Register Here](/register)

### Quoting space in [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} {#QuotingspaceinTracLinks}

Immediately after a
[TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} prefix,
targets containing space characters should be enclosed in a pair of
quotes or double quotes. Examples:

-   wiki:\"The whitespace convention\"
-   attachment:\'the file.txt\' or
-   attachment:\"the file.txt\"
-   attachment:\"the file.txt:ticket:123\"

Note that by using
[[​]{.icon}WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac"){.ext-link}
style links, it\'s quite natural to write links containing spaces:

-   \[\[The whitespace convention\]\]
-   \[\[attachment:the file.txt\]\]

### Escaping Links {#EscapingLinks}

To prevent parsing of a TracLink, you can escape it by preceding it with
a \'!\' (exclamation mark).

``` {.wiki}
 !NoLinkHere.
 ![42] is not a link either.
```

Display:

> NoLinkHere. \[42\] is not a link either.

### Parameterized Trac links {#ParameterizedTraclinks}

Many Trac resources have more than one way to be rendered, depending on
some extra parameters. For example, a Wiki page can accept a `version`
or a `format` parameter, a report can make use of dynamic variables,
etc.

Trac links can support an arbitrary set of parameters, written in the
same way as they would be for the corresponding URL. Some examples:

-   `wiki:WikiStart?format=txt`
-   `ticket:1?version=1`
-   `[/newticket?component=module1 create a ticket for module1]`
-   `[/newticket?summary=Add+short+description+here create a ticket with URL with spaces]`

[TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} Reference {#TracLinksReference}
--------------------------------------------------------------------

The following sections describe the individual link types in detail, as
well as notes on advanced usage of links.

### attachment: links {#attachment:links}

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
`raw-attachment:` instead of `attachment:`.

This can be useful for pointing directly to an HTML document, for
example. Note that for this use case, you\'d have to allow the web
browser to render the content by setting
`[attachment] render_unsafe_content = yes` (see
[TracIni\#attachment-section](http://trac.sasview.org/wiki/TracIni#attachment-section){.wiki}).
Caveat: only do that in environments for which you\'re 100% confident
you can trust the people who are able to attach files, as otherwise this
would open up your site to [[​]{.icon}cross-site
scripting](http://en.wikipedia.org/wiki/Cross-site_scripting "Cross-site_scripting in WikiPedia"){.ext-link}
attacks.

See also
[\#export:links](http://trac.sasview.org/wiki/TracLinks#export:links){.wiki}.

### comment: links {#comment:links}

When you\'re inside a given ticket, you can simply write e.g. comment:3
to link to the third change comment. It is possible to link to a comment
of a specific ticket from anywhere using one of the following syntax:

-   `comment:3:ticket:123`
-   `ticket:123#comment:3` (note that you can\'t write
    `#123#!comment:3`!)

It is also possible to link to the ticket\'s description using one of
the following syntax:

-   `comment:description` (within the ticket)
-   `comment:description:ticket:123`
-   `ticket:123#comment:description`

### htdocs: links {#htdocs:links}

Use `htdocs:path/to/file` to reference files in the `htdocs` directory
of the Trac environment, the [web resource
directory](http://trac.sasview.org/wiki/TracEnvironment#DirectoryStructure){.wiki}.

### query: links {#query:links}

See
[TracQuery\#UsingTracLinks](http://trac.sasview.org/wiki/TracQuery#UsingTracLinks){.wiki}
and
[\#ticket:links](http://trac.sasview.org/wiki/TracLinks#ticket:links){.wiki}.

### search: links {#search:links}

See
[TracSearch\#SearchLinks](http://trac.sasview.org/wiki/TracSearch#SearchLinks){.wiki}

### ticket: links {#ticket:links}

> *alias:* `bug:`

Besides the obvious `ticket:id` form, it is also possible to specify a
list of tickets or even a range of tickets instead of the `id`. This
generates a link to a custom query view containing this fixed set of
tickets.

Example:

-   `ticket:5000-6000`
-   `ticket:1,150`

*(since Trac 0.11)*

### timeline: links {#timeline:links}

Links to the timeline can be created by specifying a date in the
[[​]{.icon}ISO:8601](http://en.wikipedia.org/wiki/ISO_8601 "ISO Standard 8601 in Wikipedia"){.ext-link}
format. The date can be optionally followed by a time specification. The
time is interpreted as being UTC time, but alternatively you can specify
your local time, followed by your timezone if you don\'t want to compute
the UTC time.

Examples:

-   `timeline:2008-01-29`
-   `timeline:2008-01-29T15:48`
-   `timeline:2008-01-29T15:48Z`
-   `timeline:2008-01-29T16:48+01`

*(since Trac 0.11)*

### wiki: links {#wiki:links}

See [WikiPageNames](http://trac.sasview.org/wiki/WikiPageNames){.wiki}
and [quoting space in
TracLinks](http://trac.sasview.org/wiki/TracLinks#QuotingspaceinTracLinks){.wiki}
above. It is possible to create a link to a specific page revision using
the syntax
[WikiStart\@1](http://trac.sasview.org/wiki/WikiStart?version=1){.wiki}.

### Version Control related links {#VersionControlrelatedlinks}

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

For example, `source:/trunk/COPYING` targets the path `/trunk/COPYING`
in the default repository, whereas `source:/projectA/trunk/COPYING`
targets the path `/trunk/COPYING` in the repository named `projectA`.
This can be the same file if `'projectA'` is an alias to the default
repository or if `''` (the default repository) is an alias to
`'projectA'`.

#### source: links {#source:links}

> *aliases:* `browser:`, `repos:`

The default behavior for a [source:/some/path]{.missing .source} link is
to open the browser in that directory directory if the path points to a
directory or to show the latest content of the file.

It\'s also possible to link directly to a specific revision of a file
like this:

-   `source:/some/file@123` - link to the file\'s revision 123
-   `source:/some/file@head` - link explicitly to the latest revision of
    the file

If the revision is specified, one can even link to a specific line
number:

-   `source:/some/file@123#L10`
-   `source:/tag/0.10@head#L10`

Finally, one can also highlight an arbitrary set of lines:

-   `source:/some/file@123:10-20,100,103#L99` - highlight lines 10 to
    20, and lines 100 and 103. *(since 0.11)*

Note that in presence of multiple repositories, the name of the
repository is simply integrated in the path you specify for `source:`
(e.g. `source:reponame/trunk/README`). *(since 0.12)*

#### export: links {#export:links}

To force the download of a file in the repository, as opposed to
displaying it in the browser, use the `export` link. Several forms are
available:

-   `export:/some/file` - get the HEAD revision of the specified file
-   `export:123:/some/file` - get revision 123 of the specified file
-   `export:/some/file@123` - get revision 123 of the specified file

This can be very useful for displaying XML or HTML documentation with
correct stylesheets and images, in case that has been checked in into
the repository. Note that for this use case, you\'d have to allow the
web browser to render the content by setting
`[browser] render_unsafe_content = yes` (see
[TracIni\#browser-section](http://trac.sasview.org/wiki/TracIni#browser-section){.wiki}),
otherwise Trac will force the files to be downloaded as attachments for
security concerns.

If the path is to a directory in the repository instead of a specific
file, the source browser will be used to display the directory
(identical to the result of `source:/some/dir`).

#### log: links {#log:links}

The `log:` links are used to display revision ranges. In its simplest
form, it can link to the latest revisions of the specified path, but it
can also support displaying an arbitrary set of revisions.

-   `log:/` - the latest revisions starting at the root of the
    repository
-   `log:/trunk/tools` - the latest revisions in `trunk/tools`
-   `log:/trunk/tools@10000` - the revisions in `trunk/tools` starting
    from revision 10000
-   `log:@20788,20791:20795` - list revision 20788 and the revisions
    from 20791 to 20795
-   `log:/trunk/tools@20788,20791:20795` - list revision 20788 and the
    revisions from 20791 to 20795 which affect the given path

There are short forms for revision ranges as well:

-   `[20788,20791:20795]`
-   `[20788,20791:20795/trunk/tools]`
-   `r20791:20795` (but not `r20788,20791:20795` nor
    `r20791:20795/trunk`)

Finally, note that in all of the above, a revision range can be written
either as `x:y` or `x-y`.

In the presence of multiple repositories, the name of the repository
should be specified as the first part of the path, e.g.
`log:repos/branches` or `[20-40/repos]`.

------------------------------------------------------------------------

See also:
[WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki},
[TracWiki](http://trac.sasview.org/wiki/TracWiki){.wiki},
[WikiPageNames](http://trac.sasview.org/wiki/WikiPageNames){.wiki},
[InterTrac](http://trac.sasview.org/wiki/InterTrac){.wiki},
[InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki}
