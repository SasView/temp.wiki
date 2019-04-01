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

Wiki markup is a core feature in Trac, tightly integrating all the other parts of Trac into a flexible and powerful whole.

Trac has a built in small and powerful wiki rendering engine. This wiki engine implements an ever growing subset of the commands from other popular Wikis, especially [​MoinMoin](http://moinmo.in/) and [​WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac") .

This page will give you an in-depth explanation of the wiki markup available anywhere [WikiFormatting](WikiFormatting) is allowed.

The *Cheat sheet* below gives you a quick overview for the most common syntax, each link in the *Category* column will lead you to the more detailed explanation later in this page.

A few other wiki pages present the advanced features of the Trac wiki markup in more depth:

-   [TracLinks](TracLinks) covers all the possible ways to refer precisely to any Trac resource or parts thereof,
-   [WikiPageNames](WikiPageNames) talks about the various names a wiki page can take, [CamelCase](CamelCase) or not
-   [WikiMacros](WikiMacros) lists the macros available for generating dynamic content,
-   [WikiProcessors](WikiProcessors) and [WikiHtml](WikiHtml) details how parts of the wiki text can be processed in special ways

Cheat sheet
-----------

<table><colgroup><col style="width: 33%" /><col style="width: 33%" /><col style="width: 33%" /></colgroup><thead><tr class="header"><th><strong>Category</strong></th><th><strong>Wiki Markup</strong></th><th><strong>Display</strong></th></tr></thead><tbody><tr class="odd"><td><p><a href="WikiFormatting#FontStyles">Font Styles</a></p></td><td><code>       '''bold'''      </code> , <code>       ''italic''      </code> , <code>       '''''Wikipedia style'''''      </code></td><td><strong>bold</strong> , <em>italic</em> , <strong><em>Wikipedia style</em></strong></td></tr><tr class="even"><td><code>       `monospaced (''other markup ignored'')`      </code></td><td><code>       monospaced (''other markup ignored'')      </code></td><td></td></tr><tr class="odd"><td><code>       **bold**      </code> , <code>       //italic//      </code> , <code>       **//!WikiCreole style//**      </code></td><td><strong>bold</strong> , <em>italic</em> , <strong><em>WikiCreole style</em></strong></td><td></td></tr><tr class="even"><td><a href="WikiFormatting#Headings">Headings</a></td><td><pre><code>== Level 2 ==
=== Level 3 ^([#hn note])^</code></pre></td><td><h2 id="level-2">Level 2</h2><h3 id="level-3-note">Level 3 <sup>( <a href="WikiFormatting#hn">note</a> )</sup></h3></td></tr><tr class="odd"><td><a href="WikiFormatting#Paragraphs">Paragraphs</a></td><td><pre><code>First paragraph
on multiple lines.

Second paragraph.</code></pre></td><td><p>First paragraph on multiple lines.</p><p>Second paragraph.</p></td></tr><tr class="even"><td><a href="WikiFormatting#Lists">Lists</a></td><td><pre><code>* bullets list
  on multiple lines
  1. nested list
    a. different numbering 
       styles</code></pre></td><td><ul><li>bullets list on multiple lines<ol><li>nested list<ol><li>different numbering styles</li></ol></li></ol></li></ul></td></tr><tr class="odd"><td><p><a href="WikiFormatting#DefinitionLists">Definition Lists</a></p></td><td><pre><code> term:: definition on
        multiple lines</code></pre></td><td><dl><dt> term </dt><dd>definition on multiple lines</dd></dl></td></tr><tr class="even"><td><a href="WikiFormatting#PreformattedText">Preformatted Text</a></td><td><pre><code>{{{
multiple lines, &#39;&#39;no wiki&#39;&#39;
      white space respected
}}}</code></pre></td><td><pre><code>multiple lines, &#39;&#39;no wiki&#39;&#39;
      white space respected</code></pre></td></tr><tr class="odd"><td><a href="WikiFormatting#Blockquotes">Blockquotes</a></td><td><pre><code>  if there&#39;s some leading
  space the text is quoted</code></pre></td><td><blockquote><p>if there's some leading space the text is quoted</p></blockquote></td></tr><tr class="even"><td><a href="WikiFormatting#DiscussionCitations">Discussion Citations</a></td><td><pre><code>&gt;&gt; ... (I said)
&gt; (he replied)</code></pre></td><td><blockquote><blockquote><p>… (I said)</p></blockquote><p>(he replied)</p></blockquote></td></tr><tr class="odd"><td><a href="WikiFormatting#Tables">Tables</a></td><td><pre><code>||= Table Header =|| Cell ||
||||  (details below)  ||</code></pre></td><td><table><tbody><tr class="odd"><td>Table Header</td><td>Cell</td></tr><tr class="even"><td>(details below)</td><td></td></tr></tbody></table></td></tr><tr class="even"><td><p><a href="WikiFormatting#Links">Links</a></p></td><td><code>       http://trac.edgewall.org      </code></td><td><a href="http://trac.edgewall.org">​http://trac.edgewall.org</a></td></tr><tr class="odd"><td><code>       WikiFormatting (CamelCase)      </code></td><td><a href="WikiFormatting">WikiFormatting</a> ( <a href="CamelCase">CamelCase</a> )</td><td></td></tr><tr class="even"><td><p><a href="WikiFormatting#TracLinks">TracLinks</a></p></td><td><code>       wiki:WikiFormatting      </code> , <code>       wiki:&quot;WikiFormatting&quot;      </code></td><td><a href="WikiFormatting">wiki:WikiFormatting</a> , <a href="WikiFormatting">wiki:&quot;WikiFormatting&quot;</a></td></tr><tr class="odd"><td><code>       #1 (ticket)      </code> , <code>       [1] (changeset)      </code> , <code>       {1} (report)      </code></td><td><a href="http://trac.sasview.org/ticket/1" title="defect: fittingview: pdf should be disabled on linux (closed: fixed)">#1</a> (ticket), <span>[1]</span> (changeset), <a href="http://trac.sasview.org/report/1">{1}</a> (report)</td><td></td></tr><tr class="even"><td><code>       ticket:1, ticket:1#comment:1      </code></td><td><a href="http://trac.sasview.org/ticket/1" title="defect: fittingview: pdf should be disabled on linux (closed: fixed)">ticket:1</a> , <a href="http://trac.sasview.org/ticket/1#comment:1" title="defect: fittingview: pdf should be disabled on linux (closed: fixed)">ticket:1#comment:1</a></td><td></td></tr><tr class="odd"><td><code>       Ticket [ticket:1]      </code> , <code>       [ticket:1 ticket one]      </code></td><td>Ticket <a href="http://trac.sasview.org/ticket/1" title="defect: fittingview: pdf should be disabled on linux (closed: fixed)">1</a> , <a href="http://trac.sasview.org/ticket/1" title="defect: fittingview: pdf should be disabled on linux (closed: fixed)">ticket one</a></td><td></td></tr><tr class="even"><td><code>       Ticket [[ticket:1]]      </code> , <code>       [[ticket:1|ticket one]]      </code></td><td>Ticket <a href="http://trac.sasview.org/ticket/1" title="defect: fittingview: pdf should be disabled on linux (closed: fixed)">1</a> , <a href="http://trac.sasview.org/ticket/1" title="defect: fittingview: pdf should be disabled on linux (closed: fixed)">ticket one</a></td><td></td></tr><tr class="odd"><td><p><a href="WikiFormatting#SettingAnchors">Setting Anchors</a></p></td><td><code>       [=#point1 (1)] First...      </code></td><td>(1) First…</td></tr><tr class="even"><td><code>       see [#point1 (1)]      </code></td><td>see <a href="WikiFormatting#point1">(1)</a></td><td></td></tr><tr class="odd"><td><p><a href="WikiFormatting#Escaping">Escaping Markup</a></p></td><td><code>       !'' doubled quotes      </code></td><td>'' doubled quotes</td></tr><tr class="even"><td><code>       !wiki:WikiFormatting      </code> , <code>       !WikiFormatting      </code></td><td>wiki:WikiFormatting, WikiFormatting</td><td></td></tr><tr class="odd"><td><code>       `      </code> <code>       {{{-}}}      </code> <code>       `      </code> <code>       triple curly brackets      </code></td><td><code>       {{{-}}}      </code> triple curly brackets</td><td></td></tr><tr class="even"><td><a href="WikiFormatting#Images">Images</a></td><td><code>       [[Image(      </code> <em>link</em> <code>       )]]      </code></td><td><a href="http://trac.sasview.org/chrome/site/../common/trac_logo_mini.png"></a></td></tr><tr class="odd"><td><p><a href="WikiFormatting#Macros">Macros</a></p></td><td><code>       [[MacroList(*)]]      </code></td><td><em>(short list of all available macros)</em></td></tr><tr class="even"><td><code>       [[Image?]]      </code></td><td><em>(help for the Image macro)</em></td><td></td></tr><tr class="odd"><td><a href="WikiFormatting#Processors">Processors</a></td><td><pre><code>{{{
#!div style=&quot;font-size: 80%&quot;
Code highlighting:
  {{{#!python
  hello = lambda: &quot;world&quot;
  }}}
}}}</code></pre></td><td><p>Code highlighting:</p><pre><code>hello = lambda: &quot;world&quot;</code></pre></td></tr><tr class="even"><td><a href="WikiFormatting#Comments">Comments</a></td><td><pre><code>{{{#!comment
Note to Editors: ...
}}}</code></pre></td><td></td></tr><tr class="odd"><td><a href="WikiFormatting#Miscellaneous">Miscellaneous</a></td><td><pre><code>Line [[br]] break 
Line \\ break
----</code></pre></td><td><p>Line<br />
break Line<br />
break</p><hr /></td></tr></tbody></table>

Font Styles
-----------

The Trac wiki supports the following font styles:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code> * &#39;&#39;&#39;bold&#39;&#39;&#39;, 
   &#39;&#39;&#39; triple quotes !&#39;&#39;&#39; 
   can be bold too if prefixed by ! &#39;&#39;&#39;, 
 * &#39;&#39;italic&#39;&#39;
 * &#39;&#39;&#39;&#39;&#39;bold italic&#39;&#39;&#39;&#39;&#39; or &#39;&#39;italic and
   &#39;&#39;&#39; italic bold &#39;&#39;&#39; &#39;&#39;
 * __underline__
 * {{{monospace}}} or `monospace`
   (hence `{{{` or {{{`}}} quoting)
 * ~~strike-through~~
 * ^superscript^ 
 * ,,subscript,,
 * **also bold**, //italic as well//, 
   and **&#39;&#39; bold italic **&#39;&#39; //(since 0.12)//</code></pre></td><td><ul><li><strong>bold</strong> , <strong>triple quotes ''' can be bold too if prefixed by !</strong> ,</li><li><em>italic</em></li><li><strong><em>bold italic</em></strong> or <em>italic and <strong>italic bold</strong></em></li><li>underline</li><li><code>         monospace        </code> or <code>         monospace        </code> (hence <code>         {{{        </code> or <code>         `        </code> quoting)</li><li>strike-through</li><li><sup>superscript</sup></li><li><sub>subscript</sub></li><li><strong>also bold</strong> , <em>italic as well</em> , and <strong><em>bold italic</em></strong> <em></em> <em>(since 0.12)</em></li></ul></td></tr></tbody></table>

Notes:

-   `      {{{...}}}     ` and ``       `...`      `` commands not only select a monospace font, but also treat their content as verbatim text, meaning that no further wiki processing is done on this text.
-   `      !     ` tells wiki parser to not take the following characters as wiki format, so pay attention to put a space after !, e.g. when ending bold.
-   all the font styles marks have to be used in opening/closing pairs, and they must nest properly (in particular, an `      ''     ` italic can\'t be paired with a `      //     ` one, and `      '''     ` can\'t be paired with `      **     ` )

Headings
--------

You can create heading by starting a line with one up to six *equal* characters (\"=\") followed by a single space and the headline text.

The headline text can be followed by the same number of \"=\" characters, but this is no longer mandatory.

Finally, the heading might optionally be followed by an explicit id. If not, an implicit but nevertheless readable id will be generated.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>= Heading =
== Subheading
=== About &#39;&#39;this&#39;&#39; ===
=== Explicit id === #using-explicit-id-in-heading
== Subheading #sub2</code></pre></td><td><h1 id="heading">Heading</h1><h2 id="subheading">Subheading</h2><h3 id="about-this">About <em>this</em></h3><h3 id="explicit-id">Explicit id</h3><h2 id="subheading-1">Subheading</h2></td></tr></tbody></table>

Paragraphs
----------

A new text paragraph is created whenever two blocks of text are separated by one or more empty lines.

A forced line break can also be inserted, using:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>Line 1[[BR]]Line 2</code></pre><pre><code>Paragraph
one

Paragraph 
two</code></pre></td><td><blockquote><p>Line 1<br />
Line 2</p></blockquote><blockquote><p>Paragraph one</p></blockquote><blockquote><p>Paragraph two</p></blockquote></td></tr></tbody></table>

Lists
-----

The wiki supports both ordered/numbered and unordered lists.

Example:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code> * Item 1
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
 3. Item 3</code></pre></td><td><ul><li>Item 1<ul><li>Item 1.1<ul><li>Item 1.1.1</li><li>Item 1.1.2</li><li>Item 1.1.3</li></ul></li><li>Item 1.2</li></ul></li><li>Item 2</li></ul><ul><li>items can start at the beginning of a line and they can span multiple lines<ul><li>be careful though to continue the line with the appropriate indentation, otherwise</li></ul></li></ul><p>that will start a new paragraph…</p><ol><li>Item 1<ol><li>Item 1.a</li><li>Item 1.b<ol><li>Item 1.b.i</li><li>Item 1.b.ii</li></ol></li></ol></li><li>Item 2</li></ol><p>And numbered lists can also be restarted with an explicit number:</p><ol><li>Item 3</li></ol></td></tr></tbody></table>

Definition Lists
----------------

The wiki also supports definition lists.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code> llama::
   some kind of mammal, with hair
 ppython::
   some kind of reptile, without hair
   (can you spot the typo?)</code></pre></td><td><dl><dt> llama </dt><dd>some kind of mammal, with hair</dd><dt> ppython </dt><dd>some kind of reptile, without hair (can you spot the typo?)</dd></dl></td></tr></tbody></table>

Note that you need a space in front of the defined term.

Preformatted Text
-----------------

Block containing preformatted text are suitable for source code snippets, notes and examples. Use three *curly braces* wrapped around the text to define a block quote. The curly braces need to be on a separate line.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{
def HelloWorld():
    print &#39;&#39;&#39;Hello World&#39;&#39;&#39;
}}}</code></pre></td><td><pre><code>def HelloWorld():
    print &#39;&#39;&#39;Hello World&#39;&#39;&#39;</code></pre></td></tr></tbody></table>

Note that this kind of block is also used for selecting lines that should be processed through [WikiProcessors](WikiProcessors) .

Blockquotes
-----------

In order to mark a paragraph as blockquote, indent that paragraph with two spaces.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>Paragraph
  This text is a quote from someone else.</code></pre></td><td><p>Paragraph</p><blockquote><p>This text is a quote from someone else.</p></blockquote></td></tr></tbody></table>

Discussion Citations
--------------------

To delineate a citation in an ongoing discussion thread, such as the ticket comment area, e-mail-like citation marks (\"\>\", \"\>\>\", etc.) may be used.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>&gt;&gt; Someone&#39;s original text
&gt; Someone else&#39;s reply text
&gt;  - which can be any kind of Wiki markup
My reply text</code></pre></td><td><blockquote><blockquote><p>Someone's original text</p></blockquote><p>Someone else's reply text</p><ul><li>which can be any kind of Wiki markup</li></ul></blockquote><p>My reply text</p></td></tr></tbody></table>

Tables
------

### Simple Tables

Simple tables can be created like this:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>||Cell 1||Cell 2||Cell 3||
||Cell 4||Cell 5||Cell 6||</code></pre></td><td><table><tbody><tr class="odd"><td>Cell 1</td><td>Cell 2</td><td>Cell 3</td></tr><tr class="even"><td>Cell 4</td><td>Cell 5</td><td>Cell 6</td></tr></tbody></table></td></tr></tbody></table>

Cell headings can be specified by wrapping the content in a pair of \'=\' characters. Note that the \'=\' characters have to stick to the cell separators, like this:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>||        ||= stable =||= latest =||
||= 0.10 =||  0.10.5  || 0.10.6dev||
||= 0.11 =||  0.11.6  || 0.11.7dev||</code></pre></td><td><table><tbody><tr class="odd"><td></td><td>stable</td><td>latest</td></tr><tr class="even"><td>0.10</td><td>0.10.5</td><td>0.10.6dev</td></tr><tr class="odd"><td>0.11</td><td>0.11.6</td><td>0.11.7dev</td></tr></tbody></table></td></tr></tbody></table>

Finally, specifying an empty cell means that the next non empty cell will span the empty cells. For example:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>|| 1 || 2 || 3 ||
|||| 1-2 || 3 ||
|| 1 |||| 2-3 ||
|||||| 1-2-3 ||</code></pre></td><td><table><tbody><tr class="odd"><td>1</td><td>2</td><td>3</td></tr><tr class="even"><td>1-2</td><td>3</td><td></td></tr><tr class="odd"><td>1</td><td>2-3</td><td></td></tr><tr class="even"><td>1-2-3</td><td></td><td></td></tr></tbody></table></td></tr></tbody></table>

Note that if the content of a cell \"sticks\" to one side of the cell and only one, then the text will be aligned on that side. Example:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>||=Text =||= Numbers =||
||left align    ||        1.0||
||  center      ||        4.5||
||      right align||     4.5||
|| default alignment ||   2.5||
||default||         2.5||
||  default ||      2.5||
|| default ||       2.5||</code></pre></td><td><table><thead><tr class="header"><th>Text</th><th>Numbers</th></tr></thead><tbody><tr class="odd"><td>left align</td><td>1.0</td></tr><tr class="even"><td>center</td><td>4.5</td></tr><tr class="odd"><td>right align</td><td>4.5</td></tr><tr class="even"><td>default alignment</td><td>2.5</td></tr><tr class="odd"><td>default</td><td>2.5</td></tr><tr class="even"><td>default</td><td>2.5</td></tr><tr class="odd"><td>default</td><td>2.5</td></tr></tbody></table></td></tr></tbody></table>

If contrary to the example above, the cells in your table contain more text, it might be convenient to spread a table row over multiple lines of markup. The `     \    ` character placed at the end of a line after a cell separator tells Trac to not start a new row for the cells on the next line.

<table><colgroup><col style="width: 100%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th></tr></thead><tbody><tr class="odd"><td><pre><code>|| this is column 1 [http://trac.edgewall.org/newticket new ticket] || \
|| this is column 2 [http://trac.edgewall.org/roadmap the road ahead] || \
|| that&#39;s column 3 and last one ||</code></pre></td></tr><tr class="even"><td>Display</td></tr><tr class="odd"><td><table><tbody><tr class="odd"><td>this is column 1 <a href="http://trac.edgewall.org/newticket">​new ticket</a></td><td>this is column 2 <a href="http://trac.edgewall.org/roadmap">​the road ahead</a></td><td>that's column 3 and last one</td></tr></tbody></table></td></tr></tbody></table>

### Complex Tables

If the possibilities offered by the simple \"pipe\"-based markup for tables described above are not enough for your needs, you can create more elaborated tables by using [WikiProcessor based tables](http://trac.sasview.org/wiki/WikiFormatting#Processors-example-tables) .

Links
-----

Hyperlinks are automatically created for [WikiPageNames](WikiPageNames) and URLs. WikiPageLinks can be disabled by prepending an exclamation mark \"!\" character, such as `     !WikiPageLink    ` .

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>TitleIndex, http://www.edgewall.com/, !NotAlink</code></pre></td><td><p><a href="TitleIndex">TitleIndex</a> , <a href="http://www.edgewall.com/">​http://www.edgewall.com/</a> , NotAlink</p></td></tr></tbody></table>

Links can be given a more descriptive title by writing the link followed by a space and a title and all this inside square brackets. If the descriptive title is omitted, then the explicit prefix is discarded, unless the link is an external link. This can be useful for wiki pages not adhering to the [WikiPageNames](WikiPageNames) convention.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code> * [http://www.edgewall.com Edgewall Software]
 * [wiki:TitleIndex Title Index] 
 * [wiki:TitleIndex] 
 * [wiki:ISO9000]</code></pre></td><td><ul><li><a href="http://www.edgewall.com">​Edgewall Software</a></li><li><a href="TitleIndex">Title Index</a></li><li><a href="TitleIndex">TitleIndex</a></li><li><a href="ISO9000">ISO9000?</a></li></ul></td></tr></tbody></table>

Following the [​WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac") trend, the descriptive title can also be specified by writing the link followed by a pipe (\'\|\') and a title and all this inside *double* square brackets.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><tbody><tr class="odd"><td><pre><code> * [[http://www.edgewall.com|Edgewall Software]]
 * [[wiki:TitleIndex|Title Index]]
   or even [[TitleIndex|Title Index]]
 * [[wiki:TitleIndex]]
   &#39;&#39;&#39; but not ![[TitleIndex]]! &#39;&#39;&#39;
 * [[ISO9000]]</code></pre></td><td><ul><li><a href="http://www.edgewall.com">​Edgewall Software</a></li><li><a href="TitleIndex">Title Index</a> or even <a href="TitleIndex">Title Index</a></li><li><a href="TitleIndex">TitleIndex</a> <strong>but not [[TitleIndex]]!</strong></li><li><a href="ISO9000">ISO9000?</a></li></ul></td></tr></tbody></table>

**Note** : the [​WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac") style for links is quick to type and certainly looks familiar as it\'s the one used on Wikipedia and in many other wikis. Unfortunately it conflicts with the syntax for [macros](WikiFormatting#Macros) . So in the rare case when you need to refer to a page which is named after a macro (typical examples being [TitleIndex](TitleIndex) , [InterTrac](InterTrac) and [InterWiki](InterWiki) ), by writing `     [[TitleIndex]]    ` you will actually call the macro instead of linking to the page.

Trac Links
----------

Wiki pages can link directly to other parts of the Trac system. Pages can refer to tickets, reports, changesets, milestones, source files and other Wiki pages using the following notations:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code> * Tickets: #1 or ticket:1
 * Reports: {1} or report:1
 * Changesets: r1, [1] or changeset:1
 * ...
 * targeting other Trac instances, 
   so called InterTrac links:
   - Tickets: #Trac1 or Trac:ticket:1
   - Changesets: [Trac1] or Trac:changeset:1</code></pre></td><td><ul><li>Tickets: <a href="http://trac.sasview.org/ticket/1" title="defect: fittingview: pdf should be disabled on linux (closed: fixed)">#1</a> or <a href="http://trac.sasview.org/ticket/1" title="defect: fittingview: pdf should be disabled on linux (closed: fixed)">ticket:1</a></li><li>Reports: <a href="http://trac.sasview.org/report/1">{1}</a> or <a href="http://trac.sasview.org/report/1">report:1</a></li><li>Changesets: <span>r1</span> , <span>[1]</span> or <span>changeset:1</span></li><li>…</li><li>targeting other Trac instances, so called <a href="InterTrac">InterTrac</a> links:<ul><li>Tickets: #Trac1 or Trac:ticket:1</li><li>Changesets: [Trac1] or Trac:changeset:1</li></ul></li></ul></td></tr></tbody></table>

There are many more flavors of Trac links, see [TracLinks](TracLinks) for more in-depth information and a reference for all the default link resolvers.

Setting Anchors
---------------

An anchor, or more correctly speaking, an [​anchor name](http://www.w3.org/TR/REC-html40/struct/links.html#h-12.2.1) can be added explicitly at any place in the Wiki page, in order to uniquely identify a position in the document:

    [=#point1]

This syntax was chosen to match the format for explicitly naming the header id [documented above](WikiFormatting#Headings) . For example:

    == Long title == #title

It\'s also very close to the syntax for the corresponding link to that anchor:

    [#point1]

Optionally, a label can be given to the anchor:

    [[=#point1 '''Point 1''']]

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>[#point2 jump to the second point]

...

Point2:  [=#point2] Jump here</code></pre></td><td><blockquote><p><a href="WikiFormatting#point2">jump to the second point</a></p></blockquote><blockquote><p>…</p></blockquote><blockquote><p>Point2: Jump here</p></blockquote></td></tr></tbody></table>

For more complex anchors (e.g. when a custom title is wanted), one can use the Span macro, e.g. `     [[span(id=point2, class=wikianchor, title=Point 2, ^(2)^)]]    ` .

Escaping Links, [WikiPageNames](WikiPageNames) and other Markup
---------------------------------------------------------------

You may avoid making hyperlinks out of [TracLinks](TracLinks) by preceding an expression with a single \"!\" (exclamation mark).

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code> !NoHyperLink
 !#42 is not a link</code></pre><pre><code>Various forms of escaping for list markup:
 `-` escaped minus sign \\
 ``1. escaped number  \\
 {{{*}}} escaped asterisk sign</code></pre></td><td><blockquote><p>NoHyperLink #42 is not a link</p></blockquote><p>Various forms of escaping for list markup:</p><blockquote><p><code>         -        </code> escaped minus sign<br />
<code>        </code> 1. escaped number<br />
<code>         *        </code> escaped asterisk sign</p></blockquote></td></tr></tbody></table>

Images
------

Urls ending with `     .png    ` , `     .gif    ` or `     .jpg    ` are no longer automatically interpreted as image links, and converted to `     <img>    ` tags.

You now have to use the \[\[Image\]\] macro. The simplest way to include an image is to upload it as attachment to the current page, and put the filename in a macro call like `     [[Image(picture.gif)]]    ` .

In addition to the current page, it is possible to refer to other resources:

-   `      [[Image(wiki:WikiFormatting:picture.gif)]]     ` (referring to attachment on another page)
-   `      [[Image(ticket:1:picture.gif)]]     ` (file attached to a ticket)
-   `      [[Image(htdocs:picture.gif)]]     ` (referring to a file inside the [environment](TracEnvironment) `      htdocs     ` directory)
-   `      [[Image(source:/trunk/trac/htdocs/trac_logo_mini.png)]]     ` (a file in repository)

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>[[Image(htdocs:../common/trac_logo_mini.png)]]</code></pre></td><td><p><a href="http://trac.sasview.org/chrome/site/../common/trac_logo_mini.png"></a></p></td></tr></tbody></table>

See [WikiMacros](WikiMacros) for further documentation on the `     [[Image()]]    ` macro, which has several useful options ( `     title=    ` , `     link=    ` , etc.)

Macros
------

Macros are *custom functions* to insert dynamic content in a page.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>[[RecentChanges(Trac,3)]]</code></pre></td><td><h3 id="oct-5-2016">Oct 5, 2016</h3><ul><li><a href="TracNavigation">TracNavigation</a> ( <a href="http://trac.sasview.org/wiki/TracNavigation?action=diff&amp;version=4">diff</a> )</li><li><a href="TracIni">TracIni</a> ( <a href="http://trac.sasview.org/wiki/TracIni?action=diff&amp;version=4">diff</a> )</li><li><a href="TracModPython">TracModPython</a> ( <a href="http://trac.sasview.org/wiki/TracModPython?action=diff&amp;version=3">diff</a> )</li></ul></td></tr></tbody></table>

See [WikiMacros](WikiMacros) for more information, and a list of installed macros.

The detailed help for a specific macro can also be obtained more directly by appending a \"?\" to the macro name.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>[[MacroList?]]</code></pre></td><td><h3 id="macrolist"><code>        [[MacroList]]       </code></h3><p>Display a list of all installed Wiki macros, including documentation if available.</p><p>Optionally, the name of a specific macro can be provided as an argument. In that case, only the documentation for that macro will be rendered.</p><p>Note that this macro will not be able to display the documentation of macros if the <code>        PythonOptimize       </code> option is enabled for mod_python!</p></td></tr></tbody></table>

Processors
----------

Trac supports alternative markup formats using [WikiProcessors](WikiProcessors) . For example, processors are used to write pages in [reStructuredText](WikiRestructuredText) or [HTML](WikiHtml) .

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><blockquote><p>Example 1: HTML</p></blockquote></td><td></td></tr><tr class="even"><td><pre><code>{{{
#!html
&lt;h1 style=&quot;text-align: right; color: blue&quot;&gt;
 HTML Test
&lt;/h1&gt;
}}}</code></pre></td><td><h1 id="html-test">HTML Test</h1></td></tr><tr class="odd"><td><blockquote><p>Example 2: Code Highlighting</p></blockquote></td><td></td></tr><tr class="even"><td><pre><code>{{{
#!python
class Test:

    def __init__(self):
        print &quot;Hello World&quot;
if __name__ == &#39;__main__&#39;:
   Test()
}}}</code></pre></td><td><pre><code>class Test:
    def __init__(self):
        print &quot;Hello World&quot;
if __name__ == &#39;__main__&#39;:
   Test()</code></pre></td></tr><tr class="odd"><td><blockquote><p>Example 3: Complex Tables</p></blockquote></td><td></td></tr><tr class="even"><td><pre><code>{{{#!th rowspan=4 align=justify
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
  {{{#!td style=&quot;background: #eef&quot;
  || must be at the third level now... ||
  }}}
}}}
|----------------
{{{#!td
Even when you don&#39;t have complex markup,
this form of table cells can be convenient
to write content on multiple lines.
}}}</code></pre></td><td><table><colgroup><col style="width: 100%" /></colgroup><thead><tr class="header"><th><p>With the <code>           #td          </code> and <code>           #th          </code> processors, table cells can contain any content:</p></th></tr></thead><tbody><tr class="odd"><td><ul><li>lists</li><li>embedded tables</li><li>simple multiline content</li></ul></td></tr><tr class="even"><td><p>As processors can be easily nested, so can be tables:</p><table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><tbody><tr class="odd"><td><p>Example:</p></td><td><table><tbody><tr class="odd"><td>must be at the third level now…</td></tr></tbody></table></td></tr></tbody></table></td></tr><tr class="odd"><td><p>Even when you don't have complex markup, this form of table cells can be convenient to write content on multiple lines.</p></td></tr></tbody></table></td></tr></tbody></table>

See [WikiProcessors](WikiProcessors) for more information.

Comments
--------

Comments can be added to the plain text. These will not be rendered and will not display in any other format than plain text.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>Nothing to
{{{
#!comment
Your comment for editors here
}}}
see ;-)</code></pre></td><td><blockquote><p>Nothing to</p><p>see</p></blockquote></td></tr></tbody></table>

Miscellaneous
-------------

An horizontal line can be used to separated different parts of your page:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>Four or more dashes will be replaced 
by an horizontal line (&lt;HR&gt;)
----
See?</code></pre></td><td><p>Four or more dashes will be replaced by an horizontal line (&lt;HR&gt;)</p><hr /><p>See?</p></td></tr><tr class="even"><td><pre><code>&quot;macro&quot; style [[br]] line break</code></pre></td><td><p>&quot;macro&quot; style<br />
line break</p></td></tr><tr class="odd"><td><pre><code>!WikiCreole style \\ line\\break</code></pre></td><td><p>WikiCreole style<br />
line<br />
break</p></td></tr></tbody></table>
