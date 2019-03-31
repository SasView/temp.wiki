\<html\>\<body\>\<h1 id=\"TheTracTicketSystem\"\>The Trac Ticket
System\</h1\>

\<div class=\"wiki-toc\"\>\<h4\>Table of Contents\</h4\>

-   [Index](TracGuide)
-   [Installation](TracInstall)
-   [Customization](TracInterfaceCustomization)
-   [Plugins](TracPlugins)
-   [Upgrading](TracUpgrade)
-   [Configuration](TracIni)
-   [Administration](TracAdmin)
-   [Backup](TracBackup)
-   [Logging](TracLogging)
-   [Permissions](TracPermissions)
-   [The Wiki](TracWiki)
-   [Wiki Formatting](WikiFormatting)
-   [Timeline](TracTimeline)
-   [Repository Browser](TracBrowser)
-   [Revision Log](TracRevisionLog)
-   [Changesets](TracChangeset)
-   [Tickets](TracTickets)
-   [Workflow](TracWorkflow)
-   [Roadmap](TracRoadmap)
-   [Ticket Queries](TracQuery)
-   [Batch Modify](TracBatchModify)
-   [Reports](TracReports)
-   [RSS Support](TracRss)
-   [Notification](TracNotification)

\</div\>

The Trac ticket database provides simple but effective tracking of
issues and bugs within a project.

As the central project management element of Trac, tickets can be used
for **project tasks** , **feature requests** , **bug reports** ,
**software support issues** among others.

As with the [TracWiki](TracWiki) , this subsystem has been designed with
the goal of making user contribution and participation as simple as
possible. It should be as easy as possible to report bugs, ask
questions, suggest improvements and discuss resolutions.

An issue is assigned to a person who must resolve it or reassign the
ticket to someone else. All tickets can be edited, annotated, assigned,
prioritized and discussed at any time.

\<span class=\"wikianchor\" id=\"edit-permissions\"\>\</span\> However,
some Trac installations may put restrictions in place about who can
change what. For example, the default installation doesn\'t permit to
non-authenticated users (\"anonymous\" users) to change anything, even
to comment on an issue, for obvious spam prevention reasons. Check the
local contributing policy, which you can usually find on the front page
[WikiStart](WikiStart) , or contact your local Trac administrator.

\<h2 id=\"TicketFields\"\>Ticket Fields\</h2\>

A ticket contains the following information attributes:

-   **Reporter** --- The author of the ticket.
-   **Type** --- The nature of the ticket (for example, defect or
    enhancement request). See [TicketTypes?](TicketTypes) for more
    details.
-   **Component** --- The project module or subsystem this ticket
    concerns.
-   **Version** --- Version of the project that this ticket pertains to.
-   **Keywords** --- Keywords that a ticket is marked with. Useful for
    searching and report generation.
-   **Priority** --- The importance of this issue, ranging from
    *trivial* to *blocker* . A pull-down if different priorities where
    defined.
-   **Milestone** --- When this issue should be resolved at the latest.
    A pull-down menu containing a list of milestones.
-   **Assigned to/Owner** --- Principal person responsible for handling
    the issue.
-   **Cc** --- A comma-separated list of other users or E-Mail addresses
    to notify. *Note that this does not imply responsiblity or any other
    policy.*
-   **Resolution** --- Reason for why a ticket was closed. One of
    \<tt\>fixed\</tt\>, \<tt\>invalid\</tt\>, \<tt\>wontfix\</tt\>,
    \<tt\>duplicate\</tt\>, \<tt\>worksforme\</tt\>.
-   **Status** --- What is the current status? One of \<tt\>new\</tt\>,
    \<tt\>assigned\</tt\>, \<tt\>closed\</tt\>, \<tt\>reopened\</tt\>.
-   **Summary** --- A brief description summarizing the problem or
    issue. Simple text without [WikiFormatting](WikiFormatting) .
-   **Description** --- The body of the ticket. A good description
    should be specific, descriptive and to the point. Accepts
    [WikiFormatting](WikiFormatting) .

**Notes:**

-   Versions of Trac prior to 0.9 did not have the *type* field, but
    instead provided a *severity* field and different default values for
    the *priority* field. This change was done to simplify the ticket
    model by removing the somewhat blurry distinction between *priority*
    and *severity* . However, the old model is still available if you
    prefer it: just add/modify the default values of the *priority* and
    *severity* , and optionally hide the *type* field by removing all
    the possible values through [trac-admin](TracAdmin) .

<!-- -->

-   the [\<span
    class=\"icon\"\>​\</span\>type](http://trac.edgewall.org/intertrac/TicketTypes "TicketTypes in Trac project trac")
    , [\<span
    class=\"icon\"\>​\</span\>component](http://trac.edgewall.org/intertrac/TicketComponent "TicketComponent in Trac project trac")
    , version, priority and severity fields can be managed with
    [trac-admin](TracAdmin) or with the [\<span
    class=\"icon\"\>​\</span\>WebAdmin](http://trac.edgewall.org/intertrac/WebAdmin "WebAdmin in Trac project trac")
    plugin.

<!-- -->

-   Description of the builtin *priority* values is available at [\<span
    class=\"icon\"\>​\</span\>TicketTypes](http://trac.edgewall.org/intertrac/TicketTypes%23Whyistheseverityfieldgone "TicketTypes#Whyistheseverityfieldgone in Trac project trac")

\<h2 id=\"ChangingandCommentingTickets\"\>Changing and Commenting
Tickets\</h2\>

With appropriate permissions, as already mentioned
[above](http://trac.sasview.org/wiki/TracTickets#edit-permissions) , a
ticket entered into Trac can at any time be modified by **annotating** .

Then, annotations like changes and comments to the ticket are logged as
a part of the ticket itself. When viewing a ticket, the history of
changes will appear below the main ticket area.

Comment editing (available since 0.12) is meant to be used to make small
corrections to comments, like fixing formatting, forgotten
[WikiFormatting](WikiFormatting) or spelling errors, not major edits.
For longer edits, you should be adding a new comment instead. Editing a
comment will not produce a new entry on
[timeline](http://trac.sasview.org/timeline) while entering a new
comment or other changes will do.

All edits (field changes, new comments, comment edits) update the \"last
changed\" time of the ticket.

**Notes:**

-   An important feature is being able to use [TracLinks](TracLinks) and
    [WikiFormatting](WikiFormatting) in ticket descriptions and
    comments. Use [TracLinks](TracLinks) to refer to other issues,
    changesets or files to make your ticket more specific and easier to
    understand.

<!-- -->

-   See [TracNotification](TracNotification) for how to configure email
    notifications of ticket changes.

<!-- -->

-   See [TracWorkflow](TracWorkflow) for information about the state
    transitions (ticket lifecycle), and how this workflow can be
    customized.

\<h2 id=\"DefaultValuesforDrop-DownFields\"\>Default Values for
Drop-Down Fields\</h2\>

The option selected by default for the various drop-down fields can be
set in [trac.ini](TracIni) , in the \<tt\>\[ticket\]\</tt\> section:

-   \<tt\>default\_component\</tt\>: Name of the component selected by
    default
-   \<tt\>default\_milestone\</tt\>: Name of the default milestone
-   \<tt\>default\_priority\</tt\>: Default priority value
-   \<tt\>default\_severity\</tt\>: Default severity value
-   \<tt\>default\_type\</tt\>: Default ticket type
-   \<tt\>default\_version\</tt\>: Name of the default version
-   \<tt\>default\_owner\</tt\>: Name of the default owner. If set to
    the text \"\< default \>\" (the default value), the component owner
    is used.

If any of these options are omitted, the default value will either be
the first in the list, or an empty value, depending on whether the field
in question is required to be set. Some of these can be chosen through
the [\<span
class=\"icon\"\>​\</span\>WebAdmin](http://trac.edgewall.org/intertrac/WebAdmin "WebAdmin in Trac project trac")
plugin in the \"Ticket System\" section (others in the
[\[ticket\]](http://trac.sasview.org/wiki/TracIni#ticket-section)
section in \<tt\>trac.ini\</tt\>).

\<h2 id=\"HidingFieldsandAddingCustomFields\"\>Hiding Fields and Adding
Custom Fields\</h2\>

Many of the default ticket fields can be hidden from the ticket web
interface simply by removing all the possible values through
[trac-admin](TracAdmin) . This of course only applies to drop-down
fields, such as *type* , *priority* , *severity* , *component* ,
*version* and *milestone* .

Trac also lets you add your own custom ticket fields. See
[TracTicketsCustomFields](TracTicketsCustomFields) for more information.

\<h2 id=\"Assign-toasDrop-DownList\"\>Assign-to as Drop-Down List\</h2\>

If the list of possible ticket owners is finite, you can change the
*assign-to* ticket field from a text input to a drop-down list. This is
done by setting the \<tt\>restrict\_owner\</tt\> option of the
\<tt\>\[ticket\]\</tt\> section in [trac.ini](TracIni) to "true". In
that case, Trac will use the list of all users who have accessed the
project to populate the drop-down field.

To appear in the dropdown list, a user needs be registered with the
project, *i.e.* a user session should exist in the database. Such an
entry is automatically created in the database the first time the user
submits a change in the project, for example when editing the user\'s
details in the *Settings* page, or simply by authenticating if the user
has a login. Also, the user must have \<tt\>TICKET\_MODIFY\</tt\>
[permissions](TracPermissions) .

**Notes:**

-   See [\<span class=\"icon\"\>​\</span\>Populating Assign To Drop
    Down](http://pacopablo.com/wiki/pacopablo/blog/set-assign-to-drop-down)
    on how to add user entries at database level

<!-- -->

-   If you need serious flexibility and aren\'t afraid of a little
    plugin coding of your own, see [\<span
    class=\"icon\"\>​\</span\>FlexibleAssignTo](http://trac-hacks.org/wiki/FlexibleAssignToPlugin)
    (disclosure: I\'m the author)

<!-- -->

-   Activating this option may cause some performance degradation, read
    more about this in the [\<span class=\"icon\"\>​\</span\>Trac
    performance](http://trac.edgewall.org/intertrac/TracPerformance%23Configuration "TracPerformance#Configuration in Trac project trac")
    page.

\<h2 id=\"PresetValuesforNewTickets\"\>Preset Values for New
Tickets\</h2\>

To create a link to the new-ticket form filled with preset values, you
need to call the \<tt\>/newticket?\</tt\> URL with
\<tt\>variable=value\</tt\> separated by \<tt\>&\</tt\>.

Possible variables are :

-   **type** --- The type droplist
-   **reporter** --- Name or email of the reporter
-   **summary** --- Summary line for the ticket
-   **description** --- Long description of the ticket
-   **component** --- The component droplist
-   **version** --- The version droplist
-   **severity** --- The severity droplist
-   **keywords** --- The keywords
-   **priority** --- The priority droplist
-   **milestone** --- The milestone droplist
-   **owner** --- The person responsible for the ticket
-   **cc** --- The list of emails for notifying about the ticket change

Example:
*\<tt\>\[/newticket?summary=Compile%20Error&version=1.0&component=gui\]\</tt\>*
\<br /\>

\<hr /\>

See also: [TracGuide](TracGuide) , [TracWiki](TracWiki) ,
[TracTicketsCustomFields](TracTicketsCustomFields) ,
[TracNotification](TracNotification) , [TracReports](TracReports) ,
[TracQuery](TracQuery)

\</body\>\</html\>
