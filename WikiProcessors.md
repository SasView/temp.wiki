Wiki Processors
===============

Processors are [WikiMacros](WikiMacros) designed to provide alternative markup formats for the [Wiki engine](TracWiki) . Processors can be thought of as *macro functions to process user-edited text* .

Wiki processors can be used in any Wiki text throughout Trac, for various different purposes, like:

-   [syntax highlighting](WikiProcessors#CodeHighlightingSupport) or for rendering text verbatim,
-   rendering [Wiki markup inside a context](WikiProcessors#HTMLrelated) , like inside \<div\> blocks or \<span\> or within \<td\> or \<th\> table cells,
-   using an alternative markup syntax, like [raw HTML](WikiHtml) and [Restructured Text](WikiRestructuredText) , or [​textile](http://www.textism.com/tools/textile/)

Using Processors
----------------

To use a processor on a block of text, first delimit the lines using a Wiki *code block* :

    {{{
    The lines
    that should be processed...
    }}}

Immediately after the `     {{{    ` or on the line just below, add `     #!    ` followed by the *processor name* .

    {{{
    #!processorname
    The lines
    that should be processed...
    }}}

This is the \"shebang\" notation, familiar to most UNIX users.

Besides their content, some Wiki processors can also accept *parameters* , which are then given as `     key=value    ` pairs after the processor name, on the same line. If `     value    ` has to contain space, as it\'s often the case for the style parameter, a quoted string can be used ( `     key="value with space"    ` ).

As some processors are meant to process Wiki markup, it\'s quite possible to *nest* processor blocks. You may want to indent the content of nested blocks for increased clarity, this extra indentation will be ignored when processing the content.

Examples
--------

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><blockquote><p>Example 1: Inserting raw HTML</p></blockquote></td><td></td></tr><tr class="even"><td><pre><code>{{{
#!html
&lt;h1 style=&quot;color: grey&quot;&gt;This is raw HTML&lt;/h1&gt;
}}}</code></pre></td><td><h1 id="this-is-raw-html">This is raw HTML</h1></td></tr><tr class="odd"><td><blockquote><p>Example 2: Highlighted Python code in a &lt;div&gt; block with custom style</p></blockquote></td><td></td></tr><tr class="even"><td><pre><code>{{{#!div style=&quot;background: #ffd; border: 3px ridge&quot;

This is an example of embedded &quot;code&quot; block:

  {{{
  #!python
  def hello():
      return &quot;world&quot;
  }}}

}}}</code></pre></td><td><p>This is an example of embedded &quot;code&quot; block:</p><pre><code>def hello():
    return &quot;world&quot;</code></pre></td></tr><tr class="odd"><td><blockquote><p>Example 3: Searching tickets from a wiki page, by keywords.</p></blockquote></td><td></td></tr><tr class="even"><td><pre><code>{{{
#!html
&lt;form action=&quot;/query&quot; method=&quot;get&quot;&gt;&lt;div&gt;
&lt;input type=&quot;text&quot; name=&quot;keywords&quot; value=&quot;~&quot; size=&quot;30&quot;/&gt;
&lt;input type=&quot;submit&quot; value=&quot;Search by Keywords&quot;/&gt;
&lt;!-- To control what fields show up use hidden fields
&lt;input type=&quot;hidden&quot; name=&quot;col&quot; value=&quot;id&quot;/&gt;
&lt;input type=&quot;hidden&quot; name=&quot;col&quot; value=&quot;summary&quot;/&gt;
&lt;input type=&quot;hidden&quot; name=&quot;col&quot; value=&quot;status&quot;/&gt;
&lt;input type=&quot;hidden&quot; name=&quot;col&quot; value=&quot;milestone&quot;/&gt;
&lt;input type=&quot;hidden&quot; name=&quot;col&quot; value=&quot;version&quot;/&gt;
&lt;input type=&quot;hidden&quot; name=&quot;col&quot; value=&quot;owner&quot;/&gt;
&lt;input type=&quot;hidden&quot; name=&quot;col&quot; value=&quot;priority&quot;/&gt;
&lt;input type=&quot;hidden&quot; name=&quot;col&quot; value=&quot;component&quot;/&gt;
--&gt;
&lt;/div&gt;&lt;/form&gt;
}}}</code></pre></td><td></td></tr></tbody></table>

Available Processors
--------------------

The following processors are included in the Trac distribution:

<table><tbody><tr class="odd"><td><strong><code>        #!default       </code></strong></td><td>Present the text verbatim in a preformatted text block. This is the same as specifying <em>no</em> processor name (and no <code>       #!      </code> )</td></tr><tr class="even"><td><strong><code>        #!comment       </code></strong></td><td>Do not process the text in this section (i.e. contents exist only in the plain text - not in the rendered page).</td></tr><tr class="odd"><td></td><td></td></tr><tr class="even"><td><strong>HTML related</strong></td><td></td></tr><tr class="odd"><td><strong><code>        #!html       </code></strong></td><td>Insert custom HTML in a wiki page.</td></tr><tr class="even"><td><strong><code>        #!htmlcomment       </code></strong></td><td>Insert an HTML comment in a wiki page ( <em>since 0.12</em> ).</td></tr><tr class="odd"><td></td><td>Note that <code>       #!html      </code> blocks have to be <em>self-contained</em> , i.e. you can't start an HTML element in one block and close it later in a second block. Use the following processors for achieving a similar effect.</td></tr><tr class="even"><td><strong><code>        #!div       </code></strong></td><td>Wrap an arbitrary Wiki content inside a &lt;div&gt; element ( <em>since 0.11</em> ).</td></tr><tr class="odd"><td><strong><code>        #!span       </code></strong></td><td>Wrap an arbitrary Wiki content inside a &lt;span&gt; element ( <em>since 0.11</em> ).</td></tr><tr class="even"><td><strong><code>        #!td       </code></strong></td><td>Wrap an arbitrary Wiki content inside a &lt;td&gt; element ( <em>since 0.12</em> )</td></tr><tr class="odd"><td><strong><code>        #!th       </code></strong></td><td>Wrap an arbitrary Wiki content inside a &lt;th&gt; element ( <em>since 0.12</em> )</td></tr><tr class="even"><td><strong><code>        #!tr       </code></strong></td><td>Can optionally be used for wrapping <code>       #!td      </code> and <code>       #!th      </code> blocks, either for specifying row attributes of better visual grouping ( <em>since 0.12</em> )</td></tr><tr class="odd"><td></td><td>See <a href="WikiHtml">WikiHtml</a> for example usage and more details about these processors.</td></tr><tr class="even"><td></td><td></td></tr><tr class="odd"><td><strong>Other Markups</strong></td><td></td></tr><tr class="even"><td><strong><code>        #!rst       </code></strong></td><td>Trac support for Restructured Text. See <a href="WikiRestructuredText">WikiRestructuredText</a> .</td></tr><tr class="odd"><td><strong><code>        #!textile       </code></strong></td><td>Supported if <a href="http://cheeseshop.python.org/pypi/textile">​Textile</a> is installed. See <a href="http://www.textism.com/tools/textile/">​a Textile reference</a> .</td></tr><tr class="even"><td></td><td></td></tr><tr class="odd"><td><strong>Code Highlighting Support</strong></td><td></td></tr><tr class="even"><td><strong><code>        #!c       </code></strong><br />
<strong><code>        #!cpp       </code></strong> (C++)<br />
<strong><code>        #!python       </code></strong><br />
<strong><code>        #!perl       </code></strong><br />
<strong><code>        #!ruby       </code></strong><br />
<strong><code>        #!php       </code></strong><br />
<strong><code>        #!asp       </code></strong><br />
<strong><code>        #!java       </code></strong><br />
<strong><code>        #!js       </code></strong> (Javascript)<br />
<strong><code>        #!sql       </code></strong><br />
<strong><code>        #!xml       </code></strong> (XML or HTML)<br />
<strong><code>        #!sh       </code></strong> (Bourne/Bash shell)<br />
<strong>etc.</strong><br />
</td><td>Trac includes processors to provide inline syntax highlighting for source code in various languages.<br />
<br />
Trac relies on external software packages for syntax coloring, like <a href="http://pygments.org">​Pygments</a> .<br />
<br />
See <a href="TracSyntaxColoring">TracSyntaxColoring</a> for information about which languages are supported and how to enable support for more languages.</td></tr><tr class="odd"><td></td><td></td></tr></tbody></table>

Using the MIME type as processor, it is possible to syntax-highlight the same languages that are supported when browsing source code.

<table><colgroup><col style="width: 100%" /></colgroup><thead><tr class="header"><th><strong>MIME Type Processors</strong></th></tr></thead><tbody><tr class="odd"><td><p>Some examples:</p><pre><code>{{{
#!text/html
&lt;h1&gt;text&lt;/h1&gt;
}}}</code></pre></td></tr><tr class="even"><td><pre><code>{{{
#!diff
--- Version 55
+++ Version 56
@@ -115,8 +115,9 @@
     name=&#39;TracHelloWorld&#39;, version=&#39;1.0&#39;,
     packages=find_packages(exclude=[&#39;*.tests*&#39;]),
-    entry_points = &quot;&quot;&quot;
-        [trac.plugins]
-        helloworld = myplugs.helloworld
-    &quot;&quot;&quot;,
+    entry_points = {
+        &#39;trac.plugins&#39;: [
+            &#39;helloworld = myplugs.helloworld&#39;,
+        ],
+    },
 )
}}}</code></pre></td></tr></tbody></table>

For more processor macros developed and/or contributed by users, visit:

-   [​ProcessorBazaar](http://trac.edgewall.org/intertrac/ProcessorBazaar "ProcessorBazaar in Trac project trac")
-   [​MacroBazaar](http://trac.edgewall.org/intertrac/MacroBazaar "MacroBazaar in Trac project trac")
-   [​Trac Hacks](http://trac-hacks.org) community site

Developing processors is no different from Wiki macros. In fact they work the same way, only the usage syntax differs. See [WikiMacros\#DevelopingCustomMacros](WikiMacros#DevelopingCustomMacros) for more information.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [WikiMacros](WikiMacros) , [WikiHtml](WikiHtml) , [WikiRestructuredText](WikiRestructuredText) , [TracSyntaxColoring](TracSyntaxColoring) , [WikiFormatting](WikiFormatting) , [TracGuide](TracGuide)
