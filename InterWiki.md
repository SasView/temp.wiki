Support for [InterWiki](InterWiki) links
========================================

*(since [​0.10](http://trac.edgewall.org/intertrac/milestone%3A0.10 "milestone:0.10 in Trac project trac") )*

Definition
----------

An [InterWiki](InterWiki) link can be used for referring to a Wiki page located in another Wiki system, and by extension, to any object located in any other Web application, provided a simple URL mapping can be done.

At the extreme, [InterWiki](InterWiki) prefixes can even be used to simply introduce links to new protocols, such as `     tsvn:    ` used by [​TortoiseSvn](http://trac.edgewall.org/intertrac/TortoiseSvn "TortoiseSvn in Trac project trac") .

Link Syntax
-----------

    <target_wiki>(:<identifier>)+

The link is composed by the targeted Wiki (or system) name, followed by a colon (e.g. `     MeatBall:    ` ), followed by a page specification in the target. Note that, as for [InterTrac](InterTrac) prefixes, **[InterWiki](InterWiki) prefixes are case insensitive** .

The target Wiki URL is looked up in the `     [interwiki]    ` section of [TracIni](TracIni) or in the [InterMapTxt](InterMapTxt) wiki page, modeled after [​MeatBall:InterMapTxt](http://www.usemod.com/cgi-bin/mb.pl?InterMapTxt "InterMapTxt in MeatBall") . If a prefix is defined in both the `     [interwiki]    ` section and [InterMapTxt](InterMapTxt) , the `     [interwiki]    ` section takes precedence.

In addition to traditional [InterWiki](InterWiki) links, where the target is simply *appended* to the URL, Trac supports parametric [InterWiki](InterWiki) URLs: identifiers `     $1    ` , `     $2    ` , ... in the URL will be replaced by corresponding arguments. The argument list is formed by splitting the page identifier using the \":\" separator.

### \[interwiki\]

Every option in the `     [interwiki]    ` section in [TracIni](TracIni) defines one [InterWiki](InterWiki) prefix. The option name defines the prefix. The option value defines the URL, optionally followed by a description separated from the URL by whitespace. Parametric URLs are supported as well.

**Example:**

    [interwiki]
    MeatBall = http://www.usemod.com/cgi-bin/mb.pl?
    PEP = http://www.python.org/peps/pep-$1.html Python Enhancement Proposal $1
    tsvn = tsvn: Interact with TortoiseSvn

Examples
--------

If the following is an excerpt of the [InterMapTxt](InterMapTxt) page:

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

Then,

-   `      MoinMoin:InterWikiMap     ` should be rendered as [​MoinMoin:InterWikiMap](http://moinmoin.wikiwikiweb.de/InterWikiMap "InterWikiMap in MoinMoin") and the *title* for that link would be \"InterWikiMap in MoinMoin\"
-   `      Trac-ML:4346     ` should be rendered as [​Trac-ML:4346](http://thread.gmane.org/gmane.comp.version-control.subversion.trac.general/4346 "Message 4346 in Trac Mailing List") and the *title* for that link would be \"Message 4346 in Trac Mailing List\"

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [InterTrac](InterTrac) , [InterMapTxt](InterMapTxt)
