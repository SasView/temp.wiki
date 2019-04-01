Trac Changeset Module {#TracChangesetModule}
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

Trac has a built-in functionality for visualizing "diffs" - changes to files.

There are different kinds of *change sets*. Some can correspond to revisions made in the repositories, others can aggregate changes made in several revisions, but in the end, any kind of differences can be shown.

The changeset view consists of two parts, the *header* and the *diff views*.

Changeset Header {#ChangesetHeader}
----------------

The header shows an overview of the whole changeset. Here you will find information such as:

-   Timestamp --- When the changeset was commited
-   Author --- Who commited the changeset
-   Message --- A brief description from the author (the commit log message)
-   Location --- Parent directory of all files affected by this changeset
-   Files --- A list of files affected by this changeset

If more than one revision is involved in the set of changes being displayed, the *Timestamp*, *Author* and *Message* fields won\'t be shown.

In front of each listed file, you\'ll find a colored rectangle. The color indicates how the file is affected by the changeset.

> [* * ]{style="background:#bfb; border:1px solid #999; font-size:80%; margin-right:.5em"} Green: Added\
> [* * ]{style="background:#f88; border:1px solid #999; font-size:80%; margin-right:.5em"} Red: Removed\
> [* * ]{style="background:#fd8; border:1px solid #999; font-size:80%; margin-right:.5em"} Yellow: Modified\
> [* * ]{style="background:#88f; border:1px solid #999; font-size:80%; margin-right:.5em"} Blue: Copied\
> [* * ]{style="background:#ccc; border:1px solid #999; font-size:80%; margin-right:.5em"} Gray: Moved\

The color legend is located below the header as a reminder.

Diff Views {#DiffViews}
----------

Below the header is the main part of the changeset, the diff view. Each file is shown in a separate section, each of which will contain only the regions of the file that are affected by the changeset. There are two different styles of displaying the diffs: *inline* or *side-by-side* (you can switch between those styles using the preferences form):

-   The *inline* style shows the changed regions of a file underneath each other. A region removed from the file will be colored red, an added region will be colored green. If a region was modified, the old version is displayed above the new version. Line numbers on the left side indicate the exact position of the change in both the old and the new version of the file.
-   The *side-by-side* style shows the old version on the left and the new version on the right (this will typically require more screen width than the inline style.) Added and removed regions will be colored in the same way as with the inline style (green and red, respectively), but modified regions will have a yellow background.

In addition, various advanced options are available in the preferences form for adjusting the display of the diffs:

-   You can set how many lines are displayed before and after every change (if the value *all* is used, then the full file will be shown)
-   You can toggle whether blank lines, case changes and white space changes are ignored, thereby letting you find the functional changes more quickly

The Different Ways to Get a Diff {#TheDifferentWaystoGetaDiff}
--------------------------------

### Examining a Changeset {#ExaminingaChangeset}

When viewing a repository check-in, such as when following a changeset [link](http://trac.sasview.org/wiki/TracLinks){.wiki} or a changeset event in the [timeline](http://trac.sasview.org/wiki/TracTimeline){.wiki}, Trac will display the exact changes made by the check-in.

There will be also navigation links to the *Previous Changeset* to and *Next Changeset*.

### Examining Differences Between Revisions {#ExaminingDifferencesBetweenRevisions}

Often you\'ll want to look at changes made on a file or on a directory spanning multiple revisions. The easiest way to get there is from the [TracRevisionLog](http://trac.sasview.org/wiki/TracRevisionLog){.wiki}, where you can select the *old* and the *new* revisions of the file or directory, and then click the *View changes* button.

### Examining Differences Between Branches {#ExaminingDifferencesBetweenBranches}

One of the core features of version control systems is the possibility to work simultaneously on different *Lines of Developments*, commonly called "branches". Trac enables you to examine the exact differences between such branches.

Using the **View changes ...** button in the [TracBrowser](http://trac.sasview.org/wiki/TracBrowser){.wiki} allows you to enter *From:* and *To:* path/revision pairs. The resulting set of differences consist of the changes that should be applied to the *From:* content in order to get to the *To:* content.

For convenience, it is possible to invert the roles of the *old* and the *new* path/revision pairs by clicking the *Reverse Diff* link on the changeset page.

### Checking the Last Change {#CheckingtheLastChange}

The last possibility for examining changes is to use the *Last Change* link provided by the [TracBrowser](http://trac.sasview.org/wiki/TracBrowser){.wiki}.

This link will take you to the last change that was made on that path. From there, you can use the *Previous Change* and *Next Change* links to traverse the change history of the file or directory.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See also: [TracGuide](http://trac.sasview.org/wiki/TracGuide){.wiki}, [TracBrowser](http://trac.sasview.org/wiki/TracBrowser){.wiki}
