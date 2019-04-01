[WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki} {#WikiFormatting}
====================================================================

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
-   [Wiki Formatting](http://trac.sasview.org/wiki/WikiFormatting){.False}
-   [Timeline](http://trac.sasview.org/wiki/TracTimeline){.False}
-   [Repository Browser](http://trac.sasview.org/wiki/TracBrowser){.False}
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

Wiki markup is a core feature in Trac, tightly integrating all the other parts of Trac into a flexible and powerful whole.

Trac has a built in small and powerful wiki rendering engine. This wiki engine implements an ever growing subset of the commands from other popular Wikis, especially [[​]{.icon}MoinMoin](http://moinmo.in/){.ext-link} and [[​]{.icon}WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac"){.ext-link}.

This page will give you an in-depth explanation of the wiki markup available anywhere [WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki} is allowed.

The *Cheat sheet* below gives you a quick overview for the most common syntax, each link in the *Category* column will lead you to the more detailed explanation later in this page.

A few other wiki pages present the advanced features of the Trac wiki markup in more depth:

-   [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} covers all the possible ways to refer precisely to any Trac resource or parts thereof,
-   [WikiPageNames](http://trac.sasview.org/wiki/WikiPageNames){.wiki} talks about the various names a wiki page can take, [CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki} or not
-   [WikiMacros](http://trac.sasview.org/wiki/WikiMacros){.wiki} lists the macros available for generating dynamic content,
-   [WikiProcessors](http://trac.sasview.org/wiki/WikiProcessors){.wiki} and [WikiHtml](http://trac.sasview.org/wiki/WikiHtml){.wiki} details how parts of the wiki text can be processed in special ways

Cheat sheet {#Cheatsheet}
-----------

**Category**

**Wiki Markup**

**Display**

[Font Styles](http://trac.sasview.org/wiki/WikiFormatting#FontStyles){.wiki}

`'''bold'''`, `''italic''`, `'''''Wikipedia style'''''`

**bold**, *italic*, ***Wikipedia style***

`` `monospaced (''other markup ignored'')` ``

`monospaced (''other markup ignored'')`

`**bold**`, `//italic//`, `**//!WikiCreole style//**`

**bold**, *italic*, ***WikiCreole style***

[Headings](http://trac.sasview.org/wiki/WikiFormatting#Headings){.wiki}

``` {.wiki}
== Level 2 ==
=== Level 3 ^([#hn note])^
```

Level 2 {#Level2}
-------

### Level 3 ^([note](http://trac.sasview.org/wiki/WikiFormatting#hn){.wiki})^ {#Level3note}

[Paragraphs](http://trac.sasview.org/wiki/WikiFormatting#Paragraphs){.wiki}

``` {.wiki}
First paragraph
on multiple lines.

Second paragraph.
```

First paragraph on multiple lines.

Second paragraph.

[Lists](http://trac.sasview.org/wiki/WikiFormatting#Lists){.wiki}

``` {.wiki}
* bullets list
  on multiple lines
  1. nested list
    a. different numbering 
       styles
```

-   bullets list on multiple lines
    1.  nested list
        1.  different numbering styles

[Definition Lists](http://trac.sasview.org/wiki/WikiFormatting#DefinitionLists){.wiki}

``` {.wiki}
 term:: definition on
        multiple lines
```

term
:   definition on multiple lines

[Preformatted Text](http://trac.sasview.org/wiki/WikiFormatting#PreformattedText){.wiki}

``` {.wiki}
{{{
multiple lines, ''no wiki''
      white space respected
}}}
```

``` {.wiki}
multiple lines, ''no wiki''
      white space respected
```

[Blockquotes](http://trac.sasview.org/wiki/WikiFormatting#Blockquotes){.wiki}

``` {.wiki}
  if there's some leading
  space the text is quoted
```

> if there\'s some leading space the text is quoted

[Discussion Citations](http://trac.sasview.org/wiki/WikiFormatting#DiscussionCitations){.wiki}

``` {.wiki}
>> ... (I said)
> (he replied)
```

> > ... (I said)
>
> (he replied)

[Tables](http://trac.sasview.org/wiki/WikiFormatting#Tables){.wiki}

``` {.wiki}
||= Table Header =|| Cell ||
||||  (details below)  ||
```

Table Header

Cell

(details below)

[Links](http://trac.sasview.org/wiki/WikiFormatting#Links){.wiki}

`http://trac.edgewall.org`

[[​]{.icon}http://trac.edgewall.org](http://trac.edgewall.org){.ext-link}

`WikiFormatting (CamelCase)`

[WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki} ([CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki})

[TracLinks](http://trac.sasview.org/wiki/WikiFormatting#TracLinks){.wiki}

`wiki:WikiFormatting`, `wiki:"WikiFormatting"`

[wiki:WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki}, [wiki:\"WikiFormatting\"](http://trac.sasview.org/wiki/WikiFormatting){.wiki}

`#1 (ticket)`, `[1] (changeset)`, `{1} (report)`

[\#1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)"){.closed .ticket} (ticket), [\[1\]]{.missing .changeset} (changeset), [{1}](http://trac.sasview.org/report/1){.report} (report)

`ticket:1, ticket:1#comment:1`

[ticket:1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)"){.closed .ticket}, [ticket:1\#comment:1](http://trac.sasview.org/ticket/1#comment:1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)"){.closed .ticket}

`Ticket [ticket:1]`, `[ticket:1 ticket one]`

Ticket [1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)"){.closed .ticket}, [ticket one](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)"){.closed .ticket}

`Ticket [[ticket:1]]`, `[[ticket:1|ticket one]]`

Ticket [1](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)"){.closed .ticket}, [ticket one](http://trac.sasview.org/ticket/1 "defect: fittingview: pdf should be disabled on linux (closed: fixed)"){.closed .ticket}

[Setting Anchors](http://trac.sasview.org/wiki/WikiFormatting#SettingAnchors){.wiki}

`[=#point1 (1)] First...`

[(1)]{#point1 .wikianchor} First...

`see [#point1 (1)]`

see [(1)](http://trac.sasview.org/wiki/WikiFormatting#point1){.wiki}

[Escaping Markup](http://trac.sasview.org/wiki/WikiFormatting#Escaping){.wiki}

`!'' doubled quotes`

\'\' doubled quotes

`!wiki:WikiFormatting`, `!WikiFormatting`

wiki:WikiFormatting, WikiFormatting

`` ` ```{{{-}}}``` ` ``` triple curly brackets`

`{{{-}}}` triple curly brackets

[Images](http://trac.sasview.org/wiki/WikiFormatting#Images){.wiki}

`[[Image(`*link*`)]]`

[![trac\_logo\_mini.png](http://trac.sasview.org/chrome/site/../common/trac_logo_mini.png "trac_logo_mini.png")](http://trac.sasview.org/chrome/site/../common/trac_logo_mini.png)

[Macros](http://trac.sasview.org/wiki/WikiFormatting#Macros){.wiki}

`[[MacroList(*)]]`

*(short list of all available macros)*

`[[Image?]]`

*(help for the Image macro)*

[Processors](http://trac.sasview.org/wiki/WikiFormatting#Processors){.wiki}

``` {.wiki}
{{{
#!div style="font-size: 80%"
Code highlighting:
  {{{#!python
  hello = lambda: "world"
  }}}
}}}
```

::: {.wikipage style="font-size: 80%"}
Code highlighting:

::: {.code}
    hello = lambda: "world"
:::
:::

[Comments](http://trac.sasview.org/wiki/WikiFormatting#Comments){.wiki}

``` {.wiki}
{{{#!comment
Note to Editors: ...
}}}
```

[Miscellaneous](http://trac.sasview.org/wiki/WikiFormatting#Miscellaneous){.wiki}

``` {.wiki}
Line [[br]] break 
Line \\ break
----
```

Line\
break Line\
break

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Font Styles {#FontStyles}
-----------

The Trac wiki supports the following font styles:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code> * &#39;&#39;&#39;bold&#39;&#39;&#39;, 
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
   and **&#39;&#39; bold italic **&#39;&#39; //(since 0.12)//</code></pre></td><td><ul><li><strong>bold</strong>, <strong>triple quotes ''' can be bold too if prefixed by !</strong> ,</li><li><em>italic</em></li><li><strong><em>bold italic</em></strong> or <em>italic and <strong>italic bold</strong></em></li><li><span class="underline">underline</span></li><li><code>monospace</code> or <code>monospace</code> (hence <code>{{{</code> or <code>`</code> quoting)</li><li><del>strike-through</del></li><li><sup>superscript</sup></li><li><sub>subscript</sub></li><li><strong>also bold</strong>, <em>italic as well</em>, and <strong><em>bold italic</em></strong> <em></em> <em>(since 0.12)</em></li></ul></td></tr></tbody></table>

Notes:

-   `{{{...}}}` and `` `...` `` commands not only select a monospace font, but also treat their content as verbatim text, meaning that no further wiki processing is done on this text.
-   ` ! ` tells wiki parser to not take the following characters as wiki format, so pay attention to put a space after !, e.g. when ending bold.
-   all the font styles marks have to be used in opening/closing pairs, and they must nest properly (in particular, an `''` italic can\'t be paired with a `//` one, and `'''` can\'t be paired with `**`)

Headings {#Headings}
--------

You can create heading by starting a line with one up to six *equal* characters (\"=\") followed by a single space and the headline text.

[]{#hn .wikianchor} The headline text can be followed by the same number of \"=\" characters, but this is no longer mandatory.

Finally, the heading might optionally be followed by an explicit id. If not, an implicit but nevertheless readable id will be generated.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>= Heading =
== Subheading
=== About &#39;&#39;this&#39;&#39; ===
=== Explicit id === #using-explicit-id-in-heading
== Subheading #sub2</code></pre></td><td><div class="wikipage"><h1 id="Heading">Heading</h1><h2 id="Subheading">Subheading</h2><h3 id="Aboutthis">About <em>this</em></h3><h3 id="using-explicit-id-in-heading">Explicit id</h3><h2 id="sub2">Subheading</h2></div></td></tr></tbody></table>

Paragraphs {#Paragraphs}
----------

A new text paragraph is created whenever two blocks of text are separated by one or more empty lines.

A forced line break can also be inserted, using:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>Line 1[[BR]]Line 2</code></pre><pre class="wiki"><code>Paragraph
one

Paragraph 
two</code></pre></td><td><blockquote><p>Line 1<br />
Line 2</p></blockquote><blockquote><p>Paragraph one</p></blockquote><blockquote><p>Paragraph two</p></blockquote></td></tr></tbody></table>

Lists {#Lists}
-----

The wiki supports both ordered/numbered and unordered lists.

Example:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code> * Item 1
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
 3. Item 3</code></pre></td><td><ul><li>Item 1<ul><li>Item 1.1<ul><li>Item 1.1.1</li><li>Item 1.1.2</li><li>Item 1.1.3</li></ul></li><li>Item 1.2</li></ul></li><li>Item 2</li></ul><ul><li>items can start at the beginning of a line and they can span multiple lines<ul><li>be careful though to continue the line with the appropriate indentation, otherwise</li></ul></li></ul><p>that will start a new paragraph…</p><ol><li>Item 1<ol><li>Item 1.a</li><li>Item 1.b<ol><li>Item 1.b.i</li><li>Item 1.b.ii</li></ol></li></ol></li><li>Item 2</li></ol><p>And numbered lists can also be restarted with an explicit number:</p><ol start="3"><li>Item 3</li></ol></td></tr></tbody></table>

Definition Lists {#DefinitionLists}
----------------

The wiki also supports definition lists.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code> llama::
   some kind of mammal, with hair
 ppython::
   some kind of reptile, without hair
   (can you spot the typo?)</code></pre></td><td><dl><dt>llama</dt><dd>some kind of mammal, with hair</dd><dt>ppython</dt><dd>some kind of reptile, without hair (can you spot the typo?)</dd></dl></td></tr></tbody></table>

Note that you need a space in front of the defined term.

Preformatted Text {#PreformattedText}
-----------------

Block containing preformatted text are suitable for source code snippets, notes and examples. Use three *curly braces* wrapped around the text to define a block quote. The curly braces need to be on a separate line.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>{{{
def HelloWorld():
    print &#39;&#39;&#39;Hello World&#39;&#39;&#39;
}}}</code></pre></td><td><pre class="wiki"><code>def HelloWorld():
    print &#39;&#39;&#39;Hello World&#39;&#39;&#39;</code></pre></td></tr></tbody></table>

Note that this kind of block is also used for selecting lines that should be processed through [WikiProcessors](http://trac.sasview.org/wiki/WikiProcessors){.wiki}.

Blockquotes {#Blockquotes}
-----------

In order to mark a paragraph as blockquote, indent that paragraph with two spaces.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>Paragraph
  This text is a quote from someone else.</code></pre></td><td><p>Paragraph</p><blockquote><p>This text is a quote from someone else.</p></blockquote></td></tr></tbody></table>

Discussion Citations {#DiscussionCitations}
--------------------

To delineate a citation in an ongoing discussion thread, such as the ticket comment area, e-mail-like citation marks (\"\>\", \"\>\>\", etc.) may be used.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>&gt;&gt; Someone&#39;s original text
&gt; Someone else&#39;s reply text
&gt;  - which can be any kind of Wiki markup
My reply text</code></pre></td><td><blockquote><blockquote><p>Someone's original text</p></blockquote><p>Someone else's reply text</p><ul><li>which can be any kind of Wiki markup</li></ul></blockquote><p>My reply text</p></td></tr></tbody></table>

Tables {#Tables}
------

### Simple Tables {#SimpleTables}

Simple tables can be created like this:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>||Cell 1||Cell 2||Cell 3||
||Cell 4||Cell 5||Cell 6||</code></pre></td><td><table><tbody><tr class="odd"><td>Cell 1</td><td>Cell 2</td><td>Cell 3</td></tr><tr class="even"><td>Cell 4</td><td>Cell 5</td><td>Cell 6</td></tr></tbody></table></td></tr></tbody></table>

Cell headings can be specified by wrapping the content in a pair of \'=\' characters. Note that the \'=\' characters have to stick to the cell separators, like this:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>||        ||= stable =||= latest =||
||= 0.10 =||  0.10.5  || 0.10.6dev||
||= 0.11 =||  0.11.6  || 0.11.7dev||</code></pre></td><td><table><tbody><tr class="odd"><td style="text-align: center;"></td><td>stable</td><td>latest</td></tr><tr class="even"><td style="text-align: center;">0.10</td><td>0.10.5</td><td>0.10.6dev</td></tr><tr class="odd"><td style="text-align: center;">0.11</td><td>0.11.6</td><td>0.11.7dev</td></tr></tbody></table></td></tr></tbody></table>

Finally, specifying an empty cell means that the next non empty cell will span the empty cells. For example:

Wiki Markup

Display

``` {.wiki}
|| 1 || 2 || 3 ||
|||| 1-2 || 3 ||
|| 1 |||| 2-3 ||
|||||| 1-2-3 ||
```

1

2

3

1-2

3

1

2-3

1-2-3

Note that if the content of a cell \"sticks\" to one side of the cell and only one, then the text will be aligned on that side. Example:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>||=Text =||= Numbers =||
||left align    ||        1.0||
||  center      ||        4.5||
||      right align||     4.5||
|| default alignment ||   2.5||
||default||         2.5||
||  default ||      2.5||
|| default ||       2.5||</code></pre></td><td><table><thead><tr class="header"><th style="text-align: left;">Text</th><th style="text-align: right;">Numbers</th></tr></thead><tbody><tr class="odd"><td style="text-align: left;">left align</td><td style="text-align: right;">1.0</td></tr><tr class="even"><td style="text-align: left;">center</td><td style="text-align: right;">4.5</td></tr><tr class="odd"><td style="text-align: left;">right align</td><td style="text-align: right;">4.5</td></tr><tr class="even"><td style="text-align: left;">default alignment</td><td style="text-align: right;">2.5</td></tr><tr class="odd"><td style="text-align: left;">default</td><td style="text-align: right;">2.5</td></tr><tr class="even"><td style="text-align: left;">default</td><td style="text-align: right;">2.5</td></tr><tr class="odd"><td style="text-align: left;">default</td><td style="text-align: right;">2.5</td></tr></tbody></table></td></tr></tbody></table>

If contrary to the example above, the cells in your table contain more text, it might be convenient to spread a table row over multiple lines of markup. The `\` character placed at the end of a line after a cell separator tells Trac to not start a new row for the cells on the next line.

<table><colgroup><col style="width: 100%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>|| this is column 1 [http://trac.edgewall.org/newticket new ticket] || \
|| this is column 2 [http://trac.edgewall.org/roadmap the road ahead] || \
|| that&#39;s column 3 and last one ||</code></pre></td></tr><tr class="even"><td>Display</td></tr><tr class="odd"><td><table><tbody><tr class="odd"><td>this is column 1 <a href="http://trac.edgewall.org/newticket" class="ext-link"><span class="icon">​</span>new ticket</a></td><td>this is column 2 <a href="http://trac.edgewall.org/roadmap" class="ext-link"><span class="icon">​</span>the road ahead</a></td><td>that's column 3 and last one</td></tr></tbody></table></td></tr></tbody></table>

### Complex Tables {#ComplexTables}

If the possibilities offered by the simple \"pipe\"-based markup for tables described above are not enough for your needs, you can create more elaborated tables by using [WikiProcessor based tables](http://trac.sasview.org/wiki/WikiFormatting#Processors-example-tables){.wiki}.

Links {#Links}
-----

Hyperlinks are automatically created for [WikiPageNames](http://trac.sasview.org/wiki/WikiPageNames){.wiki} and URLs. WikiPageLinks can be disabled by prepending an exclamation mark \"!\" character, such as `!WikiPageLink`.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>TitleIndex, http://www.edgewall.com/, !NotAlink</code></pre></td><td><p><a href="http://trac.sasview.org/wiki/TitleIndex" class="wiki">TitleIndex</a>, <a href="http://www.edgewall.com/" class="ext-link"><span class="icon">​</span>http://www.edgewall.com/</a>, NotAlink</p></td></tr></tbody></table>

Links can be given a more descriptive title by writing the link followed by a space and a title and all this inside square brackets. If the descriptive title is omitted, then the explicit prefix is discarded, unless the link is an external link. This can be useful for wiki pages not adhering to the [WikiPageNames](http://trac.sasview.org/wiki/WikiPageNames){.wiki} convention.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code> * [http://www.edgewall.com Edgewall Software]
 * [wiki:TitleIndex Title Index] 
 * [wiki:TitleIndex] 
 * [wiki:ISO9000]</code></pre></td><td><ul><li><a href="http://www.edgewall.com" class="ext-link"><span class="icon">​</span>Edgewall Software</a></li><li><a href="http://trac.sasview.org/wiki/TitleIndex" class="wiki">Title Index</a></li><li><a href="http://trac.sasview.org/wiki/TitleIndex" class="wiki">TitleIndex</a></li><li><a href="http://trac.sasview.org/wiki/ISO9000" class="missing wiki">ISO9000?</a></li></ul></td></tr></tbody></table>

Following the [[​]{.icon}WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac"){.ext-link} trend, the descriptive title can also be specified by writing the link followed by a pipe (\'\|\') and a title and all this inside *double* square brackets.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><tbody><tr class="odd"><td><pre class="wiki"><code> * [[http://www.edgewall.com|Edgewall Software]]
 * [[wiki:TitleIndex|Title Index]]
   or even [[TitleIndex|Title Index]]
 * [[wiki:TitleIndex]]
   &#39;&#39;&#39; but not ![[TitleIndex]]! &#39;&#39;&#39;
 * [[ISO9000]]</code></pre></td><td><ul><li><a href="http://www.edgewall.com" class="ext-link"><span class="icon">​</span>Edgewall Software</a></li><li><a href="http://trac.sasview.org/wiki/TitleIndex" class="wiki">Title Index</a> or even <a href="http://trac.sasview.org/wiki/TitleIndex" class="wiki">Title Index</a></li><li><a href="http://trac.sasview.org/wiki/TitleIndex" class="wiki">TitleIndex</a> <strong>but not [[TitleIndex]]!</strong></li><li><a href="http://trac.sasview.org/wiki/ISO9000" class="missing wiki">ISO9000?</a></li></ul></td></tr></tbody></table>

**Note**: the [[​]{.icon}WikiCreole](http://trac.edgewall.org/intertrac/WikiCreole "WikiCreole in Trac project trac"){.ext-link} style for links is quick to type and certainly looks familiar as it\'s the one used on Wikipedia and in many other wikis. Unfortunately it conflicts with the syntax for [macros](http://trac.sasview.org/wiki/WikiFormatting#Macros){.wiki}. So in the rare case when you need to refer to a page which is named after a macro (typical examples being [TitleIndex](http://trac.sasview.org/wiki/TitleIndex){.wiki}, [InterTrac](http://trac.sasview.org/wiki/InterTrac){.wiki} and [InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki}), by writing `[[TitleIndex]]` you will actually call the macro instead of linking to the page.

Trac Links {#TracLinks}
----------

Wiki pages can link directly to other parts of the Trac system. Pages can refer to tickets, reports, changesets, milestones, source files and other Wiki pages using the following notations:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code> * Tickets: #1 or ticket:1
 * Reports: {1} or report:1
 * Changesets: r1, [1] or changeset:1
 * ...
 * targeting other Trac instances, 
   so called InterTrac links:
   - Tickets: #Trac1 or Trac:ticket:1
   - Changesets: [Trac1] or Trac:changeset:1</code></pre></td><td><ul><li>Tickets: <a href="http://trac.sasview.org/ticket/1" class="closed ticket" title="defect: fittingview: pdf should be disabled on linux (closed: fixed)">#1</a> or <a href="http://trac.sasview.org/ticket/1" class="closed ticket" title="defect: fittingview: pdf should be disabled on linux (closed: fixed)">ticket:1</a></li><li>Reports: <a href="http://trac.sasview.org/report/1" class="report">{1}</a> or <a href="http://trac.sasview.org/report/1" class="report">report:1</a></li><li>Changesets: <span class="missing changeset">r1</span>, <span class="missing changeset">[1]</span> or <span class="missing changeset">changeset:1</span></li><li>…</li><li>targeting other Trac instances, so called <a href="http://trac.sasview.org/wiki/InterTrac" class="wiki">InterTrac</a> links:<ul><li>Tickets: #Trac1 or Trac:ticket:1</li><li>Changesets: [Trac1] or Trac:changeset:1</li></ul></li></ul></td></tr></tbody></table>

There are many more flavors of Trac links, see [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} for more in-depth information and a reference for all the default link resolvers.

Setting Anchors {#SettingAnchors}
---------------

An anchor, or more correctly speaking, an [[​]{.icon}anchor name](http://www.w3.org/TR/REC-html40/struct/links.html#h-12.2.1){.ext-link} can be added explicitly at any place in the Wiki page, in order to uniquely identify a position in the document:

``` {.wiki}
[=#point1]
```

This syntax was chosen to match the format for explicitly naming the header id [documented above](http://trac.sasview.org/wiki/WikiFormatting#Headings){.wiki}. For example:

``` {.wiki}
== Long title == #title
```

It\'s also very close to the syntax for the corresponding link to that anchor:

``` {.wiki}
[#point1]
```

Optionally, a label can be given to the anchor:

``` {.wiki}
[[=#point1 '''Point 1''']]
```

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>[#point2 jump to the second point]

...

Point2:  [=#point2] Jump here</code></pre></td><td><blockquote><p><a href="http://trac.sasview.org/wiki/WikiFormatting#point2" class="wiki">jump to the second point</a></p></blockquote><blockquote><p>…</p></blockquote><blockquote><p>Point2: <span id="point2" class="wikianchor"></span> Jump here</p></blockquote></td></tr></tbody></table>

For more complex anchors (e.g. when a custom title is wanted), one can use the Span macro, e.g. `[[span(id=point2, class=wikianchor, title=Point 2, ^(2)^)]]`.

Escaping Links, [WikiPageNames](http://trac.sasview.org/wiki/WikiPageNames){.wiki} and other Markup {#Escaping}
---------------------------------------------------------------------------------------------------

You may avoid making hyperlinks out of [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} by preceding an expression with a single \"!\" (exclamation mark).

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code> !NoHyperLink
 !#42 is not a link</code></pre><pre class="wiki"><code>Various forms of escaping for list markup:
 `-` escaped minus sign \\
 ``1. escaped number  \\
 {{{*}}} escaped asterisk sign</code></pre></td><td><blockquote><p>NoHyperLink #42 is not a link</p></blockquote><p>Various forms of escaping for list markup:</p><blockquote><p><code>-</code> escaped minus sign<br />
<code></code>1. escaped number<br />
<code>*</code> escaped asterisk sign</p></blockquote></td></tr></tbody></table>

Images {#Images}
------

Urls ending with `.png`, `.gif` or `.jpg` are no longer automatically interpreted as image links, and converted to `<img>` tags.

You now have to use the \[\[Image\]\] macro. The simplest way to include an image is to upload it as attachment to the current page, and put the filename in a macro call like `[[Image(picture.gif)]]`.

In addition to the current page, it is possible to refer to other resources:

-   `[[Image(wiki:WikiFormatting:picture.gif)]]` (referring to attachment on another page)
-   `[[Image(ticket:1:picture.gif)]]` (file attached to a ticket)
-   `[[Image(htdocs:picture.gif)]]` (referring to a file inside the [environment](http://trac.sasview.org/wiki/TracEnvironment){.wiki} `htdocs` directory)
-   `[[Image(source:/trunk/trac/htdocs/trac_logo_mini.png)]]` (a file in repository)

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>[[Image(htdocs:../common/trac_logo_mini.png)]]</code></pre></td><td><p><a href="http://trac.sasview.org/chrome/site/../common/trac_logo_mini.png"><img src="http://trac.sasview.org/chrome/site/../common/trac_logo_mini.png" title="trac_logo_mini.png" alt="trac_logo_mini.png" /></a></p></td></tr></tbody></table>

See [WikiMacros](http://trac.sasview.org/wiki/WikiMacros){.wiki} for further documentation on the `[[Image()]]` macro, which has several useful options (`title=`, `link=`, etc.)

Macros {#Macros}
------

Macros are *custom functions* to insert dynamic content in a page.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>[[RecentChanges(Trac,3)]]</code></pre></td><td><div><h3 id="oct-5-2016">Oct 5, 2016</h3><ul><li><a href="http://trac.sasview.org/wiki/TracNavigation">TracNavigation</a> (<a href="http://trac.sasview.org/wiki/TracNavigation?action=diff&amp;version=4">diff</a>)</li><li><a href="http://trac.sasview.org/wiki/TracIni">TracIni</a> (<a href="http://trac.sasview.org/wiki/TracIni?action=diff&amp;version=4">diff</a>)</li><li><a href="http://trac.sasview.org/wiki/TracModPython">TracModPython</a> (<a href="http://trac.sasview.org/wiki/TracModPython?action=diff&amp;version=3">diff</a>)</li></ul></div></td></tr></tbody></table>

See [WikiMacros](http://trac.sasview.org/wiki/WikiMacros){.wiki} for more information, and a list of installed macros.

The detailed help for a specific macro can also be obtained more directly by appending a \"?\" to the macro name.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>[[MacroList?]]</code></pre></td><td><div class="trac-macrolist"><h3 id="MacroList-macro"><code>[[MacroList]]</code></h3><p>Display a list of all installed Wiki macros, including documentation if available.</p><p>Optionally, the name of a specific macro can be provided as an argument. In that case, only the documentation for that macro will be rendered.</p><p>Note that this macro will not be able to display the documentation of macros if the <code>PythonOptimize</code> option is enabled for mod_python!</p></div></td></tr></tbody></table>

Processors {#Processors}
----------

Trac supports alternative markup formats using [WikiProcessors](http://trac.sasview.org/wiki/WikiProcessors){.wiki}. For example, processors are used to write pages in [reStructuredText](http://trac.sasview.org/wiki/WikiRestructuredText){.wiki} or [HTML](http://trac.sasview.org/wiki/WikiHtml){.wiki}.

Wiki Markup

Display

> [Example 1:]{#Processors-example-html .wikianchor} HTML

``` {.wiki}
{{{
#!html
<h1 style="text-align: right; color: blue">
 HTML Test
</h1>
}}}
```

HTML Test {#html-test style="text-align: right; color: blue"}
=========

> [Example 2:]{#Processors-example-highlight .wikianchor} Code Highlighting

``` {.wiki}
{{{
#!python
class Test:

    def __init__(self):
        print "Hello World"
if __name__ == '__main__':
   Test()
}}}
```

::: {.code}
    class Test:
        def __init__(self):
            print "Hello World"
    if __name__ == '__main__':
       Test()
:::

> [Example 3:]{#Processors-example-tables .wikianchor} Complex Tables

``` {.wiki}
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
```

With the `#td` and `#th` processors, table cells can contain any content:

-   lists
-   embedded tables
-   simple multiline content

As processors can be easily nested, so can be tables:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><tbody><tr class="odd"><td><p>Example:</p></td><td><table><tbody><tr class="odd"><td>must be at the third level now…</td></tr></tbody></table></td></tr></tbody></table>

Even when you don\'t have complex markup, this form of table cells can be convenient to write content on multiple lines.

See [WikiProcessors](http://trac.sasview.org/wiki/WikiProcessors){.wiki} for more information.

Comments {#Comments}
--------

Comments can be added to the plain text. These will not be rendered and will not display in any other format than plain text.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>Nothing to
{{{
#!comment
Your comment for editors here
}}}
see ;-)</code></pre></td><td><blockquote><p>Nothing to</p><p>see <img src="http://trac.sasview.org/chrome/wikiextras-icons-16/smiley-wink.png" alt=";-)" /></p></blockquote></td></tr></tbody></table>

Miscellaneous {#Miscellaneous}
-------------

An horizontal line can be used to separated different parts of your page:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>Four or more dashes will be replaced 
by an horizontal line (&lt;HR&gt;)
----
See?</code></pre></td><td><p>Four or more dashes will be replaced by an horizontal line (&lt;HR&gt;)</p><hr /><p>See?</p></td></tr><tr class="even"><td><pre class="wiki"><code>&quot;macro&quot; style [[br]] line break</code></pre></td><td><p>&quot;macro&quot; style<br />
line break</p></td></tr><tr class="odd"><td><pre class="wiki"><code>!WikiCreole style \\ line\\break</code></pre></td><td><p>WikiCreole style<br />
line<br />
break</p></td></tr></tbody></table>
