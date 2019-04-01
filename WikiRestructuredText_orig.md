reStructuredText Support in Trac {#reStructuredTextSupportinTrac}
================================

Trac supports using *reStructuredText* (RST) as an alternative to wiki markup in any context [WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki} is used.

From the reStucturedText webpage:

> \"*reStructuredText is an easy-to-read, what-you-see-is-what-you-get plaintext markup syntax and parser system. It is useful for in-line program documentation (such as Python docstrings), for quickly creating simple web pages, and for standalone documents. reStructuredText is designed for extensibility for specific application domains.* \"

If you want a file from your Subversion repository be displayed as reStructuredText in Trac\'s source browser, set `text/x-rst` as value for the Subversion property `svn:mime-type`. See [[​]{.icon}this example](http://trac.edgewall.org/intertrac/source%3A/trunk/INSTALL "source:/trunk/INSTALL in Trac project trac"){.ext-link}.

### Requirements {#Requirements}

Note that to activate RST support in Trac, the python docutils package must be installed. If not already available on your operating system, you can download it at the [[​]{.icon}RST Website](http://docutils.sourceforge.net/rst.html){.ext-link}.

Install docutils using `easy_install docutils`. Do not use the package manager of your OS (e.g. `apt-get install python-docutils`), because Trac will not find docutils then.

### More information on RST {#MoreinformationonRST}

-   reStructuredText Website --- [[​]{.icon}http://docutils.sourceforge.net/rst.html](http://docutils.sourceforge.net/rst.html){.ext-link}
-   RST Quick Reference --- [[​]{.icon}http://docutils.sourceforge.net/docs/rst/quickref.html](http://docutils.sourceforge.net/docs/rst/quickref.html){.ext-link}

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Using RST in Trac {#UsingRSTinTrac}
-----------------

To specify that a block of text should be parsed using RST, use the *rst* processor.

### [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} in reStructuredText {#TracLinksinreStructuredText}

-   Trac provides a custom RST directive `trac::` to allow [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} from within RST text.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>{{{
#!rst
This is a reference to |a ticket|

.. |a ticket| trac:: #42
}}}</code></pre></td><td><div class="document"><p>This is a reference to <a href="http://trac.sasview.org/ticket/42" class="reference external">#42</a></p></div></td></tr></tbody></table>

-   Trac allows an even easier way of creating [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} in RST, using the custom `:trac:` role.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>{{{
#!rst
This is a reference to ticket `#12`:trac:

To learn how to use Trac, see `TracGuide`:trac:
}}}</code></pre></td><td><div class="document"><p>This is a reference to ticket <a href="http://trac.sasview.org/ticket/12" class="reference external">#12</a></p><p>To learn how to use Trac, see <a href="http://trac.sasview.org/wiki/TracGuide" class="reference external">TracGuide</a></p></div></td></tr></tbody></table>

> For a complete example of all uses of the `:trac:` role, please see [WikiRestructuredTextLinks](http://trac.sasview.org/wiki/WikiRestructuredTextLinks){.wiki}.

### Syntax highlighting in reStructuredText {#SyntaxhighlightinginreStructuredText}

There is a directive for doing [TracSyntaxColoring](http://trac.sasview.org/wiki/TracSyntaxColoring){.wiki} in RST as well. The directive is called code-block

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>{{{
#!rst

.. code-block:: python

   class Test:

       def TestFunction(self):
           pass

}}}</code></pre></td><td><div class="document"><div class="code"><pre><code>class Test:
    def TestFunction(self):
        pass</code></pre></div></div></td></tr></tbody></table>

Note the need to indent the code at least one character after the `.. code-block` directive.

### Wiki Macros in reStructuredText {#WikiMacrosinreStructuredText}

For doing [Wiki Macros](http://trac.sasview.org/wiki/WikiMacros){.wiki} in RST you use the same directive as for syntax highlighting i.e code-block.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>{{{
#!rst

.. code-block:: RecentChanges

   Trac,3

}}}</code></pre></td><td><div class="document"><div><h3 id="oct-5-2016">Oct 5, 2016</h3><ul><li><a href="http://trac.sasview.org/wiki/TracNavigation">TracNavigation</a> (<a href="http://trac.sasview.org/wiki/TracNavigation?action=diff&amp;version=4">diff</a>)</li><li><a href="http://trac.sasview.org/wiki/TracIni">TracIni</a> (<a href="http://trac.sasview.org/wiki/TracIni?action=diff&amp;version=4">diff</a>)</li><li><a href="http://trac.sasview.org/wiki/TracModPython">TracModPython</a> (<a href="http://trac.sasview.org/wiki/TracModPython?action=diff&amp;version=3">diff</a>)</li></ul></div></div></td></tr></tbody></table>

Or a more concise Wiki Macro like syntax is also available, using the `:code-block:` role:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre class="wiki"><code>{{{
#!rst

:code-block:`RecentChanges:Trac,3`
}}}</code></pre></td><td><div class="document"><div><h3 id="oct-5-2016-1">Oct 5, 2016</h3><ul><li><a href="http://trac.sasview.org/wiki/TracNavigation">TracNavigation</a> (<a href="http://trac.sasview.org/wiki/TracNavigation?action=diff&amp;version=4">diff</a>)</li><li><a href="http://trac.sasview.org/wiki/TracIni">TracIni</a> (<a href="http://trac.sasview.org/wiki/TracIni?action=diff&amp;version=4">diff</a>)</li><li><a href="http://trac.sasview.org/wiki/TracModPython">TracModPython</a> (<a href="http://trac.sasview.org/wiki/TracModPython?action=diff&amp;version=3">diff</a>)</li></ul></div></div></td></tr></tbody></table>

### Bigger RST Example {#BiggerRSTExample}

The example below should be mostly self-explanatory:

Wiki Markup

Display

``` {.wiki}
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
```

::: {#foobar-header .document}
reStructuredText is **nice**. It has its own [webpage](http://docutils.sourceforge.net/rst.html){.reference .external}.

A table:

Inputs
:::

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

::: {#rst-traclinks .section}
RST TracLinks
=============

See also ticket [\#42](http://trac.sasview.org/ticket/42){.reference .external}.
:::

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [WikiRestructuredTextLinks](http://trac.sasview.org/wiki/WikiRestructuredTextLinks){.wiki}, [WikiProcessors](http://trac.sasview.org/wiki/WikiProcessors){.wiki}, [WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki}
