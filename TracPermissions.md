\<html\>\<body\>\<h1 id=\"TracPermissions\"\>Trac Permissions\</h1\>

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

Trac uses a simple, case sensitive, permission system to control what
users can and can\'t access.

Permission privileges are managed using the [trac-admin](TracAdmin) tool
or (new in version 0.11) the *General / Permissions* panel in the
*Admin* tab of the web interface.

In addition to the default permission policy described in this page, it
is possible to activate additional permission policies by enabling
plugins and listing them in the \<tt\>\[trac\]
permission\_policies\</tt\> configuration entry in the
[TracIni](TracIni) . See
[TracFineGrainedPermissions](TracFineGrainedPermissions) for more
details.

Non-authenticated users accessing the system are assigned the name
\"anonymous\". Assign permissions to the \"anonymous\" user to set
privileges for anonymous/guest users. The parts of Trac that a user does
not have the privileges for will not be displayed in the navigation. In
addition to these privileges, users can be granted additional individual
rights in effect when authenticated and logged into the system. All
logged in users belong to the virtual group \"authenticated\", which
inherits permissions from \"anonymous\".

\<h2 id=\"GraphicalAdminTab\"\>Graphical Admin Tab\</h2\>

*This feature is new in version 0.11.*

To access this tab, a user must have one of the following permissions:
\<tt\>TRAC\_ADMIN\</tt\>, \<tt\>PERMISSION\_ADMIN\</tt\>,
\<tt\>PERMISSION\_ADD\</tt\>, \<tt\>PERMISSION\_REMOVE\</tt\>. The
permissions can granted using the \<tt\>trac-admin\</tt\> command (more
on \<tt\>trac-admin\</tt\> below):

      $ trac-admin /path/to/projenv permission add bob TRAC_ADMIN

Then, the user \<tt\>bob\</tt\> will be able to see the Admin tab, and
can then access the permissions menu. This menu will allow you to
perform all the following actions, but from the browser without
requiring root access to the server (just the correct permissions for
your user account). **Use at least one lowercase character in user
names, as all-uppercase names are reserved for permissions.**

1.  [\<img
    src=\"http://trac.sasview.org/chrome/site/../common/guide/admin.png\"
    alt=\"admin.png\" title=\"admin.png\"
    /\>](http://trac.sasview.org/chrome/site/../common/guide/admin.png)
2.  [\<img
    src=\"http://trac.sasview.org/chrome/site/../common/guide/admin-permissions.png\"
    alt=\"admin-permissions.png\" title=\"admin-permissions.png\"
    /\>](http://trac.sasview.org/chrome/site/../common/guide/admin-permissions.png)
3.  [\<img
    src=\"http://trac.sasview.org/chrome/site/../common/guide/admin-permissions-TICKET\_ADMIN.png\"
    alt=\"admin-permissions-TICKET\_ADMIN.png\"
    title=\"admin-permissions-TICKET\_ADMIN.png\"
    /\>](http://trac.sasview.org/chrome/site/../common/guide/admin-permissions-TICKET_ADMIN.png)

An easy way to quickly secure a new Trac install is to run the above
command on the anonymous user, install the [\<span
class=\"icon\"\>​\</span\>AccountManagerPlugin](http://trac-hacks.org/wiki/AccountManagerPlugin)
, create a new admin account graphically and then remove the TRAC\_ADMIN
permission from the anonymous user.

\<h2 id=\"AvailablePrivileges\"\>Available Privileges\</h2\>

To enable all privileges for a user, use the \<tt\>TRAC\_ADMIN\</tt\>
permission. Having \<tt\>TRAC\_ADMIN\</tt\> is like being
\<tt\>root\</tt\> on a \*NIX system: it will allow you to perform any
operation.

Otherwise, individual privileges can be assigned to users for the
various different functional areas of Trac ( **note that the privilege
names are case-sensitive** ):

\<h3 id=\"RepositoryBrowser\"\>Repository Browser\</h3\>

\<tbody\>

\<tt\>BROWSER\_VIEW\</tt\>

View directory listings in the [repository browser](TracBrowser)

\<tt\>LOG\_VIEW\</tt\>

View revision logs of files and directories in the [repository
browser](TracBrowser)

\<tt\>FILE\_VIEW\</tt\>

View files in the [repository browser](TracBrowser)

\<tt\>CHANGESET\_VIEW\</tt\>

View [repository check-ins](TracChangeset)

\</tbody\>

\<h3 id=\"TicketSystem\"\>Ticket System\</h3\>

\<tbody\>

\<tt\>TICKET\_VIEW\</tt\>

View existing [tickets](TracTickets) and perform [ticket
queries](TracQuery)

\<tt\>TICKET\_CREATE\</tt\>

Create new [tickets](TracTickets)

\<tt\>TICKET\_APPEND\</tt\>

Add comments or attachments to [tickets](TracTickets)

\<tt\>TICKET\_CHGPROP\</tt\>

Modify [ticket](TracTickets) properties (priority, assignment, keywords,
etc.) with the following exceptions: edit description field, add/remove
other users from cc field when logged in, and set email to pref

\<tt\>TICKET\_MODIFY\</tt\>

Includes both \<tt\>TICKET\_APPEND\</tt\> and
\<tt\>TICKET\_CHGPROP\</tt\>, and in addition allows resolving
[tickets](TracTickets) . Tickets can be assigned to users through a
[drop-down
list](http://trac.sasview.org/wiki/TracTickets#Assign-toasDrop-DownList)
when the list of possible owners has been restricted.

\<tt\>TICKET\_EDIT\_CC\</tt\>

Full modify cc field

\<tt\>TICKET\_EDIT\_DESCRIPTION\</tt\>

Modify description field

\<tt\>TICKET\_EDIT\_COMMENT\</tt\>

Modify comments

\<tt\>TICKET\_BATCH\_MODIFY\</tt\>

[Batch modify](TracBatchModify) tickets

\<tt\>TICKET\_ADMIN\</tt\>

All \<tt\>TICKET\_\*\</tt\> permissions, plus the deletion of ticket
attachments and modification of the reporter and description fields. It
also allows managing ticket properties in the [WebAdmin?](WebAdmin)
panel.

\</tbody\>

Attention: the \"view tickets\" button appears with the
\<tt\>REPORT\_VIEW\</tt\> permission.

\<h3 id=\"Roadmap\"\>Roadmap\</h3\>

\<tbody\>

\<tt\>MILESTONE\_VIEW\</tt\>

View milestones and assign tickets to milestones.

\<tt\>MILESTONE\_CREATE\</tt\>

Create a new milestone

\<tt\>MILESTONE\_MODIFY\</tt\>

Modify existing milestones

\<tt\>MILESTONE\_DELETE\</tt\>

Delete milestones

\<tt\>MILESTONE\_ADMIN\</tt\>

All \<tt\>MILESTONE\_\*\</tt\> permissions

\<tt\>ROADMAP\_VIEW\</tt\>

View the [roadmap](TracRoadmap) page, is not (yet) the same as
MILESTONE\_VIEW, see [\<span
class=\"icon\"\>​\</span\>\#4292](http://trac.edgewall.org/intertrac/%234292 "#4292 in Trac project trac")

\<tt\>ROADMAP\_ADMIN\</tt\>

to be removed with [\<span
class=\"icon\"\>​\</span\>\#3022](http://trac.edgewall.org/intertrac/%233022 "#3022 in Trac project trac")
, replaced by MILESTONE\_ADMIN

\</tbody\>

\<h3 id=\"Reports\"\>Reports\</h3\>

\<tbody\>

\<tt\>REPORT\_VIEW\</tt\>

View [reports](TracReports) , i.e. the \"view tickets\" link.

\<tt\>REPORT\_SQL\_VIEW\</tt\>

View the underlying SQL query of a [report](TracReports)

\<tt\>REPORT\_CREATE\</tt\>

Create new [reports](TracReports)

\<tt\>REPORT\_MODIFY\</tt\>

Modify existing [reports](TracReports)

\<tt\>REPORT\_DELETE\</tt\>

Delete [reports](TracReports)

\<tt\>REPORT\_ADMIN\</tt\>

All \<tt\>REPORT\_\*\</tt\> permissions

\</tbody\>

\<h3 id=\"WikiSystem\"\>Wiki System\</h3\>

\<tbody\>

\<tt\>WIKI\_VIEW\</tt\>

View existing [wiki](TracWiki) pages

\<tt\>WIKI\_CREATE\</tt\>

Create new [wiki](TracWiki) pages

\<tt\>WIKI\_MODIFY\</tt\>

Change [wiki](TracWiki) pages

\<tt\>WIKI\_RENAME\</tt\>

Rename [wiki](TracWiki) pages

\<tt\>WIKI\_DELETE\</tt\>

Delete [wiki](TracWiki) pages and attachments

\<tt\>WIKI\_ADMIN\</tt\>

All \<tt\>WIKI\_\*\</tt\> permissions, plus the management of *readonly*
pages.

\</tbody\>

\<h3 id=\"Permissions\"\>Permissions\</h3\>

\<tbody\>

\<tt\>PERMISSION\_GRANT\</tt\>

add/grant a permission

\<tt\>PERMISSION\_REVOKE\</tt\>

remove/revoke a permission

\<tt\>PERMISSION\_ADMIN\</tt\>

All \<tt\>PERMISSION\_\*\</tt\> permissions

\</tbody\>

\<h3 id=\"Others\"\>Others\</h3\>

\<tbody\>

\<tt\>TIMELINE\_VIEW\</tt\>

View the [timeline](TracTimeline) page

\<tt\>SEARCH\_VIEW\</tt\>

View and execute [search](TracSearch) queries

\<tt\>CONFIG\_VIEW\</tt\>

Enables additional pages on *About Trac* that show the current
configuration or the list of installed plugins

\<tt\>EMAIL\_VIEW\</tt\>

Shows email addresses even if [trac
show\_email\_addresses](http://trac.sasview.org/wiki/TracIni#trac-section)
configuration option is false

\</tbody\>

\<h2 id=\"CreatingNewPrivileges\"\>Creating New Privileges\</h2\>

To create custom permissions, for example to be used in a custom
workflow, enable the optional [\<span
class=\"icon\"\>​\</span\>tracopt.perm.config\_perm\_provider.ExtraPermissionsProvider](http://trac.edgewall.org/intertrac/ExtraPermissionsProvider "ExtraPermissionsProvider in Trac project trac")
component in the \"Plugins\" admin panel, and add the desired
permissions to the \<tt\>\[extra-permissions\]\</tt\> section in your
[trac.ini](http://trac.sasview.org/wiki/TracIni#extra-permissions-section)
. For more information, please refer to the documentation of the
component in the admin panel.

\<h2 id=\"GrantingPrivileges\"\>Granting Privileges\</h2\>

You grant privileges to users using [trac-admin](TracAdmin) . The
current set of privileges can be listed with the following command:

      $ trac-admin /path/to/projenv permission list

This command will allow the user *bob* to delete reports:

      $ trac-admin /path/to/projenv permission add bob REPORT_DELETE

The \<tt\>permission add\</tt\> command also accepts multiple privilege
names:

      $ trac-admin /path/to/projenv permission add bob REPORT_DELETE WIKI_CREATE

Or add all privileges:

      $ trac-admin /path/to/projenv permission add bob TRAC_ADMIN

\<h2 id=\"PermissionGroups\"\>Permission Groups\</h2\>

There are two built-in groups, \"authenticated\" and \"anonymous\". Any
user who has not logged in is automatically in the \"anonymous\" group.
Any user who has logged in is also in the \"authenticated\" group. The
\"authenticated\" group inherits permissions from the \"anonymous\"
group. For example, if the \"anonymous\" group has permission
WIKI\_MODIFY, it is not necessary to add the WIKI\_MODIFY permission to
the \"authenticated\" group as well.

Custom groups may be defined that inherit permissions from the two
built-in groups.

Permissions can be grouped together to form roles such as *developer* ,
*admin* , etc.

      $ trac-admin /path/to/projenv permission add developer WIKI_ADMIN
      $ trac-admin /path/to/projenv permission add developer REPORT_ADMIN
      $ trac-admin /path/to/projenv permission add developer TICKET_MODIFY
      $ trac-admin /path/to/projenv permission add bob developer
      $ trac-admin /path/to/projenv permission add john developer

Group membership can be checked by doing a \<tt\>permission list\</tt\>
with no further arguments; the resulting output will include group
memberships. **Use at least one lowercase character in group names, as
all-uppercase names are reserved for permissions** .

\<h2 id=\"AddingaNewGroupandPermissions\"\>Adding a New Group and
Permissions\</h2\>

Permission groups can be created by assigning a user to a group you wish
to create, then assign permissions to that group.

The following will add *bob* to the new group called *beta\_testers* and
then will assign WIKI\_ADMIN permissions to that group. (Thus, *bob*
will inherit the WIKI\_ADMIN permission)

       $ trac-admin /path/to/projenv permission add bob beta_testers
       $ trac-admin /path/to/projenv permission add beta_testers WIKI_ADMIN

\<h2 id=\"RemovingPermissions\"\>Removing Permissions\</h2\>

Permissions can be removed using the \'remove\' command. For example:

This command will prevent the user *bob* from deleting reports:

      $ trac-admin /path/to/projenv permission remove bob REPORT_DELETE

Just like \<tt\>permission add\</tt\>, this command accepts multiple
privilege names.

You can also remove all privileges for a specific user:

      $ trac-admin /path/to/projenv permission remove bob '*'

Or one privilege for all users:

      $ trac-admin /path/to/projenv permission remove '*' REPORT_ADMIN

\<h2 id=\"DefaultPermissions\"\>Default Permissions\</h2\>

By default on a new Trac installation, the \<tt\>anonymous\</tt\> user
will have *view* access to everything in Trac, but will not be able to
create or modify anything. On the other hand, the
\<tt\>authenticated\</tt\> users will have the permissions to *create
and modify tickets and wiki pages* .

**anonymous**

     BROWSER_VIEW 
     CHANGESET_VIEW 
     FILE_VIEW 
     LOG_VIEW 
     MILESTONE_VIEW 
     REPORT_SQL_VIEW 
     REPORT_VIEW 
     ROADMAP_VIEW 
     SEARCH_VIEW 
     TICKET_VIEW 
     TIMELINE_VIEW
     WIKI_VIEW

**authenticated**

     TICKET_CREATE 
     TICKET_MODIFY 
     WIKI_CREATE 
     WIKI_MODIFY  

\<hr /\>

See also: [TracAdmin](TracAdmin) , [TracGuide](TracGuide) and
[TracFineGrainedPermissions](TracFineGrainedPermissions)

\</body\>\</html\>
