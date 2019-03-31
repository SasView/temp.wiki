The Trac User and Administration Guide
======================================

Table of Contents

-   [Index](TracGuide.md)
-   [Installation](TracInstall.md)
-   [Customization](TracInterfaceCustomization.md)
-   [Plugins](TracPlugins.md)
-   [Upgrading](TracUpgrade.md)
-   [Configuration](TracIni.md)
-   [Administration](TracAdmin.md)
-   [Backup](TracBackup.md)
-   [Logging](TracLogging.md)
-   [Permissions](TracPermissions.md)
-   [The Wiki](TracWiki.md)
-   [Wiki Formatting](WikiFormatting.md)
-   [Timeline](TracTimeline.md)
-   [Repository Browser](TracBrowser.md)
-   [Revision Log](TracRevisionLog.md)
-   [Changesets](TracChangeset.md)
-   [Tickets](TracTickets.md)
-   [Workflow](TracWorkflow.md)
-   [Roadmap](TracRoadmap.md)
-   [Ticket Queries](TracQuery.md)
-   [Batch Modify](TracBatchModify.md)
-   [Reports](TracReports.md)
-   [RSS Support](TracRss.md)
-   [Notification](TracNotification.md)

*The [TracGuide](TracGuide.md) is meant to serve as a starting point for
all documentation regarding Trac usage and development. The guide is a
free document, a collaborative effort, and a part of the [​Trac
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
    -   [TracWiki](TracWiki.md) --- How to use the built-in Wiki.
    -   [WikiFormatting](WikiFormatting.md) --- Reference to the wiki
        syntax used throughout.
-   Using the Version Control subsystem
    -   [TracBrowser](TracBrowser.md) --- Browsing source code with
        Trac.
    -   [TracChangeset](TracChangeset.md) --- Viewing changes to source
        code.
    -   [TracRevisionLog](TracRevisionLog.md) --- Viewing change
        history.
-   Using the Ticket subsystem
    -   [TracTickets](TracTickets.md) --- Using the issue tracker.
    -   [TracRoadmap](TracRoadmap.md) --- The roadmap helps tracking
        project progress.
    -   [TracReports](TracReports.md) --- Writing and using reports.
    -   [TracQuery](TracQuery.md) --- Executing custom ticket queries.
    -   [TracBatchModify](TracBatchModify.md) - Modifying a batch of
        tickets in one request.
-   Other modules and general topics
    -   [TracSearch](TracSearch.md) --- Full text search in all content.
    -   [TracTimeline](TracTimeline.md) --- The timeline provides a
        historic perspective on a project.
    -   [TracRss](TracRss.md) --- RSS content syndication in Trac.
    -   [TracAccessibility](TracAccessibility.md) --- Accessibility keys
        support

Administrator Guide
-------------------

-   Installation and upgrade
    -   [TracInstall](TracInstall.md) --- How to install and run Trac.
    -   [TracUpgrade](TracUpgrade.md) --- How to upgrade existing
        installations.
    -   [TracImport](TracImport.md) --- Importing tickets from other bug
        databases.
    -   [TracPlugins](TracPlugins.md) --- Installing and managing Trac
        extensions.
-   Configuration and customization
    -   [TracIni](TracIni.md) --- Trac configuration file reference.
    -   [TracPermissions](TracPermissions.md) --- Access control and
        permissions.
    -   [TracNavigation](TracNavigation.md) --- Customize main
        navigation menus.
    -   [TracInterfaceCustomization](TracInterfaceCustomization.md) ---
        Customizing the Trac interface.
    -   [TracLogging](TracLogging.md) --- The Trac logging facility.
-   Administering the Version Control subsystem
    -   [TracRepositoryAdmin](TracRepositoryAdmin.md) --- Management of
        Source Code Repositories.
-   Administering the Ticket subsystem
    -   [TracTicketsCustomFields](TracTicketsCustomFields.md) ---
        Expanding tickets with customized fields.
    -   [TracNotification](TracNotification.md) --- Email notification.
    -   [TracWorkflow](TracWorkflow.md) --- Configurable Ticket
        Workflow.
-   Reference
    -   [TracEnvironment](TracEnvironment.md) --- All you need to know
        about Trac environments
    -   [TracAdmin](TracAdmin.md) --- Administering a Trac project via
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
-   [TracSupport](TracSupport.md) --- How to get more information

If you are looking for a good place to ask a question about Trac, look
no further than the
[​MailingList](http://trac.edgewall.org/wiki/MailingList) . It provides
a friendly environment to discuss openly among Trac users and
developers.
