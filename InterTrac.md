\<html\>\<body\>\<h1 id=\"InterTracLinks\"\> [InterTrac](InterTrac)
Links\</h1\>

Trac supports a convenient way to refer to resources of other Trac
servers, from within the Wiki markup, since version 0.10.

\<h2 id=\"Definitions\"\>Definitions\</h2\>

An [InterTrac](InterTrac) link can be seen as a scoped
[TracLinks](TracLinks) . It is used for referring to a Trac resource
(Wiki page, changeset, ticket, ...) located in another Trac environment.

\<h2 id=\"ListofActiveInterTracPrefixes\"\>List of Active
[InterTrac](InterTrac) Prefixes\</h2\>

\<tbody\>

*Prefix*

*Trac Site*

[**trac**](http://trac.edgewall.org/timeline)

[The Trac Project](http://trac.edgewall.org)

\</tbody\>

\<h2 id=\"LinkSyntax\"\>Link Syntax\</h2\>

Simply use the name of the other Trac environment as a prefix, followed
by a colon, ending with the resource located in the other environment.

    <target_environment>:<TracLinks>

The other resource is specified using a regular [TracLinks](TracLinks) ,
of any flavor.

That target environment name is either the real name of the environment,
or an alias for it. The aliases are defined in \<tt\>trac.ini\</tt\>
(see below). The prefix is case insensitive.

If the [InterTrac](InterTrac) link is enclosed in square brackets (like
\<tt\>\[th:WikiExtrasPlugin\]\</tt\>), the [InterTrac](InterTrac) prefix
is removed in the displayed link, like a normal link resolver would be
(i.e. the above would be displayed as \<tt\>WikiExtrasPlugin\</tt\>).

For convenience, there\'s also some alternative short-hand form, where
one can use an alias as an immediate prefix for the identifier of a
ticket, changeset or report: (e.g. \<tt\>\#T234\</tt\>,
\<tt\>\[T1508\]\</tt\>, \<tt\>\[trac 1508\]\</tt\>, ...)

\<h2 id=\"Examples\"\>Examples\</h2\>

It is necessary to setup a configuration for the [InterTrac](InterTrac)
facility. This configuration has to be done in the [TracIni](TracIni)
file, \<tt\>\[intertrac\]\</tt\> section.

Example configuration:

    ...
    [intertrac]
    # -- Example of setting up an alias:
    t = trac

    # -- Link to an external Trac:
    trac.title = Edgewall's Trac for Trac
    trac.url = http://trac.edgewall.org

The \<tt\>.url\</tt\> is mandatory and is used for locating the other
Trac. This can be a relative URL in case that Trac environment is
located on the same server.

The \<tt\>.title\</tt\> information will be used for providing an useful
tooltip when moving the cursor over an [InterTrac](InterTrac) links.

Finally, the \<tt\>.compat\</tt\> option can be used to activate or
disable a *compatibility* mode:

-   If the targeted Trac is running a version below [\<span
    class=\"icon\"\>​\</span\>0.10](http://trac.edgewall.org/intertrac/milestone%3A0.10 "milestone:0.10 in Trac project trac")
    ( [\<span
    class=\"icon\"\>​\</span\>r3526](http://trac.edgewall.org/intertrac/r3526 "r3526 in Trac project trac")
    to be precise), then it doesn\'t know how to dispatch an
    [InterTrac](InterTrac) link, and it\'s up to the local Trac to
    prepare the correct link. Not all links will work that way, but the
    most common do. This is called the compatibility mode, and is
    \<tt\>true\</tt\> by default.
-   If you know that the remote Trac knows how to dispatch
    [InterTrac](InterTrac) links, you can explicitly disable this
    compatibility mode and then *any* [TracLinks](TracLinks) can become
    an [InterTrac](InterTrac) link.

Now, given the above configuration, one could create the following
links:

-   to this [InterTrac](InterTrac) page:
    -   \<tt\>trac:wiki:InterTrac\</tt\> [\<span
        class=\"icon\"\>​\</span\>trac:wiki:InterTrac](http://trac.edgewall.org/intertrac/wiki%3AInterTrac "wiki:InterTrac in Trac project trac")
    -   \<tt\>t:wiki:InterTrac\</tt\> t:wiki:InterTrac
    -   Keys are case insensitive: \<tt\>T:wiki:InterTrac\</tt\>
        T:wiki:InterTrac
-   to the ticket
    [\#234](http://trac.sasview.org/ticket/234 "enhancement: Add warning about using the dataset drop down on Batch page (closed: fixed)")
    :
    -   \<tt\>trac:ticket:234\</tt\> [\<span
        class=\"icon\"\>​\</span\>trac:ticket:234](http://trac.edgewall.org/intertrac/ticket%3A234 "ticket:234 in Trac project trac")
    -   \<tt\>trac:\#234\</tt\> [\<span
        class=\"icon\"\>​\</span\>trac:\#234](http://trac.edgewall.org/intertrac/%23234 "#234 in Trac project trac")
    -   \<tt\>\#T234\</tt\> \#T234
-   to the changeset \[1912\] :
    -   \<tt\>trac:changeset:1912\</tt\> [\<span
        class=\"icon\"\>​\</span\>trac:changeset:1912](http://trac.edgewall.org/intertrac/changeset%3A1912 "changeset:1912 in Trac project trac")
    -   \<tt\>\[T1912\]\</tt\> \[T1912\]
-   to the log range
    [\[3300:3330\]](http://trac.sasview.org/log/sasview/?revs=3300-3330)
    : **(Note: the following ones need \<tt\>trac.compat=false\</tt\>)**
    -   \<tt\>trac:log:\@3300:3330\</tt\> [\<span
        class=\"icon\"\>​\</span\>trac:log:\@3300:3330](http://trac.edgewall.org/intertrac/log%3A%403300%3A3330 "log:@3300:3330 in Trac project trac")
    -   \<tt\>\[trac 3300:3330\]\</tt\> [\<span
        class=\"icon\"\>​\</span\>\[trac
        3300:3330\]](http://trac.edgewall.org/intertrac/log%3A/%403300%3A3330 "log:/@3300:3330 in Trac project trac")
-   finally, to link to the start page of a remote trac, simply use its
    prefix followed by \':\', inside an explicit link. Example:
    \<tt\>\[th: Trac Hacks\]\</tt\> ( *since 0.11; note that the* remote
    *Trac has to run 0.11 for this to work* )

The generic form \<tt\>intertrac\_prefix:module:id\</tt\> is translated
to the corresponding URL \<tt\>\<remote\>/module/id\</tt\>, shorthand
links are specific to some modules (e.g. \#T234 is processed by the
ticket module) and for the rest
(\<tt\>intertrac\_prefix:something\</tt\>), we rely on the
[TracSearch\#quickjump](TracSearch#quickjump) facility of the remote
Trac.

\<hr /\>

See also: [TracLinks](TracLinks) , [InterWiki](InterWiki)

\</body\>\</html\>
