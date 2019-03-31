\<html\>\<body\>

\<div class=\"wiki-toc\"\>\<h4\>Contents\</h4\>

1.  [Permission Policies](#PermissionPolicies)
    1.  [AuthzPolicy](#AuthzPolicy)
        1.  [Configuration](#Configuration)
        2.  [Usage Notes](#UsageNotes)
        3.  [Missing Features](#MissingFeatures)
    2.  [AuthzSourcePolicy (mod\_authz\_svn-like permission
        policy)](#AuthzSourcePolicy)
        1.  [Trac Configuration](#TracConfiguration)
        2.  [Subversion Configuration](#SubversionConfiguration)
2.  [Debugging permissions](#Debuggingpermissions)

\</div\>

\<h1 id=\"Finegrainedpermissions\"\>Fine grained permissions\</h1\>

Before Trac 0.11, it was only possible to define fine-grained
permissions checks on the repository browser sub-system.

Since 0.11, there\'s a general mechanism in place that allows custom
**permission policy plugins** to grant or deny any action on any kind of
Trac resources, even at the level of specific versions of such
resources.

Note that for Trac 0.12, \<tt\>authz\_policy\</tt\> has been integrated
as an optional module (in \<tt\>tracopt.perm.authz\_policy.\*\</tt\>),
so it\'s installed by default and can simply be activated via the
*Plugins* panel in the Trac administration module.

\<h2 id=\"PermissionPolicies\"\>Permission Policies\</h2\>

A great diversity of permission policies can be implemented, and Trac
comes with a few examples.

Which policies are currently active is determined by a configuration
setting in [TracIni](TracIni) : e.g.

    [trac]
    permission_policies = AuthzSourcePolicy, DefaultPermissionPolicy, LegacyAttachmentPolicy

This lists the
[\#AuthzSourcePolicy](TracFineGrainedPermissions#AuthzSourcePolicy)
described below as the first policy, followed by the
DefaultPermissionPolicy which checks for the traditional coarse grained
style permissions described in [TracPermissions](TracPermissions) , and
the LegacyAttachmentPolicy which knows how to use the coarse grained
permissions for checking the permissions available on attachments.

Among the possible optional choices, there is
[\#AuthzPolicy](TracFineGrainedPermissions#AuthzPolicy) , a very generic
permission policy, based on an Authz-style system. See [\<span
class=\"icon\"\>​\</span\>authz\_policy.py](http://trac.edgewall.org/intertrac/source%3Abranches/0.12-stable/tracopt/perm/authz_policy.py "source:branches/0.12-stable/tracopt/perm/authz_policy.py in Trac project trac")
for details.

Another popular permission policy
[\#AuthzSourcePolicy](TracFineGrainedPermissions#AuthzSourcePolicy) ,
re-implements the pre-0.12 support for checking fine-grained permissions
limited to Subversion repositories in terms of the new system.

See also [\<span
class=\"icon\"\>​\</span\>sample-plugins/permissions](http://trac.edgewall.org/intertrac/source%3Abranches/0.12-stable/sample-plugins/permissions "source:branches/0.12-stable/sample-plugins/permissions in Trac project trac")
for more examples.

\<h3 id=\"AuthzPolicy\"\>AuthzPolicy\</h3\> \<h4
id=\"Configuration\"\>Configuration\</h4\>

-   Install [\<span
    class=\"icon\"\>​\</span\>ConfigObj](http://www.voidspace.org.uk/python/configobj.html)
    (still needed for 0.12).
-   Copy authz\_policy.py into your plugins directory (only for Trac
    0.11).
-   Put a [\<span
    class=\"icon\"\>​\</span\>authzpolicy.conf](http://swapoff.org/files/authzpolicy.conf)
    file somewhere, preferably on a secured location on the server, not
    readable for others than the webuser. If the file contains non-ASCII
    characters, the UTF-8 encoding should be used.
-   Update your \<tt\>trac.ini\</tt\>:
    1.  modify the
        [permission\_policies](http://trac.sasview.org/wiki/TracIni#trac-section)
        entry in the \<tt\>\[trac\]\</tt\> section

            [trac]
            ...
            permission_policies = AuthzPolicy, DefaultPermissionPolicy, LegacyAttachmentPolicy

    2.  add a new \<tt\>\[authz\_policy\]\</tt\> section

            [authz_policy]
            authz_file = /some/trac/env/conf/authzpolicy.conf

    3.  enable the plugin through
        [WebAdmin](http://trac.sasview.org/admin/general/plugin) or by
        editing the \<tt\>\[components\]\</tt\> section

            [components]
            ...
            # Trac 0.12
            tracopt.perm.authz_policy.* = enabled
            # for Trac 0.11 use this
            #authz_policy.* = enabled 

\<h4 id=\"UsageNotes\"\>Usage Notes\</h4\>

Note that the order in which permission policies are specified is quite
critical, as policies will be examined in the sequence provided.

A policy will return either \<tt\>True\</tt\>, \<tt\>False\</tt\> or
\<tt\>None\</tt\> for a given permission check. \<tt\>True\</tt\> is
returned if the policy explicitly grants the permission.
\<tt\>False\</tt\> is returned if the policy explicitly denies the
permission. \<tt\>None\</tt\> is returned if the policy is unable to
either grant or deny the permission.

NOTE: Only if the return value is \<tt\>None\</tt\> will the *next*
permission policy be consulted. If none of the policies explicitly
grants the permission, the final result will be \<tt\>False\</tt\> (i.e.
permission denied).

The \<tt\>authzpolicy.conf\</tt\> file is a \<tt\>.ini\</tt\> style
configuration file:

    [wiki:PrivatePage@*]
    john = WIKI_VIEW, !WIKI_MODIFY
    jack = WIKI_VIEW
    * =

-   Each section of the config is a glob pattern used to match against a
    Trac resource descriptor. These descriptors are in the form:

        <realm>:<id>@<version>[/<realm>:<id>@<version> ...]

    Resources are ordered left to right, from parent to child. If any
    component is inapplicable, \<tt\>\*\</tt\> is substituted. If the
    version pattern is not specified explicitely, all versions
    (\<tt\>@\*\</tt\>) is added implicitly

> Example: Match the [WikiStart](WikiStart) page
>
>     [wiki:*]
>     [wiki:WikiStart*]
>     [wiki:WikiStart@*]
>     [wiki:WikiStart]

> Example: Match the attachment
> \<tt\>wiki:WikiStart\@117/attachment/FOO.JPG@\*\</tt\> on
> [WikiStart](WikiStart)
>
>     [wiki:*]
>     [wiki:WikiStart*]
>     [wiki:WikiStart@*]
>     [wiki:WikiStart@*/attachment/*]
>     [wiki:WikiStart@117/attachment/FOO.JPG]

-   Sections are checked against the current Trac resource descriptor
    **IN ORDER** of appearance in the configuration file. **ORDER IS
    CRITICAL** .

<!-- -->

-   Once a section matches, the current username is matched against the
    keys (usernames) of the section, **IN ORDER** .
    -   If a key (username) is prefixed with a \<tt\>@\</tt\>, it is
        treated as a group.
    -   If a value (permission) is prefixed with a \<tt\>!\</tt\>, the
        permission is denied rather than granted.

> The username will match any of \'anonymous\', \'authenticated\',
> \<username\> or \'\*\', using normal Trac permission rules.
>
> \<tbody\>
>
> **Note:** Other groups which are created by user (e.g. by \'adding
> subjects to groups\' on web interface page *Admin / Permissions* )
> cannot be used. See [\<span
> class=\"icon\"\>​\</span\>\#5648](http://trac.edgewall.org/intertrac/ticket%3A5648 "ticket:5648 in Trac project trac")
> for details about this missing feature

\</tbody\>

For example, if the \<tt\>authz\_file\</tt\> contains:

    [wiki:WikiStart@*]
    * = WIKI_VIEW

    [wiki:PrivatePage@*]
    john = WIKI_VIEW
    * = !WIKI_VIEW

and the default permissions are set like this:

    john           WIKI_VIEW
    jack           WIKI_VIEW
    # anonymous has no WIKI_VIEW

Then:

-   All versions of [WikiStart](WikiStart) will be viewable by everybody
    (including anonymous)
-   PrivatePage will be viewable only by john
-   other pages will be viewable only by john and jack

Groups:

    [groups]
    admins = john, jack
    devs = alice, bob

    [wiki:Dev@*]
    @admins = TRAC_ADMIN
    @devs = WIKI_VIEW
    * =

    [*]
    @admins = TRAC_ADMIN
    * =

Then:

-   everything is blocked (whitelist approach), but
-   admins get all TRAC\_ADMIN everywhere and
-   devs can view wiki pages.

Some repository examples (Browse Source specific):

    # A single repository:
    [repository:test_repo@*]
    john = BROWSER_VIEW, FILE_VIEW
    # John has BROWSER_VIEW and FILE_VIEW for the entire test_repo

    # All repositories:
    [repository:*@*]
    jack = BROWSER_VIEW, FILE_VIEW
    # John has BROWSER_VIEW and FILE_VIEW for all repositories

Very fine grain repository access:

    # John has BROWSER_VIEW and FILE_VIEW access to trunk/src/some/location/ only
    [repository:test_repo@*/source:trunk/src/some/location/*@*]
    john = BROWSER_VIEW, FILE_VIEW


    # John has BROWSER_VIEW and FILE_VIEW access to only revision 1 of all files at trunk/src/some/location only
    [repository:test_repo@*/source:trunk/src/some/location/*@1]
    john = BROWSER_VIEW, FILE_VIEW


    # John has BROWSER_VIEW and FILE_VIEW access to all revisions of 'somefile' at trunk/src/some/location only 
    [repository:test_repo@*/source:trunk/src/some/location/somefile@*]
    john = BROWSER_VIEW, FILE_VIEW


    # John has BROWSER_VIEW and FILE_VIEW access to only revision 1 of 'somefile' at trunk/src/some/location only
    [repository:test_repo@*/source:trunk/src/some/location/somefile@1]
    john = BROWSER_VIEW, FILE_VIEW

Note: In order for Timeline to work/visible for John, we must add
CHANGESET\_VIEW to the above permission list.

\<h4 id=\"MissingFeatures\"\>Missing Features\</h4\>

Although possible with the DefaultPermissionPolicy handling (see Admin
panel), fine-grained permissions still miss those grouping features (see
[\<span
class=\"icon\"\>​\</span\>\#9573](http://trac.edgewall.org/intertrac/ticket%3A9573 "ticket:9573 in Trac project trac")
, [\<span
class=\"icon\"\>​\</span\>\#5648](http://trac.edgewall.org/intertrac/ticket%3A5648 "ticket:5648 in Trac project trac")
). Patches are partially available, see forgotten authz\_policy.2.patch
part of [\<span
class=\"icon\"\>​\</span\>\#6680](http://trac.edgewall.org/intertrac/ticket%3A6680 "ticket:6680 in Trac project trac")
).

You cannot do the following:

    [groups]
    team1 = a, b, c
    team2 = d, e, f
    team3 = g, h, i
    departmentA = team1, team2

Permission groups are not supported either. You cannot do the following:

    [groups]
    permission_level_1 = WIKI_VIEW, TICKET_VIEW
    permission_level_2  = permission_level_1, WIKI_MODIFY, TICKET_MODIFY
    [*]
    @team1 = permission_level_1
    @team2 = permission_level_2
    @team3 = permission_level_2, TICKET_CREATE

\<h3 id=\"AuthzSourcePolicy\"\>AuthzSourcePolicy (mod\_authz\_svn-like
permission policy)\</h3\>

At the time of this writing, the old fine grained permissions system
from Trac 0.11 and before used for restricting access to the repository
has been converted to a permission policy component, but from the user
point of view, this makes little if no difference.

That kind of fine-grained permission control needs a definition file,
which is the one used by Subversion\'s mod\_authz\_svn. More information
about this file format and about its usage in Subversion is available in
the [\<span class=\"icon\"\>​\</span\>Path-Based
Authorization](http://svnbook.red-bean.com/en/1.5/svn.serverconfig.pathbasedauthz.html)
section in the Server Configuration chapter of the svn book.

Example:

    [/]
    * = r

    [/branches/calc/bug-142]
    harry = rw
    sally = r

    [/branches/calc/bug-142/secret]
    harry =

-   **/** = *Everyone has read access by default*
-   **/branches/calc/bug-142** = *harry has read/write access, sally
    read only*
-   **/branches/calc/bug-142/secret** = *harry has no access, sally has
    read access (inherited as a sub folder permission)*

\<h4 id=\"TracConfiguration\"\>Trac Configuration\</h4\>

To activate fine grained permissions you \<span
class=\"underline\"\>must\</span\> specify the \<tt\>authz\_file\</tt\>
option in the \<tt\>\[trac\]\</tt\> section of trac.ini. If this option
is set to null or not specified the permissions will not be used.

    [trac]
    authz_file = /path/to/svnaccessfile

If you want to support the use of the \<tt\>\[\</tt\> *modulename*
\<tt\>:/\</tt\> *some* \<tt\>/\</tt\> *path* \<tt\>\]\</tt\> syntax
within the \<tt\>authz\_file\</tt\>, add

    authz_module_name = modulename

where *modulename* refers to the same repository indicated by the
\<tt\>repository\_dir\</tt\> entry in the \<tt\>\[trac\]\</tt\> section.
As an example, if the \<tt\>repository\_dir\</tt\> entry in the
\<tt\>\[trac\]\</tt\> section is \<tt\>/srv/active/svn/blahblah\</tt\>,
that would yield the following:

    [trac]
    authz_file = /path/to/svnaccessfile
    authz_module_name = blahblah
    ...
    repository_dir = /srv/active/svn/blahblah 

where the svn access file, \<tt\>/path/to/svnaccessfile\</tt\>, contains
entries such as \<tt\>\[blahblah:/some/path\]\</tt\>.

**Note:** Usernames inside the Authz file \<span
class=\"underline\"\>must\</span\> be the same as those used inside
trac.

As of version 0.12, make sure you have *AuthzSourcePolicy* included in
the permission\_policies list in trac.ini, otherwise the authz
permissions file will be ignored.

    [trac]
    permission_policies = AuthzSourcePolicy, DefaultPermissionPolicy, LegacyAttachmentPolicy

\<h4 id=\"SubversionConfiguration\"\>Subversion Configuration\</h4\>

The same access file is typically applied to the corresponding
Subversion repository using an Apache directive like this:

    <Location /repos>
      DAV svn
      SVNParentPath /usr/local/svn

      # our access control policy
      AuthzSVNAccessFile /path/to/svnaccessfile
    </Location>

For information about how to restrict access to entire projects in a
multiple project environment see [\<span
class=\"icon\"\>​\</span\>wiki:TracMultipleProjectsSVNAccess](http://trac.edgewall.org/intertrac/wiki%3ATracMultipleProjectsSVNAccess "wiki:TracMultipleProjectsSVNAccess in Trac project trac")

\<h2 id=\"Debuggingpermissions\"\>Debugging permissions\</h2\>

In trac.ini set:

    [logging]
    log_file = trac.log
    log_level = DEBUG
    log_type = file

And watch:

    tail -n 0 -f log/trac.log | egrep '\[perm\]|\[authz_policy\]'

to understand what checks are being performed. See the sourced
documentation of the plugin for more info.

\<hr /\>

See also: [TracPermissions](TracPermissions) , [\<span
class=\"icon\"\>​\</span\>TracHacks:FineGrainedPageAuthzEditorPlugin](http://trac-hacks.org/wiki/FineGrainedPageAuthzEditorPlugin)
for a simple editor plugin.

\</body\>\</html\>
