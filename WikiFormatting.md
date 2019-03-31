\<html\>\<body\>\<h1 id=\"WikiFormatting\"\>
[WikiFormatting](WikiFormatting) \</h1\>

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

Wiki markup is a core feature in Trac, tightly integrating all the other
parts of Trac into a flexible and powerful whole.

Trac has a built in small and powerful wiki rendering engine. This wiki
engine implements an ever growing subset of the commands from other
popular Wikis, especially [\<span
class=\"icon\"\>​\</span\>MoinMoin](http://moinmo.in/) and [\<span
class=\"icon\"\>​\</span\>WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac")
.

This page will give you an in-depth explanation of the wiki markup
available anywhere [WikiFormatting](WikiFormatting) is allowed.

The *Cheat sheet* below gives you a quick overview for the most common
syntax, each link in the *Category* column will lead you to the more
detailed explanation later in this page.

A few other wiki pages present the advanced features of the Trac wiki
markup in more depth:

-   [TracLinks](TracLinks) covers all the possible ways to refer
    precisely to any Trac resource or parts thereof,
-   [WikiPageNames](WikiPageNames) talks about the various names a wiki
    page can take, [CamelCase](CamelCase) or not
-   [WikiMacros](WikiMacros) lists the macros available for generating
    dynamic content,
-   [WikiProcessors](WikiProcessors) and [WikiHtml](WikiHtml) details
    how parts of the wiki text can be processed in special ways

\<h2 id=\"Cheatsheet\"\>Cheat sheet\</h2\>

\<tbody\>

**Category**

**Wiki Markup**

**Display**

[Font Styles](WikiFormatting#FontStyles)

\<tt\>\'\'\'bold\'\'\'\</tt\>, \<tt\>\'\'italic\'\'\</tt\>,
\<tt\>\'\'\'\'\'Wikipedia style\'\'\'\'\'\</tt\>

**bold** , *italic* , ***Wikipedia style***

\<tt\>\`monospaced (\'\'other markup ignored\'\')\`\</tt\>

\<tt\>monospaced (\'\'other markup ignored\'\')\</tt\>

\<tt\>\*\*bold\*\*\</tt\>, \<tt\>//italic//\</tt\>,
\<tt\>\*\*//!WikiCreole style//\*\*\</tt\>

**bold** , *italic* , ***WikiCreole style***

[Headings](WikiFormatting#Headings)

    == Level 2 ==
    === Level 3 ^([#hn note])^

\<h2 id=\"Level2\"\>Level 2\</h2\> \<h3 id=\"Level3note\"\>Level 3
\<sup\>( [note](WikiFormatting#hn) )\</sup\>\</h3\>

[Paragraphs](WikiFormatting#Paragraphs)

    First paragraph
    on multiple lines.

    Second paragraph.

First paragraph on multiple lines.

Second paragraph.

[Lists](WikiFormatting#Lists)

    * bullets list
      on multiple lines
      1. nested list
        a. different numbering 
           styles

-   bullets list on multiple lines
    1.  nested list
        1.  different numbering styles

[Definition Lists](WikiFormatting#DefinitionLists)

     term:: definition on
            multiple lines

\<dl class=\"wiki\"\>\<dt\>term\</dt\>\<dd\>definition on multiple lines
\</dd\>\</dl\>

[Preformatted Text](WikiFormatting#PreformattedText)

    {{{
    multiple lines, ''no wiki''
          white space respected
    }}}

    multiple lines, ''no wiki''
          white space respected

[Blockquotes](WikiFormatting#Blockquotes)

      if there's some leading
      space the text is quoted

> if there\'s some leading space the text is quoted

[Discussion Citations](WikiFormatting#DiscussionCitations)

    >> ... (I said)
    > (he replied)

> > ... (I said)
>
> (he replied)

[Tables](WikiFormatting#Tables)

    ||= Table Header =|| Cell ||
    ||||  (details below)  ||

\<tbody\>

Table Header

Cell

(details below)

\</tbody\>

[Links](WikiFormatting#Links)

\<tt\>http://trac.edgewall.org\</tt\>

[\<span
class=\"icon\"\>​\</span\>http://trac.edgewall.org](http://trac.edgewall.org)

\<tt\>WikiFormatting (CamelCase)\</tt\>

[WikiFormatting](WikiFormatting) ( [CamelCase](CamelCase) )

[TracLinks](WikiFormatting#TracLinks)

\<tt\>wiki:WikiFormatting\</tt\>, \<tt\>wiki:\"WikiFormatting\"\</tt\>

[wiki:WikiFormatting](WikiFormatting) ,
[wiki:\"WikiFormatting\"](WikiFormatting)

\<tt\>\#1 (ticket)\</tt\>, \<tt\>\[1\] (changeset)\</tt\>, \<tt\>{1}
(report)\</tt\>

[\#1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")
(ticket), \[1\] (changeset), [{1}](http://trac.sasview.org/report/1)
(report)

\<tt\>ticket:1, ticket:1\#comment:1\</tt\>

[ticket:1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")
,
[ticket:1\#comment:1](http://trac.sasview.org/ticket/1#comment:1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")

\<tt\>Ticket \[ticket:1\]\</tt\>, \<tt\>\[ticket:1 ticket one\]\</tt\>

Ticket
[1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")
,
[ticket one](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")

\<tt\>Ticket \[\[ticket:1\]\]\</tt\>,
\<tt\>\[\[ticket:1|ticket one\]\]\</tt\>

Ticket
[1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")
,
[ticket one](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")

[Setting Anchors](WikiFormatting#SettingAnchors)

\<tt\>\[=\#point1 (1)\] First\...\</tt\>

\<span class=\"wikianchor\" id=\"point1\"\>(1)\</span\> First...

\<tt\>see \[\#point1 (1)\]\</tt\>

see [(1)](WikiFormatting#point1)

[Escaping Markup](WikiFormatting#Escaping)

\<tt\>!\'\' doubled quotes\</tt\>

\'\' doubled quotes

\<tt\>!wiki:WikiFormatting\</tt\>, \<tt\>!WikiFormatting\</tt\>

wiki:WikiFormatting, WikiFormatting

\<tt\>\`\</tt\>\<tt\>{{{-}}}\</tt\>\<tt\>\`\</tt\>\<tt\> triple curly
brackets\</tt\>

\<tt\>{{{-}}}\</tt\> triple curly brackets

[Images](WikiFormatting#Images)

\<tt\>\[\[Image(\</tt\> *link* \<tt\>)\]\]\</tt\>

[\<img
src=\"http://trac.sasview.org/chrome/site/../common/trac\_logo\_mini.png\"
alt=\"trac\_logo\_mini.png\" title=\"trac\_logo\_mini.png\"
/\>](http://trac.sasview.org/chrome/site/../common/trac_logo_mini.png)

[Macros](WikiFormatting#Macros)

\<tt\>\[\[MacroList(\*)\]\]\</tt\>

*(short list of all available macros)*

\<tt\>\[\[Image?\]\]\</tt\>

*(help for the Image macro)*

[Processors](WikiFormatting#Processors)

    {{{
    #!div style="font-size: 80%"
    Code highlighting:
      {{{#!python
      hello = lambda: "world"
      }}}
    }}}

\<div style=\"font-size: 80%\" class=\"wikipage\"\>

Code highlighting:

\<div class=\"code\"\>

    hello <span class="o">=</span> <span class="k">lambda</span><span class="p">:</span> <span class="s">"world"</span>

\</div\>\</div\>

[Comments](WikiFormatting#Comments)

    {{{#!comment
    Note to Editors: ...
    }}}

[Miscellaneous](WikiFormatting#Miscellaneous)

    Line [[br]] break 
    Line \\ break
    ----

Line \<br /\> break Line \<br /\> break

\<hr /\>

\</tbody\>

\<h2 id=\"FontStyles\"\>Font Styles\</h2\>

The Trac wiki supports the following font styles:

\<tbody\>

Wiki Markup

Display

     * '''bold''', 
       ''' triple quotes !''' 
       can be bold too if prefixed by ! ''', 
     * ''italic''
     * '''''bold italic''''' or ''italic and
       ''' italic bold ''' ''
     * __underline__
     * {{{monospace}}} or `monospace`
       (hence `{{{` or {{{`}}} quoting)
     * ~~strike-through~~
     * ^superscript^ 
     * ,,subscript,,
     * **also bold**, //italic as well//, 
       and **'' bold italic **'' //(since 0.12)//

-   **bold** , **triple quotes \'\'\' can be bold too if prefixed by !**
    ,
-   *italic*
-   ***bold italic*** or *italic and **italic bold***
-   \<span class=\"underline\"\>underline\</span\>
-   \<tt\>monospace\</tt\> or \<tt\>monospace\</tt\> (hence
    \<tt\>{{{\</tt\> or \<tt\>\`\</tt\> quoting)
-   \<del\>strike-through\</del\>
-   \<sup\>superscript\</sup\>
-   \<sub\>subscript\</sub\>
-   **also bold** , *italic as well* , and ***bold italic*** *(since
    0.12)*

\</tbody\>

Notes:

-   \<tt\>{{{\...}}}\</tt\> and \<tt\>\`\...\`\</tt\> commands not only
    select a monospace font, but also treat their content as verbatim
    text, meaning that no further wiki processing is done on this text.
-   \<tt\> ! \</tt\> tells wiki parser to not take the following
    characters as wiki format, so pay attention to put a space after !,
    e.g. when ending bold.
-   all the font styles marks have to be used in opening/closing pairs,
    and they must nest properly (in particular, an \<tt\>\'\'\</tt\>
    italic can\'t be paired with a \<tt\>//\</tt\> one, and
    \<tt\>\'\'\'\</tt\> can\'t be paired with \<tt\>\*\*\</tt\>)

\<h2 id=\"Headings\"\>Headings\</h2\>

You can create heading by starting a line with one up to six *equal*
characters (\"=\") followed by a single space and the headline text.

\<span class=\"wikianchor\" id=\"hn\"\>\</span\> The headline text can
be followed by the same number of \"=\" characters, but this is no
longer mandatory.

Finally, the heading might optionally be followed by an explicit id. If
not, an implicit but nevertheless readable id will be generated.

\<tbody\>

Wiki Markup

Display

    = Heading =
    == Subheading
    === About ''this'' ===
    === Explicit id === #using-explicit-id-in-heading
    == Subheading #sub2

\<div class=\"wikipage\"\>\<h1 id=\"Heading\"\>Heading\</h1\> \<h2
id=\"Subheading\"\>Subheading\</h2\> \<h3 id=\"Aboutthis\"\>About *this*
\</h3\> \<h3 id=\"using-explicit-id-in-heading\"\>Explicit id\</h3\>
\<h2 id=\"sub2\"\>Subheading\</h2\> \</div\>

\</tbody\>

\<h2 id=\"Paragraphs\"\>Paragraphs\</h2\>

A new text paragraph is created whenever two blocks of text are
separated by one or more empty lines.

A forced line break can also be inserted, using:

\<tbody\>

Wiki Markup

Display

    Line 1[[BR]]Line 2

    Paragraph
    one

    Paragraph 
    two

> Line 1\<br /\>Line 2

> Paragraph one

> Paragraph two

\</tbody\>

\<h2 id=\"Lists\"\>Lists\</h2\>

The wiki supports both ordered/numbered and unordered lists.

Example:

\<tbody\>

Wiki Markup

Display

     * Item 1
       * Item 1.1
          * Item 1.1.1   
          * Item 1.1.2
          * Item 1.1.3
       * Item 1.2
     * Item 2
    - items can start at the beginning of a line
      and they can span multiple lines
      - be careful though to continue the line 
      with the appropriate indentation, otherwise
    that will start a new paragraph...

     1. Item 1
       a. Item 1.a
       a. Item 1.b
          i. Item 1.b.i
          i. Item 1.b.ii
     1. Item 2
    And numbered lists can also be restarted
    with an explicit number:
     3. Item 3

-   Item 1
    -   Item 1.1
        -   Item 1.1.1
        -   Item 1.1.2
        -   Item 1.1.3
    -   Item 1.2
-   Item 2

<!-- -->

-   items can start at the beginning of a line and they can span
    multiple lines
    -   be careful though to continue the line with the appropriate
        indentation, otherwise

that will start a new paragraph...

1.  Item 1
    1.  Item 1.a
    2.  Item 1.b
        1.  Item 1.b.i
        2.  Item 1.b.ii
2.  Item 2

And numbered lists can also be restarted with an explicit number:

1.  Item 3

\</tbody\>

\<h2 id=\"DefinitionLists\"\>Definition Lists\</h2\>

The wiki also supports definition lists.

\<tbody\>

Wiki Markup

Display

     llama::
       some kind of mammal, with hair
     ppython::
       some kind of reptile, without hair
       (can you spot the typo?)

\<dl class=\"wiki\"\>\<dt\>llama\</dt\>\<dd\> some kind of mammal, with
hair \</dd\>\<dt\>ppython\</dt\>\<dd\> some kind of reptile, without
hair (can you spot the typo?) \</dd\>\</dl\>

\</tbody\>

Note that you need a space in front of the defined term.

\<h2 id=\"PreformattedText\"\>Preformatted Text\</h2\>

Block containing preformatted text are suitable for source code
snippets, notes and examples. Use three *curly braces* wrapped around
the text to define a block quote. The curly braces need to be on a
separate line.

\<tbody\>

Wiki Markup

Display

    {{{
    def HelloWorld():
        print '''Hello World'''
    }}}

    def HelloWorld():
        print '''Hello World'''

\</tbody\>

Note that this kind of block is also used for selecting lines that
should be processed through [WikiProcessors](WikiProcessors) .

\<h2 id=\"Blockquotes\"\>Blockquotes\</h2\>

In order to mark a paragraph as blockquote, indent that paragraph with
two spaces.

\<tbody\>

Wiki Markup

Display

    Paragraph
      This text is a quote from someone else.

Paragraph

> This text is a quote from someone else.

\</tbody\>

\<h2 id=\"DiscussionCitations\"\>Discussion Citations\</h2\>

To delineate a citation in an ongoing discussion thread, such as the
ticket comment area, e-mail-like citation marks (\"\>\", \"\>\>\", etc.)
may be used.

\<tbody\>

Wiki Markup

Display

    >> Someone's original text
    > Someone else's reply text
    >  - which can be any kind of Wiki markup
    My reply text

> > Someone\'s original text
>
> Someone else\'s reply text
>
> -   which can be any kind of Wiki markup

My reply text

\</tbody\>

\<h2 id=\"Tables\"\>Tables\</h2\> \<h3 id=\"SimpleTables\"\>Simple
Tables\</h3\>

Simple tables can be created like this:

\<tbody\>

Wiki Markup

Display

    ||Cell 1||Cell 2||Cell 3||
    ||Cell 4||Cell 5||Cell 6||

\<tbody\>

Cell 1

Cell 2

Cell 3

Cell 4

Cell 5

Cell 6

\</tbody\>

\</tbody\>

Cell headings can be specified by wrapping the content in a pair of
\'=\' characters. Note that the \'=\' characters have to stick to the
cell separators, like this:

\<tbody\>

Wiki Markup

Display

    ||        ||= stable =||= latest =||
    ||= 0.10 =||  0.10.5  || 0.10.6dev||
    ||= 0.11 =||  0.11.6  || 0.11.7dev||

\<tbody\>

stable

latest

0.10

0.10.5

0.10.6dev

0.11

0.11.6

0.11.7dev

\</tbody\>

\</tbody\>

Finally, specifying an empty cell means that the next non empty cell
will span the empty cells. For example:

\<tbody\>

Wiki Markup

Display

    || 1 || 2 || 3 ||
    |||| 1-2 || 3 ||
    || 1 |||| 2-3 ||
    |||||| 1-2-3 ||

\<tbody\>

1

2

3

1-2

3

1

2-3

1-2-3

\</tbody\>

\</tbody\>

Note that if the content of a cell \"sticks\" to one side of the cell
and only one, then the text will be aligned on that side. Example:

\<tbody\>

Wiki Markup

Display

    ||=Text =||= Numbers =||
    ||left align    ||        1.0||
    ||  center      ||        4.5||
    ||      right align||     4.5||
    || default alignment ||   2.5||
    ||default||         2.5||
    ||  default ||      2.5||
    || default ||       2.5||

\<tbody\>

Text

Numbers

left align

1.0

center

4.5

right align

4.5

default alignment

2.5

default

2.5

default

2.5

default

2.5

\</tbody\>

\</tbody\>

If contrary to the example above, the cells in your table contain more
text, it might be convenient to spread a table row over multiple lines
of markup. The \<tt\>\\\</tt\> character placed at the end of a line
after a cell separator tells Trac to not start a new row for the cells
on the next line.

\<tbody\>

Wiki Markup

    || this is column 1 [http://trac.edgewall.org/newticket new ticket] || \
    || this is column 2 [http://trac.edgewall.org/roadmap the road ahead] || \
    || that's column 3 and last one ||

Display

\<tbody\>

this is column 1 [\<span class=\"icon\"\>​\</span\>new
ticket](http://trac.edgewall.org/newticket)

this is column 2 [\<span class=\"icon\"\>​\</span\>the road
ahead](http://trac.edgewall.org/roadmap)

that\'s column 3 and last one

\</tbody\>

\</tbody\>

\<h3 id=\"ComplexTables\"\>Complex Tables\</h3\>

If the possibilities offered by the simple \"pipe\"-based markup for
tables described above are not enough for your needs, you can create
more elaborated tables by using [WikiProcessor based
tables](http://trac.sasview.org/wiki/WikiFormatting#Processors-example-tables)
.

\<h2 id=\"Links\"\>Links\</h2\>

Hyperlinks are automatically created for [WikiPageNames](WikiPageNames)
and URLs. WikiPageLinks can be disabled by prepending an exclamation
mark \"!\" character, such as \<tt\>!WikiPageLink\</tt\>.

\<tbody\>

Wiki Markup

Display

    TitleIndex, http://www.edgewall.com/, !NotAlink

[TitleIndex](TitleIndex) , [\<span
class=\"icon\"\>​\</span\>http://www.edgewall.com/](http://www.edgewall.com/)
, NotAlink

\</tbody\>

Links can be given a more descriptive title by writing the link followed
by a space and a title and all this inside square brackets. If the
descriptive title is omitted, then the explicit prefix is discarded,
unless the link is an external link. This can be useful for wiki pages
not adhering to the [WikiPageNames](WikiPageNames) convention.

\<tbody\>

Wiki Markup

Display

     * [http://www.edgewall.com Edgewall Software]
     * [wiki:TitleIndex Title Index] 
     * [wiki:TitleIndex] 
     * [wiki:ISO9000]

-   [\<span class=\"icon\"\>​\</span\>Edgewall
    Software](http://www.edgewall.com)
-   [Title Index](TitleIndex)
-   [TitleIndex](TitleIndex)
-   [ISO9000?](ISO9000)

\</tbody\>

Following the [\<span
class=\"icon\"\>​\</span\>WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac")
trend, the descriptive title can also be specified by writing the link
followed by a pipe (\'|\') and a title and all this inside *double*
square brackets.

\<tbody\>

     * [[http://www.edgewall.com|Edgewall Software]]
     * [[wiki:TitleIndex|Title Index]]
       or even [[TitleIndex|Title Index]]
     * [[wiki:TitleIndex]]
       ''' but not ![[TitleIndex]]! '''
     * [[ISO9000]]

-   [\<span class=\"icon\"\>​\</span\>Edgewall
    Software](http://www.edgewall.com)
-   [Title Index](TitleIndex) or even [Title Index](TitleIndex)
-   [TitleIndex](TitleIndex) **but not \[\[TitleIndex\]\]!**
-   [ISO9000?](ISO9000)

\</tbody\>

**Note** : the [\<span
class=\"icon\"\>​\</span\>WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac")
style for links is quick to type and certainly looks familiar as it\'s
the one used on Wikipedia and in many other wikis. Unfortunately it
conflicts with the syntax for [macros](WikiFormatting#Macros) . So in
the rare case when you need to refer to a page which is named after a
macro (typical examples being [TitleIndex](TitleIndex) ,
[InterTrac](InterTrac) and [InterWiki](InterWiki) ), by writing
\<tt\>\[\[TitleIndex\]\]\</tt\> you will actually call the macro instead
of linking to the page.

\<h2 id=\"TracLinks\"\>Trac Links\</h2\>

Wiki pages can link directly to other parts of the Trac system. Pages
can refer to tickets, reports, changesets, milestones, source files and
other Wiki pages using the following notations:

\<tbody\>

Wiki Markup

Display

     * Tickets: #1 or ticket:1
     * Reports: {1} or report:1
     * Changesets: r1, [1] or changeset:1
     * ...
     * targeting other Trac instances, 
       so called InterTrac links:
       - Tickets: #Trac1 or Trac:ticket:1
       - Changesets: [Trac1] or Trac:changeset:1

-   Tickets:
    [\#1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")
    or
    [ticket:1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)")
-   Reports: [{1}](http://trac.sasview.org/report/1) or
    [report:1](http://trac.sasview.org/report/1)
-   Changesets: r1 , \[1\] or changeset:1
-   ...
-   targeting other Trac instances, so called [InterTrac](InterTrac)
    links:
    -   Tickets: \#Trac1 or Trac:ticket:1
    -   Changesets: \[Trac1\] or Trac:changeset:1

\</tbody\>

There are many more flavors of Trac links, see [TracLinks](TracLinks)
for more in-depth information and a reference for all the default link
resolvers.

\<h2 id=\"SettingAnchors\"\>Setting Anchors\</h2\>

An anchor, or more correctly speaking, an [\<span
class=\"icon\"\>​\</span\>anchor
name](http://www.w3.org/TR/REC-html40/struct/links.html#h-12.2.1) can be
added explicitly at any place in the Wiki page, in order to uniquely
identify a position in the document:

    [=#point1]

This syntax was chosen to match the format for explicitly naming the
header id [documented above](WikiFormatting#Headings) . For example:

    == Long title == #title

It\'s also very close to the syntax for the corresponding link to that
anchor:

    [#point1]

Optionally, a label can be given to the anchor:

    [[=#point1 '''Point 1''']]

\<tbody\>

Wiki Markup

Display

    [#point2 jump to the second point]

    ...

    Point2:  [=#point2] Jump here

> [jump to the second point](WikiFormatting#point2)

> ...

> Point2: \<span class=\"wikianchor\" id=\"point2\"\>\</span\> Jump here

\</tbody\>

For more complex anchors (e.g. when a custom title is wanted), one can
use the Span macro, e.g. \<tt\>\[\[span(id=point2, class=wikianchor,
title=Point 2, \^(2)\^)\]\]\</tt\>.

\<h2 id=\"Escaping\"\>Escaping Links, [WikiPageNames](WikiPageNames) and
other Markup\</h2\>

You may avoid making hyperlinks out of [TracLinks](TracLinks) by
preceding an expression with a single \"!\" (exclamation mark).

\<tbody\>

Wiki Markup

Display

     !NoHyperLink
     !#42 is not a link

    Various forms of escaping for list markup:
     `-` escaped minus sign \\
     ``1. escaped number  \\
     {{{*}}} escaped asterisk sign

> NoHyperLink \#42 is not a link

Various forms of escaping for list markup:

> \<tt\>-\</tt\> escaped minus sign \<br /\> \<tt\>\</tt\>1. escaped
> number \<br /\> \<tt\>\*\</tt\> escaped asterisk sign

\</tbody\>

\<h2 id=\"Images\"\>Images\</h2\>

Urls ending with \<tt\>.png\</tt\>, \<tt\>.gif\</tt\> or
\<tt\>.jpg\</tt\> are no longer automatically interpreted as image
links, and converted to \<tt\>\<img\>\</tt\> tags.

You now have to use the \[\[Image\]\] macro. The simplest way to include
an image is to upload it as attachment to the current page, and put the
filename in a macro call like \<tt\>\[\[Image(picture.gif)\]\]\</tt\>.

In addition to the current page, it is possible to refer to other
resources:

-   \<tt\>\[\[Image(wiki:WikiFormatting:picture.gif)\]\]\</tt\>
    (referring to attachment on another page)
-   \<tt\>\[\[Image(ticket:1:picture.gif)\]\]\</tt\> (file attached to a
    ticket)
-   \<tt\>\[\[Image(htdocs:picture.gif)\]\]\</tt\> (referring to a file
    inside the [environment](TracEnvironment) \<tt\>htdocs\</tt\>
    directory)
-   \<tt\>\[\[Image(source:/trunk/trac/htdocs/trac\_logo\_mini.png)\]\]\</tt\>
    (a file in repository)

\<tbody\>

Wiki Markup

Display

    [[Image(htdocs:../common/trac_logo_mini.png)]]

[\<img
src=\"http://trac.sasview.org/chrome/site/../common/trac\_logo\_mini.png\"
alt=\"trac\_logo\_mini.png\" title=\"trac\_logo\_mini.png\"
/\>](http://trac.sasview.org/chrome/site/../common/trac_logo_mini.png)

\</tbody\>

See [WikiMacros](WikiMacros) for further documentation on the
\<tt\>\[\[Image()\]\]\</tt\> macro, which has several useful options
(\<tt\>title=\</tt\>, \<tt\>link=\</tt\>, etc.)

\<h2 id=\"Macros\"\>Macros\</h2\>

Macros are *custom functions* to insert dynamic content in a page.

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

\</tbody\>

See [WikiMacros](WikiMacros) for more information, and a list of
installed macros.

The detailed help for a specific macro can also be obtained more
directly by appending a \"?\" to the macro name.

\<tbody\>

Wiki Markup

Display

    [[MacroList?]]

\<div class=\"trac-macrolist\"\>\<h3 id=\"MacroList-macro\"\>
`       [[MacroList]]      ` \</h3\>

Display a list of all installed Wiki macros, including documentation if
available.

Optionally, the name of a specific macro can be provided as an argument.
In that case, only the documentation for that macro will be rendered.

Note that this macro will not be able to display the documentation of
macros if the \<tt\>PythonOptimize\</tt\> option is enabled for
mod\_python!

\</div\>

\</tbody\>

\<h2 id=\"Processors\"\>Processors\</h2\>

Trac supports alternative markup formats using
[WikiProcessors](WikiProcessors) . For example, processors are used to
write pages in [reStructuredText](WikiRestructuredText) or
[HTML](WikiHtml) .

\<tbody\>

Wiki Markup

Display

> \<span class=\"wikianchor\" id=\"Processors-example-html\"\>Example
> 1:\</span\> HTML

    {{{
    #!html
    <h1 style="text-align: right; color: blue">
     HTML Test
    </h1>
    }}}

\<h1 style=\"text-align: right; color: blue\"\>HTML Test\</h1\>

> \<span class=\"wikianchor\"
> id=\"Processors-example-highlight\"\>Example 2:\</span\> Code
> Highlighting

    {{{
    #!python
    class Test:

        def __init__(self):
            print "Hello World"
    if __name__ == '__main__':
       Test()
    }}}

\<div class=\"code\"\>

    <span class="k">class</span> <span class="nc">Test</span><span class="p">:</span>
        <span class="k">def</span> <span class="nf">__init__</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
            <span class="k">print</span> <span class="s">"Hello World"</span>
    <span class="k">if</span> __name__ <span class="o">==</span> <span class="s">'__main__'</span><span class="p">:</span>
       Test<span class="p">()</span>

\</div\>

> \<span class=\"wikianchor\" id=\"Processors-example-tables\"\>Example
> 3:\</span\> Complex Tables

    {{{#!th rowspan=4 align=justify
    With the `#td` and `#th` processors,
    table cells can contain any content:
    }}}
    |----------------
    {{{#!td
      - lists
      - embedded tables
      - simple multiline content
    }}}
    |----------------
    {{{#!td
    As processors can be easily nested, 
    so can be tables:
      {{{#!th
      Example:
      }}}
      {{{#!td style="background: #eef"
      || must be at the third level now... ||
      }}}
    }}}
    |----------------
    {{{#!td
    Even when you don't have complex markup,
    this form of table cells can be convenient
    to write content on multiple lines.
    }}}

\<tbody\>

With the \<tt\>\#td\</tt\> and \<tt\>\#th\</tt\> processors, table cells
can contain any content:

-   lists
-   embedded tables
-   simple multiline content

As processors can be easily nested, so can be tables:

\<tbody\>

Example:

\<tbody\>

must be at the third level now...

\</tbody\>

\</tbody\>

Even when you don\'t have complex markup, this form of table cells can
be convenient to write content on multiple lines.

\</tbody\>

\</tbody\>

See [WikiProcessors](WikiProcessors) for more information.

\<h2 id=\"Comments\"\>Comments\</h2\>

Comments can be added to the plain text. These will not be rendered and
will not display in any other format than plain text.

\<tbody\>

Wiki Markup

Display

    Nothing to
    {{{
    #!comment
    Your comment for editors here
    }}}
    see ;-)

> Nothing to
>
> see \<img
> src=\"http://trac.sasview.org/chrome/wikiextras-icons-16/smiley-wink.png\"
> style=\"vertical-align: text-bottom\" alt=\";-)\" /\>

\</tbody\>

\<h2 id=\"Miscellaneous\"\>Miscellaneous\</h2\>

An horizontal line can be used to separated different parts of your
page:

\<tbody\>

Wiki Markup

Display

    Four or more dashes will be replaced 
    by an horizontal line (<HR>)
    ----
    See?

Four or more dashes will be replaced by an horizontal line (\<HR\>)

\<hr /\>

See?

    "macro" style [[br]] line break

\"macro\" style \<br /\> line break

    !WikiCreole style \\ line\\break

WikiCreole style \<br /\> line\<br /\>break

\</tbody\>

\</body\>\</html\>
