How to link commits and pull requests with GitHub issue actions {#HowtolinkcommitsandpullrequestswithGitHubissueactions}
===============================================================

Issues being addressed by a commit or pull request should be referred to
in that commit or pull request. Most often you will be closing the issue
with the pull request. To do so use one of the magic words below in the
commit message or the pull request.

To refer to issues in commit messages simply type the issue ref such as
[\#10](http://trac.sasview.org/ticket/10 "defect: Save Analysis doesn't work for combined models (closed: fixed)"){.closed
.ticket}. In order to have the issue be closed whenever the change is
merged into master, the syntax is of the form \[command\] \[issueno\]. A
colon between the command and the issue reference is allowed as is
capitalization of the command. The allowed commands are given below:

``` {.wiki}
close
closes
closed
fix
fixes
fixed
resolve
resolves
resolved
```

**NOTE**: unlike with track each issue to be closed **must** be
**individually** prefaced by the command.for example:

``` {.wiki}
closes #10 and will also Close #11
```

The full documentation is available on github:
​​[[​]{.icon}https://help.github.com/en/articles/closing-issues-using-keywords](https://help.github.com/en/articles/closing-issues-using-keywords){.ext-link}
