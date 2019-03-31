Using HTML in Wiki Text {#UsingHTMLinWikiText}
=======================

Trac supports inserting HTML into any wiki context, accomplished using
the `     #!html    ` [WikiProcessor](WikiProcessors){.wiki} .

However a constraint is that this HTML has to be well-formed. In
particular you can\'t insert a start tag in an `     #!html    ` block,
resume normal wiki text and insert the corresponding end tag in a second
`     #!html    ` block.

Fortunately, for creating styled \<div\>s, \<span\>s or even complex
tables containing arbitrary Wiki text, there\'s a powerful alternative:
use of dedicated `     #!div    ` , `     #!span    ` and
`     #!table    ` , `     #!tr    ` , `     #!td    ` and
`     #!th    ` blocks.

Those Wiki processors are built-in, and does not require installing any
additional packages.

How to use `     #!html    ` {#HowtoUseHTML}
----------------------------

To inform the wiki engine that a block of text should be treated as
HTML, use the *html* processor.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | HTML Test {#html-test style="text |
| {{{                               | -align: right; color: blue"}      |
| #!html                            | =========                         |
| <h1 style="text-align: right; col |                                   |
| or: blue">HTML Test</h1>          |                                   |
| }}}                               |                                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Note that Trac sanitizes your HTML code before displaying it. That means
that if you try to use potentially dangerous constructs such as
Javascript event handlers, those will be removed from the output.

Since 0.11, the filtering is done by Genshi, and as such, the produced
output will be a well-formed fragment of HTML. As noted above in the
introduction, this mean that you can no longer use two HTML blocks, one
for opening a \<div\>, the second for closing it, in order to wrap
arbitrary wiki text. The new way to wrap any wiki content inside a
\<div\> is to use the `     #!div    ` Wiki processor.

How to use `     #!div    ` and `     #!span    ` {#HowtoUseDivSpan}
-------------------------------------------------

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | ::: {.important}                  |
| {{{                               | **important** is a predefined     |
| #!div class="important"           | class.                            |
| **important** is a predefined cla | :::                               |
| ss.                               |                                   |
| }}}                               | ::: {.wikipage style="border: 1pt |
| ```                               |  dotted; margin: 1em"}            |
|                                   | **wikipage** is another           |
| ``` {.wiki}                       | predefined class that will be     |
| {{{                               | used when no class is specified.  |
| #!div style="border: 1pt dotted;  | :::                               |
| margin: 1em"                      |                                   |
| **wikipage** is another predefine | ::: {.compact style="border: 1pt  |
| d class that will                 | dotted; margin: 1em"}             |
| be used when no class is specifie | **compact** is another predefined |
| d.                                | class reducing the padding within |
| }}}                               | the `         <div>        ` to a |
| ```                               | minimum.                          |
|                                   | :::                               |
| ``` {.wiki}                       |                                   |
| {{{                               | ::: {.wikipage .compact style="bo |
| #!div class="compact" style="bord | rder: 1pt dotted"}                |
| er: 1pt dotted; margin: 1em"      | Classes can be combined (here     |
| **compact** is another predefined | **wikipage** and **compact** )    |
|  class reducing                   | which results in this case in     |
| the padding within the `<div>` to | reduced *vertical* padding but    |
|  a minimum.                       | there\'s still some horizontal    |
| }}}                               | space for coping with headings.   |
| ```                               | :::                               |
|                                   |                                   |
| ``` {.wiki}                       | ::: {style="border: 1pt dotted; m |
| {{{                               | argin: 1em"}                      |
| #!div class="wikipage compact" st | Explicitly specifying no classes  |
| yle="border: 1pt dotted"          | is *not* the same as specifying   |
| Classes can be combined (here **w | no class attribute, as this will  |
| ikipage** and **compact**)        | remove the *wikipage* default     |
| which results in this case in red | class.                            |
| uced //vertical//                 | :::                               |
| padding but there's still some ho |                                   |
| rizontal space for coping         |                                   |
| with headings.                    |                                   |
| }}}                               |                                   |
| ```                               |                                   |
|                                   |                                   |
| ``` {.wiki}                       |                                   |
| {{{                               |                                   |
| #!div class="" style="border: 1pt |                                   |
|  dotted; margin: 1em"             |                                   |
| Explicitly specifying no classes  |                                   |
| is //not// the same               |                                   |
| as specifying no class attribute, |                                   |
|  as this will remove              |                                   |
| the //wikipage// default class.   |                                   |
| }}}                               |                                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Note that the contents of a `     #!div    ` block are contained in one
or more paragraphs, which have a non-zero top and bottom margin. This
leads to the top and bottom padding in the example above. To remove the
top and bottom margin of the contents, add the `     compact    ` class
to the `     #!div    ` . Another predefined class besides
`     wikipage    ` and `     compact    ` is `     important    ` ,
which can be used to make a paragraph stand out. Extra CSS classes can
be defined via the `     site/style.css    ` file for example, see
[TracInterfaceCustomization\#SiteAppearance](TracInterfaceCustomization#SiteAppearance){.wiki}
.

For spans, you should rather use the Macro call syntax:

+-----------------------------------------------------------------------+
| Wiki Markup                                                           |
+=======================================================================+
| ``` {.wiki}                                                           |
| Hello                                                                 |
| [[span(''WORLD'' (click [#anchor here]), style=color: green; font-siz |
| e: 120%, id=anchor)]]!                                                |
| ```                                                                   |
+-----------------------------------------------------------------------+
| Display                                                               |
+-----------------------------------------------------------------------+
| > Hello [ *WORLD* (click [here](WikiHtml#anchor){.wiki} ) ]{#anchor   |
| > style="color: green; font-size: 120%"} !                            |
+-----------------------------------------------------------------------+

How to use `     #!td    ` and other table related processors {#Tables}
-------------------------------------------------------------

`     #!td    ` or `     #!th    ` processors are actually the main
ones, for creating table data and header cells, respectively. The other
processors `     #!table    ` and `     #!tr    ` are not required for
introducing a table structure, as `     #!td    ` and `     #!th    `
will do this automatically. The `     |-    ` row separator can be used
to start a new row when needed, but some may prefer to use a
`     #!tr    ` block for that, as this introduces a more formal
grouping and offers the possibility to use an extra level of
indentation. The main purpose of the `     #!table    ` and
`     #!tr    ` is to give the possibility to specify HTML attributes,
like *style* or *valign* to these elements.

Wiki Markup

Display

``` {.wiki}
Simple 2x2 table with rich content:
{{{#!th align=left
 - Left
 - Header
}}}
{{{#!th align=left
 - Right
 - Header
}}}
|----------------------------------
{{{#!td style="background: #ffd"
 - Left
 - Content
}}}
{{{#!td style="vertical-align: top"
!RightContent
}}}
|----------------------------------
|| ... and this can be mixed||\
||with pipe-based cells ||
{{{#!td colspan=2
Pick the style the more appropriate
to your content

See WikiFormatting#Tables for details
on the pipe-based table syntax.
}}}

If one needs to add some 
attributes to the table itself...

{{{
#!table style="border:none;text-align:center;margin:auto"
  {{{#!tr ====================================
    {{{#!th style="border: none"
    Left header
    }}}
    {{{#!th style="border: none"
    Right header
    }}}
  }}}
  {{{#!tr ==== style="border: 1px dotted grey"
    {{{#!td style="border: none"
    1.1
    }}}
    {{{#!td style="border: none"
    1.2
    }}}
  }}}
  {{{#!tr ====================================
    {{{#!td style="border: none"
    2.1
    }}}
    {{{#!td
    2.2
    }}}
  }}}
}}}

```

Simple 2x2 table with rich content:

-   Left
-   Header

<!-- -->

-   Right
-   Header

<!-- -->

-   Left
-   Content

RightContent

... and this can be mixed

with pipe-based cells

Pick the style the more appropriate to your content

See [WikiFormatting\#Tables](WikiFormatting#Tables){.wiki} for details
on the pipe-based table syntax.

If one needs to add some attributes to the table itself...

+-----------------------------------+-----------------------------------+
| Left header                       | Right header                      |
+===================================+===================================+
| 1.1                               | 1.2                               |
+-----------------------------------+-----------------------------------+
| 2.1                               | 2.2                               |
+-----------------------------------+-----------------------------------+

Note that by default tables are assigned the \"wiki\" CSS class, which
gives a distinctive look to the header cells and a default border to the
table and cells (as can be seen for the tables on this page). By
removing this class ( `     #!table class=""    ` ), one regains
complete control on the table presentation. In particular, neither the
table, the rows nor the cells will have a border, so this is a more
effective way to get such an effect than having to specify a
`     style="border: no"    ` parameter everywhere.

Wiki Markup

Display

``` {.wiki}
{{{#!table class=""
||  0||  1||  2||
|| 10|| 20|| 30||
|| 11|| 22|| 33||
||||||=  numbers  =||
}}}
```

0

1

2

10

20

30

11

22

33

numbers

Other classes can be specified as alternatives (remember that you can
define your own in
[site/style.css](TracInterfaceCustomization#SiteAppearance){.wiki} ).

Wiki Markup

Display

``` {.wiki}
{{{#!table class="listing"
||  0||  1||  2||
|| 10|| 20|| 30||
|| 11|| 22|| 33||
||||||=  numbers  =||
}}}
```

0

1

2

10

20

30

11

22

33

numbers

HTML comments {#HTMLcomments}
-------------

HTML comments are stripped from the output of the `     html    `
processor. To add an HTML comment to a wiki page, use the
`     htmlcomment    ` processor (available since 0.12). For example,
the following code block:

+-----------------------------------------------------------------------+
| Wiki Markup                                                           |
+=======================================================================+
| ``` {.wiki}                                                           |
| {{{                                                                   |
| #!htmlcomment                                                         |
| This block is translated to an HTML comment.                          |
| It can contain <tags> and &entities; that will not be escaped in the  |
| output.                                                               |
| }}}                                                                   |
| ```                                                                   |
+-----------------------------------------------------------------------+
| Display                                                               |
+-----------------------------------------------------------------------+
| ``` {.wiki}                                                           |
| <!--                                                                  |
| This block is translated to an HTML comment.                          |
| It can contain <tags> and &entities; that will not be escaped in the  |
| output.                                                               |
| -->                                                                   |
| ```                                                                   |
+-----------------------------------------------------------------------+

Please note that the character sequence \" `     --    ` \" is not
allowed in HTML comments, and will generate a rendering error.

More Information {#MoreInformation}
----------------

-   [[ ​ ]{.icon} http://www.w3.org/](http://www.w3.org/){.ext-link} ---
    World Wide Web Consortium
-   [[ ​ ]{.icon}
    http://www.w3.org/MarkUp/](http://www.w3.org/MarkUp/){.ext-link} ---
    HTML Markup Home Page

------------------------------------------------------------------------

See also: [WikiProcessors](WikiProcessors){.wiki} ,
[WikiFormatting](WikiFormatting){.wiki} ,
[WikiRestructuredText](WikiRestructuredText){.wiki}
