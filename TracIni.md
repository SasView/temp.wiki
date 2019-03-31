\<html\>\<body\>\<h1 id=\"TheTracConfigurationFile\"\>The Trac
Configuration File\</h1\>

> *\[Note To Editors\] Please discuss documentation changes in the
> [\#Discussion](TracIni#Discussion) section. Even better, send us
> [documentation patches?](TracDev_SubmittingPatches) against the* code
> *(i.e. where the configuration entries are documented), either on
> Trac-dev or on new tickets.*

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

\<div class=\"wiki-toc\"\>

1.  [The Trac Configuration File](#TheTracConfigurationFile)
    1.  [Global Configuration](#GlobalConfiguration)
    2.  [Reference for settings](#Referenceforsettings)

\</div\>

Trac configuration is done by editing the **\<tt\>trac.ini\</tt\>**
config file, located in \<tt\>\<projectenv\>/conf/trac.ini\</tt\>.
Changes to the configuration are usually reflected immediately, though
changes to the \<tt\>\[components\]\</tt\> or \<tt\>\[logging\]\</tt\>
sections will require restarting the web server. You may also need to
restart the web server after creating a global configuration file when
none was previously present.

The \<tt\>trac.ini\</tt\> configuration file and its parent directory
should be writable by the web server, as Trac currently relies on the
possibility to trigger a complete environment reload to flush its
caches.

\<h2 id=\"GlobalConfiguration\"\>Global Configuration\</h2\>

In versions prior to 0.11, the global configuration was by default
located in \<tt\>\$prefix/share/trac/conf/trac.ini\</tt\> or
/etc/trac/trac.ini, depending on the distribution. If you\'re upgrading,
you may want to specify that file to inherit from. Literally, when
you\'re upgrading to 0.11, you have to add an \<tt\>\[inherit\]\</tt\>
section to your project\'s \<tt\>trac.ini\</tt\> file. Additionally, you
have to move your customized templates and common images from
\<tt\>\$prefix/share/trac/\...\</tt\> to the new location.

Global options will be merged with the environment-specific options,
where local options override global options. The options file is
specified as follows:

    [inherit]
    file = /path/to/global/trac.ini

Multiple files can be specified using a comma-separated list.

Note that you can also specify a global option file when creating a new
project, by adding the option
\<tt\>\--inherit=/path/to/global/trac.ini\</tt\> to
[trac-admin](TracAdmin#initenv) \'s \<tt\>initenv\</tt\> command. If you
do not do this but nevertheless intend to use a global option file with
your new environment, you will have to go through the newly generated
\<tt\>conf/trac.ini\</tt\> file and delete the entries that will
otherwise override those set in the global file.

There are two more entries in the
[\[inherit\]](http://trac.sasview.org/wiki/TracIni#inherit-section)
section, \<tt\>templates\_dir\</tt\> for sharing global templates and
\<tt\>plugins\_dir\</tt\>, for sharing plugins. Those entries can
themselves be specified in the shared configuration file, and in fact,
configuration files can even be chained if you specify another
\<tt\>\[inherit\] file\</tt\> there.

Note that the templates found in the \<tt\>templates/\</tt\> directory
of the [TracEnvironment](TracEnvironment) have precedence over those
found in \<tt\>\[inherit\] templates\_dir\</tt\>. In turn, the latter
have precedence over the installed templates, so be careful about what
you put there, notably if you override a default template be sure to
refresh your modifications when you upgrade to a new version of Trac
(the preferred way to perform
[TracInterfaceCustomization](TracInterfaceCustomization) being still to
write a custom plugin doing an appropriate
\<tt\>ITemplateStreamFilter\</tt\> transformation).

\<h2 id=\"Referenceforsettings\"\>Reference for settings\</h2\>

This is a brief reference of available configuration options, and their
default settings.

\<div class=\"tracini\"\>\<h3 id=\"account-manager-section\"\>
`    [account-manager]   ` \</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>account\_changes\_notify\_addresses\</tt\>

List of email addresses that get notified of user changes, ie, new user,
password change and delete user.

(no default)

\<tt\>allow\_delete\_account\</tt\>

Allow users to delete their own account.

`       true      `

\<tt\>authentication\_url\</tt\>

URL of the HTTP authentication service

(no default)

\<tt\>cookie\_refresh\_pct\</tt\>

Persistent sessions randomly get a new session cookie ID with likelihood
in percent per work hour given here (zero equals to never) to decrease
vulnerability of long-lasting sessions.

`       10      `

\<tt\>db\_htdigest\_realm\</tt\>

Realm to select relevant htdigest db entries

(no default)

\<tt\>db\_htpasswd\_hash\_type\</tt\>

Default hash type of new/updated passwords

`       crypt      `

\<tt\>environ\_auth\_overwrite\</tt\>

Whether environment variable REMOTE\_USER should get overwritten after
processing login form input. Otherwise it will only be set, if unset at
the time of authentication.

`       true      `

\<tt\>force\_passwd\_change\</tt\>

Force the user to change password when it\'s reset.

`       true      `

\<tt\>generated\_password\_length\</tt\>

Length of the randomly-generated passwords created when resetting the
password for an account.

`       8      `

\<tt\>hash\_method\</tt\>

IPasswordHashMethod used to create new/updated passwords

`       HtDigestHashMethod      `

\<tt\>htdigest\_file\</tt\>

Path relative to Trac environment or full host machine path to password
file

(no default)

\<tt\>htdigest\_realm\</tt\>

Realm to select relevant htdigest file entries

(no default)

\<tt\>htpasswd\_file\</tt\>

Path relative to Trac environment or full host machine path to password
file

(no default)

\<tt\>htpasswd\_hash\_type\</tt\>

Default hash type of new/updated passwords

`       crypt      `

\<tt\>login\_opt\_list\</tt\>

Set to True, to switch login page style showing alternative actions in a
single listing together.

`       false      `

\<tt\>password\_format\</tt\>

Legacy option, deprecated since acct\_mgr-0.1.2

(no default)

\<tt\>password\_store\</tt\>

Ordered list of password stores, queried in turn.

(no default)

\<tt\>persistent\_sessions\</tt\>

Allow the user to be remembered across sessions without needing to
re-authenticate. This is, user checks a \"Remember Me\" checkbox and,
next time he visits the site, he\'ll be remembered.

`       false      `

\<tt\>refresh\_passwd\</tt\>

Re-set passwords on successful authentication. This is most useful to
move users to a new password store or enforce new store configuration
(i.e. changed hash type), but should be disabled/unset otherwise.

`       false      `

\<tt\>register\_check\</tt\>

Ordered list of IAccountRegistrationInspector\'s to use for registration
checks.

`       BasicCheck, EmailCheck, BotTrapCheck, RegExpCheck,                  UsernamePermCheck      `

\<tt\>reset\_password\</tt\>

Set to False, if there is no email system setup.

`       true      `

\<tt\>username\_char\_blacklist\</tt\>

Always exclude some special characters from usernames. This is enforced
upon new user registration.

`       :[]      `

\<tt\>verify\_email\</tt\>

Verify the email address of Trac users.

`       true      `

\</tbody\>

\<h3 id=\"announcer-section\"\> `    [announcer]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>always\_notify\_cc\</tt\>

The always\_notify\_cc will notify users in the cc field by default when
a ticket is modified.

`       true      `

\<tt\>always\_notify\_cc\_distributor\</tt\>

Comma-separated list of distributors to send the message to by default.
ex. email, xmpp

`       email      `

\<tt\>always\_notify\_component\_owner\</tt\>

Whether or not to notify the owner of the ticket\'s component. The user
can override this setting in their preferences.

`       true      `

\<tt\>always\_notify\_component\_owner\_distributor\</tt\>

Comma-separated list of distributors to send the message to by default.
ex. email, xmpp

`       email      `

\<tt\>always\_notify\_custom\_cc\</tt\>

The always\_notify\_custom\_cc will notify the users in the custom cc
field by default when a ticket is modified.

`       true      `

\<tt\>always\_notify\_custom\_cc\_distributor\</tt\>

Comma-separated list of distributors to send the message to by default.
ex. email, xmpp

`       email      `

\<tt\>always\_notify\_owner\</tt\>

The always\_notify\_owner option mimics the option of the same name in
the notification section, except users can override it in their
preferences.

`       true      `

\<tt\>always\_notify\_owner\_distributor\</tt\>

Comma-separated list of distributors to send the message to by default.
ex. email, xmpp

`       email      `

\<tt\>always\_notify\_reporter\</tt\>

The always\_notify\_reporter will notify the ticket reporter when a
ticket is modified by default.

`       true      `

\<tt\>always\_notify\_reporter\_distributor\</tt\>

Comma-separated list of distributors to send the message to by default.
ex. email, xmpp

`       email      `

\<tt\>always\_notify\_user\_admins\</tt\>

Sent user account notification to admin users per default, so they may
opt-out individually instead of requiring everyone to opt-in.

`       true      `

\<tt\>always\_notify\_user\_admins\_distributor\</tt\>

Comma-separated list of distributors to send the message to by default.
ex. email, xmpp

`       email      `

\<tt\>ctxtnav\_names\</tt\>

Text of context navigation entries. An empty list removes them from the
context navigation bar.

`       Watch This, Unwatch This      `

\<tt\>custom\_cc\_fields\</tt\>

Field names that contain users that should be notified on ticket changes

(no default)

\<tt\>default\_email\_format\</tt\>

The default mime type of the email notifications. This can be overridden
on a per user basis through the announcer preferences panel.

`       text/plain      `

\<tt\>email\_address\_resolvers\</tt\>

`       SpecifiedEmailResolver, SessionEmailResolver, DefaultDomainEmailResolver      `

\<tt\>email\_always\_bcc\</tt\>

Email addresses specified here will always be bcc\'d on all
announcements. This setting is dangerous if accountmanager is present.

(no default)

\<tt\>email\_always\_cc\</tt\>

Email addresses specified here will always be cc\'d on all
announcements. This setting is dangerous if accountmanager is present.

(no default)

\<tt\>email\_crypto\</tt\>

Enable cryptographically operation on email msg body. Empty string, the
default for unset, disables all crypto operations. Valid values are:
sign sign msg body with given privkey encrypt encrypt msg body with
pubkeys of all recipients sign,encrypt sign, than encrypt msg body

(no default)

\<tt\>email\_default\_domain\</tt\>

Default host/domain to append to address that do not specify one

(no default)

\<tt\>email\_enabled\</tt\>

Enable email notification.

`       true      `

\<tt\>email\_from\</tt\>

Sender address to use in notification emails.

`       trac@localhost      `

\<tt\>email\_from\_name\</tt\>

Sender name to use in notification emails.

(no default)

\<tt\>email\_replyto\</tt\>

Reply-To address to use in notification emails.

`       trac@localhost      `

\<tt\>email\_sender\</tt\>

Name of the component implementing \<tt\>IEmailSender\</tt\>. This
component is used by the announcer system to send emails. Currently,
\<tt\>SmtpEmailSender\</tt\> and \<tt\>SendmailEmailSender\</tt\> are
provided.

`       SmtpEmailSender      `

\<tt\>email\_subject\_prefix\</tt\>

Text to prepend to subject line of notification emails. If the setting
is not defined, then the \[\$project\_name\] prefix. If no prefix is
desired, then specifying an empty option will disable it.

`       __default__      `

\<tt\>email\_threaded\_realms\</tt\>

These are realms with announcements that should be threaded emails. In
order for email threads to work, the announcer system needs to give the
email recreatable Message-IDs based on the resources in the realm. The
resources must have a unique and immutable id, name or str()
representation in it\'s realm

`       ticket,wiki      `

\<tt\>email\_to\</tt\>

Default To: field

`       undisclosed-recipients: ;      `

\<tt\>filter\_exception\_realms\</tt\>

The [PermissionFilter?](PermissionFilter) will filter announcements, for
which the user doesn\'t have \${REALM}\_VIEW permission. If there is
some realm that doesn\'t use a permission called \${REALM}\_VIEW, then
you should add it to this list and create a custom filter to enforce
it\'s permissions. Be careful, or permissions could be bypassed using
the [AnnouncerPlugin?](AnnouncerPlugin) .

`       acct_mgr      `

\<tt\>gpg\_binary\</tt\>

GnuPG binary name, allows for full path too. Value \'gpg\' is same
default as in python-gnupg itself. For usual installations location of
the gpg binary is auto-detected.

`       gpg      `

\<tt\>gpg\_home\</tt\>

Directory containing keyring files. In case of wrong configuration
missing keyring files without content will be created in the configured
location, provided necessary write permssion is granted for the
corresponding parent directory.

(no default)

\<tt\>gpg\_signing\_key\</tt\>

Keyid of private key (last 8 chars or more) used for signing. If unset,
a private key will be selected from keyring automagicly. The password
must be available i.e. provided by running gpg-agent or empty (bad
security). On failing to unlock the private key, msg body will get
emptied.

(no default)

\<tt\>ignore\_cc\_changes\</tt\>

When true, the system will not send out announcement events if the only
field that was changed was CC. A change to the CC field that happens at
the same as another field will still result in an event being created.

`       false      `

\<tt\>joinable\_groups\</tt\>

Joinable groups represent \'opt-in\' groups that users may freely join.
Enter a list of groups (without @) seperated by commas. The name of the
groups should be a simple alphanumeric string. By adding the group name
preceeded by @ (such as \@sec for the sec group) to the CC field of a
ticket, everyone in that group will receive an announcement when that
ticket is changed.

(no default)

\<tt\>mime\_encoding\</tt\>

Specifies the MIME encoding scheme for emails. Valid options are
\'base64\' for Base64 encoding, \'qp\' for Quoted-Printable, and
\'none\' for no encoding. Note that the no encoding means that non-ASCII
characters in text are going to cause problems with notifications.

`       base64      `

\<tt\>never\_notify\_updater\</tt\>

The never\_notify\_updater stops users from recieving announcements when
they update tickets.

`       false      `

\<tt\>never\_notify\_updater\_distributor\</tt\>

Comma-separated list of distributors to send the message to by default.
ex. email, xmpp

`       email      `

\<tt\>rcpt\_allow\_regexp\</tt\>

A whitelist pattern to match any address to before adding to recipients
list.

(no default)

\<tt\>rcpt\_local\_regexp\</tt\>

A whitelist pattern to match any address, that should be considered
local. This will be evaluated only if msg encryption is set too.
Recipients with matching email addresses will continue to receive
unencrypted email messages.

(no default)

\<tt\>subscription\_resolvers\</tt\>

Comma-separated list of subscription resolver components in the order
they will be called.

`       SubscriptionResolver      `

\<tt\>ticket\_email\_header\_fields\</tt\>

Comma-separated list of fields to appear in tickets. Use \* to include
all headers.

`       owner, reporter, milestone, priority, severity      `

\<tt\>ticket\_email\_subject\</tt\>

Format string for ticket email subject. This is a mini genshi template
that is passed the ticket event and action objects.

`       Ticket #${ticket.id}: ${ticket['summary']} {% if action %}[${action}]{% end %}      `

\<tt\>ticket\_link\_with\_comment\</tt\>

Include last change anchor in the ticket URL.

`       false      `

\<tt\>use\_public\_cc\</tt\>

Recipients can see email addresses of other CC\'ed recipients. If this
option is disabled (the default), recipients are put on BCC

`       false      `

\<tt\>use\_threaded\_delivery\</tt\>

Do message delivery in a separate thread. Enabling this will improve
responsiveness for requests that end up with an announcement being sent
over email. It requires building Python with threading support
enabled--- which is usually the case. To test, start Python and type
\'import threading\' to see if it raises an error.

`       false      `

\<tt\>watchable\_paths\</tt\>

List of URL paths to allow watching. Globs are supported.

`       wiki/*,ticket/*      `

\<tt\>wiki\_email\_diff\</tt\>

Should a wiki diff be sent with emails?

`       true      `

\<tt\>wiki\_email\_subject\</tt\>

Format string for the wiki email subject. This is a mini genshi template
and it is passed the page, event and action objects.

`       Page: ${page.name} ${action}      `

\</tbody\>

\<h3 id=\"attachment-section\"\> `    [attachment]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>max\_size\</tt\>

Maximum allowed file size (in bytes) for ticket and wiki attachments.

`       262144      `

\<tt\>max\_zip\_size\</tt\>

Maximum allowed total size (in bytes) for an attachment list to be
downloadable as a \<tt\>.zip\</tt\>. Set this to -1 to disable download
as \<tt\>.zip\</tt\>. ( *since 1.0* )

`       2097152      `

\<tt\>render\_unsafe\_content\</tt\>

Whether attachments should be rendered in the browser, or only made
downloadable. Pretty much any file may be interpreted as HTML by the
browser, which allows a malicious user to attach a file containing
cross-site scripting attacks. For public sites where anonymous users can
create attachments it is recommended to leave this option disabled
(which is the default).

`       false      `

\</tbody\>

\<h3 id=\"browser-section\"\> `    [browser]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>color\_scale\</tt\>

Enable colorization of the *age* column. This uses the same color scale
as the source code annotation: blue is older, red is newer. ( *since
0.11* )

`       true      `

\<tt\>downloadable\_paths\</tt\>

List of repository paths that can be downloaded. Leave this option empty
if you want to disable all downloads, otherwise set it to a
comma-separated list of authorized paths (those paths are glob patterns,
i.e. \"\*\" can be used as a wild card). In a multi-repository
environment, the path must be qualified with the repository name if the
path does not point to the default repository (e.g. /reponame/trunk).
Note that a simple prefix matching is performed on the paths, so aliases
won\'t get automatically resolved. ( *since 0.10* )

`       /trunk, /branches/*, /tags/*      `

\<tt\>hide\_properties\</tt\>

Comma-separated list of version control properties to hide from the
repository browser. ( *since 0.9* )

`       svk:merge      `

\<tt\>intermediate\_color\</tt\>

(r,g,b) color triple to use for the color corresponding to the
intermediate color, if two linear interpolations are used for the color
scale (see \<tt\>intermediate\_point\</tt\>). If not set, the
intermediate color between \<tt\>oldest\_color\</tt\> and
\<tt\>newest\_color\</tt\> will be used. ( *since 0.11* )

(no default)

\<tt\>intermediate\_point\</tt\>

If set to a value between 0 and 1 (exclusive), this will be the point
chosen to set the \<tt\>intermediate\_color\</tt\> for interpolating the
color value. ( *since 0.11* )

(no default)

\<tt\>newest\_color\</tt\>

(r,g,b) color triple to use for the color corresponding to the newest
color, for the color scale used in *blame* or the browser *age* column
if \<tt\>color\_scale\</tt\> is enabled. ( *since 0.11* )

`       (255, 136, 136)      `

\<tt\>oldest\_color\</tt\>

(r,g,b) color triple to use for the color corresponding to the oldest
color, for the color scale used in *blame* or the browser *age* column
if \<tt\>color\_scale\</tt\> is enabled. ( *since 0.11* )

`       (136, 136, 255)      `

\<tt\>oneliner\_properties\</tt\>

Comma-separated list of version control properties to render as oneliner
wiki content in the repository browser. ( *since 0.11* )

`       trac:summary      `

\<tt\>render\_unsafe\_content\</tt\>

Whether raw files should be rendered in the browser, or only made
downloadable. Pretty much any file may be interpreted as HTML by the
browser, which allows a malicious user to create a file containing
cross-site scripting attacks. For open repositories where anyone can
check-in a file, it is recommended to leave this option disabled (which
is the default).

`       false      `

\<tt\>wiki\_properties\</tt\>

Comma-separated list of version control properties to render as wiki
content in the repository browser. ( *since 0.11* )

`       trac:description      `

\</tbody\>

\<h3 id=\"changeset-section\"\> `    [changeset]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>max\_diff\_bytes\</tt\>

Maximum total size in bytes of the modified files (their old size plus
their new size) for which the changeset view will attempt to show the
diffs inlined ( *since 0.10* ).

`       10000000      `

\<tt\>max\_diff\_files\</tt\>

Maximum number of modified files for which the changeset view will
attempt to show the diffs inlined ( *since 0.10* ).

`       0      `

\<tt\>wiki\_format\_messages\</tt\>

Whether wiki formatting should be applied to changeset messages. If this
option is disabled, changeset messages will be rendered as pre-formatted
text.

`       true      `

\</tbody\>

\<h3 id=\"components-section\"\> `    [components]   ` \</h3\>

This section is used to enable or disable components provided by
plugins, as well as by Trac itself. The component to enable/disable is
specified via the name of the option. Whether its enabled is determined
by the option value; setting the value to \<tt\>enabled\</tt\> or
\<tt\>on\</tt\> will enable the component, any other value (typically
\<tt\>disabled\</tt\> or \<tt\>off\</tt\>) will disable the component.

The option name is either the fully qualified name of the components or
the module/package prefix of the component. The former enables/disables
a specific component, while the latter enables/disables any component in
the specified package/module.

Consider the following configuration snippet:

    [components]
    trac.ticket.report.ReportModule = disabled
    webadmin.* = enabled

The first option tells Trac to disable the [report module](TracReports)
. The second option instructs Trac to enable all components in the
\<tt\>webadmin\</tt\> package. Note that the trailing wildcard is
required for module/package matching.

To view the list of active components, go to the *Plugins* page on
*About Trac* (requires \<tt\>CONFIG\_VIEW\</tt\>
[permissions](TracPermissions) ).

See also: [TracPlugins](TracPlugins)

\<tbody\>\</tbody\>

\<h3 id=\"fullblog-section\"\> `    [fullblog]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>default\_postname\</tt\>

Option for a default naming scheme for new posts. The string can include
substitution markers for time (UTC) and user: %Y=year, %m=month, %d=day,
%H=hour, %M=minute, %S=second, \$USER. Example template string:
\<tt\>%Y/%m/%d/my\_topic\</tt\>

(no default)

\</tbody\>

\<h3 id=\"fullblog-announcement-section\"\>
`    [fullblog-announcement]   ` \</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>always\_notify\_author\</tt\>

Notify the blog author of any changes to her blogs, including changes to
comments.

`       true      `

\<tt\>blog\_email\_subject\</tt\>

Format string for the blog email subject. This is a mini genshi template
and it is passed the blog\_post and action objects.

`       Blog: ${blog.name} ${action}      `

\</tbody\>

\<h3 id=\"git-section\"\> `    [git]   ` \</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>cached\_repository\</tt\>

Wrap \<tt\>GitRepository\</tt\> in \<tt\>CachedRepository\</tt\>.

`       false      `

\<tt\>git\_bin\</tt\>

Path to the git executable.

`       git      `

\<tt\>git\_fs\_encoding\</tt\>

Define charset encoding of paths within git repositories.

`       utf-8      `

\<tt\>persistent\_cache\</tt\>

Enable persistent caching of commit tree.

`       false      `

\<tt\>projects\_base\</tt\>

Path to the base of your git projects

(no default)

\<tt\>projects\_list\</tt\>

Path to a gitweb-formatted projects.list

(no default)

\<tt\>projects\_url\</tt\>

Template for project URLs. %s will be replaced with the repo name

(no default)

\<tt\>shortrev\_len\</tt\>

The length at which a sha1 should be abbreviated to (must be ≥ 4 and ⇐
40).

`       7      `

\<tt\>trac\_user\_rlookup\</tt\>

Enable reverse mapping of git email addresses to trac user ids (costly
if you have many users).

`       false      `

\<tt\>use\_committer\_id\</tt\>

Use git-committer id instead of git-author id for the changeset *Author*
field.

`       true      `

\<tt\>use\_committer\_time\</tt\>

Use git-committer timestamp instead of git-author timestamp for the
changeset *Timestamp* field.

`       true      `

\<tt\>wikishortrev\_len\</tt\>

The minimum length of an hex-string for which auto-detection as sha1 is
performed (must be ≥ 4 and ⇐ 40).

`       40      `

\</tbody\>

\<h3 id=\"github-section\"\> `    [github]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>branches\</tt\>

Notify only commits on these branches to Trac

(no default)

\</tbody\>

\<h3 id=\"header\_logo-section\"\> `    [header_logo]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>alt\</tt\>

Alternative text for the header logo.

`       (please configure the [header_logo] section in trac.ini)      `

\<tt\>height\</tt\>

Height of the header logo image in pixels.

`       -1      `

\<tt\>link\</tt\>

URL to link to, from the header logo.

(no default)

\<tt\>src\</tt\>

URL of the image to use as header logo. It can be absolute, server
relative or relative. If relative, it is relative to one of the
\<tt\>/chrome\</tt\> locations: \<tt\>site/your-logo.png\</tt\> if
\<tt\>your-logo.png\</tt\> is located in the \<tt\>htdocs\</tt\> folder
within your [TracEnvironment](TracEnvironment) ;
\<tt\>common/your-logo.png\</tt\> if \<tt\>your-logo.png\</tt\> is
located in the folder mapped to the
[htdocs\_location](http://trac.sasview.org/wiki/TracIni#trac-section)
URL. Only specifying \<tt\>your-logo.png\</tt\> is equivalent to the
latter.

`       site/your_project_logo.png      `

\<tt\>width\</tt\>

Width of the header logo image in pixels.

`       -1      `

\</tbody\>

\<h3 id=\"inherit-section\"\> `    [inherit]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>htdocs\_dir\</tt\>

Path to the *shared htdocs directory* . Static resources in that
directory are mapped to /chrome/shared under the environment URL, in
addition to common and site locations. This can be useful in site.html
for common interface customization of multiple Trac environments. (
*since 1.0* )

(no default)

\<tt\>plugins\_dir\</tt\>

Path to the *shared plugins directory* . Plugins in that directory are
loaded in addition to those in the directory of the environment
\<tt\>plugins\</tt\>, with this one taking precedence. ( *since 0.11* )

(no default)

\<tt\>templates\_dir\</tt\>

Path to the *shared templates directory* . Templates in that directory
are loaded in addition to those in the environments
\<tt\>templates\</tt\> directory, but the latter take precedence. (
*since 0.11* )

(no default)

\</tbody\>

\<h3 id=\"intertrac-section\"\> `    [intertrac]   ` \</h3\>

This section configures [InterTrac](InterTrac) prefixes. Options in this
section whose name contain a \".\" define aspects of the
[InterTrac](InterTrac) prefix corresponding to the option name up to the
\".\". Options whose name don\'t contain a \".\" define an alias.

The \<tt\>.url\</tt\> is mandatory and is used for locating the other
Trac. This can be a relative URL in case that Trac environment is
located on the same server.

The \<tt\>.title\</tt\> information is used for providing a useful
tooltip when moving the cursor over an [InterTrac](InterTrac) link.

The \<tt\>.compat\</tt\> option can be used to activate or disable a
*compatibility* mode:

-   If the targeted Trac is running a version below [\<span
    class=\"icon\"\>​\</span\>0.10](http://trac.edgewall.org/intertrac/milestone%3A0.10 "milestone:0.10 in Trac project trac")
    ( [\<span
    class=\"icon\"\>​\</span\>r3526](http://trac.edgewall.org/intertrac/r3526 "r3526 in Trac project trac")
    to be precise), then it doesn\'t know how to dispatch an
    [InterTrac](InterTrac) link, and it\'s up to the local Trac to
    prepare the correct link. Not all links will work that way, but the
    most common do. This is called the compatibility mode, and is
    \<tt\>true\</tt\> by default.
-   If you know that the remote Trac knows how to dispatch
    [InterTrac](InterTrac) links, you can explicitly disable this
    compatibility mode and then *any* [TracLinks](TracLinks) can become
    [InterTrac](InterTrac) links.

Example configuration:

    [intertrac]
    # -- Example of setting up an alias:
    t = trac

    # -- Link to an external Trac:
    trac.title = Edgewall's Trac for Trac
    trac.url = http://trac.edgewall.org

\<tbody\>\</tbody\>

\<h3 id=\"interwiki-section\"\> `    [interwiki]   ` \</h3\>

Every option in the \<tt\>\[interwiki\]\</tt\> section defines one
[InterWiki](InterWiki) prefix. The option name defines the prefix. The
option value defines the URL, optionally followed by a description
separated from the URL by whitespace. Parametric URLs are supported as
well.

**Example:**

    [interwiki]
    MeatBall = http://www.usemod.com/cgi-bin/mb.pl?
    PEP = http://www.python.org/peps/pep-$1.html Python Enhancement Proposal $1
    tsvn = tsvn: Interact with TortoiseSvn

\<tbody\>\</tbody\>

\<h3 id=\"logging-section\"\> `    [logging]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>log\_file\</tt\>

If \<tt\>log\_type\</tt\> is \<tt\>file\</tt\>, this should be a path to
the log-file. Relative paths are resolved relative to the
\<tt\>log\</tt\> directory of the environment.

`       trac.log      `

\<tt\>log\_format\</tt\>

Custom logging format. If nothing is set, the following will be used:
Trac\[\$(module)s\] \$(levelname)s: \$(message)s In addition to regular
key names supported by the Python logger library (see [\<span
class=\"icon\"\>​\</span\>http://docs.python.org/library/logging.html](http://docs.python.org/library/logging.html)
), one could use: - \$(path)s the path for the current environment -
\$(basename)s the last path component of the current environment -
\$(project)s the project name Note the usage of \<tt\>\$(\...)s\</tt\>
instead of \<tt\>%(\...)s\</tt\> as the latter form would be interpreted
by the [ConfigParser?](ConfigParser) itself. Example:
\<tt\>(\$(thread)d) Trac\[\$(basename)s:\$(module)s\] \$(levelname)s:
\$(message)s\</tt\> *(since 0.10.5)*

(no default)

\<tt\>log\_level\</tt\>

Level of verbosity in log. Should be one of (\<tt\>CRITICAL\</tt\>,
\<tt\>ERROR\</tt\>, \<tt\>WARN\</tt\>, \<tt\>INFO\</tt\>,
\<tt\>DEBUG\</tt\>).

`       DEBUG      `

\<tt\>log\_type\</tt\>

Logging facility to use. Should be one of (\<tt\>none\</tt\>,
\<tt\>file\</tt\>, \<tt\>stderr\</tt\>, \<tt\>syslog\</tt\>,
\<tt\>winlog\</tt\>).

`       none      `

\</tbody\>

\<h3 id=\"milestone-section\"\> `    [milestone]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>stats\_provider\</tt\>

Name of the component implementing
\<tt\>ITicketGroupStatsProvider\</tt\>, which is used to collect
statistics on groups of tickets for display in the milestone views.

`       DefaultTicketGroupStatsProvider      `

\</tbody\>

\<h3 id=\"milestone-groups-section\"\> `    [milestone-groups]   `
\</h3\>

As the workflow for tickets is now configurable, there can be many
ticket states, and simply displaying closed tickets vs. all the others
is maybe not appropriate in all cases. This section enables one to
easily create *groups* of states that will be shown in different colors
in the milestone progress bar.

Note that the groups can only be based on the ticket *status* , nothing
else. In particular, it\'s not possible to distinguish between different
closed tickets based on the *resolution* .

Example configuration with three groups, *closed* , *new* and *active*
(the default only has closed and active):

    # the 'closed' group correspond to the 'closed' tickets
    closed = closed

    # .order: sequence number in the progress bar
    closed.order = 0

    # .query_args: optional parameters for the corresponding
    #              query.  In this example, the changes from the
    #              default are two additional columns ('created' and
    #              'modified'), and sorting is done on 'created'.
    closed.query_args = group=resolution,order=time,col=id,col=summary,col=owner,col=type,col=priority,col=component,col=severity,col=time,col=changetime

    # .overall_completion: indicates groups that count for overall
    #                      completion percentage
    closed.overall_completion = true

    new = new
    new.order = 1
    new.css_class = new
    new.label = new

    # Note: one catch-all group for other statuses is allowed
    active = *
    active.order = 2

    # .css_class: CSS class for this interval
    active.css_class = open

    # .label: displayed label for this group
    active.label = in progress

The definition consists in a comma-separated list of accepted status.
Also, \'\*\' means any status and could be used to associate all
remaining states to one catch-all group.

The CSS class can be one of: new (yellow), open (no color) or closed
(green). Other styles can easily be added using custom CSS rule:
\<tt\>table.progress td.\<class\> { background: \<color\> }\</tt\> to a
[site/style.css](TracInterfaceCustomization#SiteAppearance) file for
example.

( *since 0.11* )

\<tbody\>\</tbody\>

\<h3 id=\"mimeviewer-section\"\> `    [mimeviewer]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>max\_preview\_size\</tt\>

Maximum file size for HTML preview. ( *since 0.9* )

`       262144      `

\<tt\>mime\_map\</tt\>

List of additional MIME types and keyword mappings. Mappings are
comma-separated, and for each MIME type, there\'s a colon (\":\")
separated list of associated keywords or file extensions. ( *since 0.10*
)

`       text/x-dylan:dylan, text/x-idl:ice, text/x-ada:ads:adb      `

\<tt\>mime\_map\_patterns\</tt\>

List of additional MIME types associated to filename patterns. Mappings
are comma-separated, and each mapping consists of a MIME type and a
Python regexp used for matching filenames, separated by a colon (\":\").
( *since 1.0* )

`       text/plain:README|INSTALL|COPYING.*      `

\<tt\>pygments\_default\_style\</tt\>

The default style to use for Pygments syntax highlighting.

`       trac      `

\<tt\>pygments\_modes\</tt\>

List of additional MIME types known by Pygments. For each, a tuple
\<tt\>mimetype:mode:quality\</tt\> has to be specified, where
\<tt\>mimetype\</tt\> is the MIME type, \<tt\>mode\</tt\> is the
corresponding Pygments mode to be used for the conversion and
\<tt\>quality\</tt\> is the quality ratio associated to this conversion.
That can also be used to override the default quality ratio used by the
Pygments render.

(no default)

\<tt\>tab\_width\</tt\>

Displayed tab width in file preview. ( *since 0.9* )

`       8      `

\<tt\>treat\_as\_binary\</tt\>

Comma-separated list of MIME types that should be treated as binary
data. ( *since 0.11.5* )

`       application/octet-stream, application/pdf, application/postscript, application/msword,application/rtf,      `

\</tbody\>

\<h3 id=\"notification-section\"\> `    [notification]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>always\_notify\_owner\</tt\>

Always send notifications to the ticket owner ( *since 0.9* ).

`       false      `

\<tt\>always\_notify\_reporter\</tt\>

Always send notifications to any address in the *reporter* field.

`       false      `

\<tt\>always\_notify\_updater\</tt\>

Always send notifications to the person who causes the ticket property
change and to any previous updater of that ticket.

`       true      `

\<tt\>ambiguous\_char\_width\</tt\>

Which width of ambiguous characters (e.g. \'single\' or \'double\')
should be used in the table of notification mail. If \'single\', the
same width as characters in US-ASCII. This is expected by most users. If
\'double\', twice the width of US-ASCII characters. This is expected by
CJK users. *(since 0.12.2)*

`       single      `

\<tt\>batch\_subject\_template\</tt\>

Like ticket\_subject\_template but for batch modifications. By default,
the template is \<tt\>\$prefix Batch modify: \$tickets\_descr\</tt\>.
*(since 1.0)*

`       $prefix Batch modify: $tickets_descr      `

\<tt\>ticket\_subject\_template\</tt\>

A Genshi text template snippet used to get the notification subject. By
default, the subject template is \<tt\>\$prefix \#\$ticket.id:
\$summary\</tt\>. \<tt\>\$prefix\</tt\> being the value of the
\<tt\>smtp\_subject\_prefix\</tt\> option. *(since 0.11)*

`       $prefix #$ticket.id: $summary      `

\</tbody\>

\<h3 id=\"project-section\"\> `    [project]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>admin\</tt\>

E-Mail address of the project\'s administrator.

(no default)

\<tt\>admin\_trac\_url\</tt\>

Base URL of a Trac instance where errors in this Trac should be
reported. This can be an absolute or relative URL, or \'.\' to reference
this Trac instance. An empty value will disable the reporting buttons. (
*since 0.11.3* )

`       .      `

\<tt\>descr\</tt\>

Short description of the project.

`       My example project      `

\<tt\>footer\</tt\>

Page footer text (right-aligned).

`       Visit the Trac open source project at<br /><a href="http://trac.edgewall.org/">http://trac.edgewall.org/</a>      `

\<tt\>icon\</tt\>

URL of the icon of the project.

`       common/trac.ico      `

\<tt\>name\</tt\>

Name of the project.

`       My Project      `

\<tt\>url\</tt\>

URL of the main project web site, usually the website in which the
\<tt\>base\_url\</tt\> resides. This is used in notification e-mails.

(no default)

\</tbody\>

\<h3 id=\"query-section\"\> `    [query]   ` \</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>default\_anonymous\_query\</tt\>

The default query for anonymous users. The query is either in [query
language](TracQuery#QueryLanguage) syntax, or a URL query string
starting with \<tt\>?\</tt\> as used in \<tt\>query:\</tt\> [Trac
links](TracQuery#UsingTracLinks) . ( *since 0.11.2* )

`       status!=closed&cc~=$USER      `

\<tt\>default\_query\</tt\>

The default query for authenticated users. The query is either in [query
language](TracQuery#QueryLanguage) syntax, or a URL query string
starting with \<tt\>?\</tt\> as used in \<tt\>query:\</tt\> [Trac
links](TracQuery#UsingTracLinks) . ( *since 0.11.2* )

`       status!=closed&owner=$USER      `

\<tt\>items\_per\_page\</tt\>

Number of tickets displayed per page in ticket queries, by default (
*since 0.11* )

`       100      `

\<tt\>ticketlink\_query\</tt\>

The base query to be used when linkifying values of ticket fields. The
query is a URL query string starting with \<tt\>?\</tt\> as used in
\<tt\>query:\</tt\> [Trac links](TracQuery#UsingTracLinks) . ( *since
0.12* )

`       ?status=!closed      `

\</tbody\>

\<h3 id=\"report-section\"\> `    [report]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>items\_per\_page\</tt\>

Number of tickets displayed per page in ticket reports, by default (
*since 0.11* )

`       100      `

\<tt\>items\_per\_page\_rss\</tt\>

Number of tickets displayed in the rss feeds for reports ( *since 0.11*
)

`       0      `

\</tbody\>

\<h3 id=\"repositories-section\"\> `    [repositories]   ` \</h3\>

One of the alternatives for registering new repositories is to populate
the \<tt\>\[repositories\]\</tt\> section of the \<tt\>trac.ini\</tt\>.

This is especially suited for setting up convenience aliases,
short-lived repositories, or during the initial phases of an
installation.

See
[TracRepositoryAdmin](http://trac.sasview.org/wiki/TracRepositoryAdmin#Intrac.ini)
for details about the format adopted for this section and the rest of
that page for the other alternatives.

( *since 0.12* )

\<tbody\>\</tbody\>

\<h3 id=\"revisionlog-section\"\> `    [revisionlog]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>default\_log\_limit\</tt\>

Default value for the limit argument in the
[TracRevisionLog](TracRevisionLog) . ( *since 0.11* )

`       100      `

\<tt\>graph\_colors\</tt\>

Comma-separated list of colors to use for the
[TracRevisionLog](TracRevisionLog) graph display. ( *since 1.0* )

`       #cc0, #0c0, #0cc, #00c, #c0c, #c00      `

\</tbody\>

\<h3 id=\"roadmap-section\"\> `    [roadmap]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>stats\_provider\</tt\>

Name of the component implementing
\<tt\>ITicketGroupStatsProvider\</tt\>, which is used to collect
statistics on groups of tickets for display in the roadmap views.

`       DefaultTicketGroupStatsProvider      `

\</tbody\>

\<h3 id=\"search-section\"\> `    [search]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>default\_disabled\_filters\</tt\>

Specifies which search filters should be disabled by default on the
search page. This will also restrict the filters for the quick search
function. The filter names defined by default components are:
\<tt\>wiki\</tt\>, \<tt\>ticket\</tt\>, \<tt\>milestone\</tt\> and
\<tt\>changeset\</tt\>. For plugins, look for their implementation of
the ISearchSource interface, in the \<tt\>get\_search\_filters()\</tt\>
method, the first member of returned tuple. Once disabled, search
filters can still be manually enabled by the user on the search page.
(since 0.12)

(no default)

\<tt\>min\_query\_length\</tt\>

Minimum length of query string allowed when performing a search.

`       3      `

\</tbody\>

\<h3 id=\"sendmail-section\"\> `    [sendmail]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>sendmail\_path\</tt\>

Path to the sendmail executable. The sendmail program must accept the
\<tt\>-i\</tt\> and \<tt\>-f\</tt\> options.

`       sendmail      `

\</tbody\>

\<h3 id=\"slack-section\"\> `    [slack]   ` \</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>channel\</tt\>

Channel name on Slack

`       #Trac      `

\<tt\>fields\</tt\>

Fields to include in Slack notification

`       type,component,resolution      `

\<tt\>username\</tt\>

Username of the bot on Slack notify

`       Trac-Bot      `

\<tt\>webhook\</tt\>

Incoming webhook for Slack

`       https://hooks.slack.com/services/      `

\<tt\>wiki-channel\</tt\>

Channel name on Slack

`       #TracWiki      `

\<tt\>wiki-username\</tt\>

Username of the bot on Slack notify

`       Trac-Bot      `

\<tt\>wiki-webhook\</tt\>

Incoming webhook for Slack

`       https://hooks.slack.com/services/      `

\<tt\>wikiadd\</tt\>

Turn add notification on or off (defaults on)

`       1      `

\<tt\>wikichange\</tt\>

Turn change notification on or off (defaults off)

`       0      `

\<tt\>wikidel\</tt\>

Turn delete notification on or off (defaults on)

`       1      `

\<tt\>wikipages\</tt\>

Regex of wiki pages to notify on change of

`       .*      `

\</tbody\>

\<h3 id=\"smtp-section\"\> `    [smtp]   ` \</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>debuglevel\</tt\>

Set to 1 for useful smtp debugging on stdout.

`       0      `

\<tt\>password\</tt\>

Password for SMTP server.

(no default)

\<tt\>port\</tt\>

SMTP server port to use for email notification.

`       25      `

\<tt\>server\</tt\>

SMTP server hostname to use for email notifications.

`       localhost      `

\<tt\>timeout\</tt\>

SMTP server connection timeout. (requires python-2.6)

`       10      `

\<tt\>use\_ssl\</tt\>

Use ssl for smtp connection.

`       false      `

\<tt\>use\_tls\</tt\>

Use SSL/TLS to send notifications over SMTP.

`       false      `

\<tt\>user\</tt\>

Username for SMTP server.

(no default)

\</tbody\>

\<h3 id=\"sqlite-section\"\> `    [sqlite]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>extensions\</tt\>

Paths to sqlite extensions, relative to Trac environment\'s directory or
absolute. ( *since 0.12* )

(no default)

\</tbody\>

\<h3 id=\"svn-section\"\> `    [svn]   ` \</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>branches\</tt\>

Comma separated list of paths categorized as branches. If a path ends
with \'\*\', then all the directory entries found below that path will
be included. Example: \<tt\>/trunk, /branches/\*, /projectAlpha/trunk,
/sandbox/\*\</tt\>

`       trunk, branches/*      `

\<tt\>tags\</tt\>

Comma separated list of paths categorized as tags. If a path ends with
\'\*\', then all the directory entries found below that path will be
included. Example: \<tt\>/tags/\*, /projectAlpha/tags/A-1.0,
/projectAlpha/tags/A-v1.1\</tt\>

`       tags/*      `

\</tbody\>

\<h3 id=\"svn:externals-section\"\> `    [svn:externals]   ` \</h3\>

The [TracBrowser](TracBrowser) for Subversion can interpret the
\<tt\>svn:externals\</tt\> property of folders. By default, it only
turns the URLs into links as Trac can\'t browse remote repositories.

However, if you have another Trac instance (or an other repository
browser like [\<span
class=\"icon\"\>​\</span\>ViewVC](http://www.viewvc.org/) ) configured
to browse the target repository, then you can instruct Trac which other
repository browser to use for which external URL. This mapping is done
in the \<tt\>\[svn:externals\]\</tt\> section of the [TracIni](TracIni)
.

Example:

    [svn:externals]
    1 = svn://server/repos1                       http://trac/proj1/browser/$path?rev=$rev
    2 = svn://server/repos2                       http://trac/proj2/browser/$path?rev=$rev
    3 = http://theirserver.org/svn/eng-soft       http://ourserver/viewvc/svn/$path/?pathrev=25914
    4 = svn://anotherserver.com/tools_repository  http://ourserver/tracs/tools/browser/$path?rev=$rev

With the above, the
\<tt\>svn://anotherserver.com/tools\_repository/tags/1.1/tools\</tt\>
external will be mapped to
\<tt\>http://ourserver/tracs/tools/browser/tags/1.1/tools?rev=\</tt\>
(and \<tt\>rev\</tt\> will be set to the appropriate revision number if
the external additionally specifies a revision, see the [\<span
class=\"icon\"\>​\</span\>SVN Book on
externals](http://svnbook.red-bean.com/en/1.4/svn.advanced.externals.html)
for more details).

Note that the number used as a key in the above section is purely used
as a place holder, as the URLs themselves can\'t be used as a key due to
various limitations in the configuration file parser.

Finally, the relative URLs introduced in [\<span
class=\"icon\"\>​\</span\>Subversion
1.5](http://subversion.apache.org/docs/release-notes/1.5.html#externals)
are not yet supported.

( *since 0.11* )

\<tbody\>\</tbody\>

\<h3 id=\"tags-section\"\> `    [tags]   ` \</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>cloud\_caseless\_sort\</tt\>

Whether the tag cloud should be sorted case-sensitive.

`       false      `

\<tt\>cloud\_mincount\</tt\>

Integer threshold to hide tags with smaller count.

`       1      `

\<tt\>default\_format\</tt\>

Set the default format for the handler of the \<tt\>/tags\</tt\> domain.
|| \<tt\>oldlist\</tt\> (default value) || The original format with a
bulleted-list of \"linked-id description (tags)\" || ||
\<tt\>compact\</tt\> || bulleted-list of \"linked-description\" || ||
\<tt\>table\</tt\> || table... (see corresponding column option) ||

`       oldlist      `

\<tt\>default\_table\_cols\</tt\>

Select columns and order for table format using a \"|\"-separated list
of column names. Supported columns: realm, id, description, tags

`       id|description|tags      `

\<tt\>exclude\_realms\</tt\>

Comma-separated list of realms to exclude from tags queries by default,
unless specifically included using \"realm:realm-name\" in a query.

(no default)

\<tt\>ignore\_closed\_tickets\</tt\>

Do not collect tags from closed tickets.

`       true      `

\<tt\>listtagged\_default\_format\</tt\>

Set the default format for the handler of the \<tt\>/tags\</tt\> domain.
|| \<tt\>oldlist\</tt\> (default value) || The original format with a
bulleted-list of \"linked-id description (tags)\" || ||
\<tt\>compact\</tt\> || bulleted-list of \"linked-description\" || ||
\<tt\>table\</tt\> || table... (see corresponding column option) ||

`       oldlist      `

\<tt\>listtagged\_default\_table\_cols\</tt\>

Select columns and order for table format using a \"|\"-separated list
of column names. Supported columns: realm, id, description, tags

`       id|description|tags      `

\<tt\>listtagged\_exclude\_realms\</tt\>

Comma-separated list of realms to exclude from tags queries by default,
unless specifically included using \"realm:realm-name\" in a query.

(no default)

\<tt\>listtagged\_items\_per\_page\</tt\>

Number of tagged resources displayed per page in tag queries, by default

`       100      `

\<tt\>query\_exclude\_wiki\_templates\</tt\>

Whether tagged wiki page templates should be queried.

`       true      `

\<tt\>revisable\_realms\</tt\>

Comma-separated list of realms requiring tag change history.

`       wiki      `

\<tt\>ticket\_fields\</tt\>

List of ticket fields to expose as tags.

`       keywords      `

\<tt\>wiki\_page\_link\</tt\>

Link a tag to the wiki page with same name, if it exists.

`       true      `

\</tbody\>

\<h3 id=\"theme-section\"\> `    [theme]   ` \</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>enable\_css\</tt\>

Enable or disable custom CSS from theme.

`       false      `

\<tt\>theme\</tt\>

The theme to use to style this Trac.

`       default      `

\</tbody\>

\<h3 id=\"ticket-section\"\> `    [ticket]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>commit\_ticket\_update\_check\_perms\</tt\>

Check that the committer has permission to perform the requested
operations on the referenced tickets. This requires that the user names
be the same for Trac and repository operations.

`       true      `

\<tt\>commit\_ticket\_update\_commands.close\</tt\>

Commands that close tickets, as a space-separated list.

`       close closed closes fix fixed fixes      `

\<tt\>commit\_ticket\_update\_commands.refs\</tt\>

Commands that add a reference, as a space-separated list. If set to the
special value \<ALL\>, all tickets referenced by the message will get a
reference to the changeset.

`       addresses re references refs see      `

\<tt\>commit\_ticket\_update\_envelope\</tt\>

Require commands to be enclosed in an envelope. Must be empty or contain
two characters. For example, if set to \"\[\]\", then commands must be
in the form of \[closes
[\#4](http://trac.sasview.org/ticket/4 "defect: Clean up warnings in C/C++ code (closed: wontfix)")
\].

(no default)

\<tt\>commit\_ticket\_update\_notify\</tt\>

Send ticket change notification when updating a ticket.

`       true      `

\<tt\>default\_cc\</tt\>

Default cc: list for newly created tickets.

(no default)

\<tt\>default\_component\</tt\>

Default component for newly created tickets.

(no default)

\<tt\>default\_description\</tt\>

Default description for newly created tickets.

(no default)

\<tt\>default\_keywords\</tt\>

Default keywords for newly created tickets.

(no default)

\<tt\>default\_milestone\</tt\>

Default milestone for newly created tickets.

(no default)

\<tt\>default\_owner\</tt\>

Default owner for newly created tickets.

`       < default >      `

\<tt\>default\_priority\</tt\>

Default priority for newly created tickets.

`       major      `

\<tt\>default\_resolution\</tt\>

Default resolution for resolving (closing) tickets ( *since 0.11* ).

`       fixed      `

\<tt\>default\_severity\</tt\>

Default severity for newly created tickets.

(no default)

\<tt\>default\_summary\</tt\>

Default summary (title) for newly created tickets.

(no default)

\<tt\>default\_type\</tt\>

Default type for newly created tickets ( *since 0.9* ).

`       defect      `

\<tt\>default\_version\</tt\>

Default version for newly created tickets.

(no default)

\<tt\>max\_comment\_size\</tt\>

Don\'t accept tickets with a too big comment. ( *since 0.11.2* )

`       262144      `

\<tt\>max\_description\_size\</tt\>

Don\'t accept tickets with a too big description. ( *since 0.11* ).

`       262144      `

\<tt\>preserve\_newlines\</tt\>

Whether Wiki formatter should respect the new lines present in the Wiki
text. If set to \'default\', this is equivalent to \'yes\' for new
environments but keeps the old behavior for upgraded environments (i.e.
\'no\'). ( *since 0.11* ).

`       default      `

\<tt\>restrict\_owner\</tt\>

Make the owner field of tickets use a drop-down menu. Be sure to
understand the performance implications before activating this option.
See [Assign-to as Drop-Down
List](http://trac.sasview.org/wiki/TracTickets#Assign-toasDrop-DownList)
. Please note that e-mail addresses are **not** obfuscated in the
resulting drop-down menu, so this option should not be used if e-mail
addresses must remain protected. ( *since 0.9* )

`       false      `

\<tt\>workflow\</tt\>

Ordered list of workflow controllers to use for ticket actions ( *since
0.11* ).

`       ConfigurableTicketWorkflow      `

\</tbody\>

\<h3 id=\"ticket-custom-section\"\> `    [ticket-custom]   ` \</h3\>

In this section, you can define additional fields for tickets. See
[TracTicketsCustomFields](TracTicketsCustomFields) for more details.

\<tbody\>\</tbody\>

\<h3 id=\"ticket-workflow-section\"\> `    [ticket-workflow]   ` \</h3\>

The workflow for tickets is controlled by plugins. By default, there\'s
only a \<tt\>ConfigurableTicketWorkflow\</tt\> component in charge. That
component allows the workflow to be configured via this section in the
\<tt\>trac.ini\</tt\> file. See [TracWorkflow](TracWorkflow) for more
details.

( *since 0.11* )

\<tbody\>\</tbody\>

\<h3 id=\"timeline-section\"\> `    [timeline]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>abbreviated\_messages\</tt\>

Whether wiki-formatted event messages should be truncated or not. This
only affects the default rendering, and can be overriden by specific
event providers, see their own documentation. ( *Since 0.11* )

`       true      `

\<tt\>changeset\_collapse\_events\</tt\>

Whether consecutive changesets from the same author having exactly the
same message should be presented as one event. That event will link to
the range of changesets in the log view. ( *since 0.11* )

`       false      `

\<tt\>changeset\_long\_messages\</tt\>

Whether wiki-formatted changeset messages should be multiline or not. If
this option is not specified or is false and
\<tt\>wiki\_format\_messages\</tt\> is set to true, changeset messages
will be single line only, losing some formatting (bullet points, etc).

`       false      `

\<tt\>changeset\_show\_files\</tt\>

Number of files to show (\<tt\>-1\</tt\> for unlimited, \<tt\>0\</tt\>
to disable). This can also be \<tt\>location\</tt\>, for showing the
common prefix for the changed files. (since 0.11).

`       0      `

\<tt\>default\_daysback\</tt\>

Default number of days displayed in the Timeline, in days. ( *since
0.9.* )

`       30      `

\<tt\>max\_daysback\</tt\>

Maximum number of days (-1 for unlimited) displayable in the Timeline. (
*since 0.11* )

`       90      `

\<tt\>newticket\_formatter\</tt\>

Which formatter flavor (e.g. \'html\' or \'oneliner\') should be used
when presenting the description for new tickets. If \'oneliner\', the
\[timeline\] abbreviated\_messages option applies. ( *since 0.11* ).

`       oneliner      `

\<tt\>ticket\_show\_details\</tt\>

Enable the display of all ticket changes in the timeline, not only open
/ close operations ( *since 0.9* ).

`       false      `

\</tbody\>

\<h3 id=\"trac-section\"\> `    [trac]   ` \</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>auth\_cookie\_lifetime\</tt\>

Lifetime of the authentication cookie, in seconds. This value determines
how long the browser will cache authentication information, and
therefore, after how much inactivity a user will have to log in again.
The default value of 0 makes the cookie expire at the end of the
browsing session. ( *since 0.12* )

`       0      `

\<tt\>auth\_cookie\_path\</tt\>

Path for the authentication cookie. Set this to the common base path of
several Trac instances if you want them to share the cookie. ( *since
0.12* )

(no default)

\<tt\>authz\_file\</tt\>

The path to the Subversion [\<span
class=\"icon\"\>​\</span\>authorization (authz)
file](http://svnbook.red-bean.com/en/1.5/svn.serverconfig.pathbasedauthz.html)
. To enable authz permission checking, the
\<tt\>AuthzSourcePolicy\</tt\> permission policy must be added to
\<tt\>\[trac\] permission\_policies\</tt\>.

(no default)

\<tt\>authz\_module\_name\</tt\>

The module prefix used in the \<tt\>authz\_file\</tt\> for the default
repository. If left empty, the global section is used.

(no default)

\<tt\>auto\_preview\_timeout\</tt\>

Inactivity timeout in seconds after which the automatic wiki preview
triggers an update. This option can contain floating-point values. The
lower the setting, the more requests will be made to the server. Set
this to 0 to disable automatic preview. The default is 2.0 seconds. (
*since 0.12* )

`       2.0      `

\<tt\>auto\_reload\</tt\>

Automatically reload template files after modification.

`       false      `

\<tt\>backup\_dir\</tt\>

Database backup location

`       db      `

\<tt\>base\_url\</tt\>

Reference URL for the Trac deployment. This is the base URL that will be
used when producing documents that will be used outside of the web
browsing context, like for example when inserting URLs pointing to Trac
resources in notification e-mails.

(no default)

\<tt\>check\_auth\_ip\</tt\>

Whether the IP address of the user should be checked for authentication
( *since 0.9* ).

`       false      `

\<tt\>database\</tt\>

Database connection [string](TracEnvironment#DatabaseConnectionStrings)
for this project

`       sqlite:db/trac.db      `

\<tt\>debug\_sql\</tt\>

Show the SQL queries in the Trac log, at DEBUG level. *(Since 0.11.5)*

`       false      `

\<tt\>default\_charset\</tt\>

Charset to be used when in doubt.

`       utf-8      `

\<tt\>default\_date\_format\</tt\>

The date format. Valid options are \'iso8601\' for selecting ISO 8601
format, or leave it empty which means the default date format will be
inferred from the browser\'s default language. ( *since 1.0* )

(no default)

\<tt\>default\_dateinfo\_format\</tt\>

The date information format. Valid options are \'relative\' for
displaying relative format and \'absolute\' for displaying absolute
format. ( *since 1.0* )

`       relative      `

\<tt\>default\_handler\</tt\>

Name of the component that handles requests to the base URL. Options
include \<tt\>TimelineModule\</tt\>, \<tt\>RoadmapModule\</tt\>,
\<tt\>BrowserModule\</tt\>, \<tt\>QueryModule\</tt\>,
\<tt\>ReportModule\</tt\>, \<tt\>TicketModule\</tt\> and
\<tt\>WikiModule\</tt\>. The default is \<tt\>WikiModule\</tt\>. (
*since 0.9* )

`       WikiModule      `

\<tt\>default\_language\</tt\>

The preferred language to use if no user preference has been set. (
*since 0.12.1* )

(no default)

\<tt\>default\_timezone\</tt\>

The default timezone to use

(no default)

\<tt\>genshi\_cache\_size\</tt\>

The maximum number of templates that the template loader will cache in
memory. The default value is 128. You may want to choose a higher value
if your site uses a larger number of templates, and you have enough
memory to spare, or you can reduce it if you are short on memory.

`       128      `

\<tt\>htdocs\_location\</tt\>

Base URL for serving the core static resources below
\<tt\>/chrome/common/\</tt\>. It can be left empty, and Trac will simply
serve those resources itself. Advanced users can use this together with
[trac-admin \... deploy \<deploydir\>](TracAdmin) to allow serving the
static resources for Trac directly from the web server. Note however
that this only applies to the \<tt\>\<deploydir\>/htdocs/common\</tt\>
directory, the other deployed resources (i.e. those from plugins) will
not be made available this way and additional rewrite rules will be
needed in the web server.

(no default)

\<tt\>ignore\_auth\_case\</tt\>

Whether login names should be converted to lower case ( *since 0.9* ).

`       false      `

\<tt\>jquery\_location\</tt\>

Location of the jQuery JavaScript library (version 1.7.2). An empty
value loads jQuery from the copy bundled with Trac. Alternatively,
jQuery could be loaded from a CDN, for example: [\<span
class=\"icon\"\>​\</span\>http://code.jquery.com/jquery-1.7.2.min.js](http://code.jquery.com/jquery-1.7.2.min.js)
, [\<span
class=\"icon\"\>​\</span\>http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.7.2.min.js](http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.7.2.min.js)
or [\<span
class=\"icon\"\>​\</span\>https://ajax.googleapis.com/ajax/libs/jquery/1.7.2/jquery.min.js](https://ajax.googleapis.com/ajax/libs/jquery/1.7.2/jquery.min.js)
. ( *since 1.0* )

(no default)

\<tt\>jquery\_ui\_location\</tt\>

Location of the jQuery UI JavaScript library (version 1.8.21). An empty
value loads jQuery UI from the copy bundled with Trac. Alternatively,
jQuery UI could be loaded from a CDN, for example: [\<span
class=\"icon\"\>​\</span\>https://ajax.googleapis.com/ajax/libs/jqueryui/1.8.21/jquery-ui.min.js](https://ajax.googleapis.com/ajax/libs/jqueryui/1.8.21/jquery-ui.min.js)
or [\<span
class=\"icon\"\>​\</span\>http://ajax.aspnetcdn.com/ajax/jquery.ui/1.8.21/jquery-ui.min.js](http://ajax.aspnetcdn.com/ajax/jquery.ui/1.8.21/jquery-ui.min.js)
. ( *since 1.0* )

(no default)

\<tt\>jquery\_ui\_theme\_location\</tt\>

Location of the theme to be used with the jQuery UI JavaScript library
(version 1.8.21). An empty value loads the custom Trac jQuery UI theme
from the copy bundled with Trac. Alternatively, a jQuery UI theme could
be loaded from a CDN, for example: [\<span
class=\"icon\"\>​\</span\>https://ajax.googleapis.com/ajax/libs/jqueryui/1.8.21/themes/start/jquery-ui.css](https://ajax.googleapis.com/ajax/libs/jqueryui/1.8.21/themes/start/jquery-ui.css)
or [\<span
class=\"icon\"\>​\</span\>http://ajax.aspnetcdn.com/ajax/jquery.ui/1.8.21/themes/start/jquery-ui.css](http://ajax.aspnetcdn.com/ajax/jquery.ui/1.8.21/themes/start/jquery-ui.css)
. ( *since 1.0* )

(no default)

\<tt\>mainnav\</tt\>

Order of the items to display in the \<tt\>mainnav\</tt\> navigation
bar, listed by IDs. See also [TracNavigation](TracNavigation) .

`       wiki, timeline, roadmap, browser, tickets, newticket, search      `

\<tt\>metanav\</tt\>

Order of the items to display in the \<tt\>metanav\</tt\> navigation
bar, listed by IDs. See also [TracNavigation](TracNavigation) .

`       login, logout, prefs, help, about      `

\<tt\>mysqldump\_path\</tt\>

Location of mysqldump for MySQL database backups

`       mysqldump      `

\<tt\>never\_obfuscate\_mailto\</tt\>

Never obfuscate \<tt\>mailto:\</tt\> links explicitly written in the
wiki, even if \<tt\>show\_email\_addresses\</tt\> is false or the user
has not the EMAIL\_VIEW permission ( *since 0.11.6* ).

`       false      `

\<tt\>permission\_policies\</tt\>

List of components implementing \<tt\>IPermissionPolicy\</tt\>, in the
order in which they will be applied. These components manage
fine-grained access control to Trac resources. Defaults to the
[DefaultPermissionPolicy?](DefaultPermissionPolicy) (pre-0.11 behavior)
and [LegacyAttachmentPolicy?](LegacyAttachmentPolicy) (map
ATTACHMENT\_\* permissions to realm specific ones)

`       DefaultPermissionPolicy, LegacyAttachmentPolicy      `

\<tt\>permission\_store\</tt\>

Name of the component implementing \<tt\>IPermissionStore\</tt\>, which
is used for managing user and group permissions.

`       DefaultPermissionStore      `

\<tt\>pg\_dump\_path\</tt\>

Location of pg\_dump for Postgres database backups

`       pg_dump      `

\<tt\>repository\_dir\</tt\>

Path to the default repository. This can also be a relative path (
*since 0.11* ). This option is deprecated, and repositories should be
defined in the
[repositories](http://trac.sasview.org/wiki/TracIni#repositories-section)
section, or using the \"Repositories\" admin panel. ( *since 0.12* )

(no default)

\<tt\>repository\_sync\_per\_request\</tt\>

List of repositories that should be synchronized on every page request.
Leave this option empty if you have set up post-commit hooks calling
\<tt\>trac-admin \$ENV changeset added\</tt\> on all your repositories
(recommended). Otherwise, set it to a comma-separated list of repository
names. Note that this will negatively affect performance, and will
prevent changeset listeners from receiving events from the repositories
specified here. The default is to synchronize the default repository,
for backward compatibility. ( *since 0.12* )

`       (default)      `

\<tt\>repository\_type\</tt\>

Default repository connector type. ( *since 0.10* ) This is also used as
the default repository type for repositories defined in
[TracIni\#repositories-section
repositories](http://trac.sasview.org/wiki/TracIni#repositories-section%20repositories)
or using the \"Repositories\" admin panel. ( *since 0.12* )

`       svn      `

\<tt\>request\_filters\</tt\>

Ordered list of filters to apply to all requests ( *since 0.10* ).

(no default)

\<tt\>resizable\_textareas\</tt\>

Make \<tt\>\<textarea\>\</tt\> fields resizable. Requires JavaScript. (
*since 0.12* )

`       true      `

\<tt\>secure\_cookies\</tt\>

Restrict cookies to HTTPS connections. When true, set the
\<tt\>secure\</tt\> flag on all cookies so that they are only sent to
the server on HTTPS connections. Use this if your Trac instance is only
accessible through HTTPS. ( *since 0.11.2* )

`       false      `

\<tt\>show\_email\_addresses\</tt\>

Show email addresses instead of usernames. If false, we obfuscate email
addresses. ( *since 0.11* )

`       false      `

\<tt\>show\_ip\_addresses\</tt\>

Show IP addresses for resource edits (e.g. wiki). ( *since 0.11.3* )

`       false      `

\<tt\>timeout\</tt\>

Timeout value for database connection, in seconds. Use \'0\' to specify
*no timeout* . *(Since 0.11)*

`       20      `

\<tt\>use\_base\_url\_for\_redirect\</tt\>

Optionally use \<tt\>\[trac\] base\_url\</tt\> for redirects. In some
configurations, usually involving running Trac behind a HTTP proxy, Trac
can\'t automatically reconstruct the URL that is used to access it. You
may need to use this option to force Trac to use the
\<tt\>base\_url\</tt\> setting also for redirects. This introduces the
obvious limitation that this environment will only be usable when
accessible from that URL, as redirects are frequently used. *(since
0.10.5)*

`       false      `

\<tt\>use\_xsendfile\</tt\>

When true, send a \<tt\>X-Sendfile\</tt\> header and no content when
sending files from the filesystem, so that the web server handles the
content. This requires a web server that knows how to handle such a
header, like Apache with \<tt\>mod\_xsendfile\</tt\> or lighttpd. (
*since 1.0* )

`       false      `

\</tbody\>

\<h3 id=\"tracmath-section\"\> `    [tracmath]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>cache\_dir\</tt\>

The directory that will be used to cache the generated images. If not
given as an absolute path, the path will be relative to the Trac
environment\'s directory.

`       tmcache      `

\<tt\>gs\_cmd\</tt\>

Full path to the gs program (including the filename).

`       /usr/bin/gs      `

\<tt\>invalid\_commands\</tt\>

`       \newcommand, \providecommand, \renewcommand, \input, \def, \edef, \gdef, \xdef, \loop, \csname, \catcode, \output, \everycr, \everypar, \everymath, \everyhbox, \everyvbox, \everyjob, \openin, \read, \openout, \write, ^^      `

\<tt\>max\_png\</tt\>

The maximum number of files that the cache should contain.

`       500      `

\<tt\>pdflatex\_cmd\</tt\>

Full path to the pdflatex program (including the filename).

`       /usr/bin/pdflatex      `

\<tt\>png\_resolution\</tt\>

PNG resolution when rendering.

`       110      `

\<tt\>use\_dollars\</tt\>

Should support for dollar wiki syntax be enabled.

`       false      `

\</tbody\>

\<h3 id=\"tracwysiwyg-section\"\> `    [tracwysiwyg]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>templates\</tt\>

List of template names that the plugin will show a WYSIWYG editor on
each [TracWiki](TracWiki) textarea. The plugin shows on all pages by
default.

(no default)

\<tt\>wysiwyg\_stylesheets\</tt\>

Add stylesheets to the WYSIWYG editor

(no default)

\</tbody\>

\<h3 id=\"versioncontrol-section\"\> `    [versioncontrol]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>allowed\_repository\_dir\_prefixes\</tt\>

Comma-separated list of allowed prefixes for repository directories when
adding and editing repositories in the repository admin panel. If the
list is empty, all repository directories are allowed. ( *since 0.12.1*
)

(no default)

\</tbody\>

\<h3 id=\"wiki-section\"\> `    [wiki]   ` \</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>ignore\_missing\_pages\</tt\>

Enable/disable highlighting [CamelCase](CamelCase) links to missing
pages ( *since 0.9* ).

`       false      `

\<tt\>max\_size\</tt\>

Maximum allowed wiki page size in bytes. ( *since 0.11.2* )

`       262144      `

\<tt\>render\_unsafe\_content\</tt\>

Enable/disable the use of unsafe HTML tags such as
\<tt\>\<script\>\</tt\> or \<tt\>\<embed\>\</tt\> with the HTML
[WikiProcessor](WikiProcessors) ( *since 0.10.4* ). For public sites
where anonymous users can edit the wiki it is recommended to leave this
option disabled (which is the default).

`       false      `

\<tt\>safe\_schemes\</tt\>

List of URI schemes considered \"safe\", that will be rendered as
external links even if \<tt\>\[wiki\] render\_unsafe\_content\</tt\> is
\<tt\>false\</tt\>. ( *since 0.11.8* )

`       cvs, file, ftp, git, irc, http, https, news, sftp, smb, ssh, svn, svn+ssh      `

\<tt\>split\_page\_names\</tt\>

Enable/disable splitting the [WikiPageNames](WikiPageNames) with space
characters ( *since 0.10* ).

`       false      `

\</tbody\>

\<h3 id=\"wikiextras-section\"\> `    [wikiextras]   `
\</h3\>\<tbody\>\</tbody\>

\<tbody\>

\<tt\>done\_phrases\</tt\>

Analogous to \<tt\>FIXME\</tt\>-phrases, but presentation is less
eye-catching.

`       DONE, DEBUGGED, FIXED, REVIEWED      `

\<tt\>fixme\_phrases\</tt\>

A list of attentional phrases or single words, separated by comma
(\<tt\>,\</tt\>) that will be highlighted to catch attention. Any
delimiter \<tt\>():\<\>\</tt\> adjacent to a phrase will not be
presented. (i.e. do not include any of these delimiters in this list).
This makes it possible to naturally write, for example,
\<tt\>FIXME:\</tt\> in a wiki text, but view the phrase highlighted
without the colon (\<tt\>:\</tt\>) which would not look natural. Use the
\<tt\>ShowPhrases\</tt\> macro to show a list of currently defined
phrases.

`       BUG, FIXME      `

\<tt\>icon\_limit\</tt\>

To prevent exhaustive network traffic, limit the maximum number of icons
generated by the macro \<tt\>Icon\</tt\>. Set to 0 for unlimited number
of icons (this will produce exhaustive network traffic---you have been
warned!)

`       32      `

\<tt\>lbox\_width\</tt\>

Width of left aligned boxes (defaults to \<tt\>rbox\_width\</tt\>).

`       300      `

\<tt\>rbox\_width\</tt\>

Width of right aligned boxes.

`       300      `

\<tt\>shadowless\_boxes\</tt\>

Use shadowless boxes.

`       false      `

\<tt\>shadowless\_icons\</tt\>

Use shadowless icons.

`       false      `

\<tt\>showicons\_limit\</tt\>

To prevent exhaustive network traffic, limit the maximum number of icons
generated by the macro \<tt\>ShowIcons\</tt\>. Set to 0 for unlimited
number of icons (this will produce exhaustive network traffic---you have
been warned!)

`       96      `

\<tt\>todo\_phrases\</tt\>

Analogous to \<tt\>FIXME\</tt\>-phrases, but presentation is less
eye-catching.

`       REVIEW, TODO      `

\<tt\>wide\_toc\</tt\>

Right aligned boxes with table of contents, produced by the
\<tt\>PageOutline\</tt\> macro, are either as wide as ordinary right
aligned boxes (\<tt\>true\</tt\>) or narrow (\<tt\>false\</tt\>).

`       false      `

\</tbody\>

\<h3 id=\"wikiextras-custom-phrases-section\"\>
`    [wikiextras-custom-phrases]   ` \</h3\>

Custom phrases are configurable by providing associations between a CSS
class and the list of phrases separated by comma.

Example:

\<div class=\"code\"\>

    <span class="k">[wikiextras-custom-phrases]</span>
    <span class="na">nice</span> <span class="o">=</span> <span class="s">NICE, COOL</span>

\</div\>\<tbody\>\</tbody\>

\<h3 id=\"wikiextras-smileys-section\"\> `    [wikiextras-smileys]   `
\</h3\>

The set of smileys is configurable by providing associations between
icon names and wiki keywords. A default set of icons and keywords is
defined, which can be revoked one-by-one (\_remove) or all at once
(\_remove\_defaults).

Example:

    [wikiextras-smileys]
    _remove_defaults = true
    _remove = :-( :(
    smiley = :-) :)
    smiley-wink = ;-) ;)
    clock = (CLOCK) (TIME)
    calendar-month = (CALENDAR) (DATE)
    chart = (CHART)
    document-excel = (EXCEL)
    document-word = (WORD)
    eye = (EYE)
    new = (NEW)
    tick = (TICK)

Keywords are space-separated!

A smiley can also be removed by associating its icon with nothing:

    smiley =

Use the \<tt\>ShowSmileys\</tt\> macro to find out the current set of
icons and keywords.

\<tbody\>\</tbody\>

\<tbody\>

\<tt\>\_remove\</tt\>

Space-separated(!) list of keywords that shall not be interpreted as
smileys (even if defined in this section).

(no default)

\<tt\>\_remove\_defaults\</tt\>

Set to true to remove all default smileys.

`       false      `

\</tbody\>

\<h3 id=\"wikiextras-symbols-section\"\> `    [wikiextras-symbols]   `
\</h3\>

The set of symbols is configurable by providing associations between
symbols and wiki keywords. A default set of symbols and keywords is
defined, which can be revoked one-by-one (\_remove) or all at once
(\_remove\_defaults).

Example:

    [wikiextras-symbols]
    _remove_defaults = true
    _remove = <- ->
    &laquo; = <<
    &raquo; = >>
    &sum; = (SUM)
    &hearts; = <3

Keywords are space-separated!

A symbol can also be removed by associating it with no keyword:

    &larr; =

Use the \<tt\>ShowSymbols\</tt\> macro to find out the current set of
symbols and keywords.

\<tbody\>\</tbody\>

\<tbody\>

\<tt\>\_remove\</tt\>

Space-separated(!) list of keywords that shall not be interpreted as
symbols (even if defined in this section).

(no default)

\<tt\>\_remove\_defaults\</tt\>

Set to true to remove all default symbols.

`       false      `

\</tbody\>

\</div\>

\<hr /\>

See also: [TracGuide](TracGuide) , [TracAdmin](TracAdmin) ,
[TracEnvironment](TracEnvironment)

\</body\>\</html\>
