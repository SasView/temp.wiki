reStructuredText Support in Trac
================================

Trac supports using *reStructuredText* (RST) as an alternative to wiki
markup in any context [WikiFormatting](WikiFormatting) is used.

From the reStucturedText webpage:

\"*reStructuredText is an easy-to-read, what-you-see-is-what-you-get
plaintext markup syntax and parser system. It is useful for in-line
program documentation (such as Python docstrings), for quickly creating
simple web pages, and for standalone documents. reStructuredText is
designed for extensibility for specific application domains.* \"

If you want a file from your Subversion repository be displayed as
reStructuredText in Trac\'s source browser, set text/x-rst as value for
the Subversion property svn:mime-type. See [​this
example](http://trac.edgewall.org/intertrac/source%3A/trunk/INSTALL "source:/trunk/INSTALL in Trac project trac").

### Requirements

Note that to activate RST support in Trac, the python docutils package
must be installed. If not already available on your operating system,
you can download it at the [​RST
Website](http://docutils.sourceforge.net/rst.html).

Install docutils using easy\_install docutils. Do not use the package
manager of your OS (e.g. apt-get install python-docutils), because Trac
will not find docutils then.

### More information on RST

-   reStructuredText Website ---
    [​http://docutils.sourceforge.net/rst.html](http://docutils.sourceforge.net/rst.html)
-   RST Quick Reference ---
    [​http://docutils.sourceforge.net/docs/rst/quickref.html](http://docutils.sourceforge.net/docs/rst/quickref.html)

------------------------------------------------------------------------

Using RST in Trac
-----------------

To specify that a block of text should be parsed using RST, use the
*rst* processor.

### [TracLinks](TracLinks) in reStructuredText

-   Trac provides a custom RST directive trac:: to allow
    [TracLinks](TracLinks) from within RST text.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     {{{ #!rst This is a reference | This is a reference to            |
|  to |a ticket| .. |a ticket| trac | [\#42](http://trac.sasview.org/ti |
| :: #42 }}}                        | cket/42)                          |
+-----------------------------------+-----------------------------------+

-   Trac allows an even easier way of creating [TracLinks](TracLinks) in
    RST, using the custom :trac: role.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     {{{ #!rst This is a reference | This is a reference to ticket     |
|  to ticket `#12`:trac: To learn h | [\#12](http://trac.sasview.org/ti |
| ow to use Trac, see `TracGuide`:t | cket/12)                          |
| rac: }}}                          |                                   |
|                                   | To learn how to use Trac, see     |
|                                   | [TracGuide](TracGuide)            |
+-----------------------------------+-----------------------------------+

For a complete example of all uses of the :trac: role, please see
[WikiRestructuredTextLinks](WikiRestructuredTextLinks).

### Syntax highlighting in reStructuredText

There is a directive for doing [TracSyntaxColoring](TracSyntaxColoring)
in RST as well. The directive is called code-block

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     {{{ #!rst .. code-block:: pyt |     class Test: def TestFunction( |
| hon class Test: def TestFunction( | self): pass                       |
| self): pass }}}                   |                                   |
+-----------------------------------+-----------------------------------+

Note the need to indent the code at least one character after the ..
code-block directive.

### Wiki Macros in reStructuredText

For doing [Wiki Macros](WikiMacros) in RST you use the same directive as
for syntax highlighting i.e code-block.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     {{{ #!rst .. code-block:: Rec | ### Oct 5, 2016                   |
| entChanges Trac,3 }}}             |                                   |
|                                   | -   [TracNavigation](TracNavigati |
|                                   | on)                               |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracNavigation?action=dif |
|                                   | f&version=4))                     |
|                                   | -   [TracIni](TracIni)            |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracIni?action=diff&versi |
|                                   | on=4))                            |
|                                   | -   [TracModPython](TracModPython |
|                                   | )                                 |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracModPython?action=diff |
|                                   | &version=3))                      |
+-----------------------------------+-----------------------------------+

Or a more concise Wiki Macro like syntax is also available, using the
:code-block: role:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     {{{ #!rst :code-block:`Recent | ### Oct 5, 2016                   |
| Changes:Trac,3` }}}               |                                   |
|                                   | -   [TracNavigation](TracNavigati |
|                                   | on)                               |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracNavigation?action=dif |
|                                   | f&version=4))                     |
|                                   | -   [TracIni](TracIni)            |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracIni?action=diff&versi |
|                                   | on=4))                            |
|                                   | -   [TracModPython](TracModPython |
|                                   | )                                 |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracModPython?action=diff |
|                                   | &version=3))                      |
+-----------------------------------+-----------------------------------+

### Bigger RST Example

The example below should be mostly self-explanatory:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
|     {{{ #!rst FooBar Header ===== | FooBar Header                     |
| ======== reStructuredText is **ni | =============                     |
| ce**. It has its own webpage_. A  |                                   |
| table: ===== ===== ====== Inputs  | reStructuredText is **nice**. It  |
| Output ------------ ------ A B A  | has its own                       |
| or B ===== ===== ====== False Fal | [webpage](http://docutils.sourcef |
| se False True False True False Tr | orge.net/rst.html).               |
| ue True True True True ===== ==== |                                   |
| = ====== RST TracLinks ---------- | A table:                          |
| --- See also ticket `#42`:trac:.  |                                   |
| .. _webpage: http://docutils.sour | +--------+--------+               |
| ceforge.net/rst.html }}}          | | Inputs | Output |               |
|                                   | +========+========+               |
|                                   | | A      | B      |               |
|                                   | +--------+--------+               |
|                                   | | False  | False  |               |
|                                   | +--------+--------+               |
|                                   | | True   | False  |               |
|                                   | +--------+--------+               |
|                                   | | False  | True   |               |
|                                   | +--------+--------+               |
|                                   | | True   | True   |               |
|                                   | +--------+--------+               |
|                                   |                                   |
|                                   | RST TracLinks                     |
|                                   | =============                     |
|                                   |                                   |
|                                   | See also ticket                   |
|                                   | [\#42](http://trac.sasview.org/ti |
|                                   | cket/42).                         |
+-----------------------------------+-----------------------------------+

------------------------------------------------------------------------

See also: [WikiRestructuredTextLinks](WikiRestructuredTextLinks),
[WikiProcessors](WikiProcessors), [WikiFormatting](WikiFormatting)
