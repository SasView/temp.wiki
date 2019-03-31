\<html\>\<body\>\<h1 id=\"TracMacros\"\>Trac Macros\</h1\>

\<div class=\"wiki-toc\"\>

1.  [Trac Macros](#TracMacros)
    1.  [Using Macros](#UsingMacros)
        1.  [Getting Detailed Help](#GettingDetailedHelp)
        2.  [Example](#Example)
    2.  [Available Macros](#AvailableMacros)
    3.  [Macros from around the world](#Macrosfromaroundtheworld)
    4.  [Developing Custom Macros](#DevelopingCustomMacros)
        1.  [Macro without arguments](#Macrowithoutarguments)
        2.  [Macro with arguments](#Macrowitharguments)

\</div\>

Trac macros are plugins to extend the Trac engine with custom
\'functions\' written in Python. A macro inserts dynamic HTML data in
any context supporting [WikiFormatting](WikiFormatting) . Its syntax is
\<tt\>\[\[macro-name(optional-arguments)\]\]\</tt\>.

The [WikiProcessors](WikiProcessors) are another kind of macros. They
typically deal with alternate markup formats and transformation of
larger \"blocks\" of information (like source code highlighting). They
are used for processing the multiline \<tt\>{{{\#!wiki-processor-name
\... }}}\</tt\> blocks.

\<h2 id=\"UsingMacros\"\>Using Macros\</h2\>

Macro calls are enclosed in two *square brackets* . Like Python
functions, macros can also have arguments, a comma separated list within
parentheses.

\<h3 id=\"GettingDetailedHelp\"\>Getting Detailed Help\</h3\>

The list of available macros and the full help can be obtained using the
MacroList macro, as seen [below](WikiMacros#AvailableMacros) .

A brief list can be obtained via \<tt\>\[\[MacroList(\*)\]\]\</tt\> or
\<tt\>\[\[?\]\]\</tt\>.

Detailed help on a specific macro can be obtained by passing it as an
argument to MacroList, e.g. \<tt\>\[\[MacroList(MacroList)\]\]\</tt\>,
or, more conveniently, by appending a question mark (\<tt\>?\</tt\>) to
the macro\'s name, like in \<tt\>\[\[MacroList?\]\]\</tt\>.

\<h3 id=\"Example\"\>Example\</h3\>

A list of 3 most recently changed wiki pages starting with \'Trac\':

\<tbody\>

Wiki Markup

Display

    [[RecentChanges(Trac,3)]]

\<div\>\<h3\>Oct 5, 2016\</h3\>

-   [TracNavigation](TracNavigation) \<small\> (
    [diff](http://trac.sasview.org/wiki/TracNavigation?action=diff&version=4)
    )\</small\>
-   [TracIni](TracIni) \<small\> (
    [diff](http://trac.sasview.org/wiki/TracIni?action=diff&version=4)
    )\</small\>
-   [TracModPython](TracModPython) \<small\> (
    [diff](http://trac.sasview.org/wiki/TracModPython?action=diff&version=3)
    )\</small\>

\</div\>

    [[RecentChanges?(Trac,3)]]

\<div class=\"trac-macrolist\"\>\<h3 id=\"RecentChanges-macro\"\>
`       [[RecentChanges]]      ` \</h3\>

List all pages that have recently been modified, ordered by the time
they were last modified.

This macro accepts two ordered arguments and a named argument. The named
argument can be placed in any position within the argument list.

The first parameter is a prefix string: if provided, only pages with
names that start with the prefix are included in the resulting list. If
this parameter is omitted, all pages are included in the list.

The second parameter is the maximum number of pages to include in the
list.

The \<tt\>group\</tt\> parameter determines how the list is presented:
\<dl class=\"wiki\"\>\<dt\>\<tt\>group=date\</tt\>\</dt\>\<dd\>The pages
are presented in bulleted lists that are grouped by date (default).
\</dd\>\<dt\>\<tt\>group=none\</tt\>\</dt\>\<dd\>The pages are presented
in a single bulleted list.

\</dd\>\</dl\>

Tip: if you only want to specify a maximum number of entries and don\'t
want to filter by prefix, specify an empty first parameter, e.g.
\<tt\>\[\[RecentChanges(,10,group=none)\]\]\</tt\>.

\</div\>

    [[?]]

\<div style=\"font-size: 80%\" class=\"trac-macrolist\"\> \<h3\>
`       [[Image]]      ` \</h3\>Embed an image in wiki-formatted text.
The first argument is the file ... \<h3\> `       [[InterTrac]]      `
\</h3\>Provide a list of known [InterTrac](/wiki/InterTrac) prefixes.
\<h3\> `       [[InterWiki]]      ` \</h3\>Provide a description list
for the known [InterWiki](/wiki/InterWiki) prefixes. \<h3\>
`       [[KnownMimeTypes]]      ` \</h3\>List all known mime-types which
can be used as [WikiProcessors](/wiki/WikiProcessors) . Can be
...\</div\>

etc.

\</tbody\>

\<h2 id=\"AvailableMacros\"\>Available Macros\</h2\>

*Note that the following list will only contain the macro documentation
if you\'ve not enabled \<tt\>-OO\</tt\> optimizations, or not set the
\<tt\>PythonOptimize\</tt\> option for [mod\_python](TracModPython) .*

\<div class=\"trac-macrolist\"\>\<h3 id=\"AboutWikiBoxes-macro\"\>
`    [[AboutWikiBoxes]]   ` \</h3\>

Display a wiki page on how to use boxes.

\<h3 id=\"AboutWikiIcons-macro\"\> `    [[AboutWikiIcons]]   ` \</h3\>

Display a wiki page on how to use icons.

\<h3 id=\"AboutWikiPhrases-macro\"\> `    [[AboutWikiPhrases]]   `
\</h3\>

Display a wiki page on how to use attentional phrases.

\<h3 id=\"CiteCode-macro\"\> `    [[CiteCode]]   ` \</h3\> *Sorry, no
documentation found* \<h3 id=\"Color-macro\"\> `    [[Color]]   `
\</h3\>

Decorate text with colors.

Syntax:

    [[Color(text, fg/bg/size)]]

where

-   \<tt\>text\</tt\> is the text to decorate. Enter a leading and/or
    trailing space character to surround the text with a decorated
    space.
-   \<tt\>fg/bg/size\</tt\> defines the foreground and background
    colors, and a font size. All parameters are optional and separated
    by slash character (\<tt\>/\</tt\>).

Colors may be specified as an RGB triplet in hexadecimal format (a hex
triplet; e.g. \<tt\>\#000\</tt\> or \<tt\>\#000000\</tt\> for black);
they may also be specified according to their common English names (e.g.
red, green, blue etc.). See [\<span
class=\"icon\"\>​\</span\>here](http://en.wikipedia.org/wiki/Web_colors)
for details.

Examples:

    [[Color(Large red on yellow, red/yellow/150%)]]
    [[Color(Red on yellow, red/yellow)]]
    [[Color(Yellow background, /yellow)]]
    [[Color(Large red, #f00/2em)]]
    [[Color(Large on yellow, /yellow/20px)]]
    [[Color(Text, can, have, commas, /yellow)]]
    [[Color( Surrounding space is also decorated , white/red)]]

To set the foreground color for a larger block, the processor variant
can be used *(background color and font size may not display as expected
due to the mechanisms of cascading style sheets, be advised and use the*
color *parameter only)* :

    {{{#!Color color=green
    ...
    }}}

\<h3 id=\"CommitTicketReference-macro\"\>
`    [[CommitTicketReference]]   ` \</h3\>

Insert a changeset message into the output.

This macro must be called using wiki processor syntax as follows:

    {{{
    #!CommitTicketReference repository="reponame" revision="rev"
    }}}

where the arguments are the following:

-   \<tt\>repository\</tt\>: the repository containing the changeset
-   \<tt\>revision\</tt\>: the revision of the desired changeset

\<h3 id=\"Icon-macro\"\> `    [[Icon]]   ` \</h3\>

Shows a named icon that can be in line with text.

Syntax:

    [[Icon(name, size)]]

where

-   \<tt\>name\</tt\> is the name of the icon. When \<tt\>name\</tt\>
    contains a pattern character (\<tt\>\*\</tt\> or \<tt\>?\</tt\>), a
    2-column preview of matching icons is presented, which should mainly
    be used for finding and selecting an icon during wiki page editing
    in side-by-side mode (however, no more than 32 icons are presented
    to prevent exhaustive network traffic.)
-   \<tt\>size\</tt\> is optionally one of \<tt\>small\</tt\>,
    \<tt\>medium\</tt\> or \<tt\>large\</tt\> or an abbreviation thereof
    (defaults \<tt\>small\</tt\>).

Example:

    [[Icon(smiley)]]

Use \<tt\>ShowIcons\</tt\> for static presentation of available icons.
Smileys like \<tt\>:-)\</tt\> are automatically rendered as icons. Use
\<tt\>ShowSmileys\</tt\> to se all available smileys.

Following wiki markup is equivalent to using this macro:

    (|name, size|)

\<h3 id=\"Image-macro\"\> `    [[Image]]   ` \</h3\>

Embed an image in wiki-formatted text.

The first argument is the file specification. The file specification may
reference attachments in three ways:

-   \<tt\>module:id:file\</tt\>, where module can be either **wiki** or
    **ticket** , to refer to the attachment named *file* of the
    specified wiki page or ticket.
-   \<tt\>id:file\</tt\>: same as above, but id is either a ticket
    shorthand or a Wiki page name.
-   \<tt\>file\</tt\> to refer to a local attachment named \'file\'.
    This only works from within that wiki page or a ticket.

Also, the file specification may refer to repository files, using the
\<tt\>source:file\</tt\> syntax (\<tt\>source:file\@rev\</tt\> works
also).

Files can also be accessed with a direct URLs; \<tt\>/file\</tt\> for a
project-relative, \<tt\>//file\</tt\> for a server-relative, or
\<tt\>http://server/file\</tt\> for absolute location of the file.

The remaining arguments are optional and allow configuring the
attributes and style of the rendered \<tt\>\<img\>\</tt\> element:

-   digits and unit are interpreted as the size (ex. 120, 25%) for the
    image
-   \<tt\>right\</tt\>, \<tt\>left\</tt\>, \<tt\>center\</tt\>,
    \<tt\>top\</tt\>, \<tt\>bottom\</tt\> and \<tt\>middle\</tt\> are
    interpreted as the alignment for the image (alternatively, the first
    three can be specified using \<tt\>align=\...\</tt\> and the last
    three using \<tt\>valign=\...\</tt\>)
-   \<tt\>link=some TracLinks\...\</tt\> replaces the link to the image
    source by the one specified using a [TracLinks](TracLinks) . If no
    value is specified, the link is simply removed.
-   \<tt\>nolink\</tt\> means without link to image source (deprecated,
    use \<tt\>link=\</tt\>)
-   \<tt\>key=value\</tt\> style are interpreted as HTML attributes or
    CSS style indications for the image. Valid keys are:
    -   align, valign, border, width, height, alt, title, longdesc,
        class, margin, margin-(left,right,top,bottom), id and usemap
    -   \<tt\>border\</tt\>, \<tt\>margin\</tt\>, and
        \<tt\>margin-\</tt\>\* can only be a single number
    -   \<tt\>margin\</tt\> is superseded by \<tt\>center\</tt\> which
        uses auto margins

Examples:

        [[Image(photo.jpg)]]                           # simplest
        [[Image(photo.jpg, 120px)]]                    # with image width size
        [[Image(photo.jpg, right)]]                    # aligned by keyword
        [[Image(photo.jpg, nolink)]]                   # without link to source
        [[Image(photo.jpg, align=right)]]              # aligned by attribute

You can use image from other page, other ticket or other module.

        [[Image(OtherPage:foo.bmp)]]    # if current module is wiki
        [[Image(base/sub:bar.bmp)]]     # from hierarchical wiki page
        [[Image(#3:baz.bmp)]]           # if in a ticket, point to #3
        [[Image(ticket:36:boo.jpg)]]
        [[Image(source:/images/bee.jpg)]] # straight from the repository!
        [[Image(htdocs:foo/bar.png)]]   # image file in project htdocs dir.

*Adapted from the Image.py macro created by Shun-ichi Goto \< [\<span
class=\"icon\"\>​\</span\>gotoh\@taiyo.co.jp](mailto:gotoh@taiyo.co.jp)
\>*

\<h3 id=\"InterTrac-macro\"\> `    [[InterTrac]]   ` \</h3\>

Provide a list of known [InterTrac](InterTrac) prefixes.

\<h3 id=\"InterWiki-macro\"\> `    [[InterWiki]]   ` \</h3\>

Provide a description list for the known [InterWiki](InterWiki)
prefixes.

\<h3 id=\"KnownMimeTypes-macro\"\> `    [[KnownMimeTypes]]   ` \</h3\>

List all known mime-types which can be used as
[WikiProcessors](WikiProcessors) .

Can be given an optional argument which is interpreted as mime-type
filter.

\<h3 id=\"ListTagged-macro\"\> `    [[ListTagged]]   ` \</h3\>

List tagged resources.

> Usage:

    [[ListTagged(query)]]

> See tags documentation for the query syntax.

\<h3 id=\"MacroList-macro\"\> `    [[MacroList]]   ` \</h3\>

Display a list of all installed Wiki macros, including documentation if
available.

Optionally, the name of a specific macro can be provided as an argument.
In that case, only the documentation for that macro will be rendered.

Note that this macro will not be able to display the documentation of
macros if the \<tt\>PythonOptimize\</tt\> option is enabled for
mod\_python!

\<h3 id=\"PageOutline-macro\"\> `    [[PageOutline]]   ` \</h3\>

Display a structural outline of the current wiki page, each item in the
outline being a link to the corresponding heading.

This macro accepts four optional parameters:

-   The first is a number or range that allows configuring the minimum
    and maximum level of headings that should be included in the
    outline. For example, specifying \"1\" here will result in only the
    top-level headings being included in the outline. Specifying \"2-3\"
    will make the outline include all headings of level 2 and 3, as a
    nested list. The default is to include all heading levels.
-   The second parameter can be used to specify a custom title (the
    default is no title).
-   The third parameter selects the style of the outline. This can be
    either \<tt\>inline\</tt\> or \<tt\>pullout\</tt\> (the latter being
    the default). The \<tt\>inline\</tt\> style renders the outline as
    normal part of the content, while \<tt\>pullout\</tt\> causes the
    outline to be rendered in a box that is by default floated to the
    right side of the other content.
-   The fourth parameter specifies whether the outline is numbered or
    not. It can be either \<tt\>numbered\</tt\> or
    \<tt\>unnumbered\</tt\> (the former being the default). This
    parameter only has an effect in \<tt\>inline\</tt\> style.

\<h3 id=\"RecentChanges-macro\"\> `    [[RecentChanges]]   ` \</h3\>

List all pages that have recently been modified, ordered by the time
they were last modified.

This macro accepts two ordered arguments and a named argument. The named
argument can be placed in any position within the argument list.

The first parameter is a prefix string: if provided, only pages with
names that start with the prefix are included in the resulting list. If
this parameter is omitted, all pages are included in the list.

The second parameter is the maximum number of pages to include in the
list.

The \<tt\>group\</tt\> parameter determines how the list is presented:
\<dl class=\"wiki\"\>\<dt\>\<tt\>group=date\</tt\>\</dt\>\<dd\>The pages
are presented in bulleted lists that are grouped by date (default).
\</dd\>\<dt\>\<tt\>group=none\</tt\>\</dt\>\<dd\>The pages are presented
in a single bulleted list.

\</dd\>\</dl\>

Tip: if you only want to specify a maximum number of entries and don\'t
want to filter by prefix, specify an empty first parameter, e.g.
\<tt\>\[\[RecentChanges(,10,group=none)\]\]\</tt\>.

\<h3 id=\"RepositoryIndex-macro\"\> `    [[RepositoryIndex]]   ` \</h3\>

Display the list of available repositories.

Can be given the following named arguments:

\<dl class=\"wiki\"\>\<dt\> *format* \</dt\>\<dd\> Select the rendering
format:

-   *compact* produces a comma-separated list of repository prefix names
    (default)
-   *list* produces a description list of repository prefix names
-   *table* produces a table view, similar to the one visible in the
    *Browse View* page

\</dd\>\<dt\> *glob* \</dt\>\<dd\> Do a glob-style filtering on the
repository names (defaults to \'\*\') \</dd\>\<dt\> *order*
\</dt\>\<dd\> Order repositories by the given column (one of \"name\",
\"date\" or \"author\") \</dd\>\<dt\> *desc* \</dt\>\<dd\> When set to
1, order by descending order \</dd\>\</dl\>

( *since 0.12* )

\<h3 id=\"ShowEntities-macro\"\> `    [[ShowEntities]]   ` \</h3\>

Renders in a table the list of HTML entities. Optional argument is the
number of columns in the table (defaults 3).

\<h3 id=\"ShowIcons-macro\"\> `    [[ShowIcons]]   ` \</h3\>

Renders in a table a list of available icons. No more than 96 icons are
displayed to prevent exhaustive network traffic.

Syntax:

    [[ShowIcons(cols, name-pattern, size, header, limit)]]

where

-   \<tt\>cols\</tt\> is optionally the number of columns in the table
    (defaults 3).
-   \<tt\>name-pattern\</tt\> selects which icons to list (use
    \<tt\>\*\</tt\> and \<tt\>?\</tt\>).
-   \<tt\>size\</tt\> is optionally one of \<tt\>small\</tt\>,
    \<tt\>medium\</tt\> or \<tt\>large\</tt\> or an abbreviation thereof
    (defaults \<tt\>small\</tt\>).
-   \<tt\>header\</tt\> is optionally one of \<tt\>header\</tt\> and
    \<tt\>noheader\</tt\> or an abbreviation thereof (header is
    displayed by default)
-   \<tt\>limit\</tt\> specifies an optional upper limit of number of
    displayed icons (however, no more than 96 will be displayed).

The last three optional parameters (\<tt\>size\</tt\>,
\<tt\>header\</tt\> and \<tt\>limit\</tt\>) can be stated in any order.

Example:

    [[ShowIcons(smile*)]]              # all small icons matching smile*
    [[ShowIcons(4, smile*)]]           # four columns
    [[ShowIcons(smile*, 10)]]          # limit to 10 icons
    [[ShowIcons(smile*, 10, nohead)]]  # no header
    [[ShowIcons(smile*, m)]]           # medium-size

\<h3 id=\"ShowPhrases-macro\"\> `    [[ShowPhrases]]   ` \</h3\>

Renders in a table the list of known phrases that are highlighted to
catch attention.

Comment: Any delimiter \<tt\>():\<\>\</tt\> adjacent to a phrase will
not be presented. This makes it possible to naturally write
\<tt\>FIXME:\</tt\>, for example, but view the phrase highlighted
without the colon (\<tt\>:\</tt\>) which would not look natural.
Prefixing a phrase with \<tt\>!\</tt\> prevents it from being
highlighted.

\<h3 id=\"ShowSmileys-macro\"\> `    [[ShowSmileys]]   ` \</h3\>

Renders in a table the list of available smileys. Optional argument is
the number of columns in the table (defaults 3).

Comment: Prefixing a character sequence with \<tt\>!\</tt\> prevents it
from being interpreted as a smiley.

\<h3 id=\"ShowSymbols-macro\"\> `    [[ShowSymbols]]   ` \</h3\>

Renders in a table the list of known symbols. Optional argument is the
number of columns in the table (defaults 3).

\<h3 id=\"TagCloud-macro\"\> `    [[TagCloud]]   ` \</h3\>

Display a tag cloud.

> Show a tag cloud for all tags on resources matching query.

> Usage:

    [[TagCloud(query,caseless_sort=<bool>,mincount=<n>)]]

\<dl class=\"wiki\"\>\<dt\>caseless\_sort\</dt\>\<dd\> Whether the tag
cloud should be sorted case-sensitive.
\</dd\>\<dt\>mincount\</dt\>\<dd\> Optional integer threshold to hide
tags with smaller count. \</dd\>\</dl\>

> See tags documentation for the query syntax.

\<h3 id=\"TicketQuery-macro\"\> `    [[TicketQuery]]   ` \</h3\>

Wiki macro listing tickets that match certain criteria.

This macro accepts a comma-separated list of keyed parameters, in the
form \"key=value\".

If the key is the name of a field, the value must use the syntax of a
filter specifier as defined in
[TracQuery\#QueryLanguage](TracQuery#QueryLanguage) . Note that this is
*not* the same as the simplified URL syntax used for \<tt\>query:\</tt\>
links starting with a \<tt\>?\</tt\> character. Commas (\<tt\>,\</tt\>)
can be included in field values by escaping them with a backslash
(\<tt\>\\\</tt\>).

Groups of field constraints to be OR-ed together can be separated by a
litteral \<tt\>or\</tt\> argument.

In addition to filters, several other named parameters can be used to
control how the results are presented. All of them are optional.

The \<tt\>format\</tt\> parameter determines how the list of tickets is
presented:

-   **list** --- the default presentation is to list the ticket ID next
    to the summary, with each ticket on a separate line.
-   **compact** --- the tickets are presented as a comma-separated list
    of ticket IDs.
-   **count** --- only the count of matching tickets is displayed
-   **table** --- a view similar to the custom query view (but without
    the controls)
-   **progress** --- a view similar to the milestone progress bars

The \<tt\>max\</tt\> parameter can be used to limit the number of
tickets shown (defaults to **0** , i.e. no maximum).

The \<tt\>order\</tt\> parameter sets the field used for ordering
tickets (defaults to **id** ).

The \<tt\>desc\</tt\> parameter indicates whether the order of the
tickets should be reversed (defaults to **false** ).

The \<tt\>group\</tt\> parameter sets the field used for grouping
tickets (defaults to not being set).

The \<tt\>groupdesc\</tt\> parameter indicates whether the natural
display order of the groups should be reversed (defaults to **false** ).

The \<tt\>verbose\</tt\> parameter can be set to a true value in order
to get the description for the listed tickets. For **table** format
only. *deprecated in favor of the \<tt\>rows\</tt\> parameter*

The \<tt\>rows\</tt\> parameter can be used to specify which field(s)
should be viewed as a row, e.g. \<tt\>rows=description|summary\</tt\>

For compatibility with Trac 0.10, if there\'s a last positional
parameter given to the macro, it will be used to specify the
\<tt\>format\</tt\>. Also, using \"&\" as a field separator still works
(except for \<tt\>order\</tt\>) but is deprecated.

\<h3 id=\"TitleIndex-macro\"\> `    [[TitleIndex]]   ` \</h3\>

Insert an alphabetic list of all wiki pages into the output.

Accepts a prefix string as parameter: if provided, only pages with names
that start with the prefix are included in the resulting list. If this
parameter is omitted, all pages are listed. If the prefix is specified,
a second argument of value \<tt\>hideprefix\</tt\> can be given as well,
in order to remove that prefix from the output.

Alternate \<tt\>format\</tt\> and \<tt\>depth\</tt\> named parameters
can be specified:

-   \<tt\>format=compact\</tt\>: The pages are displayed as
    comma-separated links.
-   \<tt\>format=group\</tt\>: The list of pages will be structured in
    groups according to common prefix. This format also supports a
    \<tt\>min=n\</tt\> argument, where \<tt\>n\</tt\> is the minimal
    number of pages for a group.
-   \<tt\>format=hierarchy\</tt\>: The list of pages will be structured
    according to the page name path hierarchy. This format also supports
    a \<tt\>min=n\</tt\> argument, where higher \<tt\>n\</tt\> flatten
    the display hierarchy
-   \<tt\>depth=n\</tt\>: limit the depth of the pages to list. If set
    to 0, only toplevel pages will be shown, if set to 1, only immediate
    children pages will be shown, etc. If not set, or set to -1, all
    pages in the hierarchy will be shown.
-   \<tt\>include=page1:page\*2\</tt\>: include only pages that match an
    item in the colon-separated list of pages. If the list is empty, or
    if no \<tt\>include\</tt\> argument is given, include all pages.
-   \<tt\>exclude=page1:page\*2\</tt\>: exclude pages that match an item
    in the colon- separated list of pages.

The \<tt\>include\</tt\> and \<tt\>exclude\</tt\> lists accept
shell-style patterns.

\<h3 id=\"TracAdminHelp-macro\"\> `    [[TracAdminHelp]]   ` \</h3\>

Display help for trac-admin commands.

Examples:

    [[TracAdminHelp]]               # all commands
    [[TracAdminHelp(wiki)]]         # all wiki commands
    [[TracAdminHelp(wiki export)]]  # the "wiki export" command
    [[TracAdminHelp(upgrade)]]      # the upgrade command

\<h3 id=\"TracGuideToc-macro\"\> `    [[TracGuideToc]]   ` \</h3\>

Display a table of content for the Trac guide.

This macro shows a quick and dirty way to make a table-of-contents for
the [Help/Guide?](Help_Guide) . The table of contents will contain the
Trac\* and [WikiFormatting](WikiFormatting) pages, and can\'t be
customized. Search for [TocMacro?](TocMacro) for a a more customizable
table of contents.

\<h3 id=\"TracIni-macro\"\> `    [[TracIni]]   ` \</h3\>

Produce documentation for the Trac configuration file.

Typically, this will be used in the [TracIni](TracIni) page. Optional
arguments are a configuration section filter, and a configuration option
name filter: only the configuration options whose section and name start
with the filters are output.

\<h3 id=\"Workflow-macro\"\> `    [[Workflow]]   ` \</h3\>

Render a workflow graph.

This macro accepts a [TracWorkflow](TracWorkflow) configuration and
renders the states and transitions as a directed graph. If no parameters
are given, the current ticket workflow is rendered. In
[WikiProcessors](WikiProcessors) mode the \<tt\>width\</tt\> and
\<tt\>height\</tt\> arguments can be specified.

(Defaults: \<tt\>width = 800\</tt\> and \<tt\>heigth = 600\</tt\>)

Examples:

        [[Workflow()]]

        [[Workflow(go = here -> there; return = there -> here)]]

        {{{
        #!Workflow width=700 height=700
        leave = * -> *
        leave.operations = leave_status
        leave.default = 1

        accept = new,assigned,accepted,reopened -> accepted
        accept.permissions = TICKET_MODIFY
        accept.operations = set_owner_to_self

        resolve = new,assigned,accepted,reopened -> closed
        resolve.permissions = TICKET_MODIFY
        resolve.operations = set_resolution

        reassign = new,assigned,accepted,reopened -> assigned
        reassign.permissions = TICKET_MODIFY
        reassign.operations = set_owner

        reopen = closed -> reopened
        reopen.permissions = TICKET_CREATE
        reopen.operations = del_resolution
        }}}

\<h3 id=\"box-macro\"\> `    [[box]]   ` \</h3\>

View wiki text in a box.

Syntax:

    {{{#!box type align=... width=...
    wiki text
    }}}

or preferably when content is short:

    [[box(wiki text, type=..., align=..., width=...)]]

where

-   \<tt\>type\</tt\> is an optional flag, or parameter, to call for
    attention depending on type of matter. When \<tt\>type\</tt\> is
    set, the box is decorated with an icon (except for
    \<tt\>news\</tt\>) and colored, depending on what *urgency* the type
    represents:

> > \<tbody\>
> >
> > Urgency *(box color)*

type

warn *(red)*

\<tt\>bug\</tt\>, \<tt\>critical\</tt\>, \<tt\>error\</tt\>,
\<tt\>important\</tt\>, \<tt\>stop\</tt\>, \<tt\>warning\</tt\>

highlight *(yellow)*

\<tt\>help\</tt\>, \<tt\>information\</tt\>, \<tt\>note\</tt\>,
\<tt\>question\</tt\>, \<tt\>tips\</tt\>

elaborate *(blue)*

\<tt\>bad\</tt\>, \<tt\>chat\</tt\>, \<tt\>comment\</tt\>,
\<tt\>discussion\</tt\>, \<tt\>good\</tt\>, \<tt\>no\</tt\>,
\<tt\>nok\</tt\>, \<tt\>ok\</tt\>, \<tt\>talk\</tt\>, \<tt\>yes\</tt\>

news *(green)*

\<tt\>news\</tt\>

normal *(white)*

\<tt\>configuration\</tt\>, \<tt\>configure\</tt\>,
\<tt\>details\</tt\>, \<tt\>look\</tt\>, \<tt\>magnifier\</tt\>,
\<tt\>tool\</tt\>

\</tbody\>

\<tt\>type\</tt\> may be abbreviated as long as the abbreviation is
unique for one of the keywords above.

-   \<tt\>align\</tt\> is optionally one of \<tt\>right\</tt\>,
    \<tt\>left\</tt\> or \<tt\>center\</tt\>. The \<tt\>rbox\</tt\>
    macro is an alias for \<tt\>align=right\</tt\>.
-   \<tt\>width\</tt\> is optional and sets the width of the box
    (defaults \<tt\>auto\</tt\> except for right aligned boxes which
    defaults a fixed width). \<tt\>width\</tt\> should be set when
    \<tt\>align=center\</tt\> for proper results.

Examples:

    {{{#!box warn
    = Warning
    Beware of the bugs
    }}}

    [[box(Beware of the bugs, type=warn)]]

A \<tt\>style\</tt\> parameter is also accepted, to allow for custom
styling of the box. See also the \<tt\>rbox\</tt\>, \<tt\>newsbox\</tt\>
and \<tt\>imagebox\</tt\> macros (processors).

\<h3 id=\"imagebox-macro\"\> `    [[imagebox]]   ` \</h3\>

Present a centered box suitable for one image.

Syntax:

    {{{#!imagebox
    wiki text
    }}}

This box is typically used together with the \<tt\>Image\</tt\> macro:

    {{{#!imagebox
    [[Image(file)]]

    Caption
    }}}

Note that the \<tt\>size\</tt\> parameter of the \<tt\>Image\</tt\>
macro may not behave as expected when using relative sizes
(\<tt\>%\</tt\>).

The following parameters are also accepted:

-   \<tt\>align\</tt\> --- One of \<tt\>right\</tt\>, \<tt\>left\</tt\>
    or \<tt\>center\</tt\> (defaults \<tt\>center\</tt\>).
-   \<tt\>width\</tt\> --- Set the width of the box (defaults
    \<tt\>auto\</tt\> except for right aligned boxes which defaults a
    fixed width).
-   \<tt\>style\</tt\> --- Custom styling of the box.

See also the \<tt\>box\</tt\>, \<tt\>rbox\</tt\> and
\<tt\>newsbox\</tt\> macros (processors).

\<h3 id=\"latex-macro\"\> `    [[latex]]   ` \</h3\>

> This plugin allows embedded equations in Trac markup. Basically a port
> of [\<span
> class=\"icon\"\>​\</span\>http://www.amk.ca/python/code/mt-math](http://www.amk.ca/python/code/mt-math)
> to Trac.

> Simply use
>
>       {{{
>       #!latex
>       [latex code]
>       }}}
>
> for a block of LaTeX code.

> If \<tt\>use\_dollars\</tt\> is enabled in \<tt\>trac.ini\</tt\>, then
> you can also use \<tt\>\$\[latex formula\]\$\</tt\> for inline math or
> \<tt\>\$\$\[latex formula\]\$\$\</tt\> for display math.

\<h3 id=\"lbox-macro\"\> `    [[lbox]]   ` \</h3\>

View a left-aligned box. (This is a shorthand for \<tt\>box
align=left\</tt\>)

Syntax:

    {{{#!lbox type width=...
    wiki text
    }}}

or preferably when content is short:

    [[lbox(wiki text, type=..., width=...)]]

where

-   \<tt\>type\</tt\> is an optional flag, or parameter, to call for
    attention depending on type of matter. When \<tt\>type\</tt\> is
    set, the box is decorated with an icon (except for
    \<tt\>news\</tt\>) and colored, depending on what *urgency* the type
    represents:

> > \<tbody\>
> >
> > Urgency *(box color)*

type

warn *(red)*

\<tt\>bug\</tt\>, \<tt\>critical\</tt\>, \<tt\>error\</tt\>,
\<tt\>important\</tt\>, \<tt\>stop\</tt\>, \<tt\>warning\</tt\>

highlight *(yellow)*

\<tt\>help\</tt\>, \<tt\>information\</tt\>, \<tt\>note\</tt\>,
\<tt\>question\</tt\>, \<tt\>tips\</tt\>

elaborate *(blue)*

\<tt\>bad\</tt\>, \<tt\>chat\</tt\>, \<tt\>comment\</tt\>,
\<tt\>discussion\</tt\>, \<tt\>good\</tt\>, \<tt\>no\</tt\>,
\<tt\>nok\</tt\>, \<tt\>ok\</tt\>, \<tt\>talk\</tt\>, \<tt\>yes\</tt\>

news *(green)*

\<tt\>news\</tt\>

normal *(white)*

\<tt\>configuration\</tt\>, \<tt\>configure\</tt\>,
\<tt\>details\</tt\>, \<tt\>look\</tt\>, \<tt\>magnifier\</tt\>,
\<tt\>tool\</tt\>

\</tbody\>

\<tt\>type\</tt\> may be abbreviated as long as the abbreviation is
unique for one of the keywords above.

-   \<tt\>width\</tt\> is optional and sets the width of the box
    (defaults a fixed width). Use \<tt\>width=auto\</tt\> for an
    automatically sized box.

Examples:

    {{{#!lbox warn
    = Warning
    Beware of the bugs
    }}}

    [[lbox(Beware of the bugs, type=warn)]]

A \<tt\>style\</tt\> parameter is also accepted, to allow for custom
styling of the box. See also the \<tt\>box\</tt\>, \<tt\>newsbox\</tt\>
and \<tt\>imagebox\</tt\> macros (processors).

\<h3 id=\"newsbox-macro\"\> `    [[newsbox]]   ` \</h3\>

Present a news box to the right. (This is a shorthand for \<tt\>rbox
news\</tt\>)

Syntax:

    {{{#!newsbox
    wiki text
    }}}

The following parameters are also accepted:

-   \<tt\>width\</tt\> --- Set the width of the box (defaults a fixed
    width).
-   \<tt\>style\</tt\> --- Custom styling of the box.

See also the \<tt\>box\</tt\>, \<tt\>rbox\</tt\> and
\<tt\>imagebox\</tt\> macros (processors). *(Comment: This box
corresponds to the well-known* \<tt\>NewsFlash\</tt\> *macro.)*

\<h3 id=\"rbox-macro\"\> `    [[rbox]]   ` \</h3\>

View a right-aligned box. (This is a shorthand for \<tt\>box
align=right\</tt\>)

Syntax:

    {{{#!rbox type width=...
    wiki text
    }}}

or preferably when content is short:

    [[rbox(wiki text, type=..., width=...)]]

where

-   \<tt\>type\</tt\> is an optional flag, or parameter, to call for
    attention depending on type of matter. When \<tt\>type\</tt\> is
    set, the box is decorated with an icon (except for
    \<tt\>news\</tt\>) and colored, depending on what *urgency* the type
    represents:

> > \<tbody\>
> >
> > Urgency *(box color)*

type

warn *(red)*

\<tt\>bug\</tt\>, \<tt\>critical\</tt\>, \<tt\>error\</tt\>,
\<tt\>important\</tt\>, \<tt\>stop\</tt\>, \<tt\>warning\</tt\>

highlight *(yellow)*

\<tt\>help\</tt\>, \<tt\>information\</tt\>, \<tt\>note\</tt\>,
\<tt\>question\</tt\>, \<tt\>tips\</tt\>

elaborate *(blue)*

\<tt\>bad\</tt\>, \<tt\>chat\</tt\>, \<tt\>comment\</tt\>,
\<tt\>discussion\</tt\>, \<tt\>good\</tt\>, \<tt\>no\</tt\>,
\<tt\>nok\</tt\>, \<tt\>ok\</tt\>, \<tt\>talk\</tt\>, \<tt\>yes\</tt\>

news *(green)*

\<tt\>news\</tt\>

normal *(white)*

\<tt\>configuration\</tt\>, \<tt\>configure\</tt\>,
\<tt\>details\</tt\>, \<tt\>look\</tt\>, \<tt\>magnifier\</tt\>,
\<tt\>tool\</tt\>

\</tbody\>

\<tt\>type\</tt\> may be abbreviated as long as the abbreviation is
unique for one of the keywords above.

-   \<tt\>width\</tt\> is optional and sets the width of the box
    (defaults a fixed width). Use \<tt\>width=auto\</tt\> for an
    automatically sized box.

Examples:

    {{{#!rbox warn
    = Warning
    Beware of the bugs
    }}}

    [[rbox(Beware of the bugs, type=warn)]]

A \<tt\>style\</tt\> parameter is also accepted, to allow for custom
styling of the box. See also the \<tt\>box\</tt\>, \<tt\>newsbox\</tt\>
and \<tt\>imagebox\</tt\> macros (processors).

\</div\>

\<h2 id=\"Macrosfromaroundtheworld\"\>Macros from around the
world\</h2\>

The [\<span class=\"icon\"\>​\</span\>Trac
Hacks](http://trac-hacks.org/) site provides a wide collection of macros
and other Trac [plugins](TracPlugins) contributed by the Trac community.
If you\'re looking for new macros, or have written one that you\'d like
to share with the world, please don\'t hesitate to visit that site.

\<h2 id=\"DevelopingCustomMacros\"\>Developing Custom Macros\</h2\>

Macros, like Trac itself, are written in the [\<span
class=\"icon\"\>​\</span\>Python programming
language](http://python.org/) and are developed as part of
[TracPlugins](TracPlugins) .

For more information about developing macros, see the [\<span
class=\"icon\"\>​\</span\>development
resources](http://trac.edgewall.org/intertrac/TracDev "TracDev in Trac project trac")
on the main project site.

Here are 2 simple examples showing how to create a Macro with Trac 0.11.

Also, have a look at [\<span
class=\"icon\"\>​\</span\>Timestamp.py](http://trac.edgewall.org/intertrac/source%3Atags/trac-0.11/sample-plugins/Timestamp.py "source:tags/trac-0.11/sample-plugins/Timestamp.py in Trac project trac")
for an example that shows the difference between old style and new style
macros and at the [\<span
class=\"icon\"\>​\</span\>macros/README](http://trac.edgewall.org/intertrac/source%3Atags/trac-0.11/wiki-macros/README "source:tags/trac-0.11/wiki-macros/README in Trac project trac")
which provides a little more insight about the transition.

\<h3 id=\"Macrowithoutarguments\"\>Macro without arguments\</h3\>

To test the following code, you should saved it in a
\<tt\>timestamp\_sample.py\</tt\> file located in the
[TracEnvironment](TracEnvironment) \'s \<tt\>plugins/\</tt\> directory.

\<div class=\"code\"\>

    <span class="kn">from</span> <span class="nn">datetime</span> <span class="kn">import</span> datetime
    <span class="c"># Note: since Trac 0.11, datetime objects are used internally</span>

    <span class="kn">from</span> <span class="nn">genshi.builder</span> <span class="kn">import</span> tag

    <span class="kn">from</span> <span class="nn">trac.util.datefmt</span> <span class="kn">import</span> format_datetime<span class="p">,</span> utc
    <span class="kn">from</span> <span class="nn">trac.wiki.macros</span> <span class="kn">import</span> WikiMacroBase

    <span class="k">class</span> <span class="nc">TimeStampMacro</span><span class="p">(</span>WikiMacroBase<span class="p">):</span>
        <span class="sd">"""Inserts the current time (in seconds) into the wiki page."""</span>

        revision <span class="o">=</span> <span class="s">"$Rev$"</span>
        url <span class="o">=</span> <span class="s">"$URL$"</span>

        <span class="k">def</span> <span class="nf">expand_macro</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> formatter<span class="p">,</span> name<span class="p">,</span> text<span class="p">):</span>
            t <span class="o">=</span> datetime<span class="o">.</span>now<span class="p">(</span>utc<span class="p">)</span>
            <span class="k">return</span> tag<span class="o">.</span>b<span class="p">(</span>format_datetime<span class="p">(</span>t<span class="p">,</span> <span class="s">'</span><span class="si">%c</span><span class="s">'</span><span class="p">))</span>

\</div\>\<h3 id=\"Macrowitharguments\"\>Macro with arguments\</h3\>

To test the following code, you should saved it in a
\<tt\>helloworld\_sample.py\</tt\> file located in the
[TracEnvironment](TracEnvironment) \'s \<tt\>plugins/\</tt\> directory.

\<div class=\"code\"\>

    <span class="kn">from</span> <span class="nn">genshi.core</span> <span class="kn">import</span> Markup

    <span class="kn">from</span> <span class="nn">trac.wiki.macros</span> <span class="kn">import</span> WikiMacroBase

    <span class="k">class</span> <span class="nc">HelloWorldMacro</span><span class="p">(</span>WikiMacroBase<span class="p">):</span>
        <span class="sd">"""Simple HelloWorld macro.

        Note that the name of the class is meaningful:
         - it must end with "Macro"
         - what comes before "Macro" ends up being the macro name

        The documentation of the class (i.e. what you're reading)
        will become the documentation of the macro, as shown by
        the !MacroList macro (usually used in the WikiMacros page).
        """</span>

        revision <span class="o">=</span> <span class="s">"$Rev$"</span>
        url <span class="o">=</span> <span class="s">"$URL$"</span>

        <span class="k">def</span> <span class="nf">expand_macro</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> formatter<span class="p">,</span> name<span class="p">,</span> text<span class="p">,</span> args<span class="p">):</span>
            <span class="sd">"""Return some output that will be displayed in the Wiki content.

            `name` is the actual name of the macro (no surprise, here it'll be
            `'HelloWorld'`),
            `text` is the text enclosed in parenthesis at the call of the macro.
              Note that if there are ''no'' parenthesis (like in, e.g.
              [[HelloWorld]]), then `text` is `None`.
            `args` are the arguments passed when HelloWorld is called using a
            `#!HelloWorld` code block.
            """</span>
            <span class="k">return</span> <span class="s">'Hello World, text = </span><span class="si">%s</span><span class="s">, args = </span><span class="si">%s</span><span class="s">'</span> <span class="o">%</span> \
                <span class="p">(</span>Markup<span class="o">.</span>escape<span class="p">(</span>text<span class="p">),</span> Markup<span class="o">.</span>escape<span class="p">(</span><span class="nb">repr</span><span class="p">(</span>args<span class="p">)))</span>

\</div\>

Note that \<tt\>expand\_macro\</tt\> optionally takes a
4\<sup\>th\</sup\> parameter *\<tt\>args\</tt\>* . When the macro is
called as a [WikiProcessor](WikiProcessors) , it\'s also possible to
pass \<tt\>key=value\</tt\> [processor
parameters](WikiProcessors#UsingProcessors) . If given, those are stored
in a dictionary and passed in this extra \<tt\>args\</tt\> parameter. On
the contrary, when called as a macro, \<tt\>args\</tt\> is
\<tt\>None\</tt\>. ( *since 0.12* ).

For example, when writing:

    {{{#!HelloWorld style="polite" -silent verbose
    <Hello World!>
    }}}

    {{{#!HelloWorld
    <Hello World!>
    }}}

    [[HelloWorld(<Hello World!>)]]

One should get:

    Hello World, text = <Hello World!> , args = {'style': u'polite', 'silent': False, 'verbose': True}
    Hello World, text = <Hello World!> , args = {}
    Hello World, text = <Hello World!> , args = None

Note that the return value of \<tt\>expand\_macro\</tt\> is **not** HTML
escaped. Depending on the expected result, you should escape it by
yourself (using \<tt\>return Markup.escape(result)\</tt\>) or, if this
is indeed HTML, wrap it in a Markup object (\<tt\>return
Markup(result)\</tt\>) with \<tt\>Markup\</tt\> coming from Genshi,
(\<tt\>from genshi.core import Markup\</tt\>).

You can also recursively use a wiki Formatter (\<tt\>from trac.wiki
import Formatter\</tt\>) to process the \<tt\>text\</tt\> as wiki
markup, for example by doing:

\<div class=\"code\"\>

    <span class="kn">from</span> <span class="nn">genshi.core</span> <span class="kn">import</span> Markup
    <span class="kn">from</span> <span class="nn">trac.wiki.macros</span> <span class="kn">import</span> WikiMacroBase
    <span class="kn">from</span> <span class="nn">trac.wiki</span> <span class="kn">import</span> Formatter
    <span class="kn">import</span> <span class="nn">StringIO</span>

    <span class="k">class</span> <span class="nc">HelloWorldMacro</span><span class="p">(</span>WikiMacroBase<span class="p">):</span>
            <span class="k">def</span> <span class="nf">expand_macro</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> formatter<span class="p">,</span> name<span class="p">,</span> text<span class="p">,</span> args<span class="p">):</span>
                    text <span class="o">=</span> <span class="s">"whatever '''wiki''' markup you want, even containing other macros"</span>
                    <span class="c"># Convert Wiki markup to HTML, new style</span>
                    out <span class="o">=</span> StringIO<span class="o">.</span>StringIO<span class="p">()</span>
                    Formatter<span class="p">(</span><span class="bp">self</span><span class="o">.</span>env<span class="p">,</span> formatter<span class="o">.</span>context<span class="p">)</span><span class="o">.</span>format<span class="p">(</span>text<span class="p">,</span> out<span class="p">)</span>
                    <span class="k">return</span> Markup<span class="p">(</span>out<span class="o">.</span>getvalue<span class="p">())</span>

\</div\>\</body\>\</html\>
