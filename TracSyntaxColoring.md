Syntax Coloring of Source Code
==============================

Trac supports language-specific syntax highlighting of source code
within wiki formatted text in [wiki processors](WikiProcessors.html)
blocks and in the [repository browser](TracBrowser.html) .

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
these packages (see [\#ExtraSoftware](TracSyntaxColoring.html) section
below). If none of these packages is available, Trac will display the
data as plain text.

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

MIME Types [WikiProcessors](WikiProcessors.html)
application/atom+xmlxmlapplication/jsonjsonapplication/msworddoc
dotapplication/pdfpdfapplication/postscriptpostscript
psapplication/rss+xmlrssapplication/rtfrtfapplication/x-awkawk gawk mawk
nawkapplication/x-befungebefungeapplication/x-brainfuckbf
brainfuckapplication/x-clojureclj
clojureapplication/x-coldfusioncfmapplication/x-cshcsh
tcshapplication/x-cythoncython
pyxapplication/x-dos-batchbatapplication/x-ecleclapplication/x-evoqueevoqueapplication/x-fantomfanapplication/x-gooddata-maqlmaqlapplication/x-httpd-lasso\[89\]html+lassoapplication/x-httpd-php5html+phpapplication/x-hybrishy
hybrisapplication/x-jinjadjango
jinjaapplication/x-jspjspapplication/x-juliajl
juliaapplication/x-kidgenshi kid xml+genshi
xml+kidapplication/x-lualuaapplication/x-makomakoapplication/x-masonmasonapplication/x-moonscriptmoon
moonscriptapplication/x-myghtymyghtyapplication/x-newlispnewlispapplication/x-openedgeabl
openedge progressapplication/x-perlperl
plapplication/x-pygments-tokensrawapplication/x-pypylogpypy
pypylogapplication/x-pythonpy python sageapplication/x-python3py3
python3application/x-qmlQt Meta Language Qt modeling Language
qmlapplication/x-racketracket rktapplication/x-rubyduby rb
rubyapplication/x-ruby-templatingerbapplication/x-schemescheme
scmapplication/x-sh-sessionshell-sessionapplication/x-shell-sessionconsoleapplication/x-shellscriptbash
ksh shapplication/x-smartysmartyapplication/x-spitfirecheetah
spitfireapplication/x-sspsspapplication/x-standardmlsmlapplication/x-tcltclapplication/x-troffroff
troffapplication/x-urbiscripturbiscriptapplication/x-yamlymlapplication/xhtml+xmlhtmlapplication/xml+evoquexml+evoqueapplication/xml+jinjaxml+django
xml+jinjaapplication/xml+lassoxml+lassoapplication/xml+makoxml+makoapplication/xml+myghtyxml+myghtyapplication/xml+phpxml+phpapplication/xml+rubyxml+erb
xml+rubyapplication/xml+smartyxml+smartyapplication/xml+spitfirexml+cheetah
xml+spitfireapplication/xml+velocityxml+velocityapplication/xml-dtddtdapplication/xqueryxq
xql xqm xquery
xqyapplication/xsl+xmlxslapplication/xslt+xmlxsltimage/svg+xmlsvgimage/x-iconicomodel/vrmlvrml
wrltext/actionscriptactionscript3 as3text/actionscript3actionscript
astext/coffeescriptcoffee-script
coffeescripttext/csscsstext/css+genshicss+genshi
css+genshitexttext/css+jinjacss+django
css+jinjatext/css+lassocss+lassotext/css+makocss+makotext/css+myghtycss+myghtytext/css+phpcss+phptext/css+rubycss+erb
css+rubytext/css+smartycss+smartytext/gettextpo pottext/haxehaXe
hxtext/htmlhtmtext/html+evoquehtml+evoquetext/html+genshihtml+genshi
html+kidtext/html+jinjahtml+django
html+jinjatext/html+makohtml+makotext/html+myghtyhtml+myghtytext/html+rubyhtml+erb
html+ruby rhtmltext/html+smartyhtml+smartytext/html+spitfirehtml+cheetah
html+spitfiretext/html+velocityhtml+velocitytext/idlidltext/javascriptjavascript
jstext/javascript+genshijavascript+genshi javascript+genshitext
js+genshi js+genshitexttext/javascript+jinjajavascript+django
javascript+jinja js+django js+jinjatext/javascript+lassojavascript+lasso
js+lassotext/javascript+makojavascript+mako
js+makotext/javascript+mygthyjavascript+myghty
js+myghtytext/javascript+phpjavascript+php
js+phptext/javascript+rubyjavascript+erb javascript+ruby js+erb
js+rubytext/javascript+smartyjavascript+smarty
js+smartytext/javascript+spitfirejavascript+cheetah javascript+spitfire
js+cheetah js+spitfiretext/livescriptlive-script
livescripttext/matlabmatlabtext/octaveoctavetext/plainAUTHORS COPYING
ChangeLog INSTALL README RELEASE TXT text
txttext/prs.fallenstein.rstrest restructuredtext
rsttext/scilabscilabtext/smalismalitext/troffgroff man
nrofftext/x-abapabaptext/x-adaada ada95ada2005 adb
adstext/x-apacheconfaconf apache
apacheconftext/x-asmasmtext/x-aspasptext/x-aspectjaspectjtext/x-asymptoteasy
asymptotetext/x-autohotkeyahktext/x-autoitAutoit
autoittext/x-bbcodebbcodetext/x-bmxblitzmax
bmaxtext/x-boobootext/x-c++hdrH HH c++hdr hh hpptext/x-c++srcC C++ CC
c++ c++src cc
cpptext/x-c-objdumpc-objdumptext/x-ceylonceylontext/x-chdrchdr
htext/x-cmakecmaketext/x-cobolcoboltext/x-common-lispcl
common-lisptext/x-coqcoqtext/x-cpp-objdumpc++-objdumb cpp-objdump
cxx-objdumptext/x-crocsrccroctext/x-csharpC\# c\# cs csharptext/x-csrcc
csrc xstext/x-cudacu
cudatext/x-d-objdumpd-objdumptext/x-dartdarttext/x-dgdgtext/x-diffpatchtext/x-dsrcdtext/x-dylandylantext/x-dylan-consoledylan-console
dylan-repltext/x-dylan-liddylan-lid lidtext/x-ecsrcectext/x-eiffele
eiffeltext/x-elispel elisptext/x-elixirelixir ex
exstext/x-elixir-shellsessioniextext/x-erl-shellsessionerltext/x-erlangerlangtext/x-factorfactortext/x-fancysrcfancy
fytext/x-felixfelix flxtext/x-fortranf
fortrantext/x-fsharpfsharptext/x-gasgastext/x-genshigenshitexttext/x-gherkinCucumber
Gherkin cucumber
gherkintext/x-glslsrcglsltext/x-gnuplotgnuplottext/x-gooddata-clgooddata-cltext/x-gosrcgotext/x-gosugosutext/x-gosu-templategsttext/x-groovygroovytext/x-hamlHAML
hamltext/x-haskellhaskell hstext/x-idlicetext/x-infinftext/x-inicfg
initext/x-iokesrcik ioketext/x-iosrciotext/x-irclogirctext/x-jadeJADE
jadetext/x-javajavatext/x-java-propertiespropertiestext/x-jbstDuel
Engine Duel View JBST JsonML+BST duel jbsttext/x-kconfigkconfig
kernel-config linux-config
menuconfigtext/x-kokakokatext/x-kotlinkotlintext/x-lassolasso
lassoscripttext/x-latexlatex textext/x-lighttpd-conflighttpd
lightytext/x-literate-haskelllhs
literate-haskelltext/x-llvmllvmtext/x-logoslogostext/x-logtalklogtalktext/x-m4m4text/x-mailmailtext/x-makefileGNUMakefile
Makefile bsdmake make makefile mf
mktext/x-minidsrcminidtext/x-modelicamodelicatext/x-modula2m2
modula2text/x-monkeymonkeytext/x-moocodemoocodetext/x-mysqlmysqltext/x-nasmnasmtext/x-nemerlenemerletext/x-newspeaknewspeaktext/x-nginx-confnginxtext/x-nimrodnim
nimrodtext/x-nsisnsh nsi nsistext/x-objcm
mmtext/x-objdumpobjdumptext/x-objective-cobj-c objc objective-c
objectivectext/x-objective-c++obj-c++ objc++ objective-c++
objectivec++text/x-objective-jobj-j objective-j objectivej
objjtext/x-ocamlml mli
ocamltext/x-oocooctext/x-opaopatext/x-pascaldelphi objectpascal pas
pascaltext/x-patchdiff udifftext/x-perlPL pmtext/x-phpphp php3 php4
php5text/x-plpgsqlplpgsqltext/x-postgresqlpostgres
postgresqltext/x-postgresql-psqlpostgres-console postgresql-console
psqltext/x-povraypovtext/x-powershellposh powershell
ps1text/x-prologprologtext/x-psppsptext/x-pyrexpyrextext/x-python-doctestpycontext/x-python-tracebackpytbtext/x-python3-tracebackpy3tbtext/x-r-docrdtext/x-r-profiler
s splustext/x-rebolreboltext/x-rfcrfctext/x-robotframeworkRobotFramework
robotframeworktext/x-rpm-specspectext/x-ruby-shellsessionirb
rbcontext/x-rustsrcrusttext/x-sassSASS
sasstext/x-scalascalatext/x-scamlSCAML
scamltext/x-scssscsstext/x-smalltalksmalltalk
squeaktext/x-snobolsnoboltext/x-sourcepawnsptext/x-sqlsqltext/x-sqlite3-consolesqlite3text/x-squidconfsquid
squid.conf squidconftext/x-systemverilogsv
systemverilogtext/x-teateatext/x-textiletextile txtltext/x-trac-wikimoin
trac-wikitext/x-typescripttstext/x-valavala vapitext/x-vbabas vb vb.net
vba vbnettext/x-verilogv verilogtext/x-vhdlvhd
vhdltext/x-vimvimtext/x-windows-registryregistrytext/x-xtendxtendtext/x-yamlyamltext/x-zshzsh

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
settings are enabled in the [TracIni](TracIni.html) (those settings are
present in multiple sections, as there are different security concerns
depending where the document comes from). If you want to ensure that an
HTML document gets syntax highlighted and not rendered, use the text/xml
mimetype.

If mimetype such as \'svn:mime-type\' is set to \'text/plain\', there is
no coloring even if file is known type like \'java\'.

### List of Languages Supported, by Highlighter

This list is only indicative.

SilverCity Enscript Pygments Ada ✓ Asm ✓ Apache Conf ✓ ASP ✓ ✓ C ✓ ✓ ✓
C\# ✓ ^[(1)](TracSyntaxColoring.html)^ ✓ C++ ✓ ✓ ✓ CMake ? ? ✓ Java ✓
^[(2)](TracSyntaxColoring.html)^ ✓ ✓ Awk ✓ Boo ✓ CSS ✓ ✓ Python Doctests
✓ Diff ✓ ✓ Eiffel ✓ Elisp ✓ Fortran ✓ ^[(1)](TracSyntaxColoring.html)^ ✓
Haskell ✓ ✓ Genshi ✓ HTML ✓ ✓ ✓ IDL ✓ INI ✓ Javascript ✓ ✓ ✓ Lua ✓ m4 ✓
Makefile ✓ ✓ Mako ✓ Matlab ^[(3)](TracSyntaxColoring.html)^ ✓ ✓ Mygthy ✓
Objective-C ✓ ✓ OCaml ✓ Pascal ✓ ✓ Perl ✓ ✓ ✓ PHP ✓ ✓ PSP ✓ Pyrex ✓
Python ✓ ✓ ✓ Ruby ✓ ✓ ^[(1)](TracSyntaxColoring.html)^ ✓ Scheme ✓ ✓
Shell ✓ ✓ Smarty ✓ SQL ✓ ✓ ✓ Troff ✓ ✓ TCL ✓ Tex ✓ ✓ Verilog ✓
^[(2)](TracSyntaxColoring.html)^ ✓ VHDL ✓ Visual Basic ✓ ✓ VRML ✓ XML ✓
✓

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

See also: [WikiProcessors](WikiProcessors.html) ,
[WikiFormatting](WikiFormatting.html) , [TracWiki](TracWiki.html) ,
[TracBrowser](TracBrowser.html)
