\<html\>\<body\>\<h1
id=\"reStructuredTextSupportinTrac\"\>reStructuredText Support in
Trac\</h1\>

Trac supports using *reStructuredText* (RST) as an alternative to wiki
markup in any context [WikiFormatting](WikiFormatting) is used.

From the reStucturedText webpage:

> \" *reStructuredText is an easy-to-read, what-you-see-is-what-you-get
> plaintext markup syntax and parser system. It is useful for in-line
> program documentation (such as Python docstrings), for quickly
> creating simple web pages, and for standalone documents.
> reStructuredText is designed for extensibility for specific
> application domains.* \"

If you want a file from your Subversion repository be displayed as
reStructuredText in Trac\'s source browser, set \<tt\>text/x-rst\</tt\>
as value for the Subversion property \<tt\>svn:mime-type\</tt\>. See
[\<span class=\"icon\"\>​\</span\>this
example](http://trac.edgewall.org/intertrac/source%3A/trunk/INSTALL "source:/trunk/INSTALL in Trac project trac")
.

\<h3 id=\"Requirements\"\>Requirements\</h3\>

Note that to activate RST support in Trac, the python docutils package
must be installed. If not already available on your operating system,
you can download it at the [\<span class=\"icon\"\>​\</span\>RST
Website](http://docutils.sourceforge.net/rst.html) .

Install docutils using \<tt\>easy\_install docutils\</tt\>. Do not use
the package manager of your OS (e.g. \<tt\>apt-get install
python-docutils\</tt\>), because Trac will not find docutils then.

\<h3 id=\"MoreinformationonRST\"\>More information on RST\</h3\>

-   reStructuredText Website --- [\<span
    class=\"icon\"\>​\</span\>http://docutils.sourceforge.net/rst.html](http://docutils.sourceforge.net/rst.html)
-   RST Quick Reference --- [\<span
    class=\"icon\"\>​\</span\>http://docutils.sourceforge.net/docs/rst/quickref.html](http://docutils.sourceforge.net/docs/rst/quickref.html)

\<hr /\> \<h2 id=\"UsingRSTinTrac\"\>Using RST in Trac\</h2\>

To specify that a block of text should be parsed using RST, use the
*rst* processor.

\<h3 id=\"TracLinksinreStructuredText\"\> [TracLinks](TracLinks) in
reStructuredText\</h3\>

-   Trac provides a custom RST directive \<tt\>trac::\</tt\> to allow
    [TracLinks](TracLinks) from within RST text.

\<tbody\>

Wiki Markup

Display

    {{{
    #!rst
    This is a reference to |a ticket|

    .. |a ticket| trac:: #42
    }}}

\<div class=\"document\"\>

This is a reference to [\#42](http://trac.sasview.org/ticket/42)

\</div\>

\</tbody\>

-   Trac allows an even easier way of creating [TracLinks](TracLinks) in
    RST, using the custom \<tt\>:trac:\</tt\> role.

\<tbody\>

Wiki Markup

Display

    {{{
    #!rst
    This is a reference to ticket `#12`:trac:

    To learn how to use Trac, see `TracGuide`:trac:
    }}}

\<div class=\"document\"\>

This is a reference to ticket [\#12](http://trac.sasview.org/ticket/12)

To learn how to use Trac, see [TracGuide](TracGuide)

\</div\>

\</tbody\>

> For a complete example of all uses of the \<tt\>:trac:\</tt\> role,
> please see [WikiRestructuredTextLinks](WikiRestructuredTextLinks) .

\<h3 id=\"SyntaxhighlightinginreStructuredText\"\>Syntax highlighting in
reStructuredText\</h3\>

There is a directive for doing [TracSyntaxColoring](TracSyntaxColoring)
in RST as well. The directive is called code-block

\<tbody\>

Wiki Markup

Display

    {{{
    #!rst

    .. code-block:: python

       class Test:

           def TestFunction(self):
               pass

    }}}

\<div class=\"document\"\> \<div class=\"code\"\>

    <span class="k">class</span> <span class="nc">Test</span><span class="p">:</span>
        <span class="k">def</span> <span class="nf">TestFunction</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
            <span class="k">pass</span>

\</div\>\</div\>

\</tbody\>

Note the need to indent the code at least one character after the
\<tt\>.. code-block\</tt\> directive.

\<h3 id=\"WikiMacrosinreStructuredText\"\>Wiki Macros in
reStructuredText\</h3\>

For doing [Wiki Macros](WikiMacros) in RST you use the same directive as
for syntax highlighting i.e code-block.

\<tbody\>

Wiki Markup

Display

    {{{
    #!rst

    .. code-block:: RecentChanges

       Trac,3

    }}}

\<div class=\"document\"\> \<div\>\<h3\>Oct 5, 2016\</h3\>

-   [TracNavigation](TracNavigation) \<small\> (
    [diff](http://trac.sasview.org/wiki/TracNavigation?action=diff&version=4)
    )\</small\>
-   [TracIni](TracIni) \<small\> (
    [diff](http://trac.sasview.org/wiki/TracIni?action=diff&version=4)
    )\</small\>
-   [TracModPython](TracModPython) \<small\> (
    [diff](http://trac.sasview.org/wiki/TracModPython?action=diff&version=3)
    )\</small\>

\</div\>\</div\>

\</tbody\>

Or a more concise Wiki Macro like syntax is also available, using the
\<tt\>:code-block:\</tt\> role:

\<tbody\>

Wiki Markup

Display

    {{{
    #!rst

    :code-block:`RecentChanges:Trac,3`
    }}}

\<div class=\"document\"\>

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

\</div\>

\</tbody\>

\<h3 id=\"BiggerRSTExample\"\>Bigger RST Example\</h3\>

The example below should be mostly self-explanatory:

\<tbody\>

Wiki Markup

Display

    {{{
    #!rst
    FooBar Header
    =============
    reStructuredText is **nice**. It has its own webpage_.

    A table:

    =====  =====  ======
       Inputs     Output
    ------------  ------
      A      B    A or B
    =====  =====  ======
    False  False  False
    True   False  True
    False  True   True
    True   True   True
    =====  =====  ======

    RST TracLinks
    -------------

    See also ticket `#42`:trac:.

    .. _webpage: http://docutils.sourceforge.net/rst.html
    }}}

\<div class=\"document\" id=\"foobar-header\"\> \<h1
class=\"title\"\>FooBar Header\</h1\>

reStructuredText is **nice** . It has its own
[webpage](http://docutils.sourceforge.net/rst.html) .

A table:

\<colgroup\> \<col width=\"31%\" /\> \<col width=\"31%\" /\> \<col
width=\"38%\" /\> \</colgroup\> \<thead valign=\"bottom\"\> \</thead\>
\<tbody valign=\"top\"\> \</tbody\>

\<tbody\>

Inputs

Output

A

B

A or B

False

False

False

True

False

True

False

True

True

True

True

True

\</tbody\>

\<div class=\"section\" id=\"rst-traclinks\"\> \<h1\>RST
TracLinks\</h1\>

See also ticket [\#42](http://trac.sasview.org/ticket/42) .

\</div\> \</div\>

\</tbody\>

\<hr /\>

See also: [WikiRestructuredTextLinks](WikiRestructuredTextLinks) ,
[WikiProcessors](WikiProcessors) , [WikiFormatting](WikiFormatting)

\</body\>\</html\>
