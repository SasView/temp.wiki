Using HTML in Wiki Text
=======================

Trac supports inserting HTML into any wiki context, accomplished using
the `     #!html    ` [WikiProcessor](WikiProcessors) .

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

How to use `     #!html    `
----------------------------

To inform the wiki engine that a block of text should be treated as
HTML, use the *html* processor.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     {{{                           | HTML Test                         |
|     #!html                        | =========                         |
|     <h1 style="text-align: right; |                                   |
|  color: blue">HTML Test</h1>      |                                   |
|     }}}                           |                                   |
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

How to use `     #!div    ` and `     #!span    `
-------------------------------------------------

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     {{{                           | **important** is a predefined     |
|     #!div class="important"       | class.                            |
|     **important** is a predefined |                                   |
|  class.                           | **wikipage** is another           |
|     }}}                           | predefined class that will be     |
|                                   | used when no class is specified.  |
|     {{{                           |                                   |
|     #!div style="border: 1pt dott | **compact** is another predefined |
| ed; margin: 1em"                  | class reducing the padding within |
|     **wikipage** is another prede | the `        <div>       ` to a   |
| fined class that will             | minimum.                          |
|     be used when no class is spec |                                   |
| ified.                            | Classes can be combined (here     |
|     }}}                           | **wikipage** and **compact** )    |
|                                   | which results in this case in     |
|     {{{                           | reduced *vertical* padding but    |
|     #!div class="compact" style=" | there\'s still some horizontal    |
| border: 1pt dotted; margin: 1em"  | space for coping with headings.   |
|     **compact** is another predef |                                   |
| ined class reducing               | Explicitly specifying no classes  |
|     the padding within the `<div> | is *not* the same as specifying   |
| ` to a minimum.                   | no class attribute, as this will  |
|     }}}                           | remove the *wikipage* default     |
|                                   | class.                            |
|     {{{                           |                                   |
|     #!div class="wikipage compact |                                   |
| " style="border: 1pt dotted"      |                                   |
|     Classes can be combined (here |                                   |
|  **wikipage** and **compact**)    |                                   |
|     which results in this case in |                                   |
|  reduced //vertical//             |                                   |
|     padding but there's still som |                                   |
| e horizontal space for coping     |                                   |
|     with headings.                |                                   |
|     }}}                           |                                   |
|                                   |                                   |
|     {{{                           |                                   |
|     #!div class="" style="border: |                                   |
|  1pt dotted; margin: 1em"         |                                   |
|     Explicitly specifying no clas |                                   |
| ses is //not// the same           |                                   |
|     as specifying no class attrib |                                   |
| ute, as this will remove          |                                   |
|     the //wikipage// default clas |                                   |
| s.                                |                                   |
|     }}}                           |                                   |
+-----------------------------------+-----------------------------------+

Note that the contents of a `     #!div    ` block are contained in one
or more paragraphs, which have a non-zero top and bottom margin. This
leads to the top and bottom padding in the example above. To remove the
top and bottom margin of the contents, add the `     compact    ` class
to the `     #!div    ` . Another predefined class besides
`     wikipage    ` and `     compact    ` is `     important    ` ,
which can be used to make a paragraph stand out. Extra CSS classes can
be defined via the `     site/style.css    ` file for example, see
[TracInterfaceCustomization\#SiteAppearance](TracInterfaceCustomization#SiteAppearance)
.

For spans, you should rather use the Macro call syntax:

+-----------------------------------------------------------------------+
| Wiki Markup                                                           |
+=======================================================================+
|     Hello                                                             |
|     [[span(''WORLD'' (click [#anchor here]), style=color: green; font |
| -size: 120%, id=anchor)]]!                                            |
+-----------------------------------------------------------------------+
| Display                                                               |
+-----------------------------------------------------------------------+
| > Hello *WORLD* (click [here](WikiHtml#anchor) )!                     |
+-----------------------------------------------------------------------+

How to use `     #!td    ` and other table related processors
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

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     Simple 2x2 table with rich co | Simple 2x2 table with rich        |
| ntent:                            | content:                          |
|     {{{#!th align=left            |                                   |
|      - Left                       | +--------------+--------------+   |
|      - Header                     | | -   Left     | -   Right    |   |
|     }}}                           | | -   Header   | -   Header   |   |
|     {{{#!th align=left            | +==============+==============+   |
|      - Right                      | | -   Left     | RightContent |   |
|      - Header                     | | -   Content  |              |   |
|     }}}                           | +--------------+--------------+   |
|     |---------------------------- | | ... and this | with         |   |
| ------                            | | can be mixed | pipe-based   |   |
|     {{{#!td style="background: #f | |              | cells        |   |
| fd"                               | +--------------+--------------+   |
|      - Left                       | | Pick the     |              |   |
|      - Content                    | | style the    |              |   |
|     }}}                           | | more         |              |   |
|     {{{#!td style="vertical-align | | appropriate  |              |   |
| : top"                            | | to your      |              |   |
|     !RightContent                 | | content      |              |   |
|     }}}                           | |              |              |   |
|     |---------------------------- | | See          |              |   |
| ------                            | | [WikiFormatt |              |   |
|     || ... and this can be mixed| | | ing\#Tables] |              |   |
| |\                                | | (WikiFormatt |              |   |
|     ||with pipe-based cells ||    | | ing#Tables)  |              |   |
|     {{{#!td colspan=2             | | for details  |              |   |
|     Pick the style the more appro | | on the       |              |   |
| priate                            | | pipe-based   |              |   |
|     to your content               | | table        |              |   |
|                                   | | syntax.      |              |   |
|     See WikiFormatting#Tables for | +--------------+--------------+   |
|  details                          |                                   |
|     on the pipe-based table synta | If one needs to add some          |
| x.                                | attributes to the table itself... |
|     }}}                           |                                   |
|                                   | +--------------+--------------+   |
|     If one needs to add some      | | Left header  | Right header |   |
|     attributes to the table itsel | +==============+==============+   |
| f...                              | | 1.1          | 1.2          |   |
|                                   | +--------------+--------------+   |
|     {{{                           | | 2.1          | 2.2          |   |
|     #!table style="border:none;te | +--------------+--------------+   |
| xt-align:center;margin:auto"      |                                   |
|       {{{#!tr =================== |                                   |
| =================                 |                                   |
|         {{{#!th style="border: no |                                   |
| ne"                               |                                   |
|         Left header               |                                   |
|         }}}                       |                                   |
|         {{{#!th style="border: no |                                   |
| ne"                               |                                   |
|         Right header              |                                   |
|         }}}                       |                                   |
|       }}}                         |                                   |
|       {{{#!tr ==== style="border: |                                   |
|  1px dotted grey"                 |                                   |
|         {{{#!td style="border: no |                                   |
| ne"                               |                                   |
|         1.1                       |                                   |
|         }}}                       |                                   |
|         {{{#!td style="border: no |                                   |
| ne"                               |                                   |
|         1.2                       |                                   |
|         }}}                       |                                   |
|       }}}                         |                                   |
|       {{{#!tr =================== |                                   |
| =================                 |                                   |
|         {{{#!td style="border: no |                                   |
| ne"                               |                                   |
|         2.1                       |                                   |
|         }}}                       |                                   |
|         {{{#!td                   |                                   |
|         2.2                       |                                   |
|         }}}                       |                                   |
|       }}}                         |                                   |
|     }}}                           |                                   |
+-----------------------------------+-----------------------------------+

Note that by default tables are assigned the \"wiki\" CSS class, which
gives a distinctive look to the header cells and a default border to the
table and cells (as can be seen for the tables on this page). By
removing this class ( `     #!table class=""    ` ), one regains
complete control on the table presentation. In particular, neither the
table, the rows nor the cells will have a border, so this is a more
effective way to get such an effect than having to specify a
`     style="border: no"    ` parameter everywhere.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     {{{#!table class=""           | +---------+----+----+             |
|     ||  0||  1||  2||             | | 0       | 1  | 2  |             |
|     || 10|| 20|| 30||             | +---------+----+----+             |
|     || 11|| 22|| 33||             | | 10      | 20 | 30 |             |
|     ||||||=  numbers  =||         | +---------+----+----+             |
|     }}}                           | | 11      | 22 | 33 |             |
|                                   | +---------+----+----+             |
|                                   | | numbers |    |    |             |
|                                   | +---------+----+----+             |
+-----------------------------------+-----------------------------------+

Other classes can be specified as alternatives (remember that you can
define your own in
[site/style.css](TracInterfaceCustomization#SiteAppearance) ).

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     {{{#!table class="listing"    | +---------+----+----+             |
|     ||  0||  1||  2||             | | 0       | 1  | 2  |             |
|     || 10|| 20|| 30||             | +---------+----+----+             |
|     || 11|| 22|| 33||             | | 10      | 20 | 30 |             |
|     ||||||=  numbers  =||         | +---------+----+----+             |
|     }}}                           | | 11      | 22 | 33 |             |
|                                   | +---------+----+----+             |
|                                   | | numbers |    |    |             |
|                                   | +---------+----+----+             |
+-----------------------------------+-----------------------------------+

HTML comments
-------------

HTML comments are stripped from the output of the `     html    `
processor. To add an HTML comment to a wiki page, use the
`     htmlcomment    ` processor (available since 0.12). For example,
the following code block:

+-----------------------------------------------------------------------+
| Wiki Markup                                                           |
+=======================================================================+
|     {{{                                                               |
|     #!htmlcomment                                                     |
|     This block is translated to an HTML comment.                      |
|     It can contain <tags> and &entities; that will not be escaped in  |
| the output.                                                           |
|     }}}                                                               |
+-----------------------------------------------------------------------+
| Display                                                               |
+-----------------------------------------------------------------------+
|     <!--                                                              |
|     This block is translated to an HTML comment.                      |
|     It can contain <tags> and &entities; that will not be escaped in  |
| the output.                                                           |
|     -->                                                               |
+-----------------------------------------------------------------------+

Please note that the character sequence \" `     --    ` \" is not
allowed in HTML comments, and will generate a rendering error.

More Information
----------------

-   [​http://www.w3.org/](http://www.w3.org/) --- World Wide Web
    Consortium
-   [​http://www.w3.org/MarkUp/](http://www.w3.org/MarkUp/) --- HTML
    Markup Home Page

------------------------------------------------------------------------

See also: [WikiProcessors](WikiProcessors) ,
[WikiFormatting](WikiFormatting) ,
[WikiRestructuredText](WikiRestructuredText)
