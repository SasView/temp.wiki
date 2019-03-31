\<html\>\<body\>\<h1 id=\"UsingSearch\"\>Using Search\</h1\>

Trac has a built-in search engine to allow finding occurrences of
keywords and substrings in wiki pages, tickets and changeset properties
(author, revision and log message).

Using the Trac search facility is straightforward and its interface
should be familiar to most users.

Apart from the [Search module](http://trac.sasview.org/search) , you
will also find a small search field above the navigation bar at all
time. It provides convenient access to the search module from all pages.

The search results show the most recent modifications ranked first in
the results rather than the most relevant result.

\<h2 id=\"Quickjumpsearches\"\>\"Quickjump\" searches\</h2\>

For quick access to various project resources, the quick-search field at
the top of every page can be used to enter a [wiki link](TracLinks) ,
which will take you directly to the resource identified by that link.

For example:

-   \[42\] --- Opens change set 42
-   \#42 --- Opens ticket number 42
-   {1} --- Opens report 1
-   /trunk --- Opens the browser for the \<tt\>trunk\</tt\> directory

\<h2 id=\"Advanced\"\>Advanced\</h2\> \<h3
id=\"DisablingQuickjumps\"\>Disabling Quickjumps\</h3\>

To disable the quickjump feature for a search keyword - for example when
searching for occurences of the literal word TracGuide - begin the query
with an exclamation mark (\<tt\>!\</tt\>).

\<h3 id=\"SearchLinks\"\>Search Links\</h3\>

From the Wiki, it is possible to link to a specific search, using
\<tt\>search:\</tt\> links:

-   \<tt\>search:?q=crash\</tt\> will search for the string \"crash\"
-   \<tt\>search:?q=trac+link&wiki=on\</tt\> will search for \"trac\"
    and \"link\" in wiki pages only

\<hr /\>

See also: [TracGuide](TracGuide) , [TracLinks](TracLinks) ,
[TracQuery](TracQuery)

\</body\>\</html\>
