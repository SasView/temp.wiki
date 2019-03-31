Wiki Processors
===============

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
    [Restructured Text](WikiRestructuredText) , or
    [​textile](http://www.textism.com/tools/textile/)

Using Processors
----------------

To use a processor on a block of text, first delimit the lines using a
Wiki *code block* :

{{{ The lines that should be processed\... }}}

Immediately after the {{{ or on the line just below, add \#! followed by
the *processor name* .

{{{ \#!processorname The lines that should be processed\... }}}

This is the \"shebang\" notation, familiar to most UNIX users.

Besides their content, some Wiki processors can also accept *parameters*
, which are then given as key=value pairs after the processor name, on
the same line. If value has to contain space, as it\'s often the case
for the style parameter, a quoted string can be used (key=\"value with
space\").

As some processors are meant to process Wiki markup, it\'s quite
possible to *nest* processor blocks. You may want to indent the content
of nested blocks for increased clarity, this extra indentation will be
ignored when processing the content.

Examples
--------

+---------+---------+---------+---------+---------+---------+---------+
| Wiki    | Example | {{{     | Example | {{{\#!d | Example | {{{     |
| Markup  | 1:      | \#!html | 2:      | iv      | 3:      | \#!html |
| Display | Inserti | \<h1    | Highlig | style=\ | Searchi | \<form  |
|         | ng      | style=\ | hted    | "backgr | ng      | action= |
|         | raw     | "color: | Python  | ound:   | tickets | \"/quer |
|         | HTML    | grey\"\ | code in | \#ffd;  | from a  | y\"     |
|         |         | >This   | a       | border: | wiki    | method= |
|         |         | is raw  | \<div\> | 3px     | page,   | \"get\" |
|         |         | HTML\</ | block   | ridge\" | by      | \>\<div |
|         |         | h1\>    | with    | This is | keyword | \>      |
|         |         | }}}     | custom  | an      | s.      | \<input |
|         |         |         | style   | example |         | type=\" |
|         |         | This is |         | of      |         | text\"  |
|         |         |  raw HT |         | embedde |         | name=\" |
|         |         | ML      |         | d       |         | keyword |
|         |         | ======= |         | \"code\ |         | s\"     |
|         |         | ======= |         | "       |         | value=\ |
|         |         | ==      |         | block:  |         | "\~\"   |
|         |         |         |         | {{{     |         | size=\" |
|         |         |         |         | \#!pyth |         | 30\"/\> |
|         |         |         |         | on      |         | \<input |
|         |         |         |         | def     |         | type=\" |
|         |         |         |         | hello() |         | submit\ |
|         |         |         |         | :       |         | "       |
|         |         |         |         | return  |         | value=\ |
|         |         |         |         | \"world |         | "Search |
|         |         |         |         | \"      |         | by      |
|         |         |         |         | }}} }}} |         | Keyword |
|         |         |         |         |         |         | s\"/\>  |
|         |         |         |         | This is |         | \<!\--  |
|         |         |         |         | an      |         | To      |
|         |         |         |         | example |         | control |
|         |         |         |         | of      |         | what    |
|         |         |         |         | embedde |         | fields  |
|         |         |         |         | d       |         | show up |
|         |         |         |         | \"code\ |         | use     |
|         |         |         |         | "       |         | hidden  |
|         |         |         |         | block:  |         | fields  |
|         |         |         |         |         |         | \<input |
|         |         |         |         | def     |         | type=\" |
|         |         |         |         | hello() |         | hidden\ |
|         |         |         |         | :       |         | "       |
|         |         |         |         | return  |         | name=\" |
|         |         |         |         | \"world |         | col\"   |
|         |         |         |         | \"      |         | value=\ |
|         |         |         |         |         |         | "id\"/\ |
|         |         |         |         |         |         | >       |
|         |         |         |         |         |         | \<input |
|         |         |         |         |         |         | type=\" |
|         |         |         |         |         |         | hidden\ |
|         |         |         |         |         |         | "       |
|         |         |         |         |         |         | name=\" |
|         |         |         |         |         |         | col\"   |
|         |         |         |         |         |         | value=\ |
|         |         |         |         |         |         | "summar |
|         |         |         |         |         |         | y\"/\>  |
|         |         |         |         |         |         | \<input |
|         |         |         |         |         |         | type=\" |
|         |         |         |         |         |         | hidden\ |
|         |         |         |         |         |         | "       |
|         |         |         |         |         |         | name=\" |
|         |         |         |         |         |         | col\"   |
|         |         |         |         |         |         | value=\ |
|         |         |         |         |         |         | "status |
|         |         |         |         |         |         | \"/\>   |
|         |         |         |         |         |         | \<input |
|         |         |         |         |         |         | type=\" |
|         |         |         |         |         |         | hidden\ |
|         |         |         |         |         |         | "       |
|         |         |         |         |         |         | name=\" |
|         |         |         |         |         |         | col\"   |
|         |         |         |         |         |         | value=\ |
|         |         |         |         |         |         | "milest |
|         |         |         |         |         |         | one\"/\ |
|         |         |         |         |         |         | >       |
|         |         |         |         |         |         | \<input |
|         |         |         |         |         |         | type=\" |
|         |         |         |         |         |         | hidden\ |
|         |         |         |         |         |         | "       |
|         |         |         |         |         |         | name=\" |
|         |         |         |         |         |         | col\"   |
|         |         |         |         |         |         | value=\ |
|         |         |         |         |         |         | "versio |
|         |         |         |         |         |         | n\"/\>  |
|         |         |         |         |         |         | \<input |
|         |         |         |         |         |         | type=\" |
|         |         |         |         |         |         | hidden\ |
|         |         |         |         |         |         | "       |
|         |         |         |         |         |         | name=\" |
|         |         |         |         |         |         | col\"   |
|         |         |         |         |         |         | value=\ |
|         |         |         |         |         |         | "owner\ |
|         |         |         |         |         |         | "/\>    |
|         |         |         |         |         |         | \<input |
|         |         |         |         |         |         | type=\" |
|         |         |         |         |         |         | hidden\ |
|         |         |         |         |         |         | "       |
|         |         |         |         |         |         | name=\" |
|         |         |         |         |         |         | col\"   |
|         |         |         |         |         |         | value=\ |
|         |         |         |         |         |         | "priori |
|         |         |         |         |         |         | ty\"/\> |
|         |         |         |         |         |         | \<input |
|         |         |         |         |         |         | type=\" |
|         |         |         |         |         |         | hidden\ |
|         |         |         |         |         |         | "       |
|         |         |         |         |         |         | name=\" |
|         |         |         |         |         |         | col\"   |
|         |         |         |         |         |         | value=\ |
|         |         |         |         |         |         | "compon |
|         |         |         |         |         |         | ent\"/\ |
|         |         |         |         |         |         | >       |
|         |         |         |         |         |         | \--\>   |
|         |         |         |         |         |         | \</div\ |
|         |         |         |         |         |         | >\</for |
|         |         |         |         |         |         | m\>     |
|         |         |         |         |         |         | }}}     |
+---------+---------+---------+---------+---------+---------+---------+

Available Processors
--------------------

The following processors are included in the Trac distribution:

  ---------------------------------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------- ------------------ ------------------------------------------------ ---------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------- ----------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------- ------------------- --------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------
  **\#!default** Present the text verbatim in a preformatted text block. This is the same as specifying *no* processor name (and no \#!)   **\#!comment** Do not process the text in this section (i.e. contents exist only in the plain text - not in the rendered page).   **HTML related**   **\#!html** Insert custom HTML in a wiki page.   **\#!htmlcomment** Insert an HTML comment in a wiki page ( *since 0.12* ).   Note that \#!html blocks have to be *self-contained* , i.e. you can\'t start an HTML element in one block and close it later in a second block. Use the following processors for achieving a similar effect.   **\#!div** Wrap an arbitrary Wiki content inside a \<div\> element ( *since 0.11* ).   **\#!span** Wrap an arbitrary Wiki content inside a \<span\> element ( *since 0.11* ).   **\#!td** Wrap an arbitrary Wiki content inside a \<td\> element ( *since 0.12* )   **\#!th** Wrap an arbitrary Wiki content inside a \<th\> element ( *since 0.12* )   **\#!tr** Can optionally be used for wrapping \#!td and \#!th blocks, either for specifying row attributes of better visual grouping ( *since 0.12* )   See [WikiHtml](WikiHtml) for example usage and more details about these processors.   **Other Markups**   **\#!rst** Trac support for Restructured Text. See [WikiRestructuredText](WikiRestructuredText) .   **\#!textile** Supported if [​Textile](http://cheeseshop.python.org/pypi/textile) is installed. See [​a Textile reference](http://www.textism.com/tools/textile/) .   **Code Highlighting Support**   **\#!c**\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **\#!cpp** (C++)\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **\#!python**\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **\#!perl**\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **\#!ruby**\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **\#!php**\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **\#!asp**\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **\#!java**\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **\#!js** (Javascript)\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **\#!sql**\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **\#!xml** (XML or HTML)\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **\#!sh** (Bourne/Bash shell)\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 **etc.**\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 Trac includes processors to provide inline syntax highlighting for source code in various languages.\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 Trac relies on external software packages for syntax coloring, like [​Pygments](http://pygments.org) .\
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 See [TracSyntaxColoring](TracSyntaxColoring) for information about which languages are supported and how to enable support for more languages.

  ---------------------------------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------- ------------------ ------------------------------------------------ ---------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------- ----------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------- ------------------- --------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------

Using the MIME type as processor, it is possible to syntax-highlight the
same languages that are supported when browsing source code.

+-----------------------+-----------------------+-----------------------+
| **MIME Type           | Some examples:        | {{{ \#!diff \-\--     |
| Processors**          |                       | Version 55 +++        |
|                       | {{{ \#!text/html      | Version 56 @@ -115,8  |
|                       | \<h1\>text\</h1\> }}} | +115,9 @@             |
|                       |                       | name=\'TracHelloWorld |
|                       | The result will be    | \',                   |
|                       | syntax highlighted    | version=\'1.0\',      |
|                       | HTML code:            | packages=find\_packag |
|                       |                       | es(exclude=\[\'\*.tes |
|                       | \<h1\>text\</h1\>     | ts\*\'\]),            |
|                       |                       | - entry\_points =     |
|                       | The same is valid for | \"\"\" -              |
|                       | all other [mime types | \[trac.plugins\] -    |
|                       | supported](TracSyntax | helloworld =          |
|                       | Coloring#SyntaxColori | myplugs.helloworld -  |
|                       | ngSupport)            | \"\"\", +             |
|                       | .                     | entry\_points = { +   |
|                       |                       | \'trac.plugins\': \[  |
|                       |                       | + \'helloworld =      |
|                       |                       | myplugs.helloworld\', |
|                       |                       | + \], + }, ) }}}      |
|                       |                       |                       |
|                       |                       | **\#!diff** has a     |
|                       |                       | particularly nice     |
|                       |                       | renderer:             |
|                       |                       |                       |
|                       |                       | -   Version           |
|                       |                       |     -------           |
|                       |                       |                       |
|                       |                       |       --------- ----- |
|                       |                       | --------------------- |
|                       |                       | ----------------- --- |
|                       |                       | ------ -------------- |
|                       |                       | --------------------- |
|                       |                       | ------------------- - |
|                       |                       | ---- ---------------- |
|                       |                       | ----------------- --- |
|                       |                       | -- --------- ----- -- |
|                       |                       | ----------------- --- |
|                       |                       | -- ------------------ |
|                       |                       | ---- ----- ---------- |
|                       |                       | --------------------- |
|                       |                       | ------- ----- ----- - |
|                       |                       | ---- ----             |
|                       |                       |       115 115   name= |
|                       |                       | \'TracHelloWorld\', v |
|                       |                       | ersion=\'1.0\',   116 |
|                       |                       |  116   packages=find\ |
|                       |                       | _packages(exclude=\[\ |
|                       |                       | '\*.tests\*\'\]),     |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |       117       entry |
|                       |                       | \_points = \"\"\"     |
|                       |                       |                   118 |
|                       |                       |        \[trac.plugins |
|                       |                       | \]                    |
|                       |                       |                     1 |
|                       |                       | 19   helloworld = myp |
|                       |                       | lugs.helloworld   120 |
|                       |                       |    \"\"\",   117   en |
|                       |                       | try\_points = {   118 |
|                       |                       |    \'trac.plugins\':  |
|                       |                       | \[   119   \'hellowor |
|                       |                       | ld = myplugs.hellowor |
|                       |                       | ld\',   120   \],   1 |
|                       |                       | 21   },               |
|                       |                       |       121 122   )     |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |                       |
|                       |                       |       --------- ----- |
|                       |                       | --------------------- |
|                       |                       | ----------------- --- |
|                       |                       | ------ -------------- |
|                       |                       | --------------------- |
|                       |                       | ------------------- - |
|                       |                       | ---- ---------------- |
|                       |                       | ----------------- --- |
|                       |                       | -- --------- ----- -- |
|                       |                       | ----------------- --- |
|                       |                       | -- ------------------ |
|                       |                       | ---- ----- ---------- |
|                       |                       | --------------------- |
|                       |                       | ------- ----- ----- - |
|                       |                       | ---- ----             |
+-----------------------+-----------------------+-----------------------+

For more processor macros developed and/or contributed by users, visit:

-   [​ProcessorBazaar](http://trac.edgewall.org/intertrac/ProcessorBazaar "ProcessorBazaar in Trac project trac")
-   [​MacroBazaar](http://trac.edgewall.org/intertrac/MacroBazaar "MacroBazaar in Trac project trac")
-   [​Trac Hacks](http://trac-hacks.org) community site

Developing processors is no different from Wiki macros. In fact they
work the same way, only the usage syntax differs. See
[WikiMacros\#DevelopingCustomMacros](WikiMacros#DevelopingCustomMacros)
for more information.

------------------------------------------------------------------------

See also: [WikiMacros](WikiMacros) , [WikiHtml](WikiHtml) ,
[WikiRestructuredText](WikiRestructuredText) ,
[TracSyntaxColoring](TracSyntaxColoring) ,
[WikiFormatting](WikiFormatting) , [TracGuide](TracGuide)
