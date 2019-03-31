The Trac User and Administration Guide {#TheTracUserandAdministrationGuide}
======================================

::: {.wiki-toc}
#### Table of Contents

-   [Index](TracGuide){.False}
-   [Installation](TracInstall){.False}
-   [Customization](TracInterfaceCustomization){.False}
-   [Plugins](TracPlugins){.False}
-   [Upgrading](TracUpgrade){.False}
-   [Configuration](TracIni){.False}
-   [Administration](TracAdmin){.False}
-   [Backup](TracBackup){.False}
-   [Logging](TracLogging){.False}
-   [Permissions](TracPermissions){.False}
-   [The Wiki](TracWiki){.False}
-   [Wiki Formatting](WikiFormatting){.False}
-   [Timeline](TracTimeline){.False}
-   [Repository Browser](TracBrowser){.False}
-   [Revision Log](TracRevisionLog){.False}
-   [Changesets](TracChangeset){.False}
-   [Tickets](TracTickets){.False}
-   [Workflow](TracWorkflow){.False}
-   [Roadmap](TracRoadmap){.False}
-   [Ticket Queries](TracQuery){.False}
-   [Batch Modify](TracBatchModify){.False}
-   [Reports](TracReports){.False}
-   [RSS Support](TracRss){.False}
-   [Notification](TracNotification){.False}
:::

[ *The [TracGuide](TracGuide){.wiki} is meant to serve as a starting
point for all documentation regarding Trac usage and development. The
guide is a free document, a collaborative effort, and a part of the [[ ​
]{.icon} Trac Project](http://trac.edgewall.org){.ext-link} itself.*
]{style="font-size:90%"}

Introduction {#Introduction}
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

User Guide {#UserGuide}
----------

-   Using the Wiki subsystem
    -   [TracWiki](TracWiki){.wiki} --- How to use the built-in Wiki.
    -   [WikiFormatting](WikiFormatting){.wiki} --- Reference to the
        wiki syntax used throughout.
-   Using the Version Control subsystem
    -   [TracBrowser](TracBrowser){.wiki} --- Browsing source code with
        Trac.
    -   [TracChangeset](TracChangeset){.wiki} --- Viewing changes to
        source code.
    -   [TracRevisionLog](TracRevisionLog){.wiki} --- Viewing change
        history.
-   Using the Ticket subsystem
    -   [TracTickets](TracTickets){.wiki} --- Using the issue tracker.
    -   [TracRoadmap](TracRoadmap){.wiki} --- The roadmap helps tracking
        project progress.
    -   [TracReports](TracReports){.wiki} --- Writing and using reports.
    -   [TracQuery](TracQuery){.wiki} --- Executing custom ticket
        queries.
    -   [TracBatchModify](TracBatchModify){.wiki} - Modifying a batch of
        tickets in one request.
-   Other modules and general topics
    -   [TracSearch](TracSearch){.wiki} --- Full text search in all
        content.
    -   [TracTimeline](TracTimeline){.wiki} --- The timeline provides a
        historic perspective on a project.
    -   [TracRss](TracRss){.wiki} --- RSS content syndication in Trac.
    -   [TracAccessibility](TracAccessibility){.wiki} --- Accessibility
        keys support

Administrator Guide {#AdministratorGuide}
-------------------

-   Installation and upgrade
    -   [TracInstall](TracInstall){.wiki} --- How to install and run
        Trac.
    -   [TracUpgrade](TracUpgrade){.wiki} --- How to upgrade existing
        installations.
    -   [TracImport](TracImport){.wiki} --- Importing tickets from other
        bug databases.
    -   [TracPlugins](TracPlugins){.wiki} --- Installing and managing
        Trac extensions.
-   Configuration and customization
    -   [TracIni](TracIni){.wiki} --- Trac configuration file reference.
    -   [TracPermissions](TracPermissions){.wiki} --- Access control and
        permissions.
    -   [TracNavigation](TracNavigation){.wiki} --- Customize main
        navigation menus.
    -   [TracInterfaceCustomization](TracInterfaceCustomization){.wiki}
        --- Customizing the Trac interface.
    -   [TracLogging](TracLogging){.wiki} --- The Trac logging facility.
-   Administering the Version Control subsystem
    -   [TracRepositoryAdmin](TracRepositoryAdmin){.wiki} --- Management
        of Source Code Repositories.
-   Administering the Ticket subsystem
    -   [TracTicketsCustomFields](TracTicketsCustomFields){.wiki} ---
        Expanding tickets with customized fields.
    -   [TracNotification](TracNotification){.wiki} --- Email
        notification.
    -   [TracWorkflow](TracWorkflow){.wiki} --- Configurable Ticket
        Workflow.
-   Reference
    -   [TracEnvironment](TracEnvironment){.wiki} --- All you need to
        know about Trac environments
    -   [TracAdmin](TracAdmin){.wiki} --- Administering a Trac project
        via the command-line.

Support and Other Sources of Information {#SupportandOtherSourcesofInformation}
----------------------------------------

-   [[ ​ ]{.icon} Trac
    FAQ](http://trac.edgewall.org/intertrac/TracFaq "TracFaq in Trac project trac"){.ext-link}
    --- A collection of Frequently Asked Questions (on the project
    website).
-   [[ ​ ]{.icon}
    TracDev](http://trac.edgewall.org/intertrac/TracDev "TracDev in Trac project trac"){.ext-link}
    and [[ ​ ]{.icon} API
    docs](http://trac.edgewall.org/intertrac/TracDev/ApiDocs "TracDev/ApiDocs in Trac project trac"){.ext-link}
    --- Trac Developer documentation
-   [TracSupport](TracSupport){.wiki} --- How to get more information

If you are looking for a good place to ask a question about Trac, look
no further than the [[ ​ ]{.icon}
MailingList](http://trac.edgewall.org/wiki/MailingList){.ext-link} . It
provides a friendly environment to discuss openly among Trac users and
developers.
