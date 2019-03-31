\<html\>\<body\>\<h1 id=\"WikiProcessors\"\>Wiki Processors\</h1\>

Processors are [WikiMacros](WikiMacros) designed to provide alternative
markup formats for the [Wiki engine](TracWiki) . Processors can be
thought of as *macro functions to process user-edited text* .

Wiki processors can be used in any Wiki text throughout Trac, for
various different purposes, like:

-   [syntax highlighting](WikiProcessors#CodeHighlightingSupport) or for
    rendering text verbatim,
-   rendering [Wiki markup inside a context](WikiProcessors#HTMLrelated)
    , like inside \<div\> blocks or \<span\> or within \<td\> or \<th\>
    table cells,
-   using an alternative markup syntax, like [raw HTML](WikiHtml) and
    [Restructured Text](WikiRestructuredText) , or [\<span
    class=\"icon\"\>​\</span\>textile](http://www.textism.com/tools/textile/)

\<h2 id=\"UsingProcessors\"\>Using Processors\</h2\>

To use a processor on a block of text, first delimit the lines using a
Wiki *code block* :

    {{{
    The lines
    that should be processed...
    }}}

Immediately after the \<tt\>{{{\</tt\> or on the line just below, add
\<tt\>\#!\</tt\> followed by the *processor name* .

    {{{
    #!processorname
    The lines
    that should be processed...
    }}}

This is the \"shebang\" notation, familiar to most UNIX users.

Besides their content, some Wiki processors can also accept *parameters*
, which are then given as \<tt\>key=value\</tt\> pairs after the
processor name, on the same line. If \<tt\>value\</tt\> has to contain
space, as it\'s often the case for the style parameter, a quoted string
can be used (\<tt\>key=\"value with space\"\</tt\>).

As some processors are meant to process Wiki markup, it\'s quite
possible to *nest* processor blocks. You may want to indent the content
of nested blocks for increased clarity, this extra indentation will be
ignored when processing the content.

\<h2 id=\"Examples\"\>Examples\</h2\>

\<tbody\>

Wiki Markup

Display

> \<span class=\"underline\"\>Example 1\</span\>: Inserting raw HTML

    {{{
    #!html
    <h1 style="color: grey">This is raw HTML</h1>
    }}}

\<h1 style=\"color: grey\"\>This is raw HTML\</h1\>

> \<span class=\"underline\"\>Example 2\</span\>: Highlighted Python
> code in a \<div\> block with custom style

    {{{#!div style="background: #ffd; border: 3px ridge"

    This is an example of embedded "code" block:

      {{{
      #!python
      def hello():
          return "world"
      }}}

    }}}

\<div style=\"background: \#ffd; border: 3px ridge\"
class=\"wikipage\"\>

This is an example of embedded \"code\" block:

\<div class=\"code\"\>

    <span class="k">def</span> <span class="nf">hello</span><span class="p">():</span>
        <span class="k">return</span> <span class="s">"world"</span>

\</div\>\</div\>

> \<span class=\"underline\"\>Example 3\</span\>: Searching tickets from
> a wiki page, by keywords.

    {{{
    #!html
    <form action="/query" method="get"><div>
    <input type="text" name="keywords" value="~" size="30"/>
    <input type="submit" value="Search by Keywords"/>
    <!-- To control what fields show up use hidden fields
    <input type="hidden" name="col" value="id"/>
    <input type="hidden" name="col" value="summary"/>
    <input type="hidden" name="col" value="status"/>
    <input type="hidden" name="col" value="milestone"/>
    <input type="hidden" name="col" value="version"/>
    <input type="hidden" name="col" value="owner"/>
    <input type="hidden" name="col" value="priority"/>
    <input type="hidden" name="col" value="component"/>
    -->
    </div></form>
    }}}

\<form action=\"/query\" method=\"get\"\>\<div\> \<input type=\"text\"
name=\"keywords\" value=\"\~\" size=\"30\" /\> \<input type=\"submit\"
value=\"Search by Keywords\" /\> \</div\>\</form\>

\</tbody\>

\<h2 id=\"AvailableProcessors\"\>Available Processors\</h2\>

The following processors are included in the Trac distribution:

\<tbody\>

**\<tt\>\#!default\</tt\>**

Present the text verbatim in a preformatted text block. This is the same
as specifying *no* processor name (and no \<tt\>\#!\</tt\>)

**\<tt\>\#!comment\</tt\>**

Do not process the text in this section (i.e. contents exist only in the
plain text - not in the rendered page).

**HTML related**

**\<tt\>\#!html\</tt\>**

Insert custom HTML in a wiki page.

**\<tt\>\#!htmlcomment\</tt\>**

Insert an HTML comment in a wiki page ( *since 0.12* ).

Note that \<tt\>\#!html\</tt\> blocks have to be *self-contained* , i.e.
you can\'t start an HTML element in one block and close it later in a
second block. Use the following processors for achieving a similar
effect.

**\<tt\>\#!div\</tt\>**

Wrap an arbitrary Wiki content inside a \<div\> element ( *since 0.11*
).

**\<tt\>\#!span\</tt\>**

Wrap an arbitrary Wiki content inside a \<span\> element ( *since 0.11*
).

**\<tt\>\#!td\</tt\>**

Wrap an arbitrary Wiki content inside a \<td\> element ( *since 0.12* )

**\<tt\>\#!th\</tt\>**

Wrap an arbitrary Wiki content inside a \<th\> element ( *since 0.12* )

**\<tt\>\#!tr\</tt\>**

Can optionally be used for wrapping \<tt\>\#!td\</tt\> and
\<tt\>\#!th\</tt\> blocks, either for specifying row attributes of
better visual grouping ( *since 0.12* )

See [WikiHtml](WikiHtml) for example usage and more details about these
processors.

**Other Markups**

**\<tt\>\#!rst\</tt\>**

Trac support for Restructured Text. See
[WikiRestructuredText](WikiRestructuredText) .

**\<tt\>\#!textile\</tt\>**

Supported if [\<span
class=\"icon\"\>​\</span\>Textile](http://cheeseshop.python.org/pypi/textile)
is installed. See [\<span class=\"icon\"\>​\</span\>a Textile
reference](http://www.textism.com/tools/textile/) .

**Code Highlighting Support**

**\<tt\>\#!c\</tt\>** \<br /\> **\<tt\>\#!cpp\</tt\>** (C++) \<br /\>
**\<tt\>\#!python\</tt\>** \<br /\> **\<tt\>\#!perl\</tt\>** \<br /\>
**\<tt\>\#!ruby\</tt\>** \<br /\> **\<tt\>\#!php\</tt\>** \<br /\>
**\<tt\>\#!asp\</tt\>** \<br /\> **\<tt\>\#!java\</tt\>** \<br /\>
**\<tt\>\#!js\</tt\>** (Javascript) \<br /\> **\<tt\>\#!sql\</tt\>**
\<br /\> **\<tt\>\#!xml\</tt\>** (XML or HTML) \<br /\>
**\<tt\>\#!sh\</tt\>** (Bourne/Bash shell) \<br /\> **etc.** \<br /\>

Trac includes processors to provide inline syntax highlighting for
source code in various languages. \<br /\> \<br /\> Trac relies on
external software packages for syntax coloring, like [\<span
class=\"icon\"\>​\</span\>Pygments](http://pygments.org) . \<br /\> \<br
/\> See [TracSyntaxColoring](TracSyntaxColoring) for information about
which languages are supported and how to enable support for more
languages.

\</tbody\>

Using the MIME type as processor, it is possible to syntax-highlight the
same languages that are supported when browsing source code.

\<tbody\>

**MIME Type Processors**

Some examples:

    {{{
    #!text/html
    <h1>text</h1>
    }}}

The result will be syntax highlighted HTML code:

\<div class=\"code\"\>

    <span class="nt"><h1></span>text<span class="nt"></h1></span>

\</div\>

The same is valid for all other [mime types
supported](TracSyntaxColoring#SyntaxColoringSupport) .

    {{{
    #!diff
    --- Version 55
    +++ Version 56
    @@ -115,8 +115,9 @@
         name='TracHelloWorld', version='1.0',
         packages=find_packages(exclude=['*.tests*']),
    -    entry_points = """
    -        [trac.plugins]
    -        helloworld = myplugs.helloworld
    -    """,
    +    entry_points = {
    +        'trac.plugins': [
    +            'helloworld = myplugs.helloworld',
    +        ],
    +    },
     )
    }}}

**\<tt\>\#!diff\</tt\>** has a particularly nice renderer:

\<div xmlns=\"http://www.w3.org/1999/xhtml\" class=\"diff\"\>

-   \<h2\> Version \</h2\> \<colgroup\>\<col class=\"lineno\" /\>\<col
    class=\"lineno\" /\>\<col class=\"content\" /\>\</colgroup\>
    \<thead\> \</thead\> \<tbody class=\"unmod\"\> \</tbody\>\<tbody
    class=\"mod\"\> \</tbody\>\<tbody class=\"unmod\"\> \</tbody\>
    \<tbody\>

\</div\>

\</tbody\>

For more processor macros developed and/or contributed by users, visit:

-   [\<span
    class=\"icon\"\>​\</span\>ProcessorBazaar](http://trac.edgewall.org/intertrac/ProcessorBazaar "ProcessorBazaar in Trac project trac")
-   [\<span
    class=\"icon\"\>​\</span\>MacroBazaar](http://trac.edgewall.org/intertrac/MacroBazaar "MacroBazaar in Trac project trac")
-   [\<span class=\"icon\"\>​\</span\>Trac Hacks](http://trac-hacks.org)
    community site

Developing processors is no different from Wiki macros. In fact they
work the same way, only the usage syntax differs. See
[WikiMacros\#DevelopingCustomMacros](WikiMacros#DevelopingCustomMacros)
for more information.

\<hr /\>

See also: [WikiMacros](WikiMacros) , [WikiHtml](WikiHtml) ,
[WikiRestructuredText](WikiRestructuredText) ,
[TracSyntaxColoring](TracSyntaxColoring) ,
[WikiFormatting](WikiFormatting) , [TracGuide](TracGuide)

\</body\>\</html\>
