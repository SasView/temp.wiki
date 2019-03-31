[InterMapTxt](http://trac.sasview.org/wiki/InterMapTxt){.wiki} {#InterMapTxt}
==============================================================

This is the place for defining [InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} prefixes {#ThisistheplacefordefiningInterWikiprefixes}
--------------------------------------------------------------------------------------------------

This page was modelled after the
[[​]{.icon}MeatBall:InterMapTxt](http://www.usemod.com/cgi-bin/mb.pl?InterMapTxt "InterMapTxt in MeatBall"){.ext-link}
page. In addition, an optional comment is allowed after the mapping.

This page is interpreted in a special way by Trac, in order to support
InterWiki links in a flexible and dynamic way.

The code block after the first line separator in this page will be
interpreted as a list of InterWiki specifications:

``` {.wiki}
prefix <space> URL [<space> # comment]
```

By using `$1`, `$2`, etc. within the URL, it is possible to create
[InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} links which
support multiple arguments, e.g. Trac:ticket:40. The URL itself can be
optionally followed by a comment, which will subsequently be used for
decorating the links using that prefix.

New InterWiki links can be created by adding to that list, in real time.
Note however that *deletions* are also taken into account immediately,
so it may be better to use comments for disabling prefixes.

Also note that InterWiki prefixes are case insensitive.

List of Active Prefixes {#ListofActivePrefixes}
-----------------------

+-----------------------------------+-----------------------------------+
| *Prefix*                          | *Site*                            |
+===================================+===================================+
| [Acronym](http://www.acronymfinde | <http://www.acronymfinder.com/af- |
| r.com/af-query.asp?String=exact&A | query.asp?String=exact&Acronym=>  |
| cronym=RecentChanges)             |                                   |
+-----------------------------------+-----------------------------------+
| [C2find](http://c2.com/cgi/wiki?F | <http://c2.com/cgi/wiki?FindPage& |
| indPage&value=RecentChanges)      | value=>                           |
+-----------------------------------+-----------------------------------+
| [c2Wiki](http://c2.com/cgi/wiki?R | <http://c2.com/cgi/wiki?>         |
| ecentChanges)                     |                                   |
+-----------------------------------+-----------------------------------+
| [Cache](http://www.google.com/sea | <http://www.google.com/search?q=c |
| rch?q=cache:RecentChanges)        | ache:>                            |
+-----------------------------------+-----------------------------------+
| [CheeseShop](http://cheeseshop.py | [Python Package \$1 from the      |
| thon.org/pypi/RecentChanges)      | Cheese                            |
|                                   | Shop](http://cheeseshop.python.or |
|                                   | g/pypi/)                          |
+-----------------------------------+-----------------------------------+
| [CPAN](http://search.cpan.org/per | <http://search.cpan.org/perldoc?> |
| ldoc?RecentChanges)               |                                   |
+-----------------------------------+-----------------------------------+
| [DebianBug](http://bugs.debian.or | <http://bugs.debian.org/>         |
| g/RecentChanges)                  |                                   |
+-----------------------------------+-----------------------------------+
| [DebianPackage](http://packages.d | <http://packages.debian.org/>     |
| ebian.org/RecentChanges)          |                                   |
+-----------------------------------+-----------------------------------+
| [Dictionary](http://www.dict.org/ | <http://www.dict.org/bin/Dict?Dat |
| bin/Dict?Database=*&Form=Dict1&St | abase=*&Form=Dict1&Strategy=*&Que |
| rategy=*&Query=RecentChanges)     | ry=>                              |
+-----------------------------------+-----------------------------------+
| [Google](http://www.google.com/se | <http://www.google.com/search?q=> |
| arch?q=RecentChanges)             |                                   |
+-----------------------------------+-----------------------------------+
| [GoogleGroups](http://groups.goog | [Message \$2 in \$1 Google        |
| le.com/group/RecentChanges/msg/)  | Group](http://groups.google.com/g |
|                                   | roup/$1/msg/$2)                   |
+-----------------------------------+-----------------------------------+
| [ISO](http://en.wikipedia.org/wik | [ISO Standard \$1 in              |
| i/ISO_RecentChanges)              | Wikipedia](http://en.wikipedia.or |
|                                   | g/wiki/ISO_)                      |
+-----------------------------------+-----------------------------------+
| [JargonFile](http://downlode.org/ | <http://downlode.org/perl/jargon- |
| perl/jargon-redirect.cgi?term=Rec | redirect.cgi?term=>               |
| entChanges)                       |                                   |
+-----------------------------------+-----------------------------------+
| [MeatBall](http://www.usemod.com/ | <http://www.usemod.com/cgi-bin/mb |
| cgi-bin/mb.pl?RecentChanges)      | .pl?>                             |
+-----------------------------------+-----------------------------------+
| [Mercurial](http://www.selenic.co | [the wiki for the Mercurial       |
| m/mercurial/wiki/index.cgi/Recent | distributed                       |
| Changes)                          | SCM](http://www.selenic.com/mercu |
|                                   | rial/wiki/index.cgi/)             |
+-----------------------------------+-----------------------------------+
| [MetaWiki](http://sunir.org/apps/ | <http://sunir.org/apps/meta.pl?>  |
| meta.pl?RecentChanges)            |                                   |
+-----------------------------------+-----------------------------------+
| [MetaWikiPedia](http://meta.wikip | <http://meta.wikipedia.org/wiki/> |
| edia.org/wiki/RecentChanges)      |                                   |
+-----------------------------------+-----------------------------------+
| [MODPYTHON](http://issues.apache. | [Issue \$1 in mod\_python\'s JIRA |
| org/jira/browse/MODPYTHON-RecentC | instance](http://issues.apache.or |
| hanges)                           | g/jira/browse/MODPYTHON-)         |
+-----------------------------------+-----------------------------------+
| [MoinMoin](http://moinmoin.wikiwi | <http://moinmoin.wikiwikiweb.de/> |
| kiweb.de/RecentChanges)           |                                   |
+-----------------------------------+-----------------------------------+
| [mysql-bugs](http://bugs.mysql.co | [Bug \#\$1 in MySQL\'s bug        |
| m/bug.php?id=RecentChanges)       | database](http://bugs.mysql.com/b |
|                                   | ug.php?id=)                       |
+-----------------------------------+-----------------------------------+
| [peak](http://peak.telecommunity. | [\$1 in Python Enterprise         |
| com/DevCenter/RecentChanges)      | Application Kit\'s                |
|                                   | Wiki](http://peak.telecommunity.c |
|                                   | om/DevCenter/)                    |
+-----------------------------------+-----------------------------------+
| [PEP](http://www.python.org/peps/ | [Python Enhancement               |
| pep-RecentChanges.html)           | Proposal](http://www.python.org/p |
|                                   | eps/pep-$1.html)                  |
+-----------------------------------+-----------------------------------+
| [PythonBug](http://bugs.python.or | [Python Issue                     |
| g/issueRecentChanges)             | \#\$1](http://bugs.python.org/iss |
|                                   | ue$1)                             |
+-----------------------------------+-----------------------------------+
| [RFC](http://tools.ietf.org/html/ | [IETF\'s RFC                      |
| rfcRecentChanges)                 | \$1](http://tools.ietf.org/html/r |
|                                   | fc$1)                             |
+-----------------------------------+-----------------------------------+
| [SQLite](http://www.sqlite.org/cv | <http://www.sqlite.org/cvstrac/wi |
| strac/wiki?p=RecentChanges)       | ki?p=>                            |
+-----------------------------------+-----------------------------------+
| [SvnWiki](http://www.orcaware.com | [Subversion                       |
| /svn/wiki/RecentChanges)          | Wiki](http://www.orcaware.com/svn |
|                                   | /wiki/)                           |
+-----------------------------------+-----------------------------------+
| [trac-dev](http://thread.gmane.or | [Message \$1 in Trac Development  |
| g/gmane.comp.version-control.subv | Mailing                           |
| ersion.trac.devel/RecentChanges)  | List](http://thread.gmane.org/gma |
|                                   | ne.comp.version-control.subversio |
|                                   | n.trac.devel/)                    |
+-----------------------------------+-----------------------------------+
| [Trac-ML](http://thread.gmane.org | [Message \$1 in Trac Mailing      |
| /gmane.comp.version-control.subve | List](http://thread.gmane.org/gma |
| rsion.trac.general/RecentChanges) | ne.comp.version-control.subversio |
|                                   | n.trac.general/)                  |
+-----------------------------------+-----------------------------------+
| [WhoIs](http://www.whois.sc/Recen | <http://www.whois.sc/>            |
| tChanges)                         |                                   |
+-----------------------------------+-----------------------------------+
| [Why](http://clublet.com/c/c/why? | <http://clublet.com/c/c/why?>     |
| RecentChanges)                    |                                   |
+-----------------------------------+-----------------------------------+
| [WikiPedia](http://en.wikipedia.o | <http://en.wikipedia.org/wiki/>   |
| rg/wiki/RecentChanges)            |                                   |
+-----------------------------------+-----------------------------------+

------------------------------------------------------------------------

Prefix Definitions {#PrefixDefinitions}
------------------

``` {.wiki}
PEP     http://www.python.org/peps/pep-$1.html                                       # Python Enhancement Proposal 
PythonBug http://bugs.python.org/issue$1                                             # Python Issue #$1
Trac-ML  http://thread.gmane.org/gmane.comp.version-control.subversion.trac.general/ # Message $1 in Trac Mailing List
trac-dev http://thread.gmane.org/gmane.comp.version-control.subversion.trac.devel/   # Message $1 in Trac Development Mailing List

Mercurial http://www.selenic.com/mercurial/wiki/index.cgi/ # the wiki for the Mercurial distributed SCM
RFC       http://tools.ietf.org/html/rfc$1 # IETF's RFC $1
ISO       http://en.wikipedia.org/wiki/ISO_ # ISO Standard $1 in Wikipedia

CheeseShop  http://cheeseshop.python.org/pypi/  # Python Package $1 from the Cheese Shop
SQLite      http://www.sqlite.org/cvstrac/wiki?p= 
mysql-bugs  http://bugs.mysql.com/bug.php?id=  # Bug #$1 in MySQL's bug database
peak        http://peak.telecommunity.com/DevCenter/ # $1 in Python Enterprise Application Kit's Wiki
MODPYTHON   http://issues.apache.org/jira/browse/MODPYTHON- # Issue $1 in mod_python's JIRA instance
SvnWiki     http://www.orcaware.com/svn/wiki/ # Subversion Wiki

#
# A arbitrary pick of InterWiki prefixes...
#
Acronym          http://www.acronymfinder.com/af-query.asp?String=exact&Acronym=
C2find           http://c2.com/cgi/wiki?FindPage&value=
Cache            http://www.google.com/search?q=cache:
CPAN             http://search.cpan.org/perldoc?
DebianBug        http://bugs.debian.org/
DebianPackage    http://packages.debian.org/
Dictionary       http://www.dict.org/bin/Dict?Database=*&Form=Dict1&Strategy=*&Query=
Google           http://www.google.com/search?q=
GoogleGroups     http://groups.google.com/group/$1/msg/$2        # Message $2 in $1 Google Group
JargonFile       http://downlode.org/perl/jargon-redirect.cgi?term=
MeatBall         http://www.usemod.com/cgi-bin/mb.pl?
MetaWiki         http://sunir.org/apps/meta.pl?
MetaWikiPedia    http://meta.wikipedia.org/wiki/
MoinMoin         http://moinmoin.wikiwikiweb.de/
WhoIs            http://www.whois.sc/
Why              http://clublet.com/c/c/why?
c2Wiki             http://c2.com/cgi/wiki?
WikiPedia        http://en.wikipedia.org/wiki/
```
