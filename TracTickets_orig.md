The Trac Ticket System {#TheTracTicketSystem}
======================

::: {.wiki-toc}
#### Table of Contents

-   [Index](http://trac.sasview.org/wiki/TracGuide){.False}
-   [Installation](http://trac.sasview.org/wiki/TracInstall){.False}
-   [Customization](http://trac.sasview.org/wiki/TracInterfaceCustomization){.False}
-   [Plugins](http://trac.sasview.org/wiki/TracPlugins){.False}
-   [Upgrading](http://trac.sasview.org/wiki/TracUpgrade){.False}
-   [Configuration](http://trac.sasview.org/wiki/TracIni){.False}
-   [Administration](http://trac.sasview.org/wiki/TracAdmin){.False}
-   [Backup](http://trac.sasview.org/wiki/TracBackup){.False}
-   [Logging](http://trac.sasview.org/wiki/TracLogging){.False}
-   [Permissions](http://trac.sasview.org/wiki/TracPermissions){.False}
-   [The Wiki](http://trac.sasview.org/wiki/TracWiki){.False}
-   [Wiki Formatting](http://trac.sasview.org/wiki/WikiFormatting){.False}
-   [Timeline](http://trac.sasview.org/wiki/TracTimeline){.False}
-   [Repository Browser](http://trac.sasview.org/wiki/TracBrowser){.False}
-   [Revision Log](http://trac.sasview.org/wiki/TracRevisionLog){.False}
-   [Changesets](http://trac.sasview.org/wiki/TracChangeset){.False}
-   [Tickets](http://trac.sasview.org/wiki/TracTickets){.False}
-   [Workflow](http://trac.sasview.org/wiki/TracWorkflow){.False}
-   [Roadmap](http://trac.sasview.org/wiki/TracRoadmap){.False}
-   [Ticket Queries](http://trac.sasview.org/wiki/TracQuery){.False}
-   [Batch Modify](http://trac.sasview.org/wiki/TracBatchModify){.False}
-   [Reports](http://trac.sasview.org/wiki/TracReports){.False}
-   [RSS Support](http://trac.sasview.org/wiki/TracRss){.False}
-   [Notification](http://trac.sasview.org/wiki/TracNotification){.False}
:::

The Trac ticket database provides simple but effective tracking of issues and bugs within a project.

As the central project management element of Trac, tickets can be used for **project tasks**, **feature requests**, **bug reports**, **software support issues** among others.

As with the [TracWiki](http://trac.sasview.org/wiki/TracWiki){.wiki}, this subsystem has been designed with the goal of making user contribution and participation as simple as possible. It should be as easy as possible to report bugs, ask questions, suggest improvements and discuss resolutions.

An issue is assigned to a person who must resolve it or reassign the ticket to someone else. All tickets can be edited, annotated, assigned, prioritized and discussed at any time.

[]{#edit-permissions .wikianchor} However, some Trac installations may put restrictions in place about who can change what. For example, the default installation doesn\'t permit to non-authenticated users (\"anonymous\" users) to change anything, even to comment on an issue, for obvious spam prevention reasons. Check the local contributing policy, which you can usually find on the front page [WikiStart](http://trac.sasview.org/wiki/WikiStart){.wiki}, or contact your local Trac administrator.

Ticket Fields {#TicketFields}
-------------

A ticket contains the following information attributes:

-   **Reporter** --- The author of the ticket.
-   **Type** --- The nature of the ticket (for example, defect or enhancement request). See [TicketTypes?](http://trac.sasview.org/wiki/TicketTypes){.missing .wiki} for more details.
-   **Component** --- The project module or subsystem this ticket concerns.
-   **Version** --- Version of the project that this ticket pertains to.
-   **Keywords** --- Keywords that a ticket is marked with. Useful for searching and report generation.
-   **Priority** --- The importance of this issue, ranging from *trivial* to *blocker*. A pull-down if different priorities where defined.
-   **Milestone** --- When this issue should be resolved at the latest. A pull-down menu containing a list of milestones.
-   **Assigned to/Owner** --- Principal person responsible for handling the issue.
-   **Cc** --- A comma-separated list of other users or E-Mail addresses to notify. *Note that this does not imply responsiblity or any other policy.*
-   **Resolution** --- Reason for why a ticket was closed. One of `fixed`, `invalid`, `wontfix`, `duplicate`, `worksforme`.
-   **Status** --- What is the current status? One of `new`, `assigned`, `closed`, `reopened`.
-   **Summary** --- A brief description summarizing the problem or issue. Simple text without [WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki}.
-   **Description** --- The body of the ticket. A good description should be specific, descriptive and to the point. Accepts [WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki}.

**Notes:**

-   Versions of Trac prior to 0.9 did not have the *type* field, but instead provided a *severity* field and different default values for the *priority* field. This change was done to simplify the ticket model by removing the somewhat blurry distinction between *priority* and *severity*. However, the old model is still available if you prefer it: just add/modify the default values of the *priority* and *severity*, and optionally hide the *type* field by removing all the possible values through [trac-admin](http://trac.sasview.org/wiki/TracAdmin){.wiki}.

<!-- -->

-   the [[​]{.icon}type](http://trac.edgewall.org/intertrac/TicketTypes "TicketTypes in Trac project trac"){.ext-link}, [[​]{.icon}component](http://trac.edgewall.org/intertrac/TicketComponent "TicketComponent in Trac project trac"){.ext-link}, version, priority and severity fields can be managed with [trac-admin](http://trac.sasview.org/wiki/TracAdmin){.wiki} or with the [[​]{.icon}WebAdmin](http://trac.edgewall.org/intertrac/WebAdmin "WebAdmin in Trac project trac"){.ext-link} plugin.

<!-- -->

-   Description of the builtin *priority* values is available at [[​]{.icon}TicketTypes](http://trac.edgewall.org/intertrac/TicketTypes%23Whyistheseverityfieldgone "TicketTypes#Whyistheseverityfieldgone in Trac project trac"){.ext-link}

Changing and Commenting Tickets {#ChangingandCommentingTickets}
-------------------------------

With appropriate permissions, as already mentioned [above](http://trac.sasview.org/wiki/TracTickets#edit-permissions){.wiki}, a ticket entered into Trac can at any time be modified by **annotating**.

Then, annotations like changes and comments to the ticket are logged as a part of the ticket itself. When viewing a ticket, the history of changes will appear below the main ticket area.

Comment editing (available since 0.12) is meant to be used to make small corrections to comments, like fixing formatting, forgotten [WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki} or spelling errors, not major edits. For longer edits, you should be adding a new comment instead. Editing a comment will not produce a new entry on [timeline](http://trac.sasview.org/timeline) while entering a new comment or other changes will do.

All edits (field changes, new comments, comment edits) update the \"last changed\" time of the ticket.

**Notes:**

-   An important feature is being able to use [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} and [WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki} in ticket descriptions and comments. Use [TracLinks](http://trac.sasview.org/wiki/TracLinks){.wiki} to refer to other issues, changesets or files to make your ticket more specific and easier to understand.

<!-- -->

-   See [TracNotification](http://trac.sasview.org/wiki/TracNotification){.wiki} for how to configure email notifications of ticket changes.

<!-- -->

-   See [TracWorkflow](http://trac.sasview.org/wiki/TracWorkflow){.wiki} for information about the state transitions (ticket lifecycle), and how this workflow can be customized.

Default Values for Drop-Down Fields {#DefaultValuesforDrop-DownFields}
-----------------------------------

The option selected by default for the various drop-down fields can be set in [trac.ini](http://trac.sasview.org/wiki/TracIni){.wiki}, in the `[ticket]` section:

-   `default_component`: Name of the component selected by default
-   `default_milestone`: Name of the default milestone
-   `default_priority`: Default priority value
-   `default_severity`: Default severity value
-   `default_type`: Default ticket type
-   `default_version`: Name of the default version
-   `default_owner`: Name of the default owner. If set to the text \"\< default \>\" (the default value), the component owner is used.

If any of these options are omitted, the default value will either be the first in the list, or an empty value, depending on whether the field in question is required to be set. Some of these can be chosen through the [[​]{.icon}WebAdmin](http://trac.edgewall.org/intertrac/WebAdmin "WebAdmin in Trac project trac"){.ext-link} plugin in the \"Ticket System\" section (others in the [\[ticket\]](http://trac.sasview.org/wiki/TracIni#ticket-section){.wiki} section in `trac.ini`).

Hiding Fields and Adding Custom Fields {#HidingFieldsandAddingCustomFields}
--------------------------------------

Many of the default ticket fields can be hidden from the ticket web interface simply by removing all the possible values through [trac-admin](http://trac.sasview.org/wiki/TracAdmin){.wiki}. This of course only applies to drop-down fields, such as *type*, *priority*, *severity*, *component*, *version* and *milestone*.

Trac also lets you add your own custom ticket fields. See [TracTicketsCustomFields](http://trac.sasview.org/wiki/TracTicketsCustomFields){.wiki} for more information.

Assign-to as Drop-Down List {#Assign-toasDrop-DownList}
---------------------------

If the list of possible ticket owners is finite, you can change the *assign-to* ticket field from a text input to a drop-down list. This is done by setting the `restrict_owner` option of the `[ticket]` section in [trac.ini](http://trac.sasview.org/wiki/TracIni){.wiki} to "true". In that case, Trac will use the list of all users who have accessed the project to populate the drop-down field.

To appear in the dropdown list, a user needs be registered with the project, *i.e.* a user session should exist in the database. Such an entry is automatically created in the database the first time the user submits a change in the project, for example when editing the user\'s details in the *Settings* page, or simply by authenticating if the user has a login. Also, the user must have `TICKET_MODIFY` [permissions](http://trac.sasview.org/wiki/TracPermissions){.wiki}.

**Notes:**

-   See [[​]{.icon}Populating Assign To Drop Down](http://pacopablo.com/wiki/pacopablo/blog/set-assign-to-drop-down){.ext-link} on how to add user entries at database level

<!-- -->

-   If you need serious flexibility and aren\'t afraid of a little plugin coding of your own, see [[​]{.icon}FlexibleAssignTo](http://trac-hacks.org/wiki/FlexibleAssignToPlugin){.ext-link} (disclosure: I\'m the author)

<!-- -->

-   Activating this option may cause some performance degradation, read more about this in the [[​]{.icon}Trac performance](http://trac.edgewall.org/intertrac/TracPerformance%23Configuration "TracPerformance#Configuration in Trac project trac"){.ext-link} page.

Preset Values for New Tickets {#PresetValuesforNewTickets}
-----------------------------

To create a link to the new-ticket form filled with preset values, you need to call the `/newticket?` URL with `variable=value` separated by `&`.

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

Example: *`[/newticket?summary=Compile%20Error&version=1.0&component=gui]`*\

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [TracGuide](http://trac.sasview.org/wiki/TracGuide){.wiki}, [TracWiki](http://trac.sasview.org/wiki/TracWiki){.wiki}, [TracTicketsCustomFields](http://trac.sasview.org/wiki/TracTicketsCustomFields){.wiki}, [TracNotification](http://trac.sasview.org/wiki/TracNotification){.wiki}, [TracReports](http://trac.sasview.org/wiki/TracReports){.wiki}, [TracQuery](http://trac.sasview.org/wiki/TracQuery){.wiki}
