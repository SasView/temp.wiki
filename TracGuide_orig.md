The Trac User and Administration Guide {#TheTracUserandAdministrationGuide}
======================================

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
-   [Wiki
    Formatting](http://trac.sasview.org/wiki/WikiFormatting){.False}
-   [Timeline](http://trac.sasview.org/wiki/TracTimeline){.False}
-   [Repository
    Browser](http://trac.sasview.org/wiki/TracBrowser){.False}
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

[*The [TracGuide](http://trac.sasview.org/wiki/TracGuide){.wiki} is
meant to serve as a starting point for all documentation regarding Trac
usage and development. The guide is a free document, a collaborative
effort, and a part of the [[​]{.icon}Trac
Project](http://trac.edgewall.org){.ext-link}
itself.*]{style="font-size:90%"}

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
    -   [TracWiki](http://trac.sasview.org/wiki/TracWiki){.wiki} --- How
        to use the built-in Wiki.
    -   [WikiFormatting](http://trac.sasview.org/wiki/WikiFormatting){.wiki}
        --- Reference to the wiki syntax used throughout.
-   Using the Version Control subsystem
    -   [TracBrowser](http://trac.sasview.org/wiki/TracBrowser){.wiki}
        --- Browsing source code with Trac.
    -   [TracChangeset](http://trac.sasview.org/wiki/TracChangeset){.wiki}
        --- Viewing changes to source code.
    -   [TracRevisionLog](http://trac.sasview.org/wiki/TracRevisionLog){.wiki}
        --- Viewing change history.
-   Using the Ticket subsystem
    -   [TracTickets](http://trac.sasview.org/wiki/TracTickets){.wiki}
        --- Using the issue tracker.
    -   [TracRoadmap](http://trac.sasview.org/wiki/TracRoadmap){.wiki}
        --- The roadmap helps tracking project progress.
    -   [TracReports](http://trac.sasview.org/wiki/TracReports){.wiki}
        --- Writing and using reports.
    -   [TracQuery](http://trac.sasview.org/wiki/TracQuery){.wiki} ---
        Executing custom ticket queries.
    -   [TracBatchModify](http://trac.sasview.org/wiki/TracBatchModify){.wiki} -
        Modifying a batch of tickets in one request.
-   Other modules and general topics
    -   [TracSearch](http://trac.sasview.org/wiki/TracSearch){.wiki} ---
        Full text search in all content.
    -   [TracTimeline](http://trac.sasview.org/wiki/TracTimeline){.wiki}
        --- The timeline provides a historic perspective on a project.
    -   [TracRss](http://trac.sasview.org/wiki/TracRss){.wiki} --- RSS
        content syndication in Trac.
    -   [TracAccessibility](http://trac.sasview.org/wiki/TracAccessibility){.wiki}
        --- Accessibility keys support

Administrator Guide {#AdministratorGuide}
-------------------

-   Installation and upgrade
    -   [TracInstall](http://trac.sasview.org/wiki/TracInstall){.wiki}
        --- How to install and run Trac.
    -   [TracUpgrade](http://trac.sasview.org/wiki/TracUpgrade){.wiki}
        --- How to upgrade existing installations.
    -   [TracImport](http://trac.sasview.org/wiki/TracImport){.wiki} ---
        Importing tickets from other bug databases.
    -   [TracPlugins](http://trac.sasview.org/wiki/TracPlugins){.wiki}
        --- Installing and managing Trac extensions.
-   Configuration and customization
    -   [TracIni](http://trac.sasview.org/wiki/TracIni){.wiki} --- Trac
        configuration file reference.
    -   [TracPermissions](http://trac.sasview.org/wiki/TracPermissions){.wiki}
        --- Access control and permissions.
    -   [TracNavigation](http://trac.sasview.org/wiki/TracNavigation){.wiki}
        --- Customize main navigation menus.
    -   [TracInterfaceCustomization](http://trac.sasview.org/wiki/TracInterfaceCustomization){.wiki}
        --- Customizing the Trac interface.
    -   [TracLogging](http://trac.sasview.org/wiki/TracLogging){.wiki}
        --- The Trac logging facility.
-   Administering the Version Control subsystem
    -   [TracRepositoryAdmin](http://trac.sasview.org/wiki/TracRepositoryAdmin){.wiki}
        --- Management of Source Code Repositories.
-   Administering the Ticket subsystem
    -   [TracTicketsCustomFields](http://trac.sasview.org/wiki/TracTicketsCustomFields){.wiki}
        --- Expanding tickets with customized fields.
    -   [TracNotification](http://trac.sasview.org/wiki/TracNotification){.wiki}
        --- Email notification.
    -   [TracWorkflow](http://trac.sasview.org/wiki/TracWorkflow){.wiki}
        --- Configurable Ticket Workflow.
-   Reference
    -   [TracEnvironment](http://trac.sasview.org/wiki/TracEnvironment){.wiki}
        --- All you need to know about Trac environments
    -   [TracAdmin](http://trac.sasview.org/wiki/TracAdmin){.wiki} ---
        Administering a Trac project via the command-line.

Support and Other Sources of Information {#SupportandOtherSourcesofInformation}
----------------------------------------

-   [[​]{.icon}Trac
    FAQ](http://trac.edgewall.org/intertrac/TracFaq "TracFaq in Trac project trac"){.ext-link}
    --- A collection of Frequently Asked Questions (on the project
    website).
-   [[​]{.icon}TracDev](http://trac.edgewall.org/intertrac/TracDev "TracDev in Trac project trac"){.ext-link}
    and [[​]{.icon}API
    docs](http://trac.edgewall.org/intertrac/TracDev/ApiDocs "TracDev/ApiDocs in Trac project trac"){.ext-link}
    --- Trac Developer documentation
-   [TracSupport](http://trac.sasview.org/wiki/TracSupport){.wiki} ---
    How to get more information

If you are looking for a good place to ask a question about Trac, look
no further than the
[[​]{.icon}MailingList](http://trac.edgewall.org/wiki/MailingList){.ext-link}.
It provides a friendly environment to discuss openly among Trac users
and developers.
