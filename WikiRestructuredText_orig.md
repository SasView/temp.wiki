reStructuredText Support in Trac {#reStructuredTextSupportinTrac}
================================

Trac supports using *reStructuredText* (RST) as an alternative to wiki
markup in any context
[WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki} is
used.

From the reStucturedText webpage:

> \"*reStructuredText is an easy-to-read, what-you-see-is-what-you-get
> plaintext markup syntax and parser system. It is useful for in-line
> program documentation (such as Python docstrings), for quickly
> creating simple web pages, and for standalone documents.
> reStructuredText is designed for extensibility for specific
> application domains.* \"

If you want a file from your Subversion repository be displayed as
reStructuredText in Trac\'s source browser, set `text/x-rst` as value
for the Subversion property `svn:mime-type`. See [[​]{.icon}this
example](http://trac.edgewall.org/intertrac/source%3A/trunk/INSTALL "source:/trunk/INSTALL in Trac project trac"){.ext-link}.

### Requirements {#Requirements}

Note that to activate RST support in Trac, the python docutils package
must be installed. If not already available on your operating system,
you can download it at the [[​]{.icon}RST
Website](http://docutils.sourceforge.net/rst.html){.ext-link}.

Install docutils using `easy_install docutils`. Do not use the package
manager of your OS (e.g. `apt-get install python-docutils`), because
Trac will not find docutils then.

### More information on RST {#MoreinformationonRST}

-   reStructuredText Website ---
    [[​]{.icon}http://docutils.sourceforge.net/rst.html](http://docutils.sourceforge.net/rst.html){.ext-link}
-   RST Quick Reference ---
    [[​]{.icon}http://docutils.sourceforge.net/docs/rst/quickref.html](http://docutils.sourceforge.net/docs/rst/quickref.html){.ext-link}

------------------------------------------------------------------------

Using RST in Trac {#UsingRSTinTrac}
-----------------

To specify that a block of text should be parsed using RST, use the
*rst* processor.

### [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} in reStructuredText {#TracLinksinreStructuredText}

-   Trac provides a custom RST directive `trac::` to allow
    [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} from
    within RST text.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | ::: {.document}                   |
| {{{                               | This is a reference to            |
| #!rst                             | [\#42](http://trac.sasview.org/ti |
| This is a reference to |a ticket| | cket/42){.reference               |
|                                   | .external}                        |
| .. |a ticket| trac:: #42          | :::                               |
| }}}                               |                                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

-   Trac allows an even easier way of creating
    [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} in RST,
    using the custom `:trac:` role.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | ::: {.document}                   |
| {{{                               | This is a reference to ticket     |
| #!rst                             | [\#12](http://trac.sasview.org/ti |
| This is a reference to ticket `#1 | cket/12){.reference               |
| 2`:trac:                          | .external}                        |
|                                   |                                   |
| To learn how to use Trac, see `Tr | To learn how to use Trac, see     |
| acGuide`:trac:                    | [TracGuide](http://trac.sasview.o |
| }}}                               | rg/wiki/TracGuide){.reference     |
| ```                               | .external}                        |
|                                   | :::                               |
+-----------------------------------+-----------------------------------+

> For a complete example of all uses of the `:trac:` role, please see
> [WikiRestructuredTextLinks](http://trac.sasview.org/wiki/WikiRestructuredTextLinks){.wiki}.

### Syntax highlighting in reStructuredText {#SyntaxhighlightinginreStructuredText}

There is a directive for doing
[TracSyntaxColoring](http://trac.sasview.org/wiki/TracSyntaxColoring){.wiki}
in RST as well. The directive is called code-block

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | ::: {.document}                   |
| {{{                               | ::: {.code}                       |
| #!rst                             |     class Test:                   |
|                                   |         def TestFunction(self):   |
| .. code-block:: python            |             pass                  |
|                                   | :::                               |
|    class Test:                    | :::                               |
|                                   |                                   |
|        def TestFunction(self):    |                                   |
|            pass                   |                                   |
|                                   |                                   |
| }}}                               |                                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Note the need to indent the code at least one character after the
`.. code-block` directive.

### Wiki Macros in reStructuredText {#WikiMacrosinreStructuredText}

For doing [Wiki Macros](http://trac.sasview.org/wiki/WikiMacros){.wiki}
in RST you use the same directive as for syntax highlighting i.e
code-block.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | ::: {.document}                   |
| {{{                               | <div>                             |
| #!rst                             |                                   |
|                                   | ### Oct 5, 2016                   |
| .. code-block:: RecentChanges     |                                   |
|                                   | -   [TracNavigation](http://trac. |
|    Trac,3                         | sasview.org/wiki/TracNavigation)  |
|                                   |     ([diff](http://trac.sasview.o |
| }}}                               | rg/wiki/TracNavigation?action=dif |
| ```                               | f&version=4))                     |
|                                   | -   [TracIni](http://trac.sasview |
|                                   | .org/wiki/TracIni)                |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracIni?action=diff&versi |
|                                   | on=4))                            |
|                                   | -   [TracModPython](http://trac.s |
|                                   | asview.org/wiki/TracModPython)    |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracModPython?action=diff |
|                                   | &version=3))                      |
|                                   |                                   |
|                                   | </div>                            |
|                                   | :::                               |
+-----------------------------------+-----------------------------------+

Or a more concise Wiki Macro like syntax is also available, using the
`:code-block:` role:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | ::: {.document}                   |
| {{{                               | <div>                             |
| #!rst                             |                                   |
|                                   | ### Oct 5, 2016                   |
| :code-block:`RecentChanges:Trac,3 |                                   |
| `                                 | -   [TracNavigation](http://trac. |
| }}}                               | sasview.org/wiki/TracNavigation)  |
| ```                               |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracNavigation?action=dif |
|                                   | f&version=4))                     |
|                                   | -   [TracIni](http://trac.sasview |
|                                   | .org/wiki/TracIni)                |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracIni?action=diff&versi |
|                                   | on=4))                            |
|                                   | -   [TracModPython](http://trac.s |
|                                   | asview.org/wiki/TracModPython)    |
|                                   |     ([diff](http://trac.sasview.o |
|                                   | rg/wiki/TracModPython?action=diff |
|                                   | &version=3))                      |
|                                   |                                   |
|                                   | </div>                            |
|                                   | :::                               |
+-----------------------------------+-----------------------------------+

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
reStructuredText is **nice**. It has its own
[webpage](http://docutils.sourceforge.net/rst.html){.reference
.external}.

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

See also ticket [\#42](http://trac.sasview.org/ticket/42){.reference
.external}.
:::

------------------------------------------------------------------------

See also:
[WikiRestructuredTextLinks](http://trac.sasview.org/wiki/WikiRestructuredTextLinks){.wiki},
[WikiProcessors](http://trac.sasview.org/wiki/WikiProcessors){.wiki},
[WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki}
