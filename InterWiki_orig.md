Support for [InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} links {#SupportforInterWikilinks}
============================================================================

*(since [[​]{.icon}0.10](http://trac.edgewall.org/intertrac/milestone%3A0.10 "milestone:0.10 in Trac project trac"){.ext-link})*

Definition {#Definition}
----------

An [InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} link can be used for referring to a Wiki page located in another Wiki system, and by extension, to any object located in any other Web application, provided a simple URL mapping can be done.

At the extreme, [InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} prefixes can even be used to simply introduce links to new protocols, such as `tsvn:` used by [[​]{.icon}TortoiseSvn](http://trac.edgewall.org/intertrac/TortoiseSvn "TortoiseSvn in Trac project trac"){.ext-link}.

Link Syntax {#LinkSyntax}
-----------

``` {.wiki}
<target_wiki>(:<identifier>)+
```

The link is composed by the targeted Wiki (or system) name, followed by a colon (e.g. `MeatBall:`), followed by a page specification in the target. Note that, as for [InterTrac](http://trac.sasview.org/wiki/InterTrac){.wiki} prefixes, **[InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} prefixes are case insensitive**.

The target Wiki URL is looked up in the `[interwiki]` section of [TracIni](http://trac.sasview.org/wiki/TracIni){.wiki} or in the [InterMapTxt](http://trac.sasview.org/wiki/InterMapTxt){.wiki} wiki page, modeled after [[​]{.icon}MeatBall:InterMapTxt](http://www.usemod.com/cgi-bin/mb.pl?InterMapTxt "InterMapTxt in MeatBall"){.ext-link}. If a prefix is defined in both the `[interwiki]` section and [InterMapTxt](http://trac.sasview.org/wiki/InterMapTxt){.wiki}, the `[interwiki]` section takes precedence.

In addition to traditional [InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} links, where the target is simply *appended* to the URL, Trac supports parametric [InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} URLs: identifiers `$1`, `$2`, ... in the URL will be replaced by corresponding arguments. The argument list is formed by splitting the page identifier using the \":\" separator.

### \[interwiki\]

Every option in the `[interwiki]` section in [TracIni](http://trac.sasview.org/wiki/TracIni){.wiki} defines one [InterWiki](http://trac.sasview.org/wiki/InterWiki){.wiki} prefix. The option name defines the prefix. The option value defines the URL, optionally followed by a description separated from the URL by whitespace. Parametric URLs are supported as well.

**Example:**

``` {.wiki}
[interwiki]
MeatBall = http://www.usemod.com/cgi-bin/mb.pl?
PEP = http://www.python.org/peps/pep-$1.html Python Enhancement Proposal $1
tsvn = tsvn: Interact with TortoiseSvn
```

Examples {#Examples}
--------

If the following is an excerpt of the [InterMapTxt](http://trac.sasview.org/wiki/InterMapTxt){.wiki} page:

``` {.wiki}
= InterMapTxt =
== This is the place for defining InterWiki prefixes ==

Currently active prefixes: [[InterWiki]]

This page is modelled after the MeatBall:InterMapTxt page.
In addition, an optional comment is allowed after the mapping.
----
{{{
PEP      http://www.python.org/peps/pep-$1.html           # Python Enhancement Proposal $1 
Trac-ML  http://thread.gmane.org/gmane.comp.version-control.subversion.trac.general/$1  # Message $1 in Trac Mailing List

tsvn     tsvn:                                            # Interact with TortoiseSvn
...
MeatBall http://www.usemod.com/cgi-bin/mb.pl?
MetaWiki http://sunir.org/apps/meta.pl?
MetaWikiPedia http://meta.wikipedia.org/wiki/
MoinMoin http://moinmoin.wikiwikiweb.de/
...
}}}
```

Then,

-   `MoinMoin:InterWikiMap` should be rendered as [[​]{.icon}MoinMoin:InterWikiMap](http://moinmoin.wikiwikiweb.de/InterWikiMap "InterWikiMap in MoinMoin"){.ext-link} and the *title* for that link would be \"InterWikiMap in MoinMoin\"
-   `Trac-ML:4346` should be rendered as [[​]{.icon}Trac-ML:4346](http://thread.gmane.org/gmane.comp.version-control.subversion.trac.general/4346 "Message 4346 in Trac Mailing List"){.ext-link} and the *title* for that link would be \"Message 4346 in Trac Mailing List\"

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [InterTrac](http://trac.sasview.org/wiki/InterTrac){.wiki}, [InterMapTxt](http://trac.sasview.org/wiki/InterMapTxt){.wiki}
