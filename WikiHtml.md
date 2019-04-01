Using HTML in Wiki Text
=======================

Trac supports inserting HTML into any wiki context, accomplished using the `     #!html    ` [WikiProcessor](WikiProcessors) .

However a constraint is that this HTML has to be well-formed. In particular you can\'t insert a start tag in an `     #!html    ` block, resume normal wiki text and insert the corresponding end tag in a second `     #!html    ` block.

Fortunately, for creating styled \<div\>s, \<span\>s or even complex tables containing arbitrary Wiki text, there\'s a powerful alternative: use of dedicated `     #!div    ` , `     #!span    ` and `     #!table    ` , `     #!tr    ` , `     #!td    ` and `     #!th    ` blocks.

Those Wiki processors are built-in, and does not require installing any additional packages.

How to use `     #!html    `
----------------------------

To inform the wiki engine that a block of text should be treated as HTML, use the *html* processor.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{
#!html
&lt;h1 style=&quot;text-align: right; color: blue&quot;&gt;HTML Test&lt;/h1&gt;
}}}</code></pre></td><td><h1 id="html-test">HTML Test</h1></td></tr></tbody></table>

Note that Trac sanitizes your HTML code before displaying it. That means that if you try to use potentially dangerous constructs such as Javascript event handlers, those will be removed from the output.

Since 0.11, the filtering is done by Genshi, and as such, the produced output will be a well-formed fragment of HTML. As noted above in the introduction, this mean that you can no longer use two HTML blocks, one for opening a \<div\>, the second for closing it, in order to wrap arbitrary wiki text. The new way to wrap any wiki content inside a \<div\> is to use the `     #!div    ` Wiki processor.

How to use `     #!div    ` and `     #!span    `
-------------------------------------------------

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{
#!div class=&quot;important&quot; 
**important** is a predefined class.
}}}</code></pre><pre><code>{{{
#!div style=&quot;border: 1pt dotted; margin: 1em&quot;
**wikipage** is another predefined class that will 
be used when no class is specified.
}}}</code></pre><pre><code>{{{
#!div class=&quot;compact&quot; style=&quot;border: 1pt dotted; margin: 1em&quot;
**compact** is another predefined class reducing
the padding within the `&lt;div&gt;` to a minimum.
}}}</code></pre><pre><code>{{{
#!div class=&quot;wikipage compact&quot; style=&quot;border: 1pt dotted&quot;
Classes can be combined (here **wikipage** and **compact**)
which results in this case in reduced //vertical// 
padding but there&#39;s still some horizontal space for coping
with headings.
}}}</code></pre><pre><code>{{{
#!div class=&quot;&quot; style=&quot;border: 1pt dotted; margin: 1em&quot;
Explicitly specifying no classes is //not// the same
as specifying no class attribute, as this will remove
the //wikipage// default class.
}}}</code></pre></td><td><p><strong>important</strong> is a predefined class.</p><p><strong>wikipage</strong> is another predefined class that will be used when no class is specified.</p><p><strong>compact</strong> is another predefined class reducing the padding within the <code>        &lt;div&gt;       </code> to a minimum.</p><p>Classes can be combined (here <strong>wikipage</strong> and <strong>compact</strong> ) which results in this case in reduced <em>vertical</em> padding but there's still some horizontal space for coping with headings.</p><p>Explicitly specifying no classes is <em>not</em> the same as specifying no class attribute, as this will remove the <em>wikipage</em> default class.</p></td></tr></tbody></table>

Note that the contents of a `     #!div    ` block are contained in one or more paragraphs, which have a non-zero top and bottom margin. This leads to the top and bottom padding in the example above. To remove the top and bottom margin of the contents, add the `     compact    ` class to the `     #!div    ` . Another predefined class besides `     wikipage    ` and `     compact    ` is `     important    ` , which can be used to make a paragraph stand out. Extra CSS classes can be defined via the `     site/style.css    ` file for example, see [TracInterfaceCustomization\#SiteAppearance](TracInterfaceCustomization#SiteAppearance) .

For spans, you should rather use the Macro call syntax:

<table><colgroup><col style="width: 100%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th></tr></thead><tbody><tr class="odd"><td><pre><code>Hello 
[[span(&#39;&#39;WORLD&#39;&#39; (click [#anchor here]), style=color: green; font-size: 120%, id=anchor)]]!</code></pre></td></tr><tr class="even"><td>Display</td></tr><tr class="odd"><td><blockquote><p>Hello <em>WORLD</em> (click <a href="WikiHtml#anchor">here</a> )!</p></blockquote></td></tr></tbody></table>

How to use `     #!td    ` and other table related processors
-------------------------------------------------------------

`     #!td    ` or `     #!th    ` processors are actually the main ones, for creating table data and header cells, respectively. The other processors `     #!table    ` and `     #!tr    ` are not required for introducing a table structure, as `     #!td    ` and `     #!th    ` will do this automatically. The `     |-    ` row separator can be used to start a new row when needed, but some may prefer to use a `     #!tr    ` block for that, as this introduces a more formal grouping and offers the possibility to use an extra level of indentation. The main purpose of the `     #!table    ` and `     #!tr    ` is to give the possibility to specify HTML attributes, like *style* or *valign* to these elements.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>Simple 2x2 table with rich content:
{{{#!th align=left
 - Left
 - Header
}}}
{{{#!th align=left
 - Right
 - Header
}}}
|----------------------------------
{{{#!td style=&quot;background: #ffd&quot;
 - Left
 - Content
}}}
{{{#!td style=&quot;vertical-align: top&quot;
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
#!table style=&quot;border:none;text-align:center;margin:auto&quot;
  {{{#!tr ====================================
    {{{#!th style=&quot;border: none&quot;
    Left header
    }}}
    {{{#!th style=&quot;border: none&quot;
    Right header
    }}}
  }}}
  {{{#!tr ==== style=&quot;border: 1px dotted grey&quot;
    {{{#!td style=&quot;border: none&quot;
    1.1
    }}}
    {{{#!td style=&quot;border: none&quot;
    1.2
    }}}
  }}}
  {{{#!tr ====================================
    {{{#!td style=&quot;border: none&quot;
    2.1
    }}}
    {{{#!td
    2.2
    }}}
  }}}
}}}

</code></pre></td><td><p>Simple 2x2 table with rich content:</p><table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th><ul><li>Left</li><li>Header</li></ul></th><th><ul><li>Right</li><li>Header</li></ul></th></tr></thead><tbody><tr class="odd"><td><ul><li>Left</li><li>Content</li></ul></td><td><p>RightContent</p></td></tr><tr class="even"><td>… and this can be mixed</td><td>with pipe-based cells</td></tr><tr class="odd"><td><p>Pick the style the more appropriate to your content</p><p>See <a href="WikiFormatting#Tables">WikiFormatting#Tables</a> for details on the pipe-based table syntax.</p></td><td></td></tr></tbody></table><p>If one needs to add some attributes to the table itself…</p><table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th><p>Left header</p></th><th><p>Right header</p></th></tr></thead><tbody><tr class="odd"><td><p>1.1</p></td><td><p>1.2</p></td></tr><tr class="even"><td><p>2.1</p></td><td><p>2.2</p></td></tr></tbody></table></td></tr></tbody></table>

Note that by default tables are assigned the \"wiki\" CSS class, which gives a distinctive look to the header cells and a default border to the table and cells (as can be seen for the tables on this page). By removing this class ( `     #!table class=""    ` ), one regains complete control on the table presentation. In particular, neither the table, the rows nor the cells will have a border, so this is a more effective way to get such an effect than having to specify a `     style="border: no"    ` parameter everywhere.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{#!table class=&quot;&quot;
||  0||  1||  2||
|| 10|| 20|| 30||
|| 11|| 22|| 33||
||||||=  numbers  =||
}}}</code></pre></td><td><table><tbody><tr class="odd"><td>0</td><td>1</td><td>2</td></tr><tr class="even"><td>10</td><td>20</td><td>30</td></tr><tr class="odd"><td>11</td><td>22</td><td>33</td></tr><tr class="even"><td>numbers</td><td></td><td></td></tr></tbody></table></td></tr></tbody></table>

Other classes can be specified as alternatives (remember that you can define your own in [site/style.css](TracInterfaceCustomization#SiteAppearance) ).

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{#!table class=&quot;listing&quot;
||  0||  1||  2||
|| 10|| 20|| 30||
|| 11|| 22|| 33||
||||||=  numbers  =||
}}}</code></pre></td><td><table><tbody><tr class="odd"><td>0</td><td>1</td><td>2</td></tr><tr class="even"><td>10</td><td>20</td><td>30</td></tr><tr class="odd"><td>11</td><td>22</td><td>33</td></tr><tr class="even"><td>numbers</td><td></td><td></td></tr></tbody></table></td></tr></tbody></table>

HTML comments
-------------

HTML comments are stripped from the output of the `     html    ` processor. To add an HTML comment to a wiki page, use the `     htmlcomment    ` processor (available since 0.12). For example, the following code block:

<table><colgroup><col style="width: 100%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{
#!htmlcomment
This block is translated to an HTML comment.
It can contain &lt;tags&gt; and &amp;entities; that will not be escaped in the output.
}}}</code></pre></td></tr><tr class="even"><td>Display</td></tr><tr class="odd"><td><pre><code>&lt;!--
This block is translated to an HTML comment.
It can contain &lt;tags&gt; and &amp;entities; that will not be escaped in the output.
--&gt;</code></pre></td></tr></tbody></table>

Please note that the character sequence \" `     --    ` \" is not allowed in HTML comments, and will generate a rendering error.

More Information
----------------

-   [​http://www.w3.org/](http://www.w3.org/) --- World Wide Web Consortium
-   [​http://www.w3.org/MarkUp/](http://www.w3.org/MarkUp/) --- HTML Markup Home Page

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [WikiProcessors](WikiProcessors) , [WikiFormatting](WikiFormatting) , [WikiRestructuredText](WikiRestructuredText)
