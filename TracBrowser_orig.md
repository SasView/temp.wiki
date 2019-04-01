The Trac Repository Browser {#TheTracRepositoryBrowser}
===========================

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

The Trac repository browser can be used to browse specific revisions of directories and files stored in the repositories associated with the Trac environment.

*(since 0.12)*: At the top-level of the repository browser is the **Repository Index**, listing all the configured repositories. Each repository has a name which is used as a path prefix in a \"virtual\" file hierarchy encompassing all the available repositories. One of the repositories can be configured with an empty name; this is the default repository. When such a default repository is present, its top-level files and directories are also listed, in a **Default Repository** section placed before the repository index. If the default repository is the only repository associated with the Trac environment the **Repository Index** will be omitted ^[(1)](http://trac.sasview.org/wiki/TracBrowser#note-multirepos){.wiki}^.

Directory entries are displayed in a list with sortable columns. The list entries can be sorted by *Name*, *Size*, *Age* or *Author* by clicking on the column headers. The sort order can be reversed by clicking on a given column header again.

The browser can be used to navigate through the directory structure by clicking on the directory names. Clicking on a file name will show the contents of the file. Clicking on the revision number of a file or directory will take you to the [TracRevisionLog](http://trac.sasview.org/wiki/TracRevisionLog){.wiki} for that file. Note that there\'s also a *Revision Log* navigation link that will do the same for the path currently being examined. Clicking on the *diff* icon after revision number will display the changes made to the files modified in that revision. Clicking on the *Age* of the file - will take you to that changeset in the timeline.

It\'s also possible to browse directories or files as they were in history, at any given repository revision. The default behavior is to display the latest revision but another revision number can easily be selected using the *View revision* input field at the top of the page.

The color bar next to the *Age* column gives a visual indication of the age of the last change to a file or directory, following the convention that **[blue]{style="color:#88f"}** is oldest and **[red]{style="color:#f88"}** is newest, but this can be [configured](http://trac.sasview.org/wiki/TracIni#browser-section){.wiki}.

At the top of the browser page, there\'s a *Visit* drop-down menu which you can use to select some interesting places in the repository, for example branches or tags. This is sometimes referred to as the *browser quickjump* facility. The precise meaning and content of this menu depends on your repository backend. For Subversion, this list contains by default the top-level trunk directory and sub-directories of the top-level branches and tags directories (`/trunk`, `/branches/*`, and `/tags/*`). This can be [configured](http://trac.sasview.org/wiki/TracIni#svn-section){.wiki} for more advanced cases.

If you\'re using a Javascript enabled browser, you\'ll be able to expand and collapse directories in-place by clicking on the arrow head at the right side of a directory. Alternatively, the [[​]{.icon}keyboard](http://trac.edgewall.org/intertrac/TracKeys "TracKeys in Trac project trac"){.ext-link} can also be used for this:

-   use `'j'` and `'k'` to select the next or previous entry, starting with the first
-   `'o'` (open) to toggle between expanded and collapsed state of the selected directory or for visiting the selected file
-   `'v'` (view, visit) and `'<Enter>'`, same as above
-   `'r'` can be used to force the reload of an already expanded directory
-   `'A'` can be used to directly visit a file in annotate (blame) mode
-   `'L'` to view the log for the selected entry

If no row has been selected using `'j'` or `'k'` these keys will operate on the entry under the mouse.

For the Subversion backend, some advanced additional features are available:

-   The `svn:needs-lock` property will be displayed
-   Support for the `svn:mergeinfo` property showing the merged and eligible information
-   Support for browsing the `svn:externals` property (which can be [configured](http://trac.sasview.org/wiki/TracIni#svn:externals-section){.wiki})
-   The `svn:mime-type` property is used to select the syntax highlighter for rendering the file. For example, setting `svn:mime-type` to `text/html` will ensure the file is highlighted as HTML, regardless of the file extension. It also allows selecting the character encoding used in the file content. For example, if the file content is encoded in UTF-8, set `svn:mime-type` to `text/html;charset=utf-8`. The `charset=` specification overrides the default encoding defined in the `default_charset` option of the `[trac]` section of [trac.ini](http://trac.sasview.org/wiki/TracIni#trac-section){.wiki}.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.wikipage style="font-size:85%"}
[(1)]{#note-multirepos .wikianchor} This means that after upgrading a single-repository Trac of version 0.11 (or below) to a multi-repository Trac (0.12), the repository browser will look and feel the same, that single repository becoming automatically the \"default\" repository.
:::

See also: [TracGuide](http://trac.sasview.org/wiki/TracGuide){.wiki}, [TracChangeset](http://trac.sasview.org/wiki/TracChangeset){.wiki}, [TracFineGrainedPermissions](http://trac.sasview.org/wiki/TracFineGrainedPermissions){.wiki}
