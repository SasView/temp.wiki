\<html\>\<body\>\<h1 id=\"SyntaxColoringofSourceCode\"\>Syntax Coloring
of Source Code\</h1\>

Trac supports language-specific syntax highlighting of source code
within wiki formatted text in [wiki
processors](WikiProcessors#CodeHighlightingSupport) blocks and in the
[repository browser](TracBrowser) .

To do this, Trac uses external libraries with support for a great number
of programming languages.

Currently Trac supports syntax coloring using one or more of the
following packages:

-   [\<span
    class=\"icon\"\>​\</span\>Pygments](http://pygments.pocoo.org/) , by
    far the preferred system, as it covers a wide range of programming
    languages and other structured texts and is actively supported
-   [\<span class=\"icon\"\>​\</span\>GNU
    Enscript](http://www.codento.com/people/mtr/genscript/) , commonly
    available on Unix but somewhat unsupported on Windows
-   [\<span
    class=\"icon\"\>​\</span\>SilverCity](http://silvercity.sourceforge.net/)
    , legacy system, some versions can be [\<span
    class=\"icon\"\>​\</span\>problematic](http://trac.edgewall.org/wiki/TracFaq#why-is-my-css-code-not-being-highlighted-even-though-i-have-silvercity-installed)

To activate syntax coloring, simply install either one (or more) of
these packages (see [\#ExtraSoftware](TracSyntaxColoring#ExtraSoftware)
section below). If none of these packages is available, Trac will
display the data as plain text.

\<h3 id=\"AboutPygments\"\>About Pygments\</h3\>

Starting with trac 0.11 [\<span
class=\"icon\"\>​\</span\>pygments](http://pygments.org/) will be the
new default highlighter. It\'s a highlighting library implemented in
pure python, very fast, easy to extend and [\<span
class=\"icon\"\>​\</span\>well documented](http://pygments.org/docs/) .

The Pygments default style can specified in the
[mime-viewer](http://trac.sasview.org/wiki/TracIni#mimeviewer-section)
section of trac.ini. The default style can be overridden by setting a
Style preference on the [preferences
page](http://trac.sasview.org/prefs/pygments) .

It\'s very likely that the list below is outdated because the list of
supported pygments lexers is growing weekly. Just have a look at the
page of [\<span class=\"icon\"\>​\</span\>supported
lexers](http://pygments.org/docs/lexers/) on the pygments webpage.

\<h2 id=\"SyntaxColoringSupport\"\>Syntax Coloring Support\</h2\> \<h3
id=\"KnownMIMETypes\"\>Known MIME Types\</h3\>

\<div class=\"mimetypes\"\>\<thead\>\</thead\>\<tbody\>\</tbody\>

\<tbody\>

MIME Types

[WikiProcessors](WikiProcessors)

\<tt\>application/atom+xml\</tt\>

`       xml      `

\<tt\>application/json\</tt\>

`       json      `

\<tt\>application/msword\</tt\>

`       doc dot      `

\<tt\>application/pdf\</tt\>

`       pdf      `

\<tt\>application/postscript\</tt\>

`       postscript ps      `

\<tt\>application/rss+xml\</tt\>

`       rss      `

\<tt\>application/rtf\</tt\>

`       rtf      `

\<tt\>application/x-awk\</tt\>

`       awk gawk mawk nawk      `

\<tt\>application/x-befunge\</tt\>

`       befunge      `

\<tt\>application/x-brainfuck\</tt\>

`       bf brainfuck      `

\<tt\>application/x-clojure\</tt\>

`       clj clojure      `

\<tt\>application/x-coldfusion\</tt\>

`       cfm      `

\<tt\>application/x-csh\</tt\>

`       csh tcsh      `

\<tt\>application/x-cython\</tt\>

`       cython pyx      `

\<tt\>application/x-dos-batch\</tt\>

`       bat      `

\<tt\>application/x-ecl\</tt\>

`       ecl      `

\<tt\>application/x-evoque\</tt\>

`       evoque      `

\<tt\>application/x-fantom\</tt\>

`       fan      `

\<tt\>application/x-gooddata-maql\</tt\>

`       maql      `

\<tt\>application/x-httpd-lasso\[89\]\</tt\>

`       html+lasso      `

\<tt\>application/x-httpd-php5\</tt\>

`       html+php      `

\<tt\>application/x-hybris\</tt\>

`       hy hybris      `

\<tt\>application/x-jinja\</tt\>

`       django jinja      `

\<tt\>application/x-jsp\</tt\>

`       jsp      `

\<tt\>application/x-julia\</tt\>

`       jl julia      `

\<tt\>application/x-kid\</tt\>

`       genshi kid xml+genshi xml+kid      `

\<tt\>application/x-lua\</tt\>

`       lua      `

\<tt\>application/x-mako\</tt\>

`       mako      `

\<tt\>application/x-mason\</tt\>

`       mason      `

\<tt\>application/x-moonscript\</tt\>

`       moon moonscript      `

\<tt\>application/x-myghty\</tt\>

`       myghty      `

\<tt\>application/x-newlisp\</tt\>

`       newlisp      `

\<tt\>application/x-openedge\</tt\>

`       abl openedge progress      `

\<tt\>application/x-perl\</tt\>

`       perl pl      `

\<tt\>application/x-pygments-tokens\</tt\>

`       raw      `

\<tt\>application/x-pypylog\</tt\>

`       pypy pypylog      `

\<tt\>application/x-python\</tt\>

`       py python sage      `

\<tt\>application/x-python3\</tt\>

`       py3 python3      `

\<tt\>application/x-qml\</tt\>

`       Qt Meta Language Qt modeling Language qml      `

\<tt\>application/x-racket\</tt\>

`       racket rkt      `

\<tt\>application/x-ruby\</tt\>

`       duby rb ruby      `

\<tt\>application/x-ruby-templating\</tt\>

`       erb      `

\<tt\>application/x-scheme\</tt\>

`       scheme scm      `

\<tt\>application/x-sh-session\</tt\>

`       shell-session      `

\<tt\>application/x-shell-session\</tt\>

`       console      `

\<tt\>application/x-shellscript\</tt\>

`       bash ksh sh      `

\<tt\>application/x-smarty\</tt\>

`       smarty      `

\<tt\>application/x-spitfire\</tt\>

`       cheetah spitfire      `

\<tt\>application/x-ssp\</tt\>

`       ssp      `

\<tt\>application/x-standardml\</tt\>

`       sml      `

\<tt\>application/x-tcl\</tt\>

`       tcl      `

\<tt\>application/x-troff\</tt\>

`       roff troff      `

\<tt\>application/x-urbiscript\</tt\>

`       urbiscript      `

\<tt\>application/x-yaml\</tt\>

`       yml      `

\<tt\>application/xhtml+xml\</tt\>

`       html      `

\<tt\>application/xml+evoque\</tt\>

`       xml+evoque      `

\<tt\>application/xml+jinja\</tt\>

`       xml+django xml+jinja      `

\<tt\>application/xml+lasso\</tt\>

`       xml+lasso      `

\<tt\>application/xml+mako\</tt\>

`       xml+mako      `

\<tt\>application/xml+myghty\</tt\>

`       xml+myghty      `

\<tt\>application/xml+php\</tt\>

`       xml+php      `

\<tt\>application/xml+ruby\</tt\>

`       xml+erb xml+ruby      `

\<tt\>application/xml+smarty\</tt\>

`       xml+smarty      `

\<tt\>application/xml+spitfire\</tt\>

`       xml+cheetah xml+spitfire      `

\<tt\>application/xml+velocity\</tt\>

`       xml+velocity      `

\<tt\>application/xml-dtd\</tt\>

`       dtd      `

\<tt\>application/xquery\</tt\>

`       xq xql xqm xquery xqy      `

\<tt\>application/xsl+xml\</tt\>

`       xsl      `

\<tt\>application/xslt+xml\</tt\>

`       xslt      `

\<tt\>image/svg+xml\</tt\>

`       svg      `

\<tt\>image/x-icon\</tt\>

`       ico      `

\<tt\>model/vrml\</tt\>

`       vrml wrl      `

\<tt\>text/actionscript\</tt\>

`       actionscript3 as3      `

\<tt\>text/actionscript3\</tt\>

`       actionscript as      `

\<tt\>text/coffeescript\</tt\>

`       coffee-script coffeescript      `

\<tt\>text/css\</tt\>

`       css      `

\<tt\>text/css+genshi\</tt\>

`       css+genshi css+genshitext      `

\<tt\>text/css+jinja\</tt\>

`       css+django css+jinja      `

\<tt\>text/css+lasso\</tt\>

`       css+lasso      `

\<tt\>text/css+mako\</tt\>

`       css+mako      `

\<tt\>text/css+myghty\</tt\>

`       css+myghty      `

\<tt\>text/css+php\</tt\>

`       css+php      `

\<tt\>text/css+ruby\</tt\>

`       css+erb css+ruby      `

\<tt\>text/css+smarty\</tt\>

`       css+smarty      `

\<tt\>text/gettext\</tt\>

`       po pot      `

\<tt\>text/haxe\</tt\>

`       haXe hx      `

\<tt\>text/html\</tt\>

`       htm      `

\<tt\>text/html+evoque\</tt\>

`       html+evoque      `

\<tt\>text/html+genshi\</tt\>

`       html+genshi html+kid      `

\<tt\>text/html+jinja\</tt\>

`       html+django html+jinja      `

\<tt\>text/html+mako\</tt\>

`       html+mako      `

\<tt\>text/html+myghty\</tt\>

`       html+myghty      `

\<tt\>text/html+ruby\</tt\>

`       html+erb html+ruby rhtml      `

\<tt\>text/html+smarty\</tt\>

`       html+smarty      `

\<tt\>text/html+spitfire\</tt\>

`       html+cheetah html+spitfire      `

\<tt\>text/html+velocity\</tt\>

`       html+velocity      `

\<tt\>text/idl\</tt\>

`       idl      `

\<tt\>text/javascript\</tt\>

`       javascript js      `

\<tt\>text/javascript+genshi\</tt\>

`       javascript+genshi javascript+genshitext js+genshi js+genshitext      `

\<tt\>text/javascript+jinja\</tt\>

`       javascript+django javascript+jinja js+django js+jinja      `

\<tt\>text/javascript+lasso\</tt\>

`       javascript+lasso js+lasso      `

\<tt\>text/javascript+mako\</tt\>

`       javascript+mako js+mako      `

\<tt\>text/javascript+mygthy\</tt\>

`       javascript+myghty js+myghty      `

\<tt\>text/javascript+php\</tt\>

`       javascript+php js+php      `

\<tt\>text/javascript+ruby\</tt\>

`       javascript+erb javascript+ruby js+erb js+ruby      `

\<tt\>text/javascript+smarty\</tt\>

`       javascript+smarty js+smarty      `

\<tt\>text/javascript+spitfire\</tt\>

`       javascript+cheetah javascript+spitfire js+cheetah js+spitfire      `

\<tt\>text/livescript\</tt\>

`       live-script livescript      `

\<tt\>text/matlab\</tt\>

`       matlab      `

\<tt\>text/octave\</tt\>

`       octave      `

\<tt\>text/plain\</tt\>

`       AUTHORS COPYING ChangeLog INSTALL README RELEASE TXT text txt      `

\<tt\>text/prs.fallenstein.rst\</tt\>

`       rest restructuredtext rst      `

\<tt\>text/scilab\</tt\>

`       scilab      `

\<tt\>text/smali\</tt\>

`       smali      `

\<tt\>text/troff\</tt\>

`       groff man nroff      `

\<tt\>text/x-abap\</tt\>

`       abap      `

\<tt\>text/x-ada\</tt\>

`       ada ada95ada2005 adb ads      `

\<tt\>text/x-apacheconf\</tt\>

`       aconf apache apacheconf      `

\<tt\>text/x-asm\</tt\>

`       asm      `

\<tt\>text/x-asp\</tt\>

`       asp      `

\<tt\>text/x-aspectj\</tt\>

`       aspectj      `

\<tt\>text/x-asymptote\</tt\>

`       asy asymptote      `

\<tt\>text/x-autohotkey\</tt\>

`       ahk      `

\<tt\>text/x-autoit\</tt\>

`       Autoit autoit      `

\<tt\>text/x-bbcode\</tt\>

`       bbcode      `

\<tt\>text/x-bmx\</tt\>

`       blitzmax bmax      `

\<tt\>text/x-boo\</tt\>

`       boo      `

\<tt\>text/x-c++hdr\</tt\>

`       H HH c++hdr hh hpp      `

\<tt\>text/x-c++src\</tt\>

`       C C++ CC c++ c++src cc cpp      `

\<tt\>text/x-c-objdump\</tt\>

`       c-objdump      `

\<tt\>text/x-ceylon\</tt\>

`       ceylon      `

\<tt\>text/x-chdr\</tt\>

`       chdr h      `

\<tt\>text/x-cmake\</tt\>

`       cmake      `

\<tt\>text/x-cobol\</tt\>

`       cobol      `

\<tt\>text/x-common-lisp\</tt\>

`       cl common-lisp      `

\<tt\>text/x-coq\</tt\>

`       coq      `

\<tt\>text/x-cpp-objdump\</tt\>

`       c++-objdumb cpp-objdump cxx-objdump      `

\<tt\>text/x-crocsrc\</tt\>

`       croc      `

\<tt\>text/x-csharp\</tt\>

`       C# c# cs csharp      `

\<tt\>text/x-csrc\</tt\>

`       c csrc xs      `

\<tt\>text/x-cuda\</tt\>

`       cu cuda      `

\<tt\>text/x-d-objdump\</tt\>

`       d-objdump      `

\<tt\>text/x-dart\</tt\>

`       dart      `

\<tt\>text/x-dg\</tt\>

`       dg      `

\<tt\>text/x-diff\</tt\>

`       patch      `

\<tt\>text/x-dsrc\</tt\>

`       d      `

\<tt\>text/x-dylan\</tt\>

`       dylan      `

\<tt\>text/x-dylan-console\</tt\>

`       dylan-console dylan-repl      `

\<tt\>text/x-dylan-lid\</tt\>

`       dylan-lid lid      `

\<tt\>text/x-ecsrc\</tt\>

`       ec      `

\<tt\>text/x-eiffel\</tt\>

`       e eiffel      `

\<tt\>text/x-elisp\</tt\>

`       el elisp      `

\<tt\>text/x-elixir\</tt\>

`       elixir ex exs      `

\<tt\>text/x-elixir-shellsession\</tt\>

`       iex      `

\<tt\>text/x-erl-shellsession\</tt\>

`       erl      `

\<tt\>text/x-erlang\</tt\>

`       erlang      `

\<tt\>text/x-factor\</tt\>

`       factor      `

\<tt\>text/x-fancysrc\</tt\>

`       fancy fy      `

\<tt\>text/x-felix\</tt\>

`       felix flx      `

\<tt\>text/x-fortran\</tt\>

`       f fortran      `

\<tt\>text/x-fsharp\</tt\>

`       fsharp      `

\<tt\>text/x-gas\</tt\>

`       gas      `

\<tt\>text/x-genshi\</tt\>

`       genshitext      `

\<tt\>text/x-gherkin\</tt\>

`       Cucumber Gherkin cucumber gherkin      `

\<tt\>text/x-glslsrc\</tt\>

`       glsl      `

\<tt\>text/x-gnuplot\</tt\>

`       gnuplot      `

\<tt\>text/x-gooddata-cl\</tt\>

`       gooddata-cl      `

\<tt\>text/x-gosrc\</tt\>

`       go      `

\<tt\>text/x-gosu\</tt\>

`       gosu      `

\<tt\>text/x-gosu-template\</tt\>

`       gst      `

\<tt\>text/x-groovy\</tt\>

`       groovy      `

\<tt\>text/x-haml\</tt\>

`       HAML haml      `

\<tt\>text/x-haskell\</tt\>

`       haskell hs      `

\<tt\>text/x-idl\</tt\>

`       ice      `

\<tt\>text/x-inf\</tt\>

`       inf      `

\<tt\>text/x-ini\</tt\>

`       cfg ini      `

\<tt\>text/x-iokesrc\</tt\>

`       ik ioke      `

\<tt\>text/x-iosrc\</tt\>

`       io      `

\<tt\>text/x-irclog\</tt\>

`       irc      `

\<tt\>text/x-jade\</tt\>

`       JADE jade      `

\<tt\>text/x-java\</tt\>

`       java      `

\<tt\>text/x-java-properties\</tt\>

`       properties      `

\<tt\>text/x-jbst\</tt\>

`       Duel Engine Duel View JBST JsonML+BST duel jbst      `

\<tt\>text/x-kconfig\</tt\>

`       kconfig kernel-config linux-config menuconfig      `

\<tt\>text/x-koka\</tt\>

`       koka      `

\<tt\>text/x-kotlin\</tt\>

`       kotlin      `

\<tt\>text/x-lasso\</tt\>

`       lasso lassoscript      `

\<tt\>text/x-latex\</tt\>

`       latex tex      `

\<tt\>text/x-lighttpd-conf\</tt\>

`       lighttpd lighty      `

\<tt\>text/x-literate-haskell\</tt\>

`       lhs literate-haskell      `

\<tt\>text/x-llvm\</tt\>

`       llvm      `

\<tt\>text/x-logos\</tt\>

`       logos      `

\<tt\>text/x-logtalk\</tt\>

`       logtalk      `

\<tt\>text/x-m4\</tt\>

`       m4      `

\<tt\>text/x-mail\</tt\>

`       mail      `

\<tt\>text/x-makefile\</tt\>

`       GNUMakefile Makefile bsdmake make makefile mf mk      `

\<tt\>text/x-minidsrc\</tt\>

`       minid      `

\<tt\>text/x-modelica\</tt\>

`       modelica      `

\<tt\>text/x-modula2\</tt\>

`       m2 modula2      `

\<tt\>text/x-monkey\</tt\>

`       monkey      `

\<tt\>text/x-moocode\</tt\>

`       moocode      `

\<tt\>text/x-mysql\</tt\>

`       mysql      `

\<tt\>text/x-nasm\</tt\>

`       nasm      `

\<tt\>text/x-nemerle\</tt\>

`       nemerle      `

\<tt\>text/x-newspeak\</tt\>

`       newspeak      `

\<tt\>text/x-nginx-conf\</tt\>

`       nginx      `

\<tt\>text/x-nimrod\</tt\>

`       nim nimrod      `

\<tt\>text/x-nsis\</tt\>

`       nsh nsi nsis      `

\<tt\>text/x-objc\</tt\>

`       m mm      `

\<tt\>text/x-objdump\</tt\>

`       objdump      `

\<tt\>text/x-objective-c\</tt\>

`       obj-c objc objective-c objectivec      `

\<tt\>text/x-objective-c++\</tt\>

`       obj-c++ objc++ objective-c++ objectivec++      `

\<tt\>text/x-objective-j\</tt\>

`       obj-j objective-j objectivej objj      `

\<tt\>text/x-ocaml\</tt\>

`       ml mli ocaml      `

\<tt\>text/x-ooc\</tt\>

`       ooc      `

\<tt\>text/x-opa\</tt\>

`       opa      `

\<tt\>text/x-pascal\</tt\>

`       delphi objectpascal pas pascal      `

\<tt\>text/x-patch\</tt\>

`       diff udiff      `

\<tt\>text/x-perl\</tt\>

`       PL pm      `

\<tt\>text/x-php\</tt\>

`       php php3 php4 php5      `

\<tt\>text/x-plpgsql\</tt\>

`       plpgsql      `

\<tt\>text/x-postgresql\</tt\>

`       postgres postgresql      `

\<tt\>text/x-postgresql-psql\</tt\>

`       postgres-console postgresql-console psql      `

\<tt\>text/x-povray\</tt\>

`       pov      `

\<tt\>text/x-powershell\</tt\>

`       posh powershell ps1      `

\<tt\>text/x-prolog\</tt\>

`       prolog      `

\<tt\>text/x-psp\</tt\>

`       psp      `

\<tt\>text/x-pyrex\</tt\>

`       pyrex      `

\<tt\>text/x-python-doctest\</tt\>

`       pycon      `

\<tt\>text/x-python-traceback\</tt\>

`       pytb      `

\<tt\>text/x-python3-traceback\</tt\>

`       py3tb      `

\<tt\>text/x-r-doc\</tt\>

`       rd      `

\<tt\>text/x-r-profile\</tt\>

`       r s splus      `

\<tt\>text/x-rebol\</tt\>

`       rebol      `

\<tt\>text/x-rfc\</tt\>

`       rfc      `

\<tt\>text/x-robotframework\</tt\>

`       RobotFramework robotframework      `

\<tt\>text/x-rpm-spec\</tt\>

`       spec      `

\<tt\>text/x-ruby-shellsession\</tt\>

`       irb rbcon      `

\<tt\>text/x-rustsrc\</tt\>

`       rust      `

\<tt\>text/x-sass\</tt\>

`       SASS sass      `

\<tt\>text/x-scala\</tt\>

`       scala      `

\<tt\>text/x-scaml\</tt\>

`       SCAML scaml      `

\<tt\>text/x-scss\</tt\>

`       scss      `

\<tt\>text/x-smalltalk\</tt\>

`       smalltalk squeak      `

\<tt\>text/x-snobol\</tt\>

`       snobol      `

\<tt\>text/x-sourcepawn\</tt\>

`       sp      `

\<tt\>text/x-sql\</tt\>

`       sql      `

\<tt\>text/x-sqlite3-console\</tt\>

`       sqlite3      `

\<tt\>text/x-squidconf\</tt\>

`       squid squid.conf squidconf      `

\<tt\>text/x-systemverilog\</tt\>

`       sv systemverilog      `

\<tt\>text/x-tea\</tt\>

`       tea      `

\<tt\>text/x-textile\</tt\>

`       textile txtl      `

\<tt\>text/x-trac-wiki\</tt\>

`       moin trac-wiki      `

\<tt\>text/x-typescript\</tt\>

`       ts      `

\<tt\>text/x-vala\</tt\>

`       vala vapi      `

\<tt\>text/x-vba\</tt\>

`       bas vb vb.net vba vbnet      `

\<tt\>text/x-verilog\</tt\>

`       v verilog      `

\<tt\>text/x-vhdl\</tt\>

`       vhd vhdl      `

\<tt\>text/x-vim\</tt\>

`       vim      `

\<tt\>text/x-windows-registry\</tt\>

`       registry      `

\<tt\>text/x-xtend\</tt\>

`       xtend      `

\<tt\>text/x-yaml\</tt\>

`       yaml      `

\<tt\>text/x-zsh\</tt\>

`       zsh      `

\</tbody\>

\</div\>

Note that the rich content may be directly *rendered* instead of syntax
highlighted. This usually depends on which auxiliary packages are
installed and on which components are activated in your setup. For
example a \<tt\>text/x-rst\</tt\> document will be rendered via
\<tt\>docutils\</tt\> if it is installed and the
\<tt\>trac.mimeview.rst.ReStructuredTextRenderer\</tt\> is not disabled,
and will be syntax highlighted otherwise.

In a similar way, a document with the mimetype
\<tt\>text/x-trac-wiki\</tt\> is rendered using the Trac wiki formatter,
unless the \<tt\>trac.mimeview.api.WikiTextRenderer\</tt\> component is
disabled.

HTML documents are directly rendered only if the
\<tt\>render\_unsafe\_html\</tt\> settings are enabled in the
[TracIni](TracIni) (those settings are present in multiple sections, as
there are different security concerns depending where the document comes
from). If you want to ensure that an HTML document gets syntax
highlighted and not rendered, use the \<tt\>text/xml\</tt\> mimetype.

If mimetype such as \'svn:mime-type\' is set to \'text/plain\', there is
no coloring even if file is known type like \'java\'.

\<h3 id=\"language-supported\"\>List of Languages Supported, by
Highlighter\</h3\>

This list is only indicative.

\<tbody\>

SilverCity

Enscript

Pygments

Ada

✓

Asm

✓

Apache Conf

✓

ASP

✓

✓

C

✓

✓

✓

C\#

✓ \<sup\> [(1)](TracSyntaxColoring#a1) \</sup\>

✓

C++

✓

✓

✓

CMake

?

?

✓

Java

✓ \<sup\> [(2)](TracSyntaxColoring#a2) \</sup\>

✓

✓

Awk

✓

Boo

✓

CSS

✓

✓

Python Doctests

✓

Diff

✓

✓

Eiffel

✓

Elisp

✓

Fortran

✓ \<sup\> [(1)](TracSyntaxColoring#a1) \</sup\>

✓

Haskell

✓

✓

Genshi

✓

HTML

✓

✓

✓

IDL

✓

INI

✓

Javascript

✓

✓

✓

Lua

✓

m4

✓

Makefile

✓

✓

Mako

✓

Matlab \<sup\> [(3)](TracSyntaxColoring#a3) \</sup\>

✓

✓

Mygthy

✓

Objective-C

✓

✓

OCaml

✓

Pascal

✓

✓

Perl

✓

✓

✓

PHP

✓

✓

PSP

✓

Pyrex

✓

Python

✓

✓

✓

Ruby

✓

✓ \<sup\> [(1)](TracSyntaxColoring#a1) \</sup\>

✓

Scheme

✓

✓

Shell

✓

✓

Smarty

✓

SQL

✓

✓

✓

Troff

✓

✓

TCL

✓

Tex

✓

✓

Verilog

✓ \<sup\> [(2)](TracSyntaxColoring#a2) \</sup\>

✓

VHDL

✓

Visual Basic

✓

✓

VRML

✓

XML

✓

✓

\</tbody\>

*\<span class=\"wikianchor\" id=\"a1\"\>(1)\</span\> Not included in the
Enscript distribution. Additional highlighting rules can be obtained for
[\<span
class=\"icon\"\>​\</span\>Ruby](http://neugierig.org/software/ruby/) ,
[\<span
class=\"icon\"\>​\</span\>C\#](http://wiki.hasno.info/index.php/Csharp.st)
, [\<span class=\"icon\"\>​\</span\>Fortran
90x/2003](http://wiki.hasno.info/index.php/F90.st)*

*\<span class=\"wikianchor\" id=\"a2\"\>(2)\</span\> since Silvercity
0.9.7 released on 2006-11-23*

*\<span class=\"wikianchor\" id=\"a3\"\>(3)\</span\> By default
\<tt\>.m\</tt\> files are considered Objective-C files. In order to
treat \<tt\>.m\</tt\> files as MATLAB files, add \"text/matlab:m\" to
the \"mime\_map\" setting in the [\[mimeviewer\] section of
trac.ini](http://trac.sasview.org/wiki/TracIni#mimeviewer-section) .*

\<h2 id=\"ExtraSoftware\"\>Extra Software\</h2\>

-   GNU Enscript --- [\<span
    class=\"icon\"\>​\</span\>http://directory.fsf.org/GNU/enscript.html](http://directory.fsf.org/GNU/enscript.html)
-   GNU Enscript for Windows --- [\<span
    class=\"icon\"\>​\</span\>http://gnuwin32.sourceforge.net/packages/enscript.htm](http://gnuwin32.sourceforge.net/packages/enscript.htm)
-   SilverCity --- [\<span
    class=\"icon\"\>​\</span\>http://silvercity.sf.net/](http://silvercity.sf.net/)
-   **Pygments --- [\<span
    class=\"icon\"\>​\</span\>http://pygments.org/](http://pygments.org/)**

\<hr /\>

See also: [WikiProcessors](WikiProcessors) ,
[WikiFormatting](WikiFormatting) , [TracWiki](TracWiki) ,
[TracBrowser](TracBrowser)

\</body\>\</html\>
