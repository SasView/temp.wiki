reStructuredText Support in Trac
================================

Trac supports using *reStructuredText* (RST) as an alternative to wiki markup in any context [WikiFormatting](WikiFormatting) is used.

From the reStucturedText webpage:

> \" *reStructuredText is an easy-to-read, what-you-see-is-what-you-get plaintext markup syntax and parser system. It is useful for in-line program documentation (such as Python docstrings), for quickly creating simple web pages, and for standalone documents. reStructuredText is designed for extensibility for specific application domains.* \"

If you want a file from your Subversion repository be displayed as reStructuredText in Trac\'s source browser, set `     text/x-rst    ` as value for the Subversion property `     svn:mime-type    ` . See [​this example](http://trac.edgewall.org/intertrac/source%3A/trunk/INSTALL "source:/trunk/INSTALL in Trac project trac") .

### Requirements

Note that to activate RST support in Trac, the python docutils package must be installed. If not already available on your operating system, you can download it at the [​RST Website](http://docutils.sourceforge.net/rst.html) .

Install docutils using `     easy_install docutils    ` . Do not use the package manager of your OS (e.g. `     apt-get install python-docutils    ` ), because Trac will not find docutils then.

### More information on RST

-   reStructuredText Website --- [​http://docutils.sourceforge.net/rst.html](http://docutils.sourceforge.net/rst.html)
-   RST Quick Reference --- [​http://docutils.sourceforge.net/docs/rst/quickref.html](http://docutils.sourceforge.net/docs/rst/quickref.html)

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Using RST in Trac
-----------------

To specify that a block of text should be parsed using RST, use the *rst* processor.

### [TracLinks](TracLinks) in reStructuredText

-   Trac provides a custom RST directive `      trac::     ` to allow [TracLinks](TracLinks) from within RST text.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{
#!rst
This is a reference to |a ticket|

.. |a ticket| trac:: #42
}}}</code></pre></td><td><p>This is a reference to <a href="http://trac.sasview.org/ticket/42">#42</a></p></td></tr></tbody></table>

-   Trac allows an even easier way of creating [TracLinks](TracLinks) in RST, using the custom `      :trac:     ` role.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{
#!rst
This is a reference to ticket `#12`:trac:

To learn how to use Trac, see `TracGuide`:trac:
}}}</code></pre></td><td><p>This is a reference to ticket <a href="http://trac.sasview.org/ticket/12">#12</a></p><p>To learn how to use Trac, see <a href="TracGuide">TracGuide</a></p></td></tr></tbody></table>

> For a complete example of all uses of the `      :trac:     ` role, please see [WikiRestructuredTextLinks](WikiRestructuredTextLinks) .

### Syntax highlighting in reStructuredText

There is a directive for doing [TracSyntaxColoring](TracSyntaxColoring) in RST as well. The directive is called code-block

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{
#!rst

.. code-block:: python

   class Test:

       def TestFunction(self):
           pass

}}}</code></pre></td><td><pre><code>class Test:
    def TestFunction(self):
        pass</code></pre></td></tr></tbody></table>

Note the need to indent the code at least one character after the `     .. code-block    ` directive.

### Wiki Macros in reStructuredText

For doing [Wiki Macros](WikiMacros) in RST you use the same directive as for syntax highlighting i.e code-block.

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{
#!rst

.. code-block:: RecentChanges

   Trac,3

}}}</code></pre></td><td><h3 id="oct-5-2016">Oct 5, 2016</h3><ul><li><a href="TracNavigation">TracNavigation</a> ( <a href="http://trac.sasview.org/wiki/TracNavigation?action=diff&amp;version=4">diff</a> )</li><li><a href="TracIni">TracIni</a> ( <a href="http://trac.sasview.org/wiki/TracIni?action=diff&amp;version=4">diff</a> )</li><li><a href="TracModPython">TracModPython</a> ( <a href="http://trac.sasview.org/wiki/TracModPython?action=diff&amp;version=3">diff</a> )</li></ul></td></tr></tbody></table>

Or a more concise Wiki Macro like syntax is also available, using the `     :code-block:    ` role:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{
#!rst

:code-block:`RecentChanges:Trac,3`
}}}</code></pre></td><td><h3 id="oct-5-2016-1">Oct 5, 2016</h3><ul><li><a href="TracNavigation">TracNavigation</a> ( <a href="http://trac.sasview.org/wiki/TracNavigation?action=diff&amp;version=4">diff</a> )</li><li><a href="TracIni">TracIni</a> ( <a href="http://trac.sasview.org/wiki/TracIni?action=diff&amp;version=4">diff</a> )</li><li><a href="TracModPython">TracModPython</a> ( <a href="http://trac.sasview.org/wiki/TracModPython?action=diff&amp;version=3">diff</a> )</li></ul></td></tr></tbody></table>

### Bigger RST Example

The example below should be mostly self-explanatory:

<table><colgroup><col style="width: 50%" /><col style="width: 50%" /></colgroup><thead><tr class="header"><th>Wiki Markup</th><th>Display</th></tr></thead><tbody><tr class="odd"><td><pre><code>{{{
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
}}}</code></pre></td><td><h1 id="foobar-header">FooBar Header</h1><p>reStructuredText is <strong>nice</strong> . It has its own <a href="http://docutils.sourceforge.net/rst.html">webpage</a> .</p><p>A table:</p><table><thead><tr class="header"><th>Inputs</th><th>Output</th></tr></thead><tbody><tr class="odd"><td>A</td><td>B</td></tr><tr class="even"><td>False</td><td>False</td></tr><tr class="odd"><td>True</td><td>False</td></tr><tr class="even"><td>False</td><td>True</td></tr><tr class="odd"><td>True</td><td>True</td></tr></tbody></table><h1 id="rst-traclinks">RST TracLinks</h1><p>See also ticket <a href="http://trac.sasview.org/ticket/42">#42</a> .</p></td></tr></tbody></table>

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [WikiRestructuredTextLinks](WikiRestructuredTextLinks) , [WikiProcessors](WikiProcessors) , [WikiFormatting](WikiFormatting)
