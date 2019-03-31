\<html\>\<body\>\<h1 id=\"TracNavigation\"\>Trac Navigation\</h1\>

Starting with Trac 0.11, it is now possible to customize the main and
meta navigation entries in some basic ways.

The new \<tt\>\[mainnav\]\</tt\> and \<tt\>\[metanav\]\</tt\>
configuration sections can now be used to customize the text and link
used for the navigation items, or even to disable them. The
\<tt\>mainnav\</tt\> and \<tt\>metanav\</tt\> options in the
\<tt\>\[trac\]\</tt\> configuration section can also be used to change
the order.

\<h3 id=\"mainnav-bar\"\>\<tt\>\[mainnav\]\</tt\>\</h3\>

\<tt\>\[mainnav\]\</tt\> corresponds to the **main navigation bar** ,
the one containing entries such as *Wiki* , *Timeline* , *Roadmap* ,
*Browse Source* and so on. This navigation bar is meant to access the
default page of the main modules enabled in Trac that are accessible for
the current user.

**\<span class=\"wikianchor\" id=\"Example\"\>Example\</span\>**

In the following example, we rename the link to the Wiki start \"Home\",
and make the \"View Tickets\" entry link to a specific report. The
second example (below) also hides the \"Help/Guide\" link.

Relevant excerpt from the [TracIni](TracIni) :

    [mainnav]
    wiki.label = Home
    tickets.href = /report/24

\<h3 id=\"metanav-bar\"\>\<tt\>\[metanav\]\</tt\>\</h3\>

\<tt\>\[metanav\]\</tt\> corresponds to the **meta navigation bar** , by
default positioned above the main navigation bar and below the *Search*
box. It contains the *Log in* , *Logout* , *Help/Guide* etc. entries.
This navigation bar is meant to access some global information about the
Trac project and the current user.

There is one special entry in the \<tt\>\[metanav\]\</tt\> section:
\<tt\>logout.redirect\</tt\> is the page the user sees after hitting the
logout button.

**Example**

    [metanav]
    help = disabled
    logout.redirect = wiki/Logout

\<h3 id=\"Notes\"\>Notes\</h3\>

Possible URL formats (for \<tt\>.href\</tt\> or \<tt\>.redirect\</tt\>):

\<tbody\>

**config**

**redirect to**

\<tt\>wiki/Logout\</tt\>

\<tt\>/projects/env/wiki/Logout\</tt\>

\<tt\>http://hostname/\</tt\>

\<tt\>http://hostname/\</tt\>

\<tt\>/projects\</tt\>

\<tt\>/projects\</tt\>

\</tbody\>

\<h3 id=\"nav-order\"\>\<tt\>\[trac\]\</tt\>\</h3\>

The \<tt\>mainnav\</tt\> and \<tt\>metanav\</tt\> options in the
\<tt\>\[trac\]\</tt\> configuration section control the order in which
the navigation items are displayed (left to right). This can be useful
with plugins that add navigation items.

**Example**

In the following example, we change the order to prioritise the ticket
related items further left.

Relevant excerpt from the [TracIni](TracIni) :

    [trac]
    mainnav = wiki,tickets,newticket,timeline,roadmap,browser,search,admin

The default order and item names can be viewed in the [trac section of
TracIni](http://trac.sasview.org/wiki/TracIni#trac-section) .

\<h3 id=\"ctxtnav-bar\"\>Context Navigation\</h3\>

Note that it is still not possible to customize the **contextual
navigation bar** , i.e. the one usually placed below the main navigation
bar.

\<hr /\>

See also: [TracInterfaceCustomization](TracInterfaceCustomization) , and
the [\<span
class=\"icon\"\>​\</span\>TracHacks:NavAddPlugin](http://trac-hacks.org/wiki/NavAddPlugin)
or [\<span
class=\"icon\"\>​\</span\>TracHacks:MenusPlugin](http://trac-hacks.org/wiki/MenusPlugin)
(still needed for adding entries)

\</body\>\</html\>
