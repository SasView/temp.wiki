[WikiFormatting](WikiFormatting)
================================

Table of Contents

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

Wiki markup is a core feature in Trac, tightly integrating all the other
parts of Trac into a flexible and powerful whole.

Trac has a built in small and powerful wiki rendering engine. This wiki
engine implements an ever growing subset of the commands from other
popular Wikis, especially [​MoinMoin](http://moinmo.in/) and
[​WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac").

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

Cheat sheet
-----------

+-----------------------+-----------------------+-----------------------+
| **Category**          | **Wiki Markup**       | **Display**           |
+=======================+=======================+=======================+
| [Font                 | \'\'\'bold\'\'\',     | **bold**, *italic*,   |
| Styles](WikiFormattin | \'\'italic\'\',       | ***Wikipedia style*** |
| g#FontStyles)         | \'\'\'\'\'Wikipedia   |                       |
|                       | style\'\'\'\'\'       |                       |
+-----------------------+-----------------------+-----------------------+
| \`monospaced          | monospaced (\'\'other |                       |
| (\'\'other markup     | markup ignored\'\')   |                       |
| ignored\'\')\`        |                       |                       |
+-----------------------+-----------------------+-----------------------+
| \*\*bold\*\*,         | **bold**, *italic*,   |                       |
| //italic//,           | ***WikiCreole         |                       |
| \*\*//!WikiCreole     | style***              |                       |
| style//\*\*           |                       |                       |
+-----------------------+-----------------------+-----------------------+
| [Headings](WikiFormat |     == Level 2 == === | Level 2               |
| ting#Headings)        |  Level 3 ^([#hn note] | -------               |
|                       | )^                    |                       |
|                       |                       | ### Level 3 ^([note]( |
|                       |                       | WikiFormatting#hn))^  |
+-----------------------+-----------------------+-----------------------+
| [Paragraphs](WikiForm |     First paragraph o | First paragraph on    |
| atting#Paragraphs)    | n multiple lines. Sec | multiple lines.       |
|                       | ond paragraph.        |                       |
|                       |                       | Second paragraph.     |
+-----------------------+-----------------------+-----------------------+
| [Lists](WikiFormattin |     * bullets list on | -   bullets list on   |
| g#Lists)              |  multiple lines 1. ne |     multiple lines    |
|                       | sted list a. differen |     1.  nested list   |
|                       | t numbering styles    |         1.  different |
|                       |                       |             numbering |
|                       |                       |             styles    |
+-----------------------+-----------------------+-----------------------+
| [Definition           |      term:: definitio | termdefinition on     |
| Lists](WikiFormatting | n on multiple lines   | multiple lines        |
| #DefinitionLists)     |                       |                       |
+-----------------------+-----------------------+-----------------------+
| [Preformatted         |     {{{ multiple line |     multiple lines, ' |
| Text](WikiFormatting# | s, ''no wiki'' white  | 'no wiki'' white spac |
| PreformattedText)     | space respected }}}   | e respected           |
+-----------------------+-----------------------+-----------------------+
| [Blockquotes](WikiFor |      if there's some  | if there\'s some      |
| matting#Blockquotes)  | leading space the tex | leading space the     |
|                       | t is quoted           | text is quoted        |
+-----------------------+-----------------------+-----------------------+
| [Discussion           |     >> ... (I said) > | \... (I said)         |
| Citations](WikiFormat |  (he replied)         |                       |
| ting#DiscussionCitati |                       | (he replied)          |
| ons)                  |                       |                       |
+-----------------------+-----------------------+-----------------------+
| [Tables](WikiFormatti |     ||= Table Header  | +-----------------+-- |
| ng#Tables)            | =|| Cell || |||| (det | ----+                 |
|                       | ails below) ||        | | Table Header    | C |
|                       |                       | ell |                 |
|                       |                       | +-----------------+-- |
|                       |                       | ----+                 |
|                       |                       | | (details below) |   |
|                       |                       |     |                 |
|                       |                       | +-----------------+-- |
|                       |                       | ----+                 |
+-----------------------+-----------------------+-----------------------+
| [Links](WikiFormattin | http://trac.edgewall. | [​http://trac.edgewal |
| g#Links)              | org                   | l.org](http://trac.ed |
|                       |                       | gewall.org)           |
+-----------------------+-----------------------+-----------------------+
| WikiFormatting        | [WikiFormatting](Wiki |                       |
| (CamelCase)           | Formatting)           |                       |
|                       | ([CamelCase](CamelCas |                       |
|                       | e))                   |                       |
+-----------------------+-----------------------+-----------------------+
| [TracLinks](WikiForma | wiki:WikiFormatting,  | [wiki:WikiFormatting] |
| tting#TracLinks)      | wiki:\"WikiFormatting | (WikiFormatting),     |
|                       | \"                    | [wiki:\"WikiFormattin |
|                       |                       | g\"](WikiFormatting)  |
+-----------------------+-----------------------+-----------------------+
| \#1 (ticket), \[1\]   | [\#1](http://trac.sas |                       |
| (changeset), {1}      | view.org/ticket/1 "de |                       |
| (report)              | fect: fittingview: pd |                       |
|                       | f should be disabled  |                       |
|                       | on linux (closed: fix |                       |
|                       | ed)")                 |                       |
|                       | (ticket), \[1\]       |                       |
|                       | (changeset),          |                       |
|                       | [{1}](http://trac.sas |                       |
|                       | view.org/report/1)    |                       |
|                       | (report)              |                       |
+-----------------------+-----------------------+-----------------------+
| ticket:1,             | [ticket:1](http://tra |                       |
| ticket:1\#comment:1   | c.sasview.org/ticket/ |                       |
|                       | 1 "defect: fittingvie |                       |
|                       | w: pdf should be disa |                       |
|                       | bled on linux (closed |                       |
|                       | : fixed)"),           |                       |
|                       | [ticket:1\#comment:1] |                       |
|                       | (http://trac.sasview. |                       |
|                       | org/ticket/1#comment: |                       |
|                       | 1 "defect: fittingvie |                       |
|                       | w: pdf should be disa |                       |
|                       | bled on linux (closed |                       |
|                       | : fixed)")            |                       |
+-----------------------+-----------------------+-----------------------+
| Ticket \[ticket:1\],  | Ticket                |                       |
| \[ticket:1 ticket     | [1](http://trac.sasvi |                       |
| one\]                 | ew.org/ticket/1 "defe |                       |
|                       | ct: fittingview: pdf  |                       |
|                       | should be disabled on |                       |
|                       |  linux (closed: fixed |                       |
|                       | )"),                  |                       |
|                       | [ticket               |                       |
|                       | one](http://trac.sasv |                       |
|                       | iew.org/ticket/1 "def |                       |
|                       | ect: fittingview: pdf |                       |
|                       |  should be disabled o |                       |
|                       | n linux (closed: fixe |                       |
|                       | d)")                  |                       |
+-----------------------+-----------------------+-----------------------+
| Ticket                | Ticket                |                       |
| \[\[ticket:1\]\],     | [1](http://trac.sasvi |                       |
| \[\[ticket:1|ticket   | ew.org/ticket/1 "defe |                       |
| one\]\]               | ct: fittingview: pdf  |                       |
|                       | should be disabled on |                       |
|                       |  linux (closed: fixed |                       |
|                       | )"),                  |                       |
|                       | [ticket               |                       |
|                       | one](http://trac.sasv |                       |
|                       | iew.org/ticket/1 "def |                       |
|                       | ect: fittingview: pdf |                       |
|                       |  should be disabled o |                       |
|                       | n linux (closed: fixe |                       |
|                       | d)")                  |                       |
+-----------------------+-----------------------+-----------------------+
| [Setting              | \[=\#point1 (1)\]     | \(1) First\...        |
| Anchors](WikiFormatti | First\...             |                       |
| ng#SettingAnchors)    |                       |                       |
+-----------------------+-----------------------+-----------------------+
| see \[\#point1 (1)\]  | see                   |                       |
|                       | [(1)](WikiFormatting# |                       |
|                       | point1)               |                       |
+-----------------------+-----------------------+-----------------------+
| [Escaping             | !\'\' doubled quotes  | \'\' doubled quotes   |
| Markup](WikiFormattin |                       |                       |
| g#Escaping)           |                       |                       |
+-----------------------+-----------------------+-----------------------+
| !wiki:WikiFormatting, | wiki:WikiFormatting,  |                       |
| !WikiFormatting       | WikiFormatting        |                       |
+-----------------------+-----------------------+-----------------------+
| \`{{{-}}}\` triple    | {{{-}}} triple curly  |                       |
| curly brackets        | brackets              |                       |
+-----------------------+-----------------------+-----------------------+
| [Images](WikiFormatti | \[\[Image(*link*)\]\] | [![](http://trac.sasv |
| ng#Images)            |                       | iew.org/chrome/site/. |
|                       |                       | ./common/trac_logo_mi |
|                       |                       | ni.png)](http://trac. |
|                       |                       | sasview.org/chrome/si |
|                       |                       | te/../common/trac_log |
|                       |                       | o_mini.png)           |
+-----------------------+-----------------------+-----------------------+
| [Macros](WikiFormatti | \[\[MacroList(\*)\]\] | *(short list of all   |
| ng#Macros)            |                       | available macros)*    |
+-----------------------+-----------------------+-----------------------+
| \[\[Image?\]\]        | *(help for the Image  |                       |
|                       | macro)*               |                       |
+-----------------------+-----------------------+-----------------------+
| [Processors](WikiForm |     {{{ #!div style=" | Code highlighting:    |
| atting#Processors)    | font-size: 80%" Code  |                       |
|                       | highlighting: {{{#!py |     hello = lambda: " |
|                       | thon hello = lambda:  | world"                |
|                       | "world" }}} }}}       |                       |
+-----------------------+-----------------------+-----------------------+
| [Comments](WikiFormat |     {{{#!comment Note |                       |
| ting#Comments)        |  to Editors: ... }}}  |                       |
+-----------------------+-----------------------+-----------------------+
| [Miscellaneous](WikiF |     Line [[br]] break | Line\                 |
| ormatting#Miscellaneo |  Line \\ break ----   | break Line\           |
| us)                   |                       | break                 |
|                       |                       |                       |
|                       |                       | -------------------   |
+-----------------------+-----------------------+-----------------------+

Font Styles
-----------

The Trac wiki supports the following font styles:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|      * '''bold''', ''' triple quo | -   **bold**, **triple quotes     |
| tes !''' can be bold too if prefi |     \'\'\' can be bold too if     |
| xed by ! ''', * ''italic'' * '''' |     prefixed by !** ,             |
| 'bold italic''''' or ''italic and | -   *italic*                      |
|  ''' italic bold ''' '' * __under | -   ***bold italic*** or *italic  |
| line__ * {{{monospace}}} or `mono |     and **italic bold***          |
| space` (hence `{{{` or {{{`}}} qu | -   underline                     |
| oting) * ~~strike-through~~ * ^su | -   monospace or monospace (hence |
| perscript^ * ,,subscript,, * **al |     {{{ or \` quoting)            |
| so bold**, //italic as well//, an | -   strike-through                |
| d **'' bold italic **'' //(since  | -   ^superscript^                 |
| 0.12)//                           | -   ~subscript~                   |
|                                   | -   **also bold**, *italic as     |
|                                   |     well*, and ***bold italic***  |
|                                   |     *(since 0.12)*                |
+-----------------------------------+-----------------------------------+

Notes:

-   {{{\...}}} and \`\...\` commands not only select a monospace font,
    but also treat their content as verbatim text, meaning that no
    further wiki processing is done on this text.
-   ! tells wiki parser to not take the following characters as wiki
    format, so pay attention to put a space after !, e.g. when ending
    bold.
-   all the font styles marks have to be used in opening/closing pairs,
    and they must nest properly (in particular, an \'\' italic can\'t be
    paired with a // one, and \'\'\' can\'t be paired with \*\*)

Headings
--------

You can create heading by starting a line with one up to six *equal*
characters (\"=\") followed by a single space and the headline text.

The headline text can be followed by the same number of \"=\"
characters, but this is no longer mandatory.

Finally, the heading might optionally be followed by an explicit id. If
not, an implicit but nevertheless readable id will be generated.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     = Heading = == Subheading === | Heading                           |
|  About ''this'' === === Explicit  | =======                           |
| id === #using-explicit-id-in-head |                                   |
| ing == Subheading #sub2           | Subheading                        |
|                                   | ----------                        |
|                                   |                                   |
|                                   | ### About *this* Explicit id      |
|                                   |                                   |
|                                   | Subheading                        |
|                                   | ----------                        |
+-----------------------------------+-----------------------------------+

Paragraphs
----------

A new text paragraph is created whenever two blocks of text are
separated by one or more empty lines.

A forced line break can also be inserted, using:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     Line 1[[BR]]Line 2 Paragraph  | Line 1\                           |
| one Paragraph two                 | Line 2                            |
|                                   |                                   |
|                                   | Paragraph one                     |
|                                   |                                   |
|                                   | Paragraph two                     |
+-----------------------------------+-----------------------------------+

Lists
-----

The wiki supports both ordered/numbered and unordered lists.

Example:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|      * Item 1 * Item 1.1 * Item 1 | -   Item 1                        |
| .1.1 * Item 1.1.2 * Item 1.1.3 *  |     -   Item 1.1                  |
| Item 1.2 * Item 2 - items can sta |         -   Item 1.1.1            |
| rt at the beginning of a line and |         -   Item 1.1.2            |
|  they can span multiple lines - b |         -   Item 1.1.3            |
| e careful though to continue the  |     -   Item 1.2                  |
| line with the appropriate indenta | -   Item 2                        |
| tion, otherwise that will start a | -   items can start at the        |
|  new paragraph... 1. Item 1 a. It |     beginning of a line and they  |
| em 1.a a. Item 1.b i. Item 1.b.i  |     can span multiple lines       |
| i. Item 1.b.ii 1. Item 2 And numb |     -   be careful though to      |
| ered lists can also be restarted  |         continue the line with    |
| with an explicit number: 3. Item  |         the appropriate           |
| 3                                 |         indentation, otherwise    |
|                                   |                                   |
|                                   | that will start a new             |
|                                   | paragraph\...                     |
|                                   |                                   |
|                                   | 1.  Item 1                        |
|                                   |     1.  Item 1.a                  |
|                                   |     2.  Item 1.b                  |
|                                   |         1.  Item 1.b.i            |
|                                   |         2.  Item 1.b.ii           |
|                                   | 2.  Item 2                        |
|                                   |                                   |
|                                   | And numbered lists can also be    |
|                                   | restarted with an explicit        |
|                                   | number:                           |
|                                   |                                   |
|                                   | 1.  Item 3                        |
+-----------------------------------+-----------------------------------+

Definition Lists
----------------

The wiki also supports definition lists.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|      llama:: some kind of mammal, | llama some kind of mammal, with   |
|  with hair ppython:: some kind of | hair ppython some kind of         |
|  reptile, without hair (can you s | reptile, without hair (can you    |
| pot the typo?)                    | spot the typo?)                   |
+-----------------------------------+-----------------------------------+

Note that you need a space in front of the defined term.

Preformatted Text
-----------------

Block containing preformatted text are suitable for source code
snippets, notes and examples. Use three *curly braces* wrapped around
the text to define a block quote. The curly braces need to be on a
separate line.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     {{{ def HelloWorld(): print ' |     def HelloWorld(): print '''He |
| ''Hello World''' }}}              | llo World'''                      |
+-----------------------------------+-----------------------------------+

Note that this kind of block is also used for selecting lines that
should be processed through [WikiProcessors](WikiProcessors).

Blockquotes
-----------

In order to mark a paragraph as blockquote, indent that paragraph with
two spaces.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     Paragraph This text is a quot | Paragraph                         |
| e from someone else.              |                                   |
|                                   | This text is a quote from someone |
|                                   | else.                             |
+-----------------------------------+-----------------------------------+

Discussion Citations
--------------------

To delineate a citation in an ongoing discussion thread, such as the
ticket comment area, e-mail-like citation marks (\"\>\", \"\>\>\", etc.)
may be used.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     >> Someone's original text >  | Someone\'s original text          |
| Someone else's reply text > - whi |                                   |
| ch can be any kind of Wiki markup | Someone else\'s reply text        |
|  My reply text                    |                                   |
|                                   | -   which can be any kind of Wiki |
|                                   |     markup                        |
|                                   |                                   |
|                                   | My reply text                     |
+-----------------------------------+-----------------------------------+

Tables
------

### Simple Tables

Simple tables can be created like this:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     ||Cell 1||Cell 2||Cell 3|| || | +--------+--------+--------+      |
| Cell 4||Cell 5||Cell 6||          | | Cell 1 | Cell 2 | Cell 3 |      |
|                                   | +--------+--------+--------+      |
|                                   | | Cell 4 | Cell 5 | Cell 6 |      |
|                                   | +--------+--------+--------+      |
+-----------------------------------+-----------------------------------+

Cell headings can be specified by wrapping the content in a pair of
\'=\' characters. Note that the \'=\' characters have to stick to the
cell separators, like this:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     || ||= stable =||= latest =|| | +------+--------+-----------+     |
|  ||= 0.10 =|| 0.10.5 || 0.10.6dev | |      | stable | latest    |     |
| || ||= 0.11 =|| 0.11.6 || 0.11.7d | +------+--------+-----------+     |
| ev||                              | | 0.10 | 0.10.5 | 0.10.6dev |     |
|                                   | +------+--------+-----------+     |
|                                   | | 0.11 | 0.11.6 | 0.11.7dev |     |
|                                   | +------+--------+-----------+     |
+-----------------------------------+-----------------------------------+

Finally, specifying an empty cell means that the next non empty cell
will span the empty cells. For example:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     || 1 || 2 || 3 || |||| 1-2 || | +-------+-----+---+               |
|  3 || || 1 |||| 2-3 || |||||| 1-2 | | 1     | 2   | 3 |               |
| -3 ||                             | +-------+-----+---+               |
|                                   | | 1-2   | 3   |   |               |
|                                   | +-------+-----+---+               |
|                                   | | 1     | 2-3 |   |               |
|                                   | +-------+-----+---+               |
|                                   | | 1-2-3 |     |   |               |
|                                   | +-------+-----+---+               |
+-----------------------------------+-----------------------------------+

Note that if the content of a cell \"sticks\" to one side of the cell
and only one, then the text will be aligned on that side. Example:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     ||=Text =||= Numbers =|| ||le | +-------------------+---------+   |
| ft align || 1.0|| || center || 4. | | Text              | Numbers |   |
| 5|| || right align|| 4.5|| || def | +===================+=========+   |
| ault alignment || 2.5|| ||default | | left align        | 1.0     |   |
| || 2.5|| || default || 2.5|| || d | +-------------------+---------+   |
| efault || 2.5||                   | | center            | 4.5     |   |
|                                   | +-------------------+---------+   |
|                                   | | right align       | 4.5     |   |
|                                   | +-------------------+---------+   |
|                                   | | default alignment | 2.5     |   |
|                                   | +-------------------+---------+   |
|                                   | | default           | 2.5     |   |
|                                   | +-------------------+---------+   |
|                                   | | default           | 2.5     |   |
|                                   | +-------------------+---------+   |
|                                   | | default           | 2.5     |   |
|                                   | +-------------------+---------+   |
+-----------------------------------+-----------------------------------+

If contrary to the example above, the cells in your table contain more
text, it might be convenient to spread a table row over multiple lines
of markup. The \\ character placed at the end of a line after a cell
separator tells Trac to not start a new row for the cells on the next
line.

+-----------------------------------------------------------------------+
| Wiki Markup                                                           |
+=======================================================================+
|     || this is column 1 [http://trac.edgewall.org/newticket new ticke |
| t] || \ || this is column 2 [http://trac.edgewall.org/roadmap the roa |
| d ahead] || \ || that's column 3 and last one ||                      |
+-----------------------------------------------------------------------+
| Display                                                               |
+-----------------------------------------------------------------------+
| +---------------------+---------------------+---------------------+   |
| | this is column 1    | this is column 2    | that\'s column 3    |   |
| | [​new               | [​the road          | and last one        |   |
| | ticket](http://trac | ahead](http://trac. |                     |   |
| | .edgewall.org/newti | edgewall.org/roadma |                     |   |
| | cket)               | p)                  |                     |   |
| +---------------------+---------------------+---------------------+   |
+-----------------------------------------------------------------------+

### Complex Tables

If the possibilities offered by the simple \"pipe\"-based markup for
tables described above are not enough for your needs, you can create
more elaborated tables by using [WikiProcessor based
tables](http://trac.sasview.org/wiki/WikiFormatting#Processors-example-tables).

Links
-----

Hyperlinks are automatically created for [WikiPageNames](WikiPageNames)
and URLs. WikiPageLinks can be disabled by prepending an exclamation
mark \"!\" character, such as !WikiPageLink.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     TitleIndex, http://www.edgewa | [TitleIndex](TitleIndex),         |
| ll.com/, !NotAlink                | [​http://www.edgewall.com/](http: |
|                                   | //www.edgewall.com/),             |
|                                   | NotAlink                          |
+-----------------------------------+-----------------------------------+

Links can be given a more descriptive title by writing the link followed
by a space and a title and all this inside square brackets. If the
descriptive title is omitted, then the explicit prefix is discarded,
unless the link is an external link. This can be useful for wiki pages
not adhering to the [WikiPageNames](WikiPageNames) convention.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|      * [http://www.edgewall.com E | -   [​Edgewall                    |
| dgewall Software] * [wiki:TitleIn |     Software](http://www.edgewall |
| dex Title Index] * [wiki:TitleInd | .com)                             |
| ex] * [wiki:ISO9000]              | -   [Title Index](TitleIndex)     |
|                                   | -   [TitleIndex](TitleIndex)      |
|                                   | -   [ISO9000?](ISO9000)           |
+-----------------------------------+-----------------------------------+

Following the
[​WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac")
trend, the descriptive title can also be specified by writing the link
followed by a pipe (\'|\') and a title and all this inside *double*
square brackets.

+-----------------------------------+-----------------------------------+
|      * [[http://www.edgewall.com| | -   [​Edgewall                    |
| Edgewall Software]] * [[wiki:Titl |     Software](http://www.edgewall |
| eIndex|Title Index]] or even [[Ti | .com)                             |
| tleIndex|Title Index]] * [[wiki:T | -   [Title Index](TitleIndex) or  |
| itleIndex]] ''' but not ![[TitleI |     even [Title                   |
| ndex]]! ''' * [[ISO9000]]         |     Index](TitleIndex)            |
|                                   | -   [TitleIndex](TitleIndex)      |
|                                   |     **but not                     |
|                                   |     \[\[TitleIndex\]\]!**         |
|                                   | -   [ISO9000?](ISO9000)           |
+-----------------------------------+-----------------------------------+

**Note**: the
[​WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac")
style for links is quick to type and certainly looks familiar as it\'s
the one used on Wikipedia and in many other wikis. Unfortunately it
conflicts with the syntax for [macros](WikiFormatting#Macros). So in the
rare case when you need to refer to a page which is named after a macro
(typical examples being [TitleIndex](TitleIndex), [InterTrac](InterTrac)
and [InterWiki](InterWiki)), by writing \[\[TitleIndex\]\] you will
actually call the macro instead of linking to the page.

Trac Links
----------

Wiki pages can link directly to other parts of the Trac system. Pages
can refer to tickets, reports, changesets, milestones, source files and
other Wiki pages using the following notations:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|      * Tickets: #1 or ticket:1 *  | -   Tickets:                      |
| Reports: {1} or report:1 * Change |     [\#1](http://trac.sasview.org |
| sets: r1, [1] or changeset:1 * .. | /ticket/1 "defect: fittingview: p |
| . * targeting other Trac instance | df should be disabled on linux (c |
| s, so called InterTrac links: - T | losed: fixed)")                   |
| ickets: #Trac1 or Trac:ticket:1 - |     or                            |
|  Changesets: [Trac1] or Trac:chan |     [ticket:1](http://trac.sasvie |
| geset:1                           | w.org/ticket/1 "defect: fittingvi |
|                                   | ew: pdf should be disabled on lin |
|                                   | ux (closed: fixed)")              |
|                                   | -   Reports:                      |
|                                   |     [{1}](http://trac.sasview.org |
|                                   | /report/1)                        |
|                                   |     or                            |
|                                   |     [report:1](http://trac.sasvie |
|                                   | w.org/report/1)                   |
|                                   | -   Changesets: r1, \[1\] or      |
|                                   |     changeset:1                   |
|                                   | -   \...                          |
|                                   | -   targeting other Trac          |
|                                   |     instances, so called          |
|                                   |     [InterTrac](InterTrac) links: |
|                                   |     -   Tickets: \#Trac1 or       |
|                                   |         Trac:ticket:1             |
|                                   |     -   Changesets: \[Trac1\] or  |
|                                   |         Trac:changeset:1          |
+-----------------------------------+-----------------------------------+

There are many more flavors of Trac links, see [TracLinks](TracLinks)
for more in-depth information and a reference for all the default link
resolvers.

Setting Anchors
---------------

An anchor, or more correctly speaking, an [​anchor
name](http://www.w3.org/TR/REC-html40/struct/links.html#h-12.2.1) can be
added explicitly at any place in the Wiki page, in order to uniquely
identify a position in the document:

    [=#point1] 

This syntax was chosen to match the format for explicitly naming the
header id [documented above](WikiFormatting#Headings). For example:

    == Long title == #title 

It\'s also very close to the syntax for the corresponding link to that
anchor:

    [#point1] 

Optionally, a label can be given to the anchor:

    [[=#point1 '''Point 1''']] 

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     [#point2 jump to the second p | [jump to the second               |
| oint] ... Point2: [=#point2] Jump | point](WikiFormatting#point2)     |
|  here                             |                                   |
|                                   | \...                              |
|                                   |                                   |
|                                   | Point2: Jump here                 |
+-----------------------------------+-----------------------------------+

For more complex anchors (e.g. when a custom title is wanted), one can
use the Span macro, e.g. \[\[span(id=point2, class=wikianchor,
title=Point 2, \^(2)\^)\]\].

Escaping Links, [WikiPageNames](WikiPageNames) and other Markup
---------------------------------------------------------------

You may avoid making hyperlinks out of [TracLinks](TracLinks) by
preceding an expression with a single \"!\" (exclamation mark).

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|      !NoHyperLink !#42 is not a l | NoHyperLink \#42 is not a link    |
| ink Various forms of escaping for |                                   |
|  list markup: `-` escaped minus s | Various forms of escaping for     |
| ign \\ ``1. escaped number \\ {{{ | list markup:                      |
| *}}} escaped asterisk sign        |                                   |
|                                   | \- escaped minus sign\            |
|                                   | 1. escaped number\                |
|                                   | \* escaped asterisk sign          |
+-----------------------------------+-----------------------------------+

Images
------

Urls ending with .png, .gif or .jpg are no longer automatically
interpreted as image links, and converted to \<img\> tags.

You now have to use the \[\[Image\]\] macro. The simplest way to include
an image is to upload it as attachment to the current page, and put the
filename in a macro call like \[\[Image(picture.gif)\]\].

In addition to the current page, it is possible to refer to other
resources:

-   \[\[Image(wiki:WikiFormatting:picture.gif)\]\] (referring to
    attachment on another page)
-   \[\[Image(ticket:1:picture.gif)\]\] (file attached to a ticket)
-   \[\[Image(htdocs:picture.gif)\]\] (referring to a file inside the
    [environment](TracEnvironment) htdocs directory)
-   \[\[Image(source:/trunk/trac/htdocs/trac\_logo\_mini.png)\]\] (a
    file in repository)

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     [[Image(htdocs:../common/trac | [![](http://trac.sasview.org/chro |
| _logo_mini.png)]]                 | me/site/../common/trac_logo_mini. |
|                                   | png)](http://trac.sasview.org/chr |
|                                   | ome/site/../common/trac_logo_mini |
|                                   | .png)                             |
+-----------------------------------+-----------------------------------+

See [WikiMacros](WikiMacros) for further documentation on the
\[\[Image()\]\] macro, which has several useful options (title=, link=,
etc.)

Macros
------

Macros are *custom functions* to insert dynamic content in a page.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     [[RecentChanges(Trac,3)]]     | ### Oct 5, 2016                   |
|                                   |                                   |
|                                   | -   [TracNavigation](TracNavigati |
|                                   | on)                               |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracNavigation?action=dif |
|                                   | f&version=4))                     |
|                                   | -   [TracIni](TracIni)            |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracIni?action=diff&versi |
|                                   | on=4))                            |
|                                   | -   [TracModPython](TracModPython |
|                                   | )                                 |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracModPython?action=diff |
|                                   | &version=3))                      |
+-----------------------------------+-----------------------------------+

See [WikiMacros](WikiMacros) for more information, and a list of
installed macros.

The detailed help for a specific macro can also be obtained more
directly by appending a \"?\" to the macro name.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     [[MacroList?]]                | ### \[\[MacroList\]\]             |
|                                   |                                   |
|                                   | Display a list of all installed   |
|                                   | Wiki macros, including            |
|                                   | documentation if available.       |
|                                   |                                   |
|                                   | Optionally, the name of a         |
|                                   | specific macro can be provided as |
|                                   | an argument. In that case, only   |
|                                   | the documentation for that macro  |
|                                   | will be rendered.                 |
|                                   |                                   |
|                                   | Note that this macro will not be  |
|                                   | able to display the documentation |
|                                   | of macros if the PythonOptimize   |
|                                   | option is enabled for             |
|                                   | mod\_python!                      |
+-----------------------------------+-----------------------------------+

Processors
----------

Trac supports alternative markup formats using
[WikiProcessors](WikiProcessors). For example, processors are used to
write pages in [reStructuredText](WikiRestructuredText) or
[HTML](WikiHtml).

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| Example 1: HTML                   |                                   |
+-----------------------------------+-----------------------------------+
|     {{{ #!html <h1 style="text-al | HTML Test                         |
| ign: right; color: blue"> HTML Te | =========                         |
| st </h1> }}}                      |                                   |
+-----------------------------------+-----------------------------------+
| Example 2: Code Highlighting      |                                   |
+-----------------------------------+-----------------------------------+
|     {{{ #!python class Test: def  |     class Test: def __init__(self |
| __init__(self): print "Hello Worl | ): print "Hello World" if __name_ |
| d" if __name__ == '__main__': Tes | _ == '__main__': Test()           |
| t() }}}                           |                                   |
+-----------------------------------+-----------------------------------+
| Example 3: Complex Tables         |                                   |
+-----------------------------------+-----------------------------------+
|     {{{#!th rowspan=4 align=justi | +------------------------------+  |
| fy With the `#td` and `#th` proce | | With the \#td and \#th       |  |
| ssors, table cells can contain an | | processors, table cells can  |  |
| y content: }}} |----------------  | | contain any content:         |  |
| {{{#!td - lists - embedded tables | +==============================+  |
|  - simple multiline content }}} | | | -   lists                    |  |
| ---------------- {{{#!td As proce | | -   embedded tables          |  |
| ssors can be easily nested, so ca | | -   simple multiline content |  |
| n be tables: {{{#!th Example: }}} | +------------------------------+  |
|  {{{#!td style="background: #eef" | | As processors can be easily  |  |
|  || must be at the third level no | | nested, so can be tables:    |  |
| w... || }}} }}} |---------------- | |                              |  |
|  {{{#!td Even when you don't have | | +------------+------------+  |  |
|  complex markup, this form of tab | | | Example:   | +-------+  |  |  |
| le cells can be convenient to wri | | |            | | must  |  |  |  |
| te content on multiple lines. }}} | | |            | | be at |  |  |  |
|                                   | | |            | | the   |  |  |  |
|                                   | | |            | | third |  |  |  |
|                                   | | |            | | level |  |  |  |
|                                   | | |            | | now\. |  |  |  |
|                                   | | |            | | ..    |  |  |  |
|                                   | | |            | +-------+  |  |  |
|                                   | | +------------+------------+  |  |
|                                   | +------------------------------+  |
|                                   | | Even when you don\'t have    |  |
|                                   | | complex markup, this form of |  |
|                                   | | table cells can be           |  |
|                                   | | convenient to write content  |  |
|                                   | | on multiple lines.           |  |
|                                   | +------------------------------+  |
+-----------------------------------+-----------------------------------+

See [WikiProcessors](WikiProcessors) for more information.

Comments
--------

Comments can be added to the plain text. These will not be rendered and
will not display in any other format than plain text.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     Nothing to {{{ #!comment Your | Nothing to                        |
|  comment for editors here }}} see |                                   |
|  ;-)                              | see                               |
|                                   | ![](http://trac.sasview.org/chrom |
|                                   | e/wikiextras-icons-16/smiley-wink |
|                                   | .png)                             |
+-----------------------------------+-----------------------------------+

Miscellaneous
-------------

An horizontal line can be used to separated different parts of your
page:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     Four or more dashes will be r | Four or more dashes will be       |
| eplaced by an horizontal line (<H | replaced by an horizontal line    |
| R>) ---- See?                     | (\<HR\>)                          |
|                                   |                                   |
|                                   | -------------------------------   |
|                                   |                                   |
|                                   | See?                              |
+-----------------------------------+-----------------------------------+
|     "macro" style [[br]] line bre | \"macro\" style\                  |
| ak                                | line break                        |
+-----------------------------------+-----------------------------------+
|     !WikiCreole style \\ line\\br | WikiCreole style\                 |
| eak                               | line\                             |
|                                   | break                             |
+-----------------------------------+-----------------------------------+
