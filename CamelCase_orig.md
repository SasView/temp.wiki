CamelCase {#CamelCase}
=========

New words created by smashing together capitalized words.

[CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki} is the original wiki convention for creating hyperlinks, with the additional requirement that the capitals are followed by a lower-case letter; hence "AlabamA" and "ABc" will not be links.

Customizing the Wiki behavior {#CustomizingtheWikibehavior}
-----------------------------

Some people dislike linking by [CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki}. While Trac remains faithful to the original Wiki style, it provides a number of ways to accomodate users with different preferences:

-   There\'s an option (`ignore_missing_pages` in the [\[wiki\]](http://trac.sasview.org/wiki/TracIni#wiki-section){.wiki} section of [TracIni](http://trac.sasview.org/wiki/TracIni){.wiki}) to simply ignore links to missing pages when the link is written using the [CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki} style, instead of that word being replaced by a gray link followed by a question mark.\
    That can be useful when [CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki} style is used to name code artifacts like class names and there\'s no corresponding page for them.
-   There\'s an option (`split_page_names` in the [\[wiki\]](http://trac.sasview.org/wiki/TracIni#wiki-section){.wiki} section of [TracIni](http://trac.sasview.org/wiki/TracIni){.wiki}) to automatically insert space characters between the words of a [CamelCase](http://trac.sasview.org/wiki/CamelCase){.wiki} link when rendering the link.
-   Creation of explicit Wiki links is also easy, see [WikiPageNames](http://trac.sasview.org/wiki/WikiPageNames){.wiki} for details.
-   In addition, Wiki formatting can be disabled completely in some places (e.g. when rendering commit log messages). See `wiki_format_messages` in the [\[changeset\]](http://trac.sasview.org/wiki/TracIni#changeset-section){.wiki} section of [TracIni](http://trac.sasview.org/wiki/TracIni){.wiki}.

See [TracIni](http://trac.sasview.org/wiki/TracIni){.wiki} for more information on the available options.

More information on CamelCase {#MoreinformationonCamelCase}
-----------------------------

-   [[​]{.icon}http://c2.com/cgi/wiki?WikiCase](http://c2.com/cgi/wiki?WikiCase){.ext-link}
-   [[​]{.icon}http://en.wikipedia.org/wiki/CamelCase](http://en.wikipedia.org/wiki/CamelCase){.ext-link}

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [WikiPageNames](http://trac.sasview.org/wiki/WikiPageNames){.wiki}, [WikiNewPage](http://trac.sasview.org/wiki/WikiNewPage){.wiki}, [WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki}, [TracWiki](http://trac.sasview.org/wiki/TracWiki){.wiki}
