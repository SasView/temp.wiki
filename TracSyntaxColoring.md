Syntax Coloring of Source Code
==============================

Trac supports language-specific syntax highlighting of source code
within wiki formatted text in [wiki
processors](WikiProcessors#CodeHighlightingSupport) blocks and in the
[repository browser](TracBrowser) .

To do this, Trac uses external libraries with support for a great number
of programming languages.

Currently Trac supports syntax coloring using one or more of the
following packages:

-   [​Pygments](http://pygments.pocoo.org/) , by far the preferred
    system, as it covers a wide range of programming languages and other
    structured texts and is actively supported
-   [​GNU Enscript](http://www.codento.com/people/mtr/genscript/) ,
    commonly available on Unix but somewhat unsupported on Windows
-   [​SilverCity](http://silvercity.sourceforge.net/) , legacy system,
    some versions can be
    [​problematic](http://trac.edgewall.org/wiki/TracFaq#why-is-my-css-code-not-being-highlighted-even-though-i-have-silvercity-installed)

To activate syntax coloring, simply install either one (or more) of
these packages (see [\#ExtraSoftware](TracSyntaxColoring#ExtraSoftware)
section below). If none of these packages is available, Trac will
display the data as plain text.

### About Pygments

Starting with trac 0.11 [​pygments](http://pygments.org/) will be the
new default highlighter. It\'s a highlighting library implemented in
pure python, very fast, easy to extend and [​well
documented](http://pygments.org/docs/) .

The Pygments default style can specified in the
[mime-viewer](http://trac.sasview.org/wiki/TracIni#mimeviewer-section)
section of trac.ini. The default style can be overridden by setting a
Style preference on the [preferences
page](http://trac.sasview.org/prefs/pygments) .

It\'s very likely that the list below is outdated because the list of
supported pygments lexers is growing weekly. Just have a look at the
page of [​supported lexers](http://pygments.org/docs/lexers/) on the
pygments webpage.

Syntax Coloring Support
-----------------------

### Known MIME Types

  MIME Types [WikiProcessors](WikiProcessors)
  ---------------------------------------------
  application/atom+xml

Note that the rich content may be directly *rendered* instead of syntax
highlighted. This usually depends on which auxiliary packages are
installed and on which components are activated in your setup. For
example a text/x-rst document will be rendered via docutils if it is
installed and the trac.mimeview.rst.ReStructuredTextRenderer is not
disabled, and will be syntax highlighted otherwise.

In a similar way, a document with the mimetype text/x-trac-wiki is
rendered using the Trac wiki formatter, unless the
trac.mimeview.api.WikiTextRenderer component is disabled.

HTML documents are directly rendered only if the render\_unsafe\_html
settings are enabled in the [TracIni](TracIni) (those settings are
present in multiple sections, as there are different security concerns
depending where the document comes from). If you want to ensure that an
HTML document gets syntax highlighted and not rendered, use the text/xml
mimetype.

If mimetype such as \'svn:mime-type\' is set to \'text/plain\', there is
no coloring even if file is known type like \'java\'.

### List of Languages Supported, by Highlighter

This list is only indicative.

  ------------------------------ ------- ------- --------------- --------- --------- ---------------------------------------- ----------- ------------- ------------------------------------------- ------- ------- --------- ------------------- ---------- ---------- --------- -------------------------------------------- ------------- ---------- ------------ ------- ------- ------------------ ------- ------ -------------- -------- ------------------------------------------- ---------- ----------------- --------- ------------ ------------ --------- ------- --------- -------------- ------------------------------------------- ------------ ----------- ---------- ----------- ----------- ------- --------- -------------------------------------------- -------- ------------------ -------- ---------
  SilverCity Enscript Pygments   Ada ✓   Asm ✓   Apache Conf ✓   ASP ✓ ✓   C ✓ ✓ ✓   C\# ✓ ^[(1)](TracSyntaxColoring#a1)^ ✓   C++ ✓ ✓ ✓   CMake ? ? ✓   Java ✓ ^[(2)](TracSyntaxColoring#a2)^ ✓ ✓   Awk ✓   Boo ✓   CSS ✓ ✓   Python Doctests ✓   Diff ✓ ✓   Eiffel ✓   Elisp ✓   Fortran ✓ ^[(1)](TracSyntaxColoring#a1)^ ✓   Haskell ✓ ✓   Genshi ✓   HTML ✓ ✓ ✓   IDL ✓   INI ✓   Javascript ✓ ✓ ✓   Lua ✓   m4 ✓   Makefile ✓ ✓   Mako ✓   Matlab ^[(3)](TracSyntaxColoring#a3)^ ✓ ✓   Mygthy ✓   Objective-C ✓ ✓   OCaml ✓   Pascal ✓ ✓   Perl ✓ ✓ ✓   PHP ✓ ✓   PSP ✓   Pyrex ✓   Python ✓ ✓ ✓   Ruby ✓ ✓ ^[(1)](TracSyntaxColoring#a1)^ ✓   Scheme ✓ ✓   Shell ✓ ✓   Smarty ✓   SQL ✓ ✓ ✓   Troff ✓ ✓   TCL ✓   Tex ✓ ✓   Verilog ✓ ^[(2)](TracSyntaxColoring#a2)^ ✓   VHDL ✓   Visual Basic ✓ ✓   VRML ✓   XML ✓ ✓
  ------------------------------ ------- ------- --------------- --------- --------- ---------------------------------------- ----------- ------------- ------------------------------------------- ------- ------- --------- ------------------- ---------- ---------- --------- -------------------------------------------- ------------- ---------- ------------ ------- ------- ------------------ ------- ------ -------------- -------- ------------------------------------------- ---------- ----------------- --------- ------------ ------------ --------- ------- --------- -------------- ------------------------------------------- ------------ ----------- ---------- ----------- ----------- ------- --------- -------------------------------------------- -------- ------------------ -------- ---------

*(1) Not included in the Enscript distribution. Additional highlighting
rules can be obtained for [​Ruby](http://neugierig.org/software/ruby/) ,
[​C\#](http://wiki.hasno.info/index.php/Csharp.st) , [​Fortran
90x/2003](http://wiki.hasno.info/index.php/F90.st)*

*(2) since Silvercity 0.9.7 released on 2006-11-23*

*(3) By default .m files are considered Objective-C files. In order to
treat .m files as MATLAB files, add \"text/matlab:m\" to the
\"mime\_map\" setting in the [\[mimeviewer\] section of
trac.ini](http://trac.sasview.org/wiki/TracIni#mimeviewer-section) .*

Extra Software
--------------

-   GNU Enscript ---
    [​http://directory.fsf.org/GNU/enscript.html](http://directory.fsf.org/GNU/enscript.html)
-   GNU Enscript for Windows ---
    [​http://gnuwin32.sourceforge.net/packages/enscript.htm](http://gnuwin32.sourceforge.net/packages/enscript.htm)
-   SilverCity ---
    [​http://silvercity.sf.net/](http://silvercity.sf.net/)
-   **Pygments --- [​http://pygments.org/](http://pygments.org/)**

------------------------------------------------------------------------

See also: [WikiProcessors](WikiProcessors) ,
[WikiFormatting](WikiFormatting) , [TracWiki](TracWiki) ,
[TracBrowser](TracBrowser)
