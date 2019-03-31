The Trac Configuration File
===========================

*\[Note To Editors\] Please discuss documentation changes in the
[\#Discussion](TracIni.html) section. Even better, send us
[documentation patches?](TracDev_SubmittingPatches.html) against the*
code *(i.e. where the configuration entries are documented), either on
Trac-dev or on new tickets.*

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

1.  [The Trac Configuration File](#TheTracConfigurationFile)
    1.  [Global Configuration](#GlobalConfiguration)
    2.  [Reference for settings](#Referenceforsettings)

Trac configuration is done by editing the **trac.ini** config file,
located in \<projectenv\>/conf/trac.ini. Changes to the configuration
are usually reflected immediately, though changes to the \[components\]
or \[logging\] sections will require restarting the web server. You may
also need to restart the web server after creating a global
configuration file when none was previously present.

The trac.ini configuration file and its parent directory should be
writable by the web server, as Trac currently relies on the possibility
to trigger a complete environment reload to flush its caches.

Global Configuration
--------------------

In versions prior to 0.11, the global configuration was by default
located in \$prefix/share/trac/conf/trac.ini or /etc/trac/trac.ini,
depending on the distribution. If you\'re upgrading, you may want to
specify that file to inherit from. Literally, when you\'re upgrading to
0.11, you have to add an \[inherit\] section to your project\'s trac.ini
file. Additionally, you have to move your customized templates and
common images from \$prefix/share/trac/\... to the new location.

Global options will be merged with the environment-specific options,
where local options override global options. The options file is
specified as follows:

\[inherit\] file = /path/to/global/trac.ini

Multiple files can be specified using a comma-separated list.

Note that you can also specify a global option file when creating a new
project, by adding the option \--inherit=/path/to/global/trac.ini to
[trac-admin](TracAdmin.html) \'s initenv command. If you do not do this
but nevertheless intend to use a global option file with your new
environment, you will have to go through the newly generated
conf/trac.ini file and delete the entries that will otherwise override
those set in the global file.

There are two more entries in the
[\[inherit\]](http://trac.sasview.org/wiki/TracIni#inherit-section)
section, templates\_dir for sharing global templates and plugins\_dir,
for sharing plugins. Those entries can themselves be specified in the
shared configuration file, and in fact, configuration files can even be
chained if you specify another \[inherit\] file there.

Note that the templates found in the templates/ directory of the
[TracEnvironment](TracEnvironment.html) have precedence over those found
in \[inherit\] templates\_dir. In turn, the latter have precedence over
the installed templates, so be careful about what you put there, notably
if you override a default template be sure to refresh your modifications
when you upgrade to a new version of Trac (the preferred way to perform
[TracInterfaceCustomization](TracInterfaceCustomization.html) being
still to write a custom plugin doing an appropriate
ITemplateStreamFilter transformation).

Reference for settings
----------------------

This is a brief reference of available configuration options, and their
default settings.

### \[account-manager\]

account\_changes\_notify\_addressesList of email addresses that get
notified of user changes, ie, new user, password change and delete
user.(no default)allow\_delete\_accountAllow users to delete their own
account.trueauthentication\_urlURL of the HTTP authentication service(no
default)cookie\_refresh\_pctPersistent sessions randomly get a new
session cookie ID with likelihood in percent per work hour given here
(zero equals to never) to decrease vulnerability of long-lasting
sessions.10db\_htdigest\_realmRealm to select relevant htdigest db
entries(no default)db\_htpasswd\_hash\_typeDefault hash type of
new/updated passwordscryptenviron\_auth\_overwriteWhether environment
variable REMOTE\_USER should get overwritten after processing login form
input. Otherwise it will only be set, if unset at the time of
authentication.trueforce\_passwd\_changeForce the user to change
password when it\'s reset.truegenerated\_password\_lengthLength of the
randomly-generated passwords created when resetting the password for an
account.8hash\_methodIPasswordHashMethod used to create new/updated
passwordsHtDigestHashMethodhtdigest\_filePath relative to Trac
environment or full host machine path to password file(no
default)htdigest\_realmRealm to select relevant htdigest file entries(no
default)htpasswd\_filePath relative to Trac environment or full host
machine path to password file(no default)htpasswd\_hash\_typeDefault
hash type of new/updated passwordscryptlogin\_opt\_listSet to True, to
switch login page style showing alternative actions in a single listing
together.falsepassword\_formatLegacy option, deprecated since
acct\_mgr-0.1.2(no default)password\_storeOrdered list of password
stores, queried in turn.(no default)persistent\_sessionsAllow the user
to be remembered across sessions without needing to re-authenticate.
This is, user checks a \"Remember Me\" checkbox and, next time he visits
the site, he\'ll be remembered.falserefresh\_passwdRe-set passwords on
successful authentication. This is most useful to move users to a new
password store or enforce new store configuration (i.e. changed hash
type), but should be disabled/unset
otherwise.falseregister\_checkOrdered list of
IAccountRegistrationInspector\'s to use for registration
checks.BasicCheck, EmailCheck, BotTrapCheck, RegExpCheck,
UsernamePermCheckreset\_passwordSet to False, if there is no email
system setup.trueusername\_char\_blacklistAlways exclude some special
characters from usernames. This is enforced upon new user
registration.:\[\]verify\_emailVerify the email address of Trac
users.true

### \[announcer\]

always\_notify\_ccThe always\_notify\_cc will notify users in the cc
field by default when a ticket is
modified.truealways\_notify\_cc\_distributorComma-separated list of
distributors to send the message to by default. ex. email,
xmppemailalways\_notify\_component\_ownerWhether or not to notify the
owner of the ticket\'s component. The user can override this setting in
their
preferences.truealways\_notify\_component\_owner\_distributorComma-separated
list of distributors to send the message to by default. ex. email,
xmppemailalways\_notify\_custom\_ccThe always\_notify\_custom\_cc will
notify the users in the custom cc field by default when a ticket is
modified.truealways\_notify\_custom\_cc\_distributorComma-separated list
of distributors to send the message to by default. ex. email,
xmppemailalways\_notify\_ownerThe always\_notify\_owner option mimics
the option of the same name in the notification section, except users
can override it in their
preferences.truealways\_notify\_owner\_distributorComma-separated list
of distributors to send the message to by default. ex. email,
xmppemailalways\_notify\_reporterThe always\_notify\_reporter will
notify the ticket reporter when a ticket is modified by
default.truealways\_notify\_reporter\_distributorComma-separated list of
distributors to send the message to by default. ex. email,
xmppemailalways\_notify\_user\_adminsSent user account notification to
admin users per default, so they may opt-out individually instead of
requiring everyone to
opt-in.truealways\_notify\_user\_admins\_distributorComma-separated list
of distributors to send the message to by default. ex. email,
xmppemailctxtnav\_namesText of context navigation entries. An empty list
removes them from the context navigation bar.Watch This, Unwatch
Thiscustom\_cc\_fieldsField names that contain users that should be
notified on ticket changes(no default)default\_email\_formatThe default
mime type of the email notifications. This can be overridden on a per
user basis through the announcer preferences
panel.text/plainemail\_address\_resolversSpecifiedEmailResolver,
SessionEmailResolver, DefaultDomainEmailResolveremail\_always\_bccEmail
addresses specified here will always be bcc\'d on all announcements.
This setting is dangerous if accountmanager is present.(no
default)email\_always\_ccEmail addresses specified here will always be
cc\'d on all announcements. This setting is dangerous if accountmanager
is present.(no default)email\_cryptoEnable cryptographically operation
on email msg body. Empty string, the default for unset, disables all
crypto operations. Valid values are: sign sign msg body with given
privkey encrypt encrypt msg body with pubkeys of all recipients
sign,encrypt sign, than encrypt msg body(no
default)email\_default\_domainDefault host/domain to append to address
that do not specify one(no default)email\_enabledEnable email
notification.trueemail\_fromSender address to use in notification
emails.trac\@localhostemail\_from\_nameSender name to use in
notification emails.(no default)email\_replytoReply-To address to use in
notification emails.trac\@localhostemail\_senderName of the component
implementing IEmailSender. This component is used by the announcer
system to send emails. Currently, SmtpEmailSender and
SendmailEmailSender are
provided.SmtpEmailSenderemail\_subject\_prefixText to prepend to subject
line of notification emails. If the setting is not defined, then the
\[\$project\_name\] prefix. If no prefix is desired, then specifying an
empty option will disable it.\_\_default\_\_email\_threaded\_realmsThese
are realms with announcements that should be threaded emails. In order
for email threads to work, the announcer system needs to give the email
recreatable Message-IDs based on the resources in the realm. The
resources must have a unique and immutable id, name or str()
representation in it\'s realmticket,wikiemail\_toDefault To:
fieldundisclosed-recipients: ;filter\_exception\_realmsThe
[PermissionFilter?](PermissionFilter.html) will filter announcements,
for which the user doesn\'t have \${REALM}\_VIEW permission. If there is
some realm that doesn\'t use a permission called \${REALM}\_VIEW, then
you should add it to this list and create a custom filter to enforce
it\'s permissions. Be careful, or permissions could be bypassed using
the [AnnouncerPlugin?](AnnouncerPlugin.html) .acct\_mgrgpg\_binaryGnuPG
binary name, allows for full path too. Value \'gpg\' is same default as
in python-gnupg itself. For usual installations location of the gpg
binary is auto-detected.gpggpg\_homeDirectory containing keyring files.
In case of wrong configuration missing keyring files without content
will be created in the configured location, provided necessary write
permssion is granted for the corresponding parent directory.(no
default)gpg\_signing\_keyKeyid of private key (last 8 chars or more)
used for signing. If unset, a private key will be selected from keyring
automagicly. The password must be available i.e. provided by running
gpg-agent or empty (bad security). On failing to unlock the private key,
msg body will get emptied.(no default)ignore\_cc\_changesWhen true, the
system will not send out announcement events if the only field that was
changed was CC. A change to the CC field that happens at the same as
another field will still result in an event being
created.falsejoinable\_groupsJoinable groups represent \'opt-in\' groups
that users may freely join. Enter a list of groups (without @) seperated
by commas. The name of the groups should be a simple alphanumeric
string. By adding the group name preceeded by @ (such as \@sec for the
sec group) to the CC field of a ticket, everyone in that group will
receive an announcement when that ticket is changed.(no
default)mime\_encodingSpecifies the MIME encoding scheme for emails.
Valid options are \'base64\' for Base64 encoding, \'qp\' for
Quoted-Printable, and \'none\' for no encoding. Note that the no
encoding means that non-ASCII characters in text are going to cause
problems with notifications.base64never\_notify\_updaterThe
never\_notify\_updater stops users from recieving announcements when
they update
tickets.falsenever\_notify\_updater\_distributorComma-separated list of
distributors to send the message to by default. ex. email,
xmppemailrcpt\_allow\_regexpA whitelist pattern to match any address to
before adding to recipients list.(no default)rcpt\_local\_regexpA
whitelist pattern to match any address, that should be considered local.
This will be evaluated only if msg encryption is set too. Recipients
with matching email addresses will continue to receive unencrypted email
messages.(no default)subscription\_resolversComma-separated list of
subscription resolver components in the order they will be
called.SubscriptionResolverticket\_email\_header\_fieldsComma-separated
list of fields to appear in tickets. Use \* to include all
headers.owner, reporter, milestone, priority,
severityticket\_email\_subjectFormat string for ticket email subject.
This is a mini genshi template that is passed the ticket event and
action objects.Ticket \#\${ticket.id}: \${ticket\[\'summary\'\]} {% if
action %}\[\${action}\]{% end %}ticket\_link\_with\_commentInclude last
change anchor in the ticket URL.falseuse\_public\_ccRecipients can see
email addresses of other CC\'ed recipients. If this option is disabled
(the default), recipients are put on BCCfalseuse\_threaded\_deliveryDo
message delivery in a separate thread. Enabling this will improve
responsiveness for requests that end up with an announcement being sent
over email. It requires building Python with threading support
enabled--- which is usually the case. To test, start Python and type
\'import threading\' to see if it raises an
error.falsewatchable\_pathsList of URL paths to allow watching. Globs
are supported.wiki/\*,ticket/\*wiki\_email\_diffShould a wiki diff be
sent with emails?truewiki\_email\_subjectFormat string for the wiki
email subject. This is a mini genshi template and it is passed the page,
event and action objects.Page: \${page.name} \${action}

### \[attachment\]

max\_sizeMaximum allowed file size (in bytes) for ticket and wiki
attachments.262144max\_zip\_sizeMaximum allowed total size (in bytes)
for an attachment list to be downloadable as a .zip. Set this to -1 to
disable download as .zip. ( *since 1.0*
)2097152render\_unsafe\_contentWhether attachments should be rendered in
the browser, or only made downloadable. Pretty much any file may be
interpreted as HTML by the browser, which allows a malicious user to
attach a file containing cross-site scripting attacks. For public sites
where anonymous users can create attachments it is recommended to leave
this option disabled (which is the default).false

### \[browser\]

color\_scaleEnable colorization of the *age* column. This uses the same
color scale as the source code annotation: blue is older, red is newer.
( *since 0.11* )truedownloadable\_pathsList of repository paths that can
be downloaded. Leave this option empty if you want to disable all
downloads, otherwise set it to a comma-separated list of authorized
paths (those paths are glob patterns, i.e. \"\*\" can be used as a wild
card). In a multi-repository environment, the path must be qualified
with the repository name if the path does not point to the default
repository (e.g. /reponame/trunk). Note that a simple prefix matching is
performed on the paths, so aliases won\'t get automatically resolved. (
*since 0.10* )/trunk, /branches/\*,
/tags/\*hide\_propertiesComma-separated list of version control
properties to hide from the repository browser. ( *since 0.9*
)svk:mergeintermediate\_color(r,g,b) color triple to use for the color
corresponding to the intermediate color, if two linear interpolations
are used for the color scale (see intermediate\_point). If not set, the
intermediate color between oldest\_color and newest\_color will be used.
( *since 0.11* )(no default)intermediate\_pointIf set to a value between
0 and 1 (exclusive), this will be the point chosen to set the
intermediate\_color for interpolating the color value. ( *since 0.11*
)(no default)newest\_color(r,g,b) color triple to use for the color
corresponding to the newest color, for the color scale used in *blame*
or the browser *age* column if color\_scale is enabled. ( *since 0.11*
)(255, 136, 136)oldest\_color(r,g,b) color triple to use for the color
corresponding to the oldest color, for the color scale used in *blame*
or the browser *age* column if color\_scale is enabled. ( *since 0.11*
)(136, 136, 255)oneliner\_propertiesComma-separated list of version
control properties to render as oneliner wiki content in the repository
browser. ( *since 0.11* )trac:summaryrender\_unsafe\_contentWhether raw
files should be rendered in the browser, or only made downloadable.
Pretty much any file may be interpreted as HTML by the browser, which
allows a malicious user to create a file containing cross-site scripting
attacks. For open repositories where anyone can check-in a file, it is
recommended to leave this option disabled (which is the
default).falsewiki\_propertiesComma-separated list of version control
properties to render as wiki content in the repository browser. ( *since
0.11* )trac:description

### \[changeset\]

max\_diff\_bytesMaximum total size in bytes of the modified files (their
old size plus their new size) for which the changeset view will attempt
to show the diffs inlined ( *since 0.10*
).10000000max\_diff\_filesMaximum number of modified files for which the
changeset view will attempt to show the diffs inlined ( *since 0.10*
).0wiki\_format\_messagesWhether wiki formatting should be applied to
changeset messages. If this option is disabled, changeset messages will
be rendered as pre-formatted text.true

### \[components\]

This section is used to enable or disable components provided by
plugins, as well as by Trac itself. The component to enable/disable is
specified via the name of the option. Whether its enabled is determined
by the option value; setting the value to enabled or on will enable the
component, any other value (typically disabled or off) will disable the
component.

The option name is either the fully qualified name of the components or
the module/package prefix of the component. The former enables/disables
a specific component, while the latter enables/disables any component in
the specified package/module.

Consider the following configuration snippet:

\[components\] trac.ticket.report.ReportModule = disabled webadmin.\* =
enabled

The first option tells Trac to disable the [report
module](TracReports.html) . The second option instructs Trac to enable
all components in the webadmin package. Note that the trailing wildcard
is required for module/package matching.

To view the list of active components, go to the *Plugins* page on
*About Trac* (requires CONFIG\_VIEW [permissions](TracPermissions.html)
).

See also: [TracPlugins](TracPlugins.html)

### \[fullblog\]

default\_postnameOption for a default naming scheme for new posts. The
string can include substitution markers for time (UTC) and user:
%Y=year, %m=month, %d=day, %H=hour, %M=minute, %S=second, \$USER.
Example template string: %Y/%m/%d/my\_topic(no default)

### \[fullblog-announcement\]

always\_notify\_authorNotify the blog author of any changes to her
blogs, including changes to comments.trueblog\_email\_subjectFormat
string for the blog email subject. This is a mini genshi template and it
is passed the blog\_post and action objects.Blog: \${blog.name}
\${action}

### \[git\]

cached\_repositoryWrap GitRepository in
CachedRepository.falsegit\_binPath to the git
executable.gitgit\_fs\_encodingDefine charset encoding of paths within
git repositories.utf-8persistent\_cacheEnable persistent caching of
commit tree.falseprojects\_basePath to the base of your git projects(no
default)projects\_listPath to a gitweb-formatted projects.list(no
default)projects\_urlTemplate for project URLs. %s will be replaced with
the repo name(no default)shortrev\_lenThe length at which a sha1 should
be abbreviated to (must be ≥ 4 and ⇐ 40).7trac\_user\_rlookupEnable
reverse mapping of git email addresses to trac user ids (costly if you
have many users).falseuse\_committer\_idUse git-committer id instead of
git-author id for the changeset *Author*
field.trueuse\_committer\_timeUse git-committer timestamp instead of
git-author timestamp for the changeset *Timestamp*
field.truewikishortrev\_lenThe minimum length of an hex-string for which
auto-detection as sha1 is performed (must be ≥ 4 and ⇐ 40).40

### \[github\]

branchesNotify only commits on these branches to Trac(no default)

### \[header\_logo\]

altAlternative text for the header logo.(please configure the
\[header\_logo\] section in trac.ini)heightHeight of the header logo
image in pixels.-1linkURL to link to, from the header logo.(no
default)srcURL of the image to use as header logo. It can be absolute,
server relative or relative. If relative, it is relative to one of the
/chrome locations: site/your-logo.png if your-logo.png is located in the
htdocs folder within your [TracEnvironment](TracEnvironment.html) ;
common/your-logo.png if your-logo.png is located in the folder mapped to
the
[htdocs\_location](http://trac.sasview.org/wiki/TracIni#trac-section)
URL. Only specifying your-logo.png is equivalent to the
latter.site/your\_project\_logo.pngwidthWidth of the header logo image
in pixels.-1

### \[inherit\]

htdocs\_dirPath to the *shared htdocs directory* . Static resources in
that directory are mapped to /chrome/shared under the environment URL,
in addition to common and site locations. This can be useful in
site.html for common interface customization of multiple Trac
environments. ( *since 1.0* )(no default)plugins\_dirPath to the *shared
plugins directory* . Plugins in that directory are loaded in addition to
those in the directory of the environment plugins, with this one taking
precedence. ( *since 0.11* )(no default)templates\_dirPath to the
*shared templates directory* . Templates in that directory are loaded in
addition to those in the environments templates directory, but the
latter take precedence. ( *since 0.11* )(no default)

### \[intertrac\]

This section configures [InterTrac](InterTrac.html) prefixes. Options in
this section whose name contain a \".\" define aspects of the
[InterTrac](InterTrac.html) prefix corresponding to the option name up
to the \".\". Options whose name don\'t contain a \".\" define an alias.

The .url is mandatory and is used for locating the other Trac. This can
be a relative URL in case that Trac environment is located on the same
server.

The .title information is used for providing a useful tooltip when
moving the cursor over an [InterTrac](InterTrac.html) link.

The .compat option can be used to activate or disable a *compatibility*
mode:

-   If the targeted Trac is running a version below
    [​0.10](http://trac.edgewall.org/intertrac/milestone%3A0.10 "milestone:0.10 in Trac project trac")
    (
    [​r3526](http://trac.edgewall.org/intertrac/r3526 "r3526 in Trac project trac")
    to be precise), then it doesn\'t know how to dispatch an
    [InterTrac](InterTrac.html) link, and it\'s up to the local Trac to
    prepare the correct link. Not all links will work that way, but the
    most common do. This is called the compatibility mode, and is true
    by default.
-   If you know that the remote Trac knows how to dispatch
    [InterTrac](InterTrac.html) links, you can explicitly disable this
    compatibility mode and then *any* [TracLinks](TracLinks.html) can
    become [InterTrac](InterTrac.html) links.

Example configuration:

\[intertrac\] \# \-- Example of setting up an alias: t = trac \# \--
Link to an external Trac: trac.title = Edgewall\'s Trac for Trac
trac.url = http://trac.edgewall.org

### \[interwiki\]

Every option in the \[interwiki\] section defines one
[InterWiki](InterWiki.html) prefix. The option name defines the prefix.
The option value defines the URL, optionally followed by a description
separated from the URL by whitespace. Parametric URLs are supported as
well.

**Example:**

\[interwiki\] MeatBall = http://www.usemod.com/cgi-bin/mb.pl? PEP =
http://www.python.org/peps/pep-\$1.html Python Enhancement Proposal \$1
tsvn = tsvn: Interact with TortoiseSvn

### \[logging\]

log\_fileIf log\_type is file, this should be a path to the log-file.
Relative paths are resolved relative to the log directory of the
environment.trac.loglog\_formatCustom logging format. If nothing is set,
the following will be used: Trac\[\$(module)s\] \$(levelname)s:
\$(message)s In addition to regular key names supported by the Python
logger library (see
[​http://docs.python.org/library/logging.html](http://docs.python.org/library/logging.html)
), one could use: - \$(path)s the path for the current environment -
\$(basename)s the last path component of the current environment -
\$(project)s the project name Note the usage of \$(\...)s instead of
%(\...)s as the latter form would be interpreted by the
[ConfigParser?](ConfigParser.html) itself. Example: (\$(thread)d)
Trac\[\$(basename)s:\$(module)s\] \$(levelname)s: \$(message)s *(since
0.10.5)* (no default)log\_levelLevel of verbosity in log. Should be one
of (CRITICAL, ERROR, WARN, INFO, DEBUG).DEBUGlog\_typeLogging facility
to use. Should be one of (none, file, stderr, syslog, winlog).none

### \[milestone\]

stats\_providerName of the component implementing
ITicketGroupStatsProvider, which is used to collect statistics on groups
of tickets for display in the milestone
views.DefaultTicketGroupStatsProvider

### \[milestone-groups\]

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

\# the \'closed\' group correspond to the \'closed\' tickets closed =
closed \# .order: sequence number in the progress bar closed.order = 0
\# .query\_args: optional parameters for the corresponding \# query. In
this example, the changes from the \# default are two additional columns
(\'created\' and \# \'modified\'), and sorting is done on \'created\'.
closed.query\_args =
group=resolution,order=time,col=id,col=summary,col=owner,col=type,col=priority,col=component,col=severity,col=time,col=changetime
\# .overall\_completion: indicates groups that count for overall \#
completion percentage closed.overall\_completion = true new = new
new.order = 1 new.css\_class = new new.label = new \# Note: one
catch-all group for other statuses is allowed active = \* active.order =
2 \# .css\_class: CSS class for this interval active.css\_class = open
\# .label: displayed label for this group active.label = in progress

The definition consists in a comma-separated list of accepted status.
Also, \'\*\' means any status and could be used to associate all
remaining states to one catch-all group.

The CSS class can be one of: new (yellow), open (no color) or closed
(green). Other styles can easily be added using custom CSS rule:
table.progress td.\<class\> { background: \<color\> } to a
[site/style.css](TracInterfaceCustomization.html) file for example.

( *since 0.11* )

### \[mimeviewer\]

max\_preview\_sizeMaximum file size for HTML preview. ( *since 0.9*
)262144mime\_mapList of additional MIME types and keyword mappings.
Mappings are comma-separated, and for each MIME type, there\'s a colon
(\":\") separated list of associated keywords or file extensions. (
*since 0.10* )text/x-dylan:dylan, text/x-idl:ice,
text/x-ada:ads:adbmime\_map\_patternsList of additional MIME types
associated to filename patterns. Mappings are comma-separated, and each
mapping consists of a MIME type and a Python regexp used for matching
filenames, separated by a colon (\":\"). ( *since 1.0*
)text/plain:README\|INSTALL\|COPYING.\*pygments\_default\_styleThe
default style to use for Pygments syntax
highlighting.tracpygments\_modesList of additional MIME types known by
Pygments. For each, a tuple mimetype:mode:quality has to be specified,
where mimetype is the MIME type, mode is the corresponding Pygments mode
to be used for the conversion and quality is the quality ratio
associated to this conversion. That can also be used to override the
default quality ratio used by the Pygments render.(no
default)tab\_widthDisplayed tab width in file preview. ( *since 0.9*
)8treat\_as\_binaryComma-separated list of MIME types that should be
treated as binary data. ( *since 0.11.5* )application/octet-stream,
application/pdf, application/postscript,
application/msword,application/rtf,

### \[notification\]

always\_notify\_ownerAlways send notifications to the ticket owner (
*since 0.9* ).falsealways\_notify\_reporterAlways send notifications to
any address in the *reporter* field.falsealways\_notify\_updaterAlways
send notifications to the person who causes the ticket property change
and to any previous updater of that
ticket.trueambiguous\_char\_widthWhich width of ambiguous characters
(e.g. \'single\' or \'double\') should be used in the table of
notification mail. If \'single\', the same width as characters in
US-ASCII. This is expected by most users. If \'double\', twice the width
of US-ASCII characters. This is expected by CJK users. *(since 0.12.2)*
singlebatch\_subject\_templateLike ticket\_subject\_template but for
batch modifications. By default, the template is \$prefix Batch modify:
\$tickets\_descr. *(since 1.0)* \$prefix Batch modify:
\$tickets\_descrticket\_subject\_templateA Genshi text template snippet
used to get the notification subject. By default, the subject template
is \$prefix \#\$ticket.id: \$summary. \$prefix being the value of the
smtp\_subject\_prefix option. *(since 0.11)* \$prefix \#\$ticket.id:
\$summary

### \[project\]

adminE-Mail address of the project\'s administrator.(no
default)admin\_trac\_urlBase URL of a Trac instance where errors in this
Trac should be reported. This can be an absolute or relative URL, or
\'.\' to reference this Trac instance. An empty value will disable the
reporting buttons. ( *since 0.11.3* ).descrShort description of the
project.My example projectfooterPage footer text (right-aligned).Visit
the Trac open source project at\<br /\>\<a
href=\"http://trac.edgewall.org/\"\>http://trac.edgewall.org/\</a\>iconURL
of the icon of the project.common/trac.iconameName of the project.My
ProjecturlURL of the main project web site, usually the website in which
the base\_url resides. This is used in notification e-mails.(no default)

### \[query\]

default\_anonymous\_queryThe default query for anonymous users. The
query is either in [query language](TracQuery.html) syntax, or a URL
query string starting with ? as used in query: [Trac
links](TracQuery.html) . ( *since 0.11.2*
)status!=closed&cc\~=\$USERdefault\_queryThe default query for
authenticated users. The query is either in [query
language](TracQuery.html) syntax, or a URL query string starting with ?
as used in query: [Trac links](TracQuery.html) . ( *since 0.11.2*
)status!=closed&owner=\$USERitems\_per\_pageNumber of tickets displayed
per page in ticket queries, by default ( *since 0.11*
)100ticketlink\_queryThe base query to be used when linkifying values of
ticket fields. The query is a URL query string starting with ? as used
in query: [Trac links](TracQuery.html) . ( *since 0.12* )?status=!closed

### \[report\]

items\_per\_pageNumber of tickets displayed per page in ticket reports,
by default ( *since 0.11* )100items\_per\_page\_rssNumber of tickets
displayed in the rss feeds for reports ( *since 0.11* )0

### \[repositories\]

One of the alternatives for registering new repositories is to populate
the \[repositories\] section of the trac.ini.

This is especially suited for setting up convenience aliases,
short-lived repositories, or during the initial phases of an
installation.

See
[TracRepositoryAdmin](http://trac.sasview.org/wiki/TracRepositoryAdmin#Intrac.ini)
for details about the format adopted for this section and the rest of
that page for the other alternatives.

( *since 0.12* )

### \[revisionlog\]

default\_log\_limitDefault value for the limit argument in the
[TracRevisionLog](TracRevisionLog.html) . ( *since 0.11*
)100graph\_colorsComma-separated list of colors to use for the
[TracRevisionLog](TracRevisionLog.html) graph display. ( *since 1.0*
)\#cc0, \#0c0, \#0cc, \#00c, \#c0c, \#c00

### \[roadmap\]

stats\_providerName of the component implementing
ITicketGroupStatsProvider, which is used to collect statistics on groups
of tickets for display in the roadmap
views.DefaultTicketGroupStatsProvider

### \[search\]

default\_disabled\_filtersSpecifies which search filters should be
disabled by default on the search page. This will also restrict the
filters for the quick search function. The filter names defined by
default components are: wiki, ticket, milestone and changeset. For
plugins, look for their implementation of the ISearchSource interface,
in the get\_search\_filters() method, the first member of returned
tuple. Once disabled, search filters can still be manually enabled by
the user on the search page. (since 0.12)(no
default)min\_query\_lengthMinimum length of query string allowed when
performing a search.3

### \[sendmail\]

sendmail\_pathPath to the sendmail executable. The sendmail program must
accept the -i and -f options.sendmail

### \[slack\]

channelChannel name on Slack\#TracfieldsFields to include in Slack
notificationtype,component,resolutionusernameUsername of the bot on
Slack notifyTrac-BotwebhookIncoming webhook for
Slackhttps://hooks.slack.com/services/wiki-channelChannel name on
Slack\#TracWikiwiki-usernameUsername of the bot on Slack
notifyTrac-Botwiki-webhookIncoming webhook for
Slackhttps://hooks.slack.com/services/wikiaddTurn add notification on or
off (defaults on)1wikichangeTurn change notification on or off (defaults
off)0wikidelTurn delete notification on or off (defaults
on)1wikipagesRegex of wiki pages to notify on change of.\*

### \[smtp\]

debuglevelSet to 1 for useful smtp debugging on stdout.0passwordPassword
for SMTP server.(no default)portSMTP server port to use for email
notification.25serverSMTP server hostname to use for email
notifications.localhosttimeoutSMTP server connection timeout. (requires
python-2.6)10use\_sslUse ssl for smtp connection.falseuse\_tlsUse
SSL/TLS to send notifications over SMTP.falseuserUsername for SMTP
server.(no default)

### \[sqlite\]

extensionsPaths to sqlite extensions, relative to Trac environment\'s
directory or absolute. ( *since 0.12* )(no default)

### \[svn\]

branchesComma separated list of paths categorized as branches. If a path
ends with \'\*\', then all the directory entries found below that path
will be included. Example: /trunk, /branches/\*, /projectAlpha/trunk,
/sandbox/\*trunk, branches/\*tagsComma separated list of paths
categorized as tags. If a path ends with \'\*\', then all the directory
entries found below that path will be included. Example: /tags/\*,
/projectAlpha/tags/A-1.0, /projectAlpha/tags/A-v1.1tags/\*

### \[svn:externals\]

The [TracBrowser](TracBrowser.html) for Subversion can interpret the
svn:externals property of folders. By default, it only turns the URLs
into links as Trac can\'t browse remote repositories.

However, if you have another Trac instance (or an other repository
browser like [​ViewVC](http://www.viewvc.org/) ) configured to browse
the target repository, then you can instruct Trac which other repository
browser to use for which external URL. This mapping is done in the
\[svn:externals\] section of the [TracIni](TracIni.html) .

Example:

\[svn:externals\] 1 = svn://server/repos1
http://trac/proj1/browser/\$path?rev=\$rev 2 = svn://server/repos2
http://trac/proj2/browser/\$path?rev=\$rev 3 =
http://theirserver.org/svn/eng-soft
http://ourserver/viewvc/svn/\$path/?pathrev=25914 4 =
svn://anotherserver.com/tools\_repository
http://ourserver/tracs/tools/browser/\$path?rev=\$rev

With the above, the
svn://anotherserver.com/tools\_repository/tags/1.1/tools external will
be mapped to http://ourserver/tracs/tools/browser/tags/1.1/tools?rev=
(and rev will be set to the appropriate revision number if the external
additionally specifies a revision, see the [​SVN Book on
externals](http://svnbook.red-bean.com/en/1.4/svn.advanced.externals.html)
for more details).

Note that the number used as a key in the above section is purely used
as a place holder, as the URLs themselves can\'t be used as a key due to
various limitations in the configuration file parser.

Finally, the relative URLs introduced in [​Subversion
1.5](http://subversion.apache.org/docs/release-notes/1.5.html#externals)
are not yet supported.

( *since 0.11* )

### \[tags\]

cloud\_caseless\_sortWhether the tag cloud should be sorted
case-sensitive.falsecloud\_mincountInteger threshold to hide tags with
smaller count.1default\_formatSet the default format for the handler of
the /tags domain. \|\| oldlist (default value) \|\| The original format
with a bulleted-list of \"linked-id description (tags)\" \|\| \|\|
compact \|\| bulleted-list of \"linked-description\" \|\| \|\| table
\|\| table\... (see corresponding column option)
\|\|oldlistdefault\_table\_colsSelect columns and order for table format
using a \"\|\"-separated list of column names. Supported columns: realm,
id, description, tagsid\|description\|tagsexclude\_realmsComma-separated
list of realms to exclude from tags queries by default, unless
specifically included using \"realm:realm-name\" in a query.(no
default)ignore\_closed\_ticketsDo not collect tags from closed
tickets.truelisttagged\_default\_formatSet the default format for the
handler of the /tags domain. \|\| oldlist (default value) \|\| The
original format with a bulleted-list of \"linked-id description (tags)\"
\|\| \|\| compact \|\| bulleted-list of \"linked-description\" \|\| \|\|
table \|\| table\... (see corresponding column option)
\|\|oldlistlisttagged\_default\_table\_colsSelect columns and order for
table format using a \"\|\"-separated list of column names. Supported
columns: realm, id, description,
tagsid\|description\|tagslisttagged\_exclude\_realmsComma-separated list
of realms to exclude from tags queries by default, unless specifically
included using \"realm:realm-name\" in a query.(no
default)listtagged\_items\_per\_pageNumber of tagged resources displayed
per page in tag queries, by
default100query\_exclude\_wiki\_templatesWhether tagged wiki page
templates should be queried.truerevisable\_realmsComma-separated list of
realms requiring tag change history.wikiticket\_fieldsList of ticket
fields to expose as tags.keywordswiki\_page\_linkLink a tag to the wiki
page with same name, if it exists.true

### \[theme\]

enable\_cssEnable or disable custom CSS from theme.falsethemeThe theme
to use to style this Trac.default

### \[ticket\]

commit\_ticket\_update\_check\_permsCheck that the committer has
permission to perform the requested operations on the referenced
tickets. This requires that the user names be the same for Trac and
repository operations.truecommit\_ticket\_update\_commands.closeCommands
that close tickets, as a space-separated list.close closed closes fix
fixed fixescommit\_ticket\_update\_commands.refsCommands that add a
reference, as a space-separated list. If set to the special value
\<ALL\>, all tickets referenced by the message will get a reference to
the changeset.addresses re references refs
seecommit\_ticket\_update\_envelopeRequire commands to be enclosed in an
envelope. Must be empty or contain two characters. For example, if set
to \"\[\]\", then commands must be in the form of \[closes
[\#4](http://trac.sasview.org/ticket/4 "defect: Clean up warnings in C/C++ code (closed: wontfix)")
\].(no default)commit\_ticket\_update\_notifySend ticket change
notification when updating a ticket.truedefault\_ccDefault cc: list for
newly created tickets.(no default)default\_componentDefault component
for newly created tickets.(no default)default\_descriptionDefault
description for newly created tickets.(no
default)default\_keywordsDefault keywords for newly created tickets.(no
default)default\_milestoneDefault milestone for newly created
tickets.(no default)default\_ownerDefault owner for newly created
tickets.\< default \>default\_priorityDefault priority for newly created
tickets.majordefault\_resolutionDefault resolution for resolving
(closing) tickets ( *since 0.11* ).fixeddefault\_severityDefault
severity for newly created tickets.(no default)default\_summaryDefault
summary (title) for newly created tickets.(no
default)default\_typeDefault type for newly created tickets ( *since
0.9* ).defectdefault\_versionDefault version for newly created
tickets.(no default)max\_comment\_sizeDon\'t accept tickets with a too
big comment. ( *since 0.11.2* )262144max\_description\_sizeDon\'t accept
tickets with a too big description. ( *since 0.11*
).262144preserve\_newlinesWhether Wiki formatter should respect the new
lines present in the Wiki text. If set to \'default\', this is
equivalent to \'yes\' for new environments but keeps the old behavior
for upgraded environments (i.e. \'no\'). ( *since 0.11*
).defaultrestrict\_ownerMake the owner field of tickets use a drop-down
menu. Be sure to understand the performance implications before
activating this option. See [Assign-to as Drop-Down
List](http://trac.sasview.org/wiki/TracTickets#Assign-toasDrop-DownList)
. Please note that e-mail addresses are **not** obfuscated in the
resulting drop-down menu, so this option should not be used if e-mail
addresses must remain protected. ( *since 0.9* )falseworkflowOrdered
list of workflow controllers to use for ticket actions ( *since 0.11*
).ConfigurableTicketWorkflow

### \[ticket-custom\]

In this section, you can define additional fields for tickets. See
[TracTicketsCustomFields](TracTicketsCustomFields.html) for more
details.

### \[ticket-workflow\]

The workflow for tickets is controlled by plugins. By default, there\'s
only a ConfigurableTicketWorkflow component in charge. That component
allows the workflow to be configured via this section in the trac.ini
file. See [TracWorkflow](TracWorkflow.html) for more details.

( *since 0.11* )

### \[timeline\]

abbreviated\_messagesWhether wiki-formatted event messages should be
truncated or not. This only affects the default rendering, and can be
overriden by specific event providers, see their own documentation. (
*Since 0.11* )truechangeset\_collapse\_eventsWhether consecutive
changesets from the same author having exactly the same message should
be presented as one event. That event will link to the range of
changesets in the log view. ( *since 0.11*
)falsechangeset\_long\_messagesWhether wiki-formatted changeset messages
should be multiline or not. If this option is not specified or is false
and wiki\_format\_messages is set to true, changeset messages will be
single line only, losing some formatting (bullet points,
etc).falsechangeset\_show\_filesNumber of files to show (-1 for
unlimited, 0 to disable). This can also be location, for showing the
common prefix for the changed files. (since
0.11).0default\_daysbackDefault number of days displayed in the
Timeline, in days. ( *since 0.9.* )30max\_daysbackMaximum number of days
(-1 for unlimited) displayable in the Timeline. ( *since 0.11*
)90newticket\_formatterWhich formatter flavor (e.g. \'html\' or
\'oneliner\') should be used when presenting the description for new
tickets. If \'oneliner\', the \[timeline\] abbreviated\_messages option
applies. ( *since 0.11* ).onelinerticket\_show\_detailsEnable the
display of all ticket changes in the timeline, not only open / close
operations ( *since 0.9* ).false

### \[trac\]

auth\_cookie\_lifetimeLifetime of the authentication cookie, in seconds.
This value determines how long the browser will cache authentication
information, and therefore, after how much inactivity a user will have
to log in again. The default value of 0 makes the cookie expire at the
end of the browsing session. ( *since 0.12* )0auth\_cookie\_pathPath for
the authentication cookie. Set this to the common base path of several
Trac instances if you want them to share the cookie. ( *since 0.12* )(no
default)authz\_fileThe path to the Subversion [​authorization (authz)
file](http://svnbook.red-bean.com/en/1.5/svn.serverconfig.pathbasedauthz.html)
. To enable authz permission checking, the AuthzSourcePolicy permission
policy must be added to \[trac\] permission\_policies.(no
default)authz\_module\_nameThe module prefix used in the authz\_file for
the default repository. If left empty, the global section is used.(no
default)auto\_preview\_timeoutInactivity timeout in seconds after which
the automatic wiki preview triggers an update. This option can contain
floating-point values. The lower the setting, the more requests will be
made to the server. Set this to 0 to disable automatic preview. The
default is 2.0 seconds. ( *since 0.12* )2.0auto\_reloadAutomatically
reload template files after modification.falsebackup\_dirDatabase backup
locationdbbase\_urlReference URL for the Trac deployment. This is the
base URL that will be used when producing documents that will be used
outside of the web browsing context, like for example when inserting
URLs pointing to Trac resources in notification e-mails.(no
default)check\_auth\_ipWhether the IP address of the user should be
checked for authentication ( *since 0.9* ).falsedatabaseDatabase
connection [string](TracEnvironment.html) for this
projectsqlite:db/trac.dbdebug\_sqlShow the SQL queries in the Trac log,
at DEBUG level. *(Since 0.11.5)* falsedefault\_charsetCharset to be used
when in doubt.utf-8default\_date\_formatThe date format. Valid options
are \'iso8601\' for selecting ISO 8601 format, or leave it empty which
means the default date format will be inferred from the browser\'s
default language. ( *since 1.0* )(no
default)default\_dateinfo\_formatThe date information format. Valid
options are \'relative\' for displaying relative format and \'absolute\'
for displaying absolute format. ( *since 1.0*
)relativedefault\_handlerName of the component that handles requests to
the base URL. Options include TimelineModule, RoadmapModule,
BrowserModule, QueryModule, ReportModule, TicketModule and WikiModule.
The default is WikiModule. ( *since 0.9* )WikiModuledefault\_languageThe
preferred language to use if no user preference has been set. ( *since
0.12.1* )(no default)default\_timezoneThe default timezone to use(no
default)genshi\_cache\_sizeThe maximum number of templates that the
template loader will cache in memory. The default value is 128. You may
want to choose a higher value if your site uses a larger number of
templates, and you have enough memory to spare, or you can reduce it if
you are short on memory.128htdocs\_locationBase URL for serving the core
static resources below /chrome/common/. It can be left empty, and Trac
will simply serve those resources itself. Advanced users can use this
together with [trac-admin \... deploy \<deploydir\>](TracAdmin.html) to
allow serving the static resources for Trac directly from the web
server. Note however that this only applies to the
\<deploydir\>/htdocs/common directory, the other deployed resources
(i.e. those from plugins) will not be made available this way and
additional rewrite rules will be needed in the web server.(no
default)ignore\_auth\_caseWhether login names should be converted to
lower case ( *since 0.9* ).falsejquery\_locationLocation of the jQuery
JavaScript library (version 1.7.2). An empty value loads jQuery from the
copy bundled with Trac. Alternatively, jQuery could be loaded from a
CDN, for example:
[​http://code.jquery.com/jquery-1.7.2.min.js](http://code.jquery.com/jquery-1.7.2.min.js)
,
[​http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.7.2.min.js](http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.7.2.min.js)
or
[​https://ajax.googleapis.com/ajax/libs/jquery/1.7.2/jquery.min.js](https://ajax.googleapis.com/ajax/libs/jquery/1.7.2/jquery.min.js)
. ( *since 1.0* )(no default)jquery\_ui\_locationLocation of the jQuery
UI JavaScript library (version 1.8.21). An empty value loads jQuery UI
from the copy bundled with Trac. Alternatively, jQuery UI could be
loaded from a CDN, for example:
[​https://ajax.googleapis.com/ajax/libs/jqueryui/1.8.21/jquery-ui.min.js](https://ajax.googleapis.com/ajax/libs/jqueryui/1.8.21/jquery-ui.min.js)
or
[​http://ajax.aspnetcdn.com/ajax/jquery.ui/1.8.21/jquery-ui.min.js](http://ajax.aspnetcdn.com/ajax/jquery.ui/1.8.21/jquery-ui.min.js)
. ( *since 1.0* )(no default)jquery\_ui\_theme\_locationLocation of the
theme to be used with the jQuery UI JavaScript library (version 1.8.21).
An empty value loads the custom Trac jQuery UI theme from the copy
bundled with Trac. Alternatively, a jQuery UI theme could be loaded from
a CDN, for example:
[​https://ajax.googleapis.com/ajax/libs/jqueryui/1.8.21/themes/start/jquery-ui.css](https://ajax.googleapis.com/ajax/libs/jqueryui/1.8.21/themes/start/jquery-ui.css)
or
[​http://ajax.aspnetcdn.com/ajax/jquery.ui/1.8.21/themes/start/jquery-ui.css](http://ajax.aspnetcdn.com/ajax/jquery.ui/1.8.21/themes/start/jquery-ui.css)
. ( *since 1.0* )(no default)mainnavOrder of the items to display in the
mainnav navigation bar, listed by IDs. See also
[TracNavigation](TracNavigation.html) .wiki, timeline, roadmap, browser,
tickets, newticket, searchmetanavOrder of the items to display in the
metanav navigation bar, listed by IDs. See also
[TracNavigation](TracNavigation.html) .login, logout, prefs, help,
aboutmysqldump\_pathLocation of mysqldump for MySQL database
backupsmysqldumpnever\_obfuscate\_mailtoNever obfuscate mailto: links
explicitly written in the wiki, even if show\_email\_addresses is false
or the user has not the EMAIL\_VIEW permission ( *since 0.11.6*
).falsepermission\_policiesList of components implementing
IPermissionPolicy, in the order in which they will be applied. These
components manage fine-grained access control to Trac resources.
Defaults to the [DefaultPermissionPolicy?](DefaultPermissionPolicy.html)
(pre-0.11 behavior) and
[LegacyAttachmentPolicy?](LegacyAttachmentPolicy.html) (map
ATTACHMENT\_\* permissions to realm specific
ones)DefaultPermissionPolicy,
LegacyAttachmentPolicypermission\_storeName of the component
implementing IPermissionStore, which is used for managing user and group
permissions.DefaultPermissionStorepg\_dump\_pathLocation of pg\_dump for
Postgres database backupspg\_dumprepository\_dirPath to the default
repository. This can also be a relative path ( *since 0.11* ). This
option is deprecated, and repositories should be defined in the
[repositories](http://trac.sasview.org/wiki/TracIni#repositories-section)
section, or using the \"Repositories\" admin panel. ( *since 0.12* )(no
default)repository\_sync\_per\_requestList of repositories that should
be synchronized on every page request. Leave this option empty if you
have set up post-commit hooks calling trac-admin \$ENV changeset added
on all your repositories (recommended). Otherwise, set it to a
comma-separated list of repository names. Note that this will negatively
affect performance, and will prevent changeset listeners from receiving
events from the repositories specified here. The default is to
synchronize the default repository, for backward compatibility. ( *since
0.12* )(default)repository\_typeDefault repository connector type. (
*since 0.10* ) This is also used as the default repository type for
repositories defined in [TracIni\#repositories-section
repositories](http://trac.sasview.org/wiki/TracIni#repositories-section%20repositories)
or using the \"Repositories\" admin panel. ( *since 0.12*
)svnrequest\_filtersOrdered list of filters to apply to all requests (
*since 0.10* ).(no default)resizable\_textareasMake \<textarea\> fields
resizable. Requires JavaScript. ( *since 0.12*
)truesecure\_cookiesRestrict cookies to HTTPS connections. When true,
set the secure flag on all cookies so that they are only sent to the
server on HTTPS connections. Use this if your Trac instance is only
accessible through HTTPS. ( *since 0.11.2*
)falseshow\_email\_addressesShow email addresses instead of usernames.
If false, we obfuscate email addresses. ( *since 0.11*
)falseshow\_ip\_addressesShow IP addresses for resource edits (e.g.
wiki). ( *since 0.11.3* )falsetimeoutTimeout value for database
connection, in seconds. Use \'0\' to specify *no timeout* . *(Since
0.11)* 20use\_base\_url\_for\_redirectOptionally use \[trac\] base\_url
for redirects. In some configurations, usually involving running Trac
behind a HTTP proxy, Trac can\'t automatically reconstruct the URL that
is used to access it. You may need to use this option to force Trac to
use the base\_url setting also for redirects. This introduces the
obvious limitation that this environment will only be usable when
accessible from that URL, as redirects are frequently used. *(since
0.10.5)* falseuse\_xsendfileWhen true, send a X-Sendfile header and no
content when sending files from the filesystem, so that the web server
handles the content. This requires a web server that knows how to handle
such a header, like Apache with mod\_xsendfile or lighttpd. ( *since
1.0* )false

### \[tracmath\]

cache\_dirThe directory that will be used to cache the generated images.
If not given as an absolute path, the path will be relative to the Trac
environment\'s directory.tmcachegs\_cmdFull path to the gs program
(including the filename)./usr/bin/gsinvalid\_commands\\newcommand,
\\providecommand, \\renewcommand, \\input, \\def, \\edef, \\gdef,
\\xdef, \\loop, \\csname, \\catcode, \\output, \\everycr, \\everypar,
\\everymath, \\everyhbox, \\everyvbox, \\everyjob, \\openin, \\read,
\\openout, \\write, \^\^max\_pngThe maximum number of files that the
cache should contain.500pdflatex\_cmdFull path to the pdflatex program
(including the filename)./usr/bin/pdflatexpng\_resolutionPNG resolution
when rendering.110use\_dollarsShould support for dollar wiki syntax be
enabled.false

### \[tracwysiwyg\]

templatesList of template names that the plugin will show a WYSIWYG
editor on each [TracWiki](TracWiki.html) textarea. The plugin shows on
all pages by default.(no default)wysiwyg\_stylesheetsAdd stylesheets to
the WYSIWYG editor(no default)

### \[versioncontrol\]

allowed\_repository\_dir\_prefixesComma-separated list of allowed
prefixes for repository directories when adding and editing repositories
in the repository admin panel. If the list is empty, all repository
directories are allowed. ( *since 0.12.1* )(no default)

### \[wiki\]

ignore\_missing\_pagesEnable/disable highlighting
[CamelCase](CamelCase.html) links to missing pages ( *since 0.9*
).falsemax\_sizeMaximum allowed wiki page size in bytes. ( *since
0.11.2* )262144render\_unsafe\_contentEnable/disable the use of unsafe
HTML tags such as \<script\> or \<embed\> with the HTML
[WikiProcessor](WikiProcessors.html) ( *since 0.10.4* ). For public
sites where anonymous users can edit the wiki it is recommended to leave
this option disabled (which is the default).falsesafe\_schemesList of
URI schemes considered \"safe\", that will be rendered as external links
even if \[wiki\] render\_unsafe\_content is false. ( *since 0.11.8*
)cvs, file, ftp, git, irc, http, https, news, sftp, smb, ssh, svn,
svn+sshsplit\_page\_namesEnable/disable splitting the
[WikiPageNames](WikiPageNames.html) with space characters ( *since 0.10*
).false

### \[wikiextras\]

done\_phrasesAnalogous to FIXME-phrases, but presentation is less
eye-catching.DONE, DEBUGGED, FIXED, REVIEWEDfixme\_phrasesA list of
attentional phrases or single words, separated by comma (,) that will be
highlighted to catch attention. Any delimiter ():\<\> adjacent to a
phrase will not be presented. (i.e. do not include any of these
delimiters in this list). This makes it possible to naturally write, for
example, FIXME: in a wiki text, but view the phrase highlighted without
the colon (:) which would not look natural. Use the ShowPhrases macro to
show a list of currently defined phrases.BUG, FIXMEicon\_limitTo prevent
exhaustive network traffic, limit the maximum number of icons generated
by the macro Icon. Set to 0 for unlimited number of icons (this will
produce exhaustive network traffic---you have been
warned!)32lbox\_widthWidth of left aligned boxes (defaults to
rbox\_width).300rbox\_widthWidth of right aligned
boxes.300shadowless\_boxesUse shadowless boxes.falseshadowless\_iconsUse
shadowless icons.falseshowicons\_limitTo prevent exhaustive network
traffic, limit the maximum number of icons generated by the macro
ShowIcons. Set to 0 for unlimited number of icons (this will produce
exhaustive network traffic---you have been
warned!)96todo\_phrasesAnalogous to FIXME-phrases, but presentation is
less eye-catching.REVIEW, TODOwide\_tocRight aligned boxes with table of
contents, produced by the PageOutline macro, are either as wide as
ordinary right aligned boxes (true) or narrow (false).false

### \[wikiextras-custom-phrases\]

Custom phrases are configurable by providing associations between a CSS
class and the list of phrases separated by comma.

Example:

\[wikiextras-custom-phrases\] nice = NICE, COOL

### \[wikiextras-smileys\]

The set of smileys is configurable by providing associations between
icon names and wiki keywords. A default set of icons and keywords is
defined, which can be revoked one-by-one (\_remove) or all at once
(\_remove\_defaults).

Example:

\[wikiextras-smileys\] \_remove\_defaults = true \_remove = :-( :(
smiley = :-) :) smiley-wink = ;-) ;) clock = (CLOCK) (TIME)
calendar-month = (CALENDAR) (DATE) chart = (CHART) document-excel =
(EXCEL) document-word = (WORD) eye = (EYE) new = (NEW) tick = (TICK)

Keywords are space-separated!

A smiley can also be removed by associating its icon with nothing:

smiley =

Use the ShowSmileys macro to find out the current set of icons and
keywords.

\_removeSpace-separated(!) list of keywords that shall not be
interpreted as smileys (even if defined in this section).(no
default)\_remove\_defaultsSet to true to remove all default
smileys.false

### \[wikiextras-symbols\]

The set of symbols is configurable by providing associations between
symbols and wiki keywords. A default set of symbols and keywords is
defined, which can be revoked one-by-one (\_remove) or all at once
(\_remove\_defaults).

Example:

\[wikiextras-symbols\] \_remove\_defaults = true \_remove = \<- -\>
&laquo; = \<\< &raquo; = \>\> &sum; = (SUM) &hearts; = \<3

Keywords are space-separated!

A symbol can also be removed by associating it with no keyword:

&larr; =

Use the ShowSymbols macro to find out the current set of symbols and
keywords.

\_removeSpace-separated(!) list of keywords that shall not be
interpreted as symbols (even if defined in this section).(no
default)\_remove\_defaultsSet to true to remove all default
symbols.false

------------------------------------------------------------------------

See also: [TracGuide](TracGuide.html) , [TracAdmin](TracAdmin.html) ,
[TracEnvironment](TracEnvironment.html)
