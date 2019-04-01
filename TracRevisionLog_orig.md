Viewing Revision Logs {#ViewingRevisionLogs}
=====================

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

When you browse the repository, it\'s always possible to query the *Revision Log* view corresponding to the path you\'re currently seeing. This will display a list of the most recent changesets in which the current path or any other path below it has been modified.

The Revision Log Form {#TheRevisionLogForm}
---------------------

It\'s possible to set the revision at which the revision log should start, using the *View log starting at* field. An empty value or a value of *head* is taken to be the newest changeset.

It\'s also possible to specify the revision at which the log should stop, using the *back to* field. By default, it\'s left empty, which means the revision log will stop as soon as 100 revisions have been listed.

Also, there are three modes of operation of the revision log.

By default, the revision log *stops on copy*, which means that whenever an *Add*, *Copy* or *Rename* operation is detected, no older revision will be shown. That\'s very convenient when working with branches, as one only sees the history corresponding to what has been done on the branch.

It\'s also possible to indicate that one wants to see what happened before a *Copy* or *Rename* change, by selecting the *Follow copies* mode. This will cross all copies or renames changes. Each time the name of the path changes, there will be an additional indentation level. That way, the changes on the different paths are easily grouped together visually.

It\'s even possible to go past an *Add* change, in order to see if there has been a *Delete* change on that path, before that *Add*. This mode corresponds to the mode called *Show only adds, moves and deletes*. While quite useful at times, be aware that this operation is quite resource intensive.

Finally, there\'s also a checkbox *Show full log messages*, which controls whether the full content of the commit log message should be displayed for each change, or only a shortened version of it.

The Revision Log Information {#TheRevisionLogInformation}
----------------------------

For each revision log entry, there are 7 columns:

1.  The first column contains a pair of radio buttons and should be used for selecting the *old* and the *new* revisions that will be used for [viewing the actual changes](http://trac.sasview.org/wiki/TracRevisionLog#viewingtheactualchanges){.wiki}.
2.  A color code (similar to the one used for the [changesets](http://trac.sasview.org/wiki/TracChangeset#ChangesetHeader){.wiki}) indicating kind of change. Clicking on this column refreshes the revision log so that it restarts with this change.
3.  The **Revision** number, displayed as `@xyz`. This is a link to the [TracBrowser](http://trac.sasview.org/wiki/TracBrowser){.wiki}, using the displayed revision as the base line. Next to it, you can see a little \"wheel\" icon [![changeset.png](http://trac.sasview.org/chrome/site/../common/changeset.png "changeset.png")](http://trac.sasview.org/chrome/site/../common/changeset.png), which is clickable and leads to the [TracChangeset](http://trac.sasview.org/wiki/TracChangeset){.wiki} view for that revision.
4.  The **Date** at which the change was made. The date is displayed as the time elapsed from the date of the revision. The time elapsed is displayed as the number of hours, days, weeks, months, or years.
5.  The **Author** of the change.
6.  The **Log Message**, which contains either the truncated or full commit log message, depending on the value of the *Show full log messages* checkbox in the form above.

Inspecting Changes Between Revisions {#InspectingChangesBetweenRevisions}
------------------------------------

The *View changes...* buttons (placed above and below the list of changes, on the left side) will show the set of differences corresponding to the aggregated changes starting from the *old* revision (first radio-button) to the *new* revision (second radio-button), in the [TracChangeset](http://trac.sasview.org/wiki/TracChangeset){.wiki} view.

Note that the *old* revision doesn\'t need to be actually *older* than the *new* revision: it simply gives a base for the diff. It\'s therefore entirely possible to easily generate a *reverse diff*, for reverting what has been done in the given range of revisions.

Finally, if the two revisions are identical, the corresponding changeset will be shown (same effect as clicking on the ChangeSet number).

Alternative Formats {#AlternativeFormats}
-------------------

### The ChangeLog Text {#TheChangeLogText}

At the bottom of the page, there\'s a *ChangeLog* link that will show the range of revisions as currently shown, but as a simple text, matching the usual conventions for ChangeLog files.

### RSS Support {#RSSSupport}

The revision log also provides a RSS feed to monitor the changes. To subscribe to a RSS feed for a file or directory, open its revision log in the browser and click the orange \'XML\' icon at the bottom of the page. For more information on RSS support in Trac, see [TracRss](http://trac.sasview.org/wiki/TracRss){.wiki}.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [TracBrowser](http://trac.sasview.org/wiki/TracBrowser){.wiki}, [TracChangeset](http://trac.sasview.org/wiki/TracChangeset){.wiki}, [TracGuide](http://trac.sasview.org/wiki/TracGuide){.wiki}
