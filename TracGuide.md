The Trac User and Administration Guide
======================================

Table of Contents

-   [Index](TracGuide.html)
-   [Installation](TracInstall.html)
-   [Customization](TracInterfaceCustomization.html)
-   [Plugins](TracPlugins.html)
-   [Upgrading](TracUpgrade.html)
-   [Configuration](TracIni.html)
-   [Administration](TracAdmin.html)
-   [Backup](TracBackup.html)
-   [Logging](TracLogging.html)
-   [Permissions](TracPermissions.html)
-   [The Wiki](TracWiki.html)
-   [Wiki Formatting](WikiFormatting.html)
-   [Timeline](TracTimeline.html)
-   [Repository Browser](TracBrowser.html)
-   [Revision Log](TracRevisionLog.html)
-   [Changesets](TracChangeset.html)
-   [Tickets](TracTickets.html)
-   [Workflow](TracWorkflow.html)
-   [Roadmap](TracRoadmap.html)
-   [Ticket Queries](TracQuery.html)
-   [Batch Modify](TracBatchModify.html)
-   [Reports](TracReports.html)
-   [RSS Support](TracRss.html)
-   [Notification](TracNotification.html)

*The [TracGuide](TracGuide.html) is meant to serve as a starting point
for all documentation regarding Trac usage and development. The guide is
a free document, a collaborative effort, and a part of the [​Trac
Project](http://trac.edgewall.org) itself.*

Introduction
------------

Trac is an enhanced wiki and issue tracking system for software
development projects. Trac uses a minimalistic approach to web-based
software project management. It strives to help developers write great
software while staying out of the way. Trac should impose as little as
possible on a team\'s established development process and policies.

It provides an interface to Subversion (and other version control
systems), an integrated Wiki and convenient reporting facilities.

Trac allows wiki markup in issue descriptions and commit messages,
creating links and seamless references between bugs, tasks, changesets,
files and wiki pages. A timeline shows all current and past project
events in order, making the acquisition of an overview of the project
and tracking progress very easy. The roadmap shows the road ahead,
listing the upcoming milestones.

User Guide
----------

-   Using the Wiki subsystem
    -   [TracWiki](TracWiki.html) --- How to use the built-in Wiki.
    -   [WikiFormatting](WikiFormatting.html) --- Reference to the wiki
        syntax used throughout.
-   Using the Version Control subsystem
    -   [TracBrowser](TracBrowser.html) --- Browsing source code with
        Trac.
    -   [TracChangeset](TracChangeset.html) --- Viewing changes to
        source code.
    -   [TracRevisionLog](TracRevisionLog.html) --- Viewing change
        history.
-   Using the Ticket subsystem
    -   [TracTickets](TracTickets.html) --- Using the issue tracker.
    -   [TracRoadmap](TracRoadmap.html) --- The roadmap helps tracking
        project progress.
    -   [TracReports](TracReports.html) --- Writing and using reports.
    -   [TracQuery](TracQuery.html) --- Executing custom ticket queries.
    -   [TracBatchModify](TracBatchModify.html) - Modifying a batch of
        tickets in one request.
-   Other modules and general topics
    -   [TracSearch](TracSearch.html) --- Full text search in all
        content.
    -   [TracTimeline](TracTimeline.html) --- The timeline provides a
        historic perspective on a project.
    -   [TracRss](TracRss.html) --- RSS content syndication in Trac.
    -   [TracAccessibility](TracAccessibility.html) --- Accessibility
        keys support

Administrator Guide
-------------------

-   Installation and upgrade
    -   [TracInstall](TracInstall.html) --- How to install and run Trac.
    -   [TracUpgrade](TracUpgrade.html) --- How to upgrade existing
        installations.
    -   [TracImport](TracImport.html) --- Importing tickets from other
        bug databases.
    -   [TracPlugins](TracPlugins.html) --- Installing and managing Trac
        extensions.
-   Configuration and customization
    -   [TracIni](TracIni.html) --- Trac configuration file reference.
    -   [TracPermissions](TracPermissions.html) --- Access control and
        permissions.
    -   [TracNavigation](TracNavigation.html) --- Customize main
        navigation menus.
    -   [TracInterfaceCustomization](TracInterfaceCustomization.html)
        --- Customizing the Trac interface.
    -   [TracLogging](TracLogging.html) --- The Trac logging facility.
-   Administering the Version Control subsystem
    -   [TracRepositoryAdmin](TracRepositoryAdmin.html) --- Management
        of Source Code Repositories.
-   Administering the Ticket subsystem
    -   [TracTicketsCustomFields](TracTicketsCustomFields.html) ---
        Expanding tickets with customized fields.
    -   [TracNotification](TracNotification.html) --- Email
        notification.
    -   [TracWorkflow](TracWorkflow.html) --- Configurable Ticket
        Workflow.
-   Reference
    -   [TracEnvironment](TracEnvironment.html) --- All you need to know
        about Trac environments
    -   [TracAdmin](TracAdmin.html) --- Administering a Trac project via
        the command-line.

Support and Other Sources of Information
----------------------------------------

-   [​Trac
    FAQ](http://trac.edgewall.org/intertrac/TracFaq "TracFaq in Trac project trac")
    --- A collection of Frequently Asked Questions (on the project
    website).
-   [​TracDev](http://trac.edgewall.org/intertrac/TracDev "TracDev in Trac project trac")
    and [​API
    docs](http://trac.edgewall.org/intertrac/TracDev/ApiDocs "TracDev/ApiDocs in Trac project trac")
    --- Trac Developer documentation
-   [TracSupport](TracSupport.html) --- How to get more information

If you are looking for a good place to ask a question about Trac, look
no further than the
[​MailingList](http://trac.edgewall.org/wiki/MailingList) . It provides
a friendly environment to discuss openly among Trac users and
developers.
