The Trac Configuration File
===========================

> *\[Note To Editors\] Please discuss documentation changes in the
> [\#Discussion](TracIni#Discussion) section. Even better, send us
> [documentation patches?](TracDev_SubmittingPatches) against the* code
> *(i.e. where the configuration entries are documented), either on
> Trac-dev or on new tickets.*

Table of Contents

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

1.  [The Trac Configuration File](#TheTracConfigurationFile)
    1.  [Global Configuration](#GlobalConfiguration)
    2.  [Reference for settings](#Referenceforsettings)

Trac configuration is done by editing the **`      trac.ini     `**
config file, located in `     <projectenv>/conf/trac.ini    ` . Changes
to the configuration are usually reflected immediately, though changes
to the `     [components]    ` or `     [logging]    ` sections will
require restarting the web server. You may also need to restart the web
server after creating a global configuration file when none was
previously present.

The `     trac.ini    ` configuration file and its parent directory
should be writable by the web server, as Trac currently relies on the
possibility to trigger a complete environment reload to flush its
caches.

Global Configuration
--------------------

In versions prior to 0.11, the global configuration was by default
located in `     $prefix/share/trac/conf/trac.ini    ` or
/etc/trac/trac.ini, depending on the distribution. If you\'re upgrading,
you may want to specify that file to inherit from. Literally, when
you\'re upgrading to 0.11, you have to add an `     [inherit]    `
section to your project\'s `     trac.ini    ` file. Additionally, you
have to move your customized templates and common images from
`     $prefix/share/trac/...    ` to the new location.

Global options will be merged with the environment-specific options,
where local options override global options. The options file is
specified as follows:

    [inherit]
    file = /path/to/global/trac.ini

Multiple files can be specified using a comma-separated list.

Note that you can also specify a global option file when creating a new
project, by adding the option
`     --inherit=/path/to/global/trac.ini    ` to
[trac-admin](TracAdmin#initenv) \'s `     initenv    ` command. If you
do not do this but nevertheless intend to use a global option file with
your new environment, you will have to go through the newly generated
`     conf/trac.ini    ` file and delete the entries that will otherwise
override those set in the global file.

There are two more entries in the
[\[inherit\]](http://trac.sasview.org/wiki/TracIni#inherit-section)
section, `     templates_dir    ` for sharing global templates and
`     plugins_dir    ` , for sharing plugins. Those entries can
themselves be specified in the shared configuration file, and in fact,
configuration files can even be chained if you specify another
`     [inherit] file    ` there.

Note that the templates found in the `     templates/    ` directory of
the [TracEnvironment](TracEnvironment) have precedence over those found
in `     [inherit] templates_dir    ` . In turn, the latter have
precedence over the installed templates, so be careful about what you
put there, notably if you override a default template be sure to refresh
your modifications when you upgrade to a new version of Trac (the
preferred way to perform
[TracInterfaceCustomization](TracInterfaceCustomization) being still to
write a custom plugin doing an appropriate
`     ITemplateStreamFilter    ` transformation).

Reference for settings
----------------------

This is a brief reference of available configuration options, and their
default settings.

### `     [account-manager]    `

+-----------------------+-----------------------+-----------------------+
| `       account_chang | List of email         | (no default)          |
| es_notify_addresses   | addresses that get    |                       |
|     `                 | notified of user      |                       |
|                       | changes, ie, new      |                       |
|                       | user, password change |                       |
|                       | and delete user.      |                       |
+-----------------------+-----------------------+-----------------------+
| `       allow_delete_ | Allow users to delete | `       true      `   |
| account      `        | their own account.    |                       |
+-----------------------+-----------------------+-----------------------+
| `       authenticatio | URL of the HTTP       | (no default)          |
| n_url      `          | authentication        |                       |
|                       | service               |                       |
+-----------------------+-----------------------+-----------------------+
| `       cookie_refres | Persistent sessions   | `       10      `     |
| h_pct      `          | randomly get a new    |                       |
|                       | session cookie ID     |                       |
|                       | with likelihood in    |                       |
|                       | percent per work hour |                       |
|                       | given here (zero      |                       |
|                       | equals to never) to   |                       |
|                       | decrease              |                       |
|                       | vulnerability of      |                       |
|                       | long-lasting          |                       |
|                       | sessions.             |                       |
+-----------------------+-----------------------+-----------------------+
| `       db_htdigest_r | Realm to select       | (no default)          |
| ealm      `           | relevant htdigest db  |                       |
|                       | entries               |                       |
+-----------------------+-----------------------+-----------------------+
| `       db_htpasswd_h | Default hash type of  | `       crypt      `  |
| ash_type      `       | new/updated passwords |                       |
+-----------------------+-----------------------+-----------------------+
| `       environ_auth_ | Whether environment   | `       true      `   |
| overwrite      `      | variable REMOTE\_USER |                       |
|                       | should get            |                       |
|                       | overwritten after     |                       |
|                       | processing login form |                       |
|                       | input. Otherwise it   |                       |
|                       | will only be set, if  |                       |
|                       | unset at the time of  |                       |
|                       | authentication.       |                       |
+-----------------------+-----------------------+-----------------------+
| `       force_passwd_ | Force the user to     | `       true      `   |
| change      `         | change password when  |                       |
|                       | it\'s reset.          |                       |
+-----------------------+-----------------------+-----------------------+
| `       generated_pas | Length of the         | `       8      `      |
| sword_length      `   | randomly-generated    |                       |
|                       | passwords created     |                       |
|                       | when resetting the    |                       |
|                       | password for an       |                       |
|                       | account.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       hash_method   | IPasswordHashMethod   | `       HtDigestHashM |
|     `                 | used to create        | ethod      `          |
|                       | new/updated passwords |                       |
+-----------------------+-----------------------+-----------------------+
| `       htdigest_file | Path relative to Trac | (no default)          |
|       `               | environment or full   |                       |
|                       | host machine path to  |                       |
|                       | password file         |                       |
+-----------------------+-----------------------+-----------------------+
| `       htdigest_real | Realm to select       | (no default)          |
| m      `              | relevant htdigest     |                       |
|                       | file entries          |                       |
+-----------------------+-----------------------+-----------------------+
| `       htpasswd_file | Path relative to Trac | (no default)          |
|       `               | environment or full   |                       |
|                       | host machine path to  |                       |
|                       | password file         |                       |
+-----------------------+-----------------------+-----------------------+
| `       htpasswd_hash | Default hash type of  | `       crypt      `  |
| _type      `          | new/updated passwords |                       |
+-----------------------+-----------------------+-----------------------+
| `       login_opt_lis | Set to True, to       | `       false      `  |
| t      `              | switch login page     |                       |
|                       | style showing         |                       |
|                       | alternative actions   |                       |
|                       | in a single listing   |                       |
|                       | together.             |                       |
+-----------------------+-----------------------+-----------------------+
| `       password_form | Legacy option,        | (no default)          |
| at      `             | deprecated since      |                       |
|                       | acct\_mgr-0.1.2       |                       |
+-----------------------+-----------------------+-----------------------+
| `       password_stor | Ordered list of       | (no default)          |
| e      `              | password stores,      |                       |
|                       | queried in turn.      |                       |
+-----------------------+-----------------------+-----------------------+
| `       persistent_se | Allow the user to be  | `       false      `  |
| ssions      `         | remembered across     |                       |
|                       | sessions without      |                       |
|                       | needing to            |                       |
|                       | re-authenticate. This |                       |
|                       | is, user checks a     |                       |
|                       | \"Remember Me\"       |                       |
|                       | checkbox and, next    |                       |
|                       | time he visits the    |                       |
|                       | site, he\'ll be       |                       |
|                       | remembered.           |                       |
+-----------------------+-----------------------+-----------------------+
| `       refresh_passw | Re-set passwords on   | `       false      `  |
| d      `              | successful            |                       |
|                       | authentication. This  |                       |
|                       | is most useful to     |                       |
|                       | move users to a new   |                       |
|                       | password store or     |                       |
|                       | enforce new store     |                       |
|                       | configuration (i.e.   |                       |
|                       | changed hash type),   |                       |
|                       | but should be         |                       |
|                       | disabled/unset        |                       |
|                       | otherwise.            |                       |
+-----------------------+-----------------------+-----------------------+
| `       register_chec | Ordered list of       | `       BasicCheck, E |
| k      `              | IAccountRegistrationI | mailCheck, BotTrapChe |
|                       | nspector\'s           | ck, RegExpCheck,      |
|                       | to use for            |              Username |
|                       | registration checks.  | PermCheck      `      |
+-----------------------+-----------------------+-----------------------+
| `       reset_passwor | Set to False, if      | `       true      `   |
| d      `              | there is no email     |                       |
|                       | system setup.         |                       |
+-----------------------+-----------------------+-----------------------+
| `       username_char | Always exclude some   | `       :[]      `    |
| _blacklist      `     | special characters    |                       |
|                       | from usernames. This  |                       |
|                       | is enforced upon new  |                       |
|                       | user registration.    |                       |
+-----------------------+-----------------------+-----------------------+
| `       verify_email  | Verify the email      | `       true      `   |
|      `                | address of Trac       |                       |
|                       | users.                |                       |
+-----------------------+-----------------------+-----------------------+

### `     [announcer]    `

+-----------------------+-----------------------+-----------------------+
| `       always_notify | The                   | `       true      `   |
| _cc      `            | always\_notify\_cc    |                       |
|                       | will notify users in  |                       |
|                       | the cc field by       |                       |
|                       | default when a ticket |                       |
|                       | is modified.          |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | Comma-separated list  | `       email      `  |
| _cc_distributor       | of distributors to    |                       |
| `                     | send the message to   |                       |
|                       | by default. ex.       |                       |
|                       | email, xmpp           |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | Whether or not to     | `       true      `   |
| _component_owner      | notify the owner of   |                       |
|  `                    | the ticket\'s         |                       |
|                       | component. The user   |                       |
|                       | can override this     |                       |
|                       | setting in their      |                       |
|                       | preferences.          |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | Comma-separated list  | `       email      `  |
| _component_owner_dist | of distributors to    |                       |
| ributor      `        | send the message to   |                       |
|                       | by default. ex.       |                       |
|                       | email, xmpp           |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | The                   | `       true      `   |
| _custom_cc      `     | always\_notify\_custo |                       |
|                       | m\_cc                 |                       |
|                       | will notify the users |                       |
|                       | in the custom cc      |                       |
|                       | field by default when |                       |
|                       | a ticket is modified. |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | Comma-separated list  | `       email      `  |
| _custom_cc_distributo | of distributors to    |                       |
| r      `              | send the message to   |                       |
|                       | by default. ex.       |                       |
|                       | email, xmpp           |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | The                   | `       true      `   |
| _owner      `         | always\_notify\_owner |                       |
|                       | option mimics the     |                       |
|                       | option of the same    |                       |
|                       | name in the           |                       |
|                       | notification section, |                       |
|                       | except users can      |                       |
|                       | override it in their  |                       |
|                       | preferences.          |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | Comma-separated list  | `       email      `  |
| _owner_distributor    | of distributors to    |                       |
|    `                  | send the message to   |                       |
|                       | by default. ex.       |                       |
|                       | email, xmpp           |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | The                   | `       true      `   |
| _reporter      `      | always\_notify\_repor |                       |
|                       | ter                   |                       |
|                       | will notify the       |                       |
|                       | ticket reporter when  |                       |
|                       | a ticket is modified  |                       |
|                       | by default.           |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | Comma-separated list  | `       email      `  |
| _reporter_distributor | of distributors to    |                       |
|       `               | send the message to   |                       |
|                       | by default. ex.       |                       |
|                       | email, xmpp           |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | Sent user account     | `       true      `   |
| _user_admins      `   | notification to admin |                       |
|                       | users per default, so |                       |
|                       | they may opt-out      |                       |
|                       | individually instead  |                       |
|                       | of requiring everyone |                       |
|                       | to opt-in.            |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | Comma-separated list  | `       email      `  |
| _user_admins_distribu | of distributors to    |                       |
| tor      `            | send the message to   |                       |
|                       | by default. ex.       |                       |
|                       | email, xmpp           |                       |
+-----------------------+-----------------------+-----------------------+
| `       ctxtnav_names | Text of context       | `       Watch This, U |
|       `               | navigation entries.   | nwatch This      `    |
|                       | An empty list removes |                       |
|                       | them from the context |                       |
|                       | navigation bar.       |                       |
+-----------------------+-----------------------+-----------------------+
| `       custom_cc_fie | Field names that      | (no default)          |
| lds      `            | contain users that    |                       |
|                       | should be notified on |                       |
|                       | ticket changes        |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_email | The default mime type | `       text/plain    |
| _format      `        | of the email          |    `                  |
|                       | notifications. This   |                       |
|                       | can be overridden on  |                       |
|                       | a per user basis      |                       |
|                       | through the announcer |                       |
|                       | preferences panel.    |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_address |                       | `       SpecifiedEmai |
| _resolvers      `     |                       | lResolver, SessionEma |
|                       |                       | ilResolver, DefaultDo |
|                       |                       | mainEmailResolver     |
|                       |                       |   `                   |
+-----------------------+-----------------------+-----------------------+
| `       email_always_ | Email addresses       | (no default)          |
| bcc      `            | specified here will   |                       |
|                       | always be bcc\'d on   |                       |
|                       | all announcements.    |                       |
|                       | This setting is       |                       |
|                       | dangerous if          |                       |
|                       | accountmanager is     |                       |
|                       | present.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_always_ | Email addresses       | (no default)          |
| cc      `             | specified here will   |                       |
|                       | always be cc\'d on    |                       |
|                       | all announcements.    |                       |
|                       | This setting is       |                       |
|                       | dangerous if          |                       |
|                       | accountmanager is     |                       |
|                       | present.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_crypto  | Enable                | (no default)          |
|      `                | cryptographically     |                       |
|                       | operation on email    |                       |
|                       | msg body. Empty       |                       |
|                       | string, the default   |                       |
|                       | for unset, disables   |                       |
|                       | all crypto            |                       |
|                       | operations. Valid     |                       |
|                       | values are: sign sign |                       |
|                       | msg body with given   |                       |
|                       | privkey encrypt       |                       |
|                       | encrypt msg body with |                       |
|                       | pubkeys of all        |                       |
|                       | recipients            |                       |
|                       | sign,encrypt sign,    |                       |
|                       | than encrypt msg body |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_default | Default host/domain   | (no default)          |
| _domain      `        | to append to address  |                       |
|                       | that do not specify   |                       |
|                       | one                   |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_enabled | Enable email          | `       true      `   |
|       `               | notification.         |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_from    | Sender address to use | `       trac@localhos |
|    `                  | in notification       | t      `              |
|                       | emails.               |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_from_na | Sender name to use in | (no default)          |
| me      `             | notification emails.  |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_replyto | Reply-To address to   | `       trac@localhos |
|       `               | use in notification   | t      `              |
|                       | emails.               |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_sender  | Name of the component | `       SmtpEmailSend |
|      `                | implementing          | er      `             |
|                       | `       IEmailSender  |                       |
|                       |      `                |                       |
|                       | . This component is   |                       |
|                       | used by the announcer |                       |
|                       | system to send        |                       |
|                       | emails. Currently,    |                       |
|                       | `       SmtpEmailSend |                       |
|                       | er      `             |                       |
|                       | and                   |                       |
|                       | `       SendmailEmail |                       |
|                       | Sender      `         |                       |
|                       | are provided.         |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_subject | Text to prepend to    | `       __default__   |
| _prefix      `        | subject line of       |     `                 |
|                       | notification emails.  |                       |
|                       | If the setting is not |                       |
|                       | defined, then the     |                       |
|                       | \[\$project\_name\]   |                       |
|                       | prefix. If no prefix  |                       |
|                       | is desired, then      |                       |
|                       | specifying an empty   |                       |
|                       | option will disable   |                       |
|                       | it.                   |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_threade | These are realms with | `       ticket,wiki   |
| d_realms      `       | announcements that    |     `                 |
|                       | should be threaded    |                       |
|                       | emails. In order for  |                       |
|                       | email threads to      |                       |
|                       | work, the announcer   |                       |
|                       | system needs to give  |                       |
|                       | the email recreatable |                       |
|                       | Message-IDs based on  |                       |
|                       | the resources in the  |                       |
|                       | realm. The resources  |                       |
|                       | must have a unique    |                       |
|                       | and immutable id,     |                       |
|                       | name or str()         |                       |
|                       | representation in     |                       |
|                       | it\'s realm           |                       |
+-----------------------+-----------------------+-----------------------+
| `       email_to      | Default To: field     | `       undisclosed-r |
|  `                    |                       | ecipients: ;      `   |
+-----------------------+-----------------------+-----------------------+
| `       filter_except | The                   | `       acct_mgr      |
| ion_realms      `     | [PermissionFilter?](P |  `                    |
|                       | ermissionFilter)      |                       |
|                       | will filter           |                       |
|                       | announcements, for    |                       |
|                       | which the user        |                       |
|                       | doesn\'t have         |                       |
|                       | \${REALM}\_VIEW       |                       |
|                       | permission. If there  |                       |
|                       | is some realm that    |                       |
|                       | doesn\'t use a        |                       |
|                       | permission called     |                       |
|                       | \${REALM}\_VIEW, then |                       |
|                       | you should add it to  |                       |
|                       | this list and create  |                       |
|                       | a custom filter to    |                       |
|                       | enforce it\'s         |                       |
|                       | permissions. Be       |                       |
|                       | careful, or           |                       |
|                       | permissions could be  |                       |
|                       | bypassed using the    |                       |
|                       | [AnnouncerPlugin?](An |                       |
|                       | nouncerPlugin)        |                       |
|                       | .                     |                       |
+-----------------------+-----------------------+-----------------------+
| `       gpg_binary    | GnuPG binary name,    | `       gpg      `    |
|    `                  | allows for full path  |                       |
|                       | too. Value \'gpg\' is |                       |
|                       | same default as in    |                       |
|                       | python-gnupg itself.  |                       |
|                       | For usual             |                       |
|                       | installations         |                       |
|                       | location of the gpg   |                       |
|                       | binary is             |                       |
|                       | auto-detected.        |                       |
+-----------------------+-----------------------+-----------------------+
| `       gpg_home      | Directory containing  | (no default)          |
|  `                    | keyring files. In     |                       |
|                       | case of wrong         |                       |
|                       | configuration missing |                       |
|                       | keyring files without |                       |
|                       | content will be       |                       |
|                       | created in the        |                       |
|                       | configured location,  |                       |
|                       | provided necessary    |                       |
|                       | write permssion is    |                       |
|                       | granted for the       |                       |
|                       | corresponding parent  |                       |
|                       | directory.            |                       |
+-----------------------+-----------------------+-----------------------+
| `       gpg_signing_k | Keyid of private key  | (no default)          |
| ey      `             | (last 8 chars or      |                       |
|                       | more) used for        |                       |
|                       | signing. If unset, a  |                       |
|                       | private key will be   |                       |
|                       | selected from keyring |                       |
|                       | automagicly. The      |                       |
|                       | password must be      |                       |
|                       | available i.e.        |                       |
|                       | provided by running   |                       |
|                       | gpg-agent or empty    |                       |
|                       | (bad security). On    |                       |
|                       | failing to unlock the |                       |
|                       | private key, msg body |                       |
|                       | will get emptied.     |                       |
+-----------------------+-----------------------+-----------------------+
| `       ignore_cc_cha | When true, the system | `       false      `  |
| nges      `           | will not send out     |                       |
|                       | announcement events   |                       |
|                       | if the only field     |                       |
|                       | that was changed was  |                       |
|                       | CC. A change to the   |                       |
|                       | CC field that happens |                       |
|                       | at the same as        |                       |
|                       | another field will    |                       |
|                       | still result in an    |                       |
|                       | event being created.  |                       |
+-----------------------+-----------------------+-----------------------+
| `       joinable_grou | Joinable groups       | (no default)          |
| ps      `             | represent \'opt-in\'  |                       |
|                       | groups that users may |                       |
|                       | freely join. Enter a  |                       |
|                       | list of groups        |                       |
|                       | (without @) seperated |                       |
|                       | by commas. The name   |                       |
|                       | of the groups should  |                       |
|                       | be a simple           |                       |
|                       | alphanumeric string.  |                       |
|                       | By adding the group   |                       |
|                       | name preceeded by @   |                       |
|                       | (such as \@sec for    |                       |
|                       | the sec group) to the |                       |
|                       | CC field of a ticket, |                       |
|                       | everyone in that      |                       |
|                       | group will receive an |                       |
|                       | announcement when     |                       |
|                       | that ticket is        |                       |
|                       | changed.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       mime_encoding | Specifies the MIME    | `       base64      ` |
|       `               | encoding scheme for   |                       |
|                       | emails. Valid options |                       |
|                       | are \'base64\' for    |                       |
|                       | Base64 encoding,      |                       |
|                       | \'qp\' for            |                       |
|                       | Quoted-Printable, and |                       |
|                       | \'none\' for no       |                       |
|                       | encoding. Note that   |                       |
|                       | the no encoding means |                       |
|                       | that non-ASCII        |                       |
|                       | characters in text    |                       |
|                       | are going to cause    |                       |
|                       | problems with         |                       |
|                       | notifications.        |                       |
+-----------------------+-----------------------+-----------------------+
| `       never_notify_ | The                   | `       false      `  |
| updater      `        | never\_notify\_update |                       |
|                       | r                     |                       |
|                       | stops users from      |                       |
|                       | recieving             |                       |
|                       | announcements when    |                       |
|                       | they update tickets.  |                       |
+-----------------------+-----------------------+-----------------------+
| `       never_notify_ | Comma-separated list  | `       email      `  |
| updater_distributor   | of distributors to    |                       |
|     `                 | send the message to   |                       |
|                       | by default. ex.       |                       |
|                       | email, xmpp           |                       |
+-----------------------+-----------------------+-----------------------+
| `       rcpt_allow_re | A whitelist pattern   | (no default)          |
| gexp      `           | to match any address  |                       |
|                       | to before adding to   |                       |
|                       | recipients list.      |                       |
+-----------------------+-----------------------+-----------------------+
| `       rcpt_local_re | A whitelist pattern   | (no default)          |
| gexp      `           | to match any address, |                       |
|                       | that should be        |                       |
|                       | considered local.     |                       |
|                       | This will be          |                       |
|                       | evaluated only if msg |                       |
|                       | encryption is set     |                       |
|                       | too. Recipients with  |                       |
|                       | matching email        |                       |
|                       | addresses will        |                       |
|                       | continue to receive   |                       |
|                       | unencrypted email     |                       |
|                       | messages.             |                       |
+-----------------------+-----------------------+-----------------------+
| `       subscription_ | Comma-separated list  | `       SubscriptionR |
| resolvers      `      | of subscription       | esolver      `        |
|                       | resolver components   |                       |
|                       | in the order they     |                       |
|                       | will be called.       |                       |
+-----------------------+-----------------------+-----------------------+
| `       ticket_email_ | Comma-separated list  | `       owner, report |
| header_fields      `  | of fields to appear   | er, milestone, priori |
|                       | in tickets. Use \* to | ty, severity      `   |
|                       | include all headers.  |                       |
+-----------------------+-----------------------+-----------------------+
| `       ticket_email_ | Format string for     | `       Ticket #${tic |
| subject      `        | ticket email subject. | ket.id}: ${ticket['su |
|                       | This is a mini genshi | mmary']} {% if action |
|                       | template that is      |  %}[${action}]{% end  |
|                       | passed the ticket     | %}      `             |
|                       | event and action      |                       |
|                       | objects.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       ticket_link_w | Include last change   | `       false      `  |
| ith_comment      `    | anchor in the ticket  |                       |
|                       | URL.                  |                       |
+-----------------------+-----------------------+-----------------------+
| `       use_public_cc | Recipients can see    | `       false      `  |
|       `               | email addresses of    |                       |
|                       | other CC\'ed          |                       |
|                       | recipients. If this   |                       |
|                       | option is disabled    |                       |
|                       | (the default),        |                       |
|                       | recipients are put on |                       |
|                       | BCC                   |                       |
+-----------------------+-----------------------+-----------------------+
| `       use_threaded_ | Do message delivery   | `       false      `  |
| delivery      `       | in a separate thread. |                       |
|                       | Enabling this will    |                       |
|                       | improve               |                       |
|                       | responsiveness for    |                       |
|                       | requests that end up  |                       |
|                       | with an announcement  |                       |
|                       | being sent over       |                       |
|                       | email. It requires    |                       |
|                       | building Python with  |                       |
|                       | threading support     |                       |
|                       | enabled--- which is   |                       |
|                       | usually the case. To  |                       |
|                       | test, start Python    |                       |
|                       | and type \'import     |                       |
|                       | threading\' to see if |                       |
|                       | it raises an error.   |                       |
+-----------------------+-----------------------+-----------------------+
| `       watchable_pat | List of URL paths to  | `       wiki/*,ticket |
| hs      `             | allow watching. Globs | /*      `             |
|                       | are supported.        |                       |
+-----------------------+-----------------------+-----------------------+
| `       wiki_email_di | Should a wiki diff be | `       true      `   |
| ff      `             | sent with emails?     |                       |
+-----------------------+-----------------------+-----------------------+
| `       wiki_email_su | Format string for the | `       Page: ${page. |
| bject      `          | wiki email subject.   | name} ${action}       |
|                       | This is a mini genshi | `                     |
|                       | template and it is    |                       |
|                       | passed the page,      |                       |
|                       | event and action      |                       |
|                       | objects.              |                       |
+-----------------------+-----------------------+-----------------------+

### `     [attachment]    `

+-----------------------+-----------------------+-----------------------+
| `       max_size      | Maximum allowed file  | `       262144      ` |
|  `                    | size (in bytes) for   |                       |
|                       | ticket and wiki       |                       |
|                       | attachments.          |                       |
+-----------------------+-----------------------+-----------------------+
| `       max_zip_size  | Maximum allowed total | `       2097152       |
|      `                | size (in bytes) for   | `                     |
|                       | an attachment list to |                       |
|                       | be downloadable as a  |                       |
|                       | `       .zip      ` . |                       |
|                       | Set this to -1 to     |                       |
|                       | disable download as   |                       |
|                       | `       .zip      ` . |                       |
|                       | ( *since 1.0* )       |                       |
+-----------------------+-----------------------+-----------------------+
| `       render_unsafe | Whether attachments   | `       false      `  |
| _content      `       | should be rendered in |                       |
|                       | the browser, or only  |                       |
|                       | made downloadable.    |                       |
|                       | Pretty much any file  |                       |
|                       | may be interpreted as |                       |
|                       | HTML by the browser,  |                       |
|                       | which allows a        |                       |
|                       | malicious user to     |                       |
|                       | attach a file         |                       |
|                       | containing cross-site |                       |
|                       | scripting attacks.    |                       |
|                       | For public sites      |                       |
|                       | where anonymous users |                       |
|                       | can create            |                       |
|                       | attachments it is     |                       |
|                       | recommended to leave  |                       |
|                       | this option disabled  |                       |
|                       | (which is the         |                       |
|                       | default).             |                       |
+-----------------------+-----------------------+-----------------------+

### `     [browser]    `

+-----------------------+-----------------------+-----------------------+
| `       color_scale   | Enable colorization   | `       true      `   |
|     `                 | of the *age* column.  |                       |
|                       | This uses the same    |                       |
|                       | color scale as the    |                       |
|                       | source code           |                       |
|                       | annotation: blue is   |                       |
|                       | older, red is newer.  |                       |
|                       | ( *since 0.11* )      |                       |
+-----------------------+-----------------------+-----------------------+
| `       downloadable_ | List of repository    | `       /trunk, /bran |
| paths      `          | paths that can be     | ches/*, /tags/*       |
|                       | downloaded. Leave     | `                     |
|                       | this option empty if  |                       |
|                       | you want to disable   |                       |
|                       | all downloads,        |                       |
|                       | otherwise set it to a |                       |
|                       | comma-separated list  |                       |
|                       | of authorized paths   |                       |
|                       | (those paths are glob |                       |
|                       | patterns, i.e. \"\*\" |                       |
|                       | can be used as a wild |                       |
|                       | card). In a           |                       |
|                       | multi-repository      |                       |
|                       | environment, the path |                       |
|                       | must be qualified     |                       |
|                       | with the repository   |                       |
|                       | name if the path does |                       |
|                       | not point to the      |                       |
|                       | default repository    |                       |
|                       | (e.g.                 |                       |
|                       | /reponame/trunk).     |                       |
|                       | Note that a simple    |                       |
|                       | prefix matching is    |                       |
|                       | performed on the      |                       |
|                       | paths, so aliases     |                       |
|                       | won\'t get            |                       |
|                       | automatically         |                       |
|                       | resolved. ( *since    |                       |
|                       | 0.10* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       hide_properti | Comma-separated list  | `       svk:merge     |
| es      `             | of version control    |   `                   |
|                       | properties to hide    |                       |
|                       | from the repository   |                       |
|                       | browser. ( *since     |                       |
|                       | 0.9* )                |                       |
+-----------------------+-----------------------+-----------------------+
| `       intermediate_ | (r,g,b) color triple  | (no default)          |
| color      `          | to use for the color  |                       |
|                       | corresponding to the  |                       |
|                       | intermediate color,   |                       |
|                       | if two linear         |                       |
|                       | interpolations are    |                       |
|                       | used for the color    |                       |
|                       | scale (see            |                       |
|                       | `       intermediate_ |                       |
|                       | point      `          |                       |
|                       | ). If not set, the    |                       |
|                       | intermediate color    |                       |
|                       | between               |                       |
|                       | `       oldest_color  |                       |
|                       |      `                |                       |
|                       | and                   |                       |
|                       | `       newest_color  |                       |
|                       |      `                |                       |
|                       | will be used. (       |                       |
|                       | *since 0.11* )        |                       |
+-----------------------+-----------------------+-----------------------+
| `       intermediate_ | If set to a value     | (no default)          |
| point      `          | between 0 and 1       |                       |
|                       | (exclusive), this     |                       |
|                       | will be the point     |                       |
|                       | chosen to set the     |                       |
|                       | `       intermediate_ |                       |
|                       | color      `          |                       |
|                       | for interpolating the |                       |
|                       | color value. ( *since |                       |
|                       | 0.11* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       newest_color  | (r,g,b) color triple  | `       (255, 136, 13 |
|      `                | to use for the color  | 6)      `             |
|                       | corresponding to the  |                       |
|                       | newest color, for the |                       |
|                       | color scale used in   |                       |
|                       | *blame* or the        |                       |
|                       | browser *age* column  |                       |
|                       | if                    |                       |
|                       | `       color_scale   |                       |
|                       |     `                 |                       |
|                       | is enabled. ( *since  |                       |
|                       | 0.11* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       oldest_color  | (r,g,b) color triple  | `       (136, 136, 25 |
|      `                | to use for the color  | 5)      `             |
|                       | corresponding to the  |                       |
|                       | oldest color, for the |                       |
|                       | color scale used in   |                       |
|                       | *blame* or the        |                       |
|                       | browser *age* column  |                       |
|                       | if                    |                       |
|                       | `       color_scale   |                       |
|                       |     `                 |                       |
|                       | is enabled. ( *since  |                       |
|                       | 0.11* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       oneliner_prop | Comma-separated list  | `       trac:summary  |
| erties      `         | of version control    |      `                |
|                       | properties to render  |                       |
|                       | as oneliner wiki      |                       |
|                       | content in the        |                       |
|                       | repository browser. ( |                       |
|                       | *since 0.11* )        |                       |
+-----------------------+-----------------------+-----------------------+
| `       render_unsafe | Whether raw files     | `       false      `  |
| _content      `       | should be rendered in |                       |
|                       | the browser, or only  |                       |
|                       | made downloadable.    |                       |
|                       | Pretty much any file  |                       |
|                       | may be interpreted as |                       |
|                       | HTML by the browser,  |                       |
|                       | which allows a        |                       |
|                       | malicious user to     |                       |
|                       | create a file         |                       |
|                       | containing cross-site |                       |
|                       | scripting attacks.    |                       |
|                       | For open repositories |                       |
|                       | where anyone can      |                       |
|                       | check-in a file, it   |                       |
|                       | is recommended to     |                       |
|                       | leave this option     |                       |
|                       | disabled (which is    |                       |
|                       | the default).         |                       |
+-----------------------+-----------------------+-----------------------+
| `       wiki_properti | Comma-separated list  | `       trac:descript |
| es      `             | of version control    | ion      `            |
|                       | properties to render  |                       |
|                       | as wiki content in    |                       |
|                       | the repository        |                       |
|                       | browser. ( *since     |                       |
|                       | 0.11* )               |                       |
+-----------------------+-----------------------+-----------------------+

### `     [changeset]    `

+-----------------------+-----------------------+-----------------------+
| `       max_diff_byte | Maximum total size in | `       10000000      |
| s      `              | bytes of the modified |  `                    |
|                       | files (their old size |                       |
|                       | plus their new size)  |                       |
|                       | for which the         |                       |
|                       | changeset view will   |                       |
|                       | attempt to show the   |                       |
|                       | diffs inlined (       |                       |
|                       | *since 0.10* ).       |                       |
+-----------------------+-----------------------+-----------------------+
| `       max_diff_file | Maximum number of     | `       0      `      |
| s      `              | modified files for    |                       |
|                       | which the changeset   |                       |
|                       | view will attempt to  |                       |
|                       | show the diffs        |                       |
|                       | inlined ( *since      |                       |
|                       | 0.10* ).              |                       |
+-----------------------+-----------------------+-----------------------+
| `       wiki_format_m | Whether wiki          | `       true      `   |
| essages      `        | formatting should be  |                       |
|                       | applied to changeset  |                       |
|                       | messages. If this     |                       |
|                       | option is disabled,   |                       |
|                       | changeset messages    |                       |
|                       | will be rendered as   |                       |
|                       | pre-formatted text.   |                       |
+-----------------------+-----------------------+-----------------------+

### `     [components]    `

This section is used to enable or disable components provided by
plugins, as well as by Trac itself. The component to enable/disable is
specified via the name of the option. Whether its enabled is determined
by the option value; setting the value to `     enabled    ` or
`     on    ` will enable the component, any other value (typically
`     disabled    ` or `     off    ` ) will disable the component.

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
`     webadmin    ` package. Note that the trailing wildcard is required
for module/package matching.

To view the list of active components, go to the *Plugins* page on
*About Trac* (requires `     CONFIG_VIEW    `
[permissions](TracPermissions) ).

See also: [TracPlugins](TracPlugins)

### `     [fullblog]    `

+-----------------------+-----------------------+-----------------------+
| `       default_postn | Option for a default  | (no default)          |
| ame      `            | naming scheme for new |                       |
|                       | posts. The string can |                       |
|                       | include substitution  |                       |
|                       | markers for time      |                       |
|                       | (UTC) and user:       |                       |
|                       | %Y=year, %m=month,    |                       |
|                       | %d=day, %H=hour,      |                       |
|                       | %M=minute, %S=second, |                       |
|                       | \$USER. Example       |                       |
|                       | template string:      |                       |
|                       | `       %Y/%m/%d/my_t |                       |
|                       | opic      `           |                       |
+-----------------------+-----------------------+-----------------------+

### `     [fullblog-announcement]    `

+-----------------------+-----------------------+-----------------------+
| `       always_notify | Notify the blog       | `       true      `   |
| _author      `        | author of any changes |                       |
|                       | to her blogs,         |                       |
|                       | including changes to  |                       |
|                       | comments.             |                       |
+-----------------------+-----------------------+-----------------------+
| `       blog_email_su | Format string for the | `       Blog: ${blog. |
| bject      `          | blog email subject.   | name} ${action}       |
|                       | This is a mini genshi | `                     |
|                       | template and it is    |                       |
|                       | passed the blog\_post |                       |
|                       | and action objects.   |                       |
+-----------------------+-----------------------+-----------------------+

### `     [git]    `

+-----------------------+-----------------------+-----------------------+
| `       cached_reposi | Wrap                  | `       false      `  |
| tory      `           | `       GitRepository |                       |
|                       |       `               |                       |
|                       | in                    |                       |
|                       | `       CachedReposit |                       |
|                       | ory      `            |                       |
|                       | .                     |                       |
+-----------------------+-----------------------+-----------------------+
| `       git_bin       | Path to the git       | `       git      `    |
| `                     | executable.           |                       |
+-----------------------+-----------------------+-----------------------+
| `       git_fs_encodi | Define charset        | `       utf-8      `  |
| ng      `             | encoding of paths     |                       |
|                       | within git            |                       |
|                       | repositories.         |                       |
+-----------------------+-----------------------+-----------------------+
| `       persistent_ca | Enable persistent     | `       false      `  |
| che      `            | caching of commit     |                       |
|                       | tree.                 |                       |
+-----------------------+-----------------------+-----------------------+
| `       projects_base | Path to the base of   | (no default)          |
|       `               | your git projects     |                       |
+-----------------------+-----------------------+-----------------------+
| `       projects_list | Path to a             | (no default)          |
|       `               | gitweb-formatted      |                       |
|                       | projects.list         |                       |
+-----------------------+-----------------------+-----------------------+
| `       projects_url  | Template for project  | (no default)          |
|      `                | URLs. %s will be      |                       |
|                       | replaced with the     |                       |
|                       | repo name             |                       |
+-----------------------+-----------------------+-----------------------+
| `       shortrev_len  | The length at which a | `       7      `      |
|      `                | sha1 should be        |                       |
|                       | abbreviated to (must  |                       |
|                       | be ≥ 4 and ⇐ 40).     |                       |
+-----------------------+-----------------------+-----------------------+
| `       trac_user_rlo | Enable reverse        | `       false      `  |
| okup      `           | mapping of git email  |                       |
|                       | addresses to trac     |                       |
|                       | user ids (costly if   |                       |
|                       | you have many users). |                       |
+-----------------------+-----------------------+-----------------------+
| `       use_committer | Use git-committer id  | `       true      `   |
| _id      `            | instead of git-author |                       |
|                       | id for the changeset  |                       |
|                       | *Author* field.       |                       |
+-----------------------+-----------------------+-----------------------+
| `       use_committer | Use git-committer     | `       true      `   |
| _time      `          | timestamp instead of  |                       |
|                       | git-author timestamp  |                       |
|                       | for the changeset     |                       |
|                       | *Timestamp* field.    |                       |
+-----------------------+-----------------------+-----------------------+
| `       wikishortrev_ | The minimum length of | `       40      `     |
| len      `            | an hex-string for     |                       |
|                       | which auto-detection  |                       |
|                       | as sha1 is performed  |                       |
|                       | (must be ≥ 4 and ⇐    |                       |
|                       | 40).                  |                       |
+-----------------------+-----------------------+-----------------------+

### `     [github]    `

+-----------------------+-----------------------+-----------------------+
| `       branches      | Notify only commits   | (no default)          |
|  `                    | on these branches to  |                       |
|                       | Trac                  |                       |
+-----------------------+-----------------------+-----------------------+

### `     [header_logo]    `

+-----------------------+-----------------------+-----------------------+
| `       alt      `    | Alternative text for  | `       (please confi |
|                       | the header logo.      | gure the [header_logo |
|                       |                       | ] section in trac.ini |
|                       |                       | )      `              |
+-----------------------+-----------------------+-----------------------+
| `       height      ` | Height of the header  | `       -1      `     |
|                       | logo image in pixels. |                       |
+-----------------------+-----------------------+-----------------------+
| `       link      `   | URL to link to, from  | (no default)          |
|                       | the header logo.      |                       |
+-----------------------+-----------------------+-----------------------+
| `       src      `    | URL of the image to   | `       site/your_pro |
|                       | use as header logo.   | ject_logo.png      `  |
|                       | It can be absolute,   |                       |
|                       | server relative or    |                       |
|                       | relative. If          |                       |
|                       | relative, it is       |                       |
|                       | relative to one of    |                       |
|                       | the                   |                       |
|                       | `       /chrome       |                       |
|                       | `                     |                       |
|                       | locations:            |                       |
|                       | `       site/your-log |                       |
|                       | o.png      `          |                       |
|                       | if                    |                       |
|                       | `       your-logo.png |                       |
|                       |       `               |                       |
|                       | is located in the     |                       |
|                       | `       htdocs      ` |                       |
|                       | folder within your    |                       |
|                       | [TracEnvironment](Tra |                       |
|                       | cEnvironment)         |                       |
|                       | ;                     |                       |
|                       | `       common/your-l |                       |
|                       | ogo.png      `        |                       |
|                       | if                    |                       |
|                       | `       your-logo.png |                       |
|                       |       `               |                       |
|                       | is located in the     |                       |
|                       | folder mapped to the  |                       |
|                       | [htdocs\_location](ht |                       |
|                       | tp://trac.sasview.org |                       |
|                       | /wiki/TracIni#trac-se |                       |
|                       | ction)                |                       |
|                       | URL. Only specifying  |                       |
|                       | `       your-logo.png |                       |
|                       |       `               |                       |
|                       | is equivalent to the  |                       |
|                       | latter.               |                       |
+-----------------------+-----------------------+-----------------------+
| `       width      `  | Width of the header   | `       -1      `     |
|                       | logo image in pixels. |                       |
+-----------------------+-----------------------+-----------------------+

### `     [inherit]    `

+-----------------------+-----------------------+-----------------------+
| `       htdocs_dir    | Path to the *shared   | (no default)          |
|    `                  | htdocs directory* .   |                       |
|                       | Static resources in   |                       |
|                       | that directory are    |                       |
|                       | mapped to             |                       |
|                       | /chrome/shared under  |                       |
|                       | the environment URL,  |                       |
|                       | in addition to common |                       |
|                       | and site locations.   |                       |
|                       | This can be useful in |                       |
|                       | site.html for common  |                       |
|                       | interface             |                       |
|                       | customization of      |                       |
|                       | multiple Trac         |                       |
|                       | environments. (       |                       |
|                       | *since 1.0* )         |                       |
+-----------------------+-----------------------+-----------------------+
| `       plugins_dir   | Path to the *shared   | (no default)          |
|     `                 | plugins directory* .  |                       |
|                       | Plugins in that       |                       |
|                       | directory are loaded  |                       |
|                       | in addition to those  |                       |
|                       | in the directory of   |                       |
|                       | the environment       |                       |
|                       | `       plugins       |                       |
|                       | `                     |                       |
|                       | , with this one       |                       |
|                       | taking precedence. (  |                       |
|                       | *since 0.11* )        |                       |
+-----------------------+-----------------------+-----------------------+
| `       templates_dir | Path to the *shared   | (no default)          |
|       `               | templates directory*  |                       |
|                       | . Templates in that   |                       |
|                       | directory are loaded  |                       |
|                       | in addition to those  |                       |
|                       | in the environments   |                       |
|                       | `       templates     |                       |
|                       |   `                   |                       |
|                       | directory, but the    |                       |
|                       | latter take           |                       |
|                       | precedence. ( *since  |                       |
|                       | 0.11* )               |                       |
+-----------------------+-----------------------+-----------------------+

### `     [intertrac]    `

This section configures [InterTrac](InterTrac) prefixes. Options in this
section whose name contain a \".\" define aspects of the
[InterTrac](InterTrac) prefix corresponding to the option name up to the
\".\". Options whose name don\'t contain a \".\" define an alias.

The `     .url    ` is mandatory and is used for locating the other
Trac. This can be a relative URL in case that Trac environment is
located on the same server.

The `     .title    ` information is used for providing a useful tooltip
when moving the cursor over an [InterTrac](InterTrac) link.

The `     .compat    ` option can be used to activate or disable a
*compatibility* mode:

-   If the targeted Trac is running a version below
    [​0.10](http://trac.edgewall.org/intertrac/milestone%3A0.10 "milestone:0.10 in Trac project trac")
    (
    [​r3526](http://trac.edgewall.org/intertrac/r3526 "r3526 in Trac project trac")
    to be precise), then it doesn\'t know how to dispatch an
    [InterTrac](InterTrac) link, and it\'s up to the local Trac to
    prepare the correct link. Not all links will work that way, but the
    most common do. This is called the compatibility mode, and is
    `      true     ` by default.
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

### `     [interwiki]    `

Every option in the `     [interwiki]    ` section defines one
[InterWiki](InterWiki) prefix. The option name defines the prefix. The
option value defines the URL, optionally followed by a description
separated from the URL by whitespace. Parametric URLs are supported as
well.

**Example:**

    [interwiki]
    MeatBall = http://www.usemod.com/cgi-bin/mb.pl?
    PEP = http://www.python.org/peps/pep-$1.html Python Enhancement Proposal $1
    tsvn = tsvn: Interact with TortoiseSvn

### `     [logging]    `

+-----------------------+-----------------------+-----------------------+
| `       log_file      | If                    | `       trac.log      |
|  `                    | `       log_type      |  `                    |
|                       |  `                    |                       |
|                       | is                    |                       |
|                       | `       file      ` , |                       |
|                       | this should be a path |                       |
|                       | to the log-file.      |                       |
|                       | Relative paths are    |                       |
|                       | resolved relative to  |                       |
|                       | the                   |                       |
|                       | `       log      `    |                       |
|                       | directory of the      |                       |
|                       | environment.          |                       |
+-----------------------+-----------------------+-----------------------+
| `       log_format    | Custom logging        | (no default)          |
|    `                  | format. If nothing is |                       |
|                       | set, the following    |                       |
|                       | will be used:         |                       |
|                       | Trac\[\$(module)s\]   |                       |
|                       | \$(levelname)s:       |                       |
|                       | \$(message)s In       |                       |
|                       | addition to regular   |                       |
|                       | key names supported   |                       |
|                       | by the Python logger  |                       |
|                       | library (see          |                       |
|                       | [​http://docs.python. |                       |
|                       | org/library/logging.h |                       |
|                       | tml](http://docs.pyth |                       |
|                       | on.org/library/loggin |                       |
|                       | g.html)               |                       |
|                       | ), one could use: -   |                       |
|                       | \$(path)s the path    |                       |
|                       | for the current       |                       |
|                       | environment -         |                       |
|                       | \$(basename)s the     |                       |
|                       | last path component   |                       |
|                       | of the current        |                       |
|                       | environment -         |                       |
|                       | \$(project)s the      |                       |
|                       | project name Note the |                       |
|                       | usage of              |                       |
|                       | `       $(...)s       |                       |
|                       | `                     |                       |
|                       | instead of            |                       |
|                       | `       %(...)s       |                       |
|                       | `                     |                       |
|                       | as the latter form    |                       |
|                       | would be interpreted  |                       |
|                       | by the                |                       |
|                       | [ConfigParser?](Confi |                       |
|                       | gParser)              |                       |
|                       | itself. Example:      |                       |
|                       | `       ($(thread)d)  |                       |
|                       | Trac[$(basename)s:$(m |                       |
|                       | odule)s] $(levelname) |                       |
|                       | s: $(message)s      ` |                       |
|                       | *(since 0.10.5)*      |                       |
+-----------------------+-----------------------+-----------------------+
| `       log_level     | Level of verbosity in | `       DEBUG      `  |
|   `                   | log. Should be one of |                       |
|                       | (                     |                       |
|                       | `       CRITICAL      |                       |
|                       |  `                    |                       |
|                       | ,                     |                       |
|                       | `       ERROR      `  |                       |
|                       | , `       WARN      ` |                       |
|                       | , `       INFO      ` |                       |
|                       | ,                     |                       |
|                       | `       DEBUG      `  |                       |
|                       | ).                    |                       |
+-----------------------+-----------------------+-----------------------+
| `       log_type      | Logging facility to   | `       none      `   |
|  `                    | use. Should be one of |                       |
|                       | ( `       none      ` |                       |
|                       | , `       file      ` |                       |
|                       | ,                     |                       |
|                       | `       stderr      ` |                       |
|                       | ,                     |                       |
|                       | `       syslog      ` |                       |
|                       | ,                     |                       |
|                       | `       winlog      ` |                       |
|                       | ).                    |                       |
+-----------------------+-----------------------+-----------------------+

### `     [milestone]    `

+-----------------------+-----------------------+-----------------------+
| `       stats_provide | Name of the component | `       DefaultTicket |
| r      `              | implementing          | GroupStatsProvider    |
|                       | `       ITicketGroupS |    `                  |
|                       | tatsProvider      `   |                       |
|                       | , which is used to    |                       |
|                       | collect statistics on |                       |
|                       | groups of tickets for |                       |
|                       | display in the        |                       |
|                       | milestone views.      |                       |
+-----------------------+-----------------------+-----------------------+

### `     [milestone-groups]    `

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
`     table.progress td.<class> { background: <color> }    ` to a
[site/style.css](TracInterfaceCustomization#SiteAppearance) file for
example.

( *since 0.11* )

### `     [mimeviewer]    `

+-----------------------+-----------------------+-----------------------+
| `       max_preview_s | Maximum file size for | `       262144      ` |
| ize      `            | HTML preview. (       |                       |
|                       | *since 0.9* )         |                       |
+-----------------------+-----------------------+-----------------------+
| `       mime_map      | List of additional    | `       text/x-dylan: |
|  `                    | MIME types and        | dylan, text/x-idl:ice |
|                       | keyword mappings.     | , text/x-ada:ads:adb  |
|                       | Mappings are          |      `                |
|                       | comma-separated, and  |                       |
|                       | for each MIME type,   |                       |
|                       | there\'s a colon      |                       |
|                       | (\":\") separated     |                       |
|                       | list of associated    |                       |
|                       | keywords or file      |                       |
|                       | extensions. ( *since  |                       |
|                       | 0.10* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       mime_map_patt | List of additional    | `       text/plain:RE |
| erns      `           | MIME types associated | ADME|INSTALL|COPYING. |
|                       | to filename patterns. | *      `              |
|                       | Mappings are          |                       |
|                       | comma-separated, and  |                       |
|                       | each mapping consists |                       |
|                       | of a MIME type and a  |                       |
|                       | Python regexp used    |                       |
|                       | for matching          |                       |
|                       | filenames, separated  |                       |
|                       | by a colon (\":\"). ( |                       |
|                       | *since 1.0* )         |                       |
+-----------------------+-----------------------+-----------------------+
| `       pygments_defa | The default style to  | `       trac      `   |
| ult_style      `      | use for Pygments      |                       |
|                       | syntax highlighting.  |                       |
+-----------------------+-----------------------+-----------------------+
| `       pygments_mode | List of additional    | (no default)          |
| s      `              | MIME types known by   |                       |
|                       | Pygments. For each, a |                       |
|                       | tuple                 |                       |
|                       | `       mimetype:mode |                       |
|                       | :quality      `       |                       |
|                       | has to be specified,  |                       |
|                       | where                 |                       |
|                       | `       mimetype      |                       |
|                       |  `                    |                       |
|                       | is the MIME type,     |                       |
|                       | `       mode      `   |                       |
|                       | is the corresponding  |                       |
|                       | Pygments mode to be   |                       |
|                       | used for the          |                       |
|                       | conversion and        |                       |
|                       | `       quality       |                       |
|                       | `                     |                       |
|                       | is the quality ratio  |                       |
|                       | associated to this    |                       |
|                       | conversion. That can  |                       |
|                       | also be used to       |                       |
|                       | override the default  |                       |
|                       | quality ratio used by |                       |
|                       | the Pygments render.  |                       |
+-----------------------+-----------------------+-----------------------+
| `       tab_width     | Displayed tab width   | `       8      `      |
|   `                   | in file preview. (    |                       |
|                       | *since 0.9* )         |                       |
+-----------------------+-----------------------+-----------------------+
| `       treat_as_bina | Comma-separated list  | `       application/o |
| ry      `             | of MIME types that    | ctet-stream, applicat |
|                       | should be treated as  | ion/pdf, application/ |
|                       | binary data. ( *since | postscript, applicati |
|                       | 0.11.5* )             | on/msword,application |
|                       |                       | /rtf,      `          |
+-----------------------+-----------------------+-----------------------+

### `     [notification]    `

+-----------------------+-----------------------+-----------------------+
| `       always_notify | Always send           | `       false      `  |
| _owner      `         | notifications to the  |                       |
|                       | ticket owner ( *since |                       |
|                       | 0.9* ).               |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | Always send           | `       false      `  |
| _reporter      `      | notifications to any  |                       |
|                       | address in the        |                       |
|                       | *reporter* field.     |                       |
+-----------------------+-----------------------+-----------------------+
| `       always_notify | Always send           | `       true      `   |
| _updater      `       | notifications to the  |                       |
|                       | person who causes the |                       |
|                       | ticket property       |                       |
|                       | change and to any     |                       |
|                       | previous updater of   |                       |
|                       | that ticket.          |                       |
+-----------------------+-----------------------+-----------------------+
| `       ambiguous_cha | Which width of        | `       single      ` |
| r_width      `        | ambiguous characters  |                       |
|                       | (e.g. \'single\' or   |                       |
|                       | \'double\') should be |                       |
|                       | used in the table of  |                       |
|                       | notification mail. If |                       |
|                       | \'single\', the same  |                       |
|                       | width as characters   |                       |
|                       | in US-ASCII. This is  |                       |
|                       | expected by most      |                       |
|                       | users. If \'double\', |                       |
|                       | twice the width of    |                       |
|                       | US-ASCII characters.  |                       |
|                       | This is expected by   |                       |
|                       | CJK users. *(since    |                       |
|                       | 0.12.2)*              |                       |
+-----------------------+-----------------------+-----------------------+
| `       batch_subject | Like                  | `       $prefix Batch |
| _template      `      | ticket\_subject\_temp |  modify: $tickets_des |
|                       | late                  | cr      `             |
|                       | but for batch         |                       |
|                       | modifications. By     |                       |
|                       | default, the template |                       |
|                       | is                    |                       |
|                       | `       $prefix Batch |                       |
|                       |  modify: $tickets_des |                       |
|                       | cr      `             |                       |
|                       | . *(since 1.0)*       |                       |
+-----------------------+-----------------------+-----------------------+
| `       ticket_subjec | A Genshi text         | `       $prefix #$tic |
| t_template      `     | template snippet used | ket.id: $summary      |
|                       | to get the            |  `                    |
|                       | notification subject. |                       |
|                       | By default, the       |                       |
|                       | subject template is   |                       |
|                       | `       $prefix #$tic |                       |
|                       | ket.id: $summary      |                       |
|                       |  `                    |                       |
|                       | .                     |                       |
|                       | `       $prefix       |                       |
|                       | `                     |                       |
|                       | being the value of    |                       |
|                       | the                   |                       |
|                       | `       smtp_subject_ |                       |
|                       | prefix      `         |                       |
|                       | option. *(since       |                       |
|                       | 0.11)*                |                       |
+-----------------------+-----------------------+-----------------------+

### `     [project]    `

+-----------------------+-----------------------+-----------------------+
| `       admin      `  | E-Mail address of the | (no default)          |
|                       | project\'s            |                       |
|                       | administrator.        |                       |
+-----------------------+-----------------------+-----------------------+
| `       admin_trac_ur | Base URL of a Trac    | `       .      `      |
| l      `              | instance where errors |                       |
|                       | in this Trac should   |                       |
|                       | be reported. This can |                       |
|                       | be an absolute or     |                       |
|                       | relative URL, or      |                       |
|                       | \'.\' to reference    |                       |
|                       | this Trac instance.   |                       |
|                       | An empty value will   |                       |
|                       | disable the reporting |                       |
|                       | buttons. ( *since     |                       |
|                       | 0.11.3* )             |                       |
+-----------------------+-----------------------+-----------------------+
| `       descr      `  | Short description of  | `       My example pr |
|                       | the project.          | oject      `          |
+-----------------------+-----------------------+-----------------------+
| `       footer      ` | Page footer text      | `       Visit the Tra |
|                       | (right-aligned).      | c open source project |
|                       |                       |  at<br /><a href="htt |
|                       |                       | p://trac.edgewall.org |
|                       |                       | /">http://trac.edgewa |
|                       |                       | ll.org/</a>      `    |
+-----------------------+-----------------------+-----------------------+
| `       icon      `   | URL of the icon of    | `       common/trac.i |
|                       | the project.          | co      `             |
+-----------------------+-----------------------+-----------------------+
| `       name      `   | Name of the project.  | `       My Project    |
|                       |                       |    `                  |
+-----------------------+-----------------------+-----------------------+
| `       url      `    | URL of the main       | (no default)          |
|                       | project web site,     |                       |
|                       | usually the website   |                       |
|                       | in which the          |                       |
|                       | `       base_url      |                       |
|                       |  `                    |                       |
|                       | resides. This is used |                       |
|                       | in notification       |                       |
|                       | e-mails.              |                       |
+-----------------------+-----------------------+-----------------------+

### `     [query]    `

+-----------------------+-----------------------+-----------------------+
| `       default_anony | The default query for | `       status!=close |
| mous_query      `     | anonymous users. The  | d&cc~=$USER      `    |
|                       | query is either in    |                       |
|                       | [query                |                       |
|                       | language](TracQuery#Q |                       |
|                       | ueryLanguage)         |                       |
|                       | syntax, or a URL      |                       |
|                       | query string starting |                       |
|                       | with `       ?      ` |                       |
|                       | as used in            |                       |
|                       | `       query:      ` |                       |
|                       | [Trac                 |                       |
|                       | links](TracQuery#Usin |                       |
|                       | gTracLinks)           |                       |
|                       | . ( *since 0.11.2* )  |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_query | The default query for | `       status!=close |
|       `               | authenticated users.  | d&owner=$USER      `  |
|                       | The query is either   |                       |
|                       | in [query             |                       |
|                       | language](TracQuery#Q |                       |
|                       | ueryLanguage)         |                       |
|                       | syntax, or a URL      |                       |
|                       | query string starting |                       |
|                       | with `       ?      ` |                       |
|                       | as used in            |                       |
|                       | `       query:      ` |                       |
|                       | [Trac                 |                       |
|                       | links](TracQuery#Usin |                       |
|                       | gTracLinks)           |                       |
|                       | . ( *since 0.11.2* )  |                       |
+-----------------------+-----------------------+-----------------------+
| `       items_per_pag | Number of tickets     | `       100      `    |
| e      `              | displayed per page in |                       |
|                       | ticket queries, by    |                       |
|                       | default ( *since      |                       |
|                       | 0.11* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       ticketlink_qu | The base query to be  | `       ?status=!clos |
| ery      `            | used when linkifying  | ed      `             |
|                       | values of ticket      |                       |
|                       | fields. The query is  |                       |
|                       | a URL query string    |                       |
|                       | starting with         |                       |
|                       | `       ?      ` as   |                       |
|                       | used in               |                       |
|                       | `       query:      ` |                       |
|                       | [Trac                 |                       |
|                       | links](TracQuery#Usin |                       |
|                       | gTracLinks)           |                       |
|                       | . ( *since 0.12* )    |                       |
+-----------------------+-----------------------+-----------------------+

### `     [report]    `

+-----------------------+-----------------------+-----------------------+
| `       items_per_pag | Number of tickets     | `       100      `    |
| e      `              | displayed per page in |                       |
|                       | ticket reports, by    |                       |
|                       | default ( *since      |                       |
|                       | 0.11* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       items_per_pag | Number of tickets     | `       0      `      |
| e_rss      `          | displayed in the rss  |                       |
|                       | feeds for reports (   |                       |
|                       | *since 0.11* )        |                       |
+-----------------------+-----------------------+-----------------------+

### `     [repositories]    `

One of the alternatives for registering new repositories is to populate
the `     [repositories]    ` section of the `     trac.ini    ` .

This is especially suited for setting up convenience aliases,
short-lived repositories, or during the initial phases of an
installation.

See
[TracRepositoryAdmin](http://trac.sasview.org/wiki/TracRepositoryAdmin#Intrac.ini)
for details about the format adopted for this section and the rest of
that page for the other alternatives.

( *since 0.12* )

### `     [revisionlog]    `

+-----------------------+-----------------------+-----------------------+
| `       default_log_l | Default value for the | `       100      `    |
| imit      `           | limit argument in the |                       |
|                       | [TracRevisionLog](Tra |                       |
|                       | cRevisionLog)         |                       |
|                       | . ( *since 0.11* )    |                       |
+-----------------------+-----------------------+-----------------------+
| `       graph_colors  | Comma-separated list  | `       #cc0, #0c0, # |
|      `                | of colors to use for  | 0cc, #00c, #c0c, #c00 |
|                       | the                   |       `               |
|                       | [TracRevisionLog](Tra |                       |
|                       | cRevisionLog)         |                       |
|                       | graph display. (      |                       |
|                       | *since 1.0* )         |                       |
+-----------------------+-----------------------+-----------------------+

### `     [roadmap]    `

+-----------------------+-----------------------+-----------------------+
| `       stats_provide | Name of the component | `       DefaultTicket |
| r      `              | implementing          | GroupStatsProvider    |
|                       | `       ITicketGroupS |    `                  |
|                       | tatsProvider      `   |                       |
|                       | , which is used to    |                       |
|                       | collect statistics on |                       |
|                       | groups of tickets for |                       |
|                       | display in the        |                       |
|                       | roadmap views.        |                       |
+-----------------------+-----------------------+-----------------------+

### `     [search]    `

+-----------------------+-----------------------+-----------------------+
| `       default_disab | Specifies which       | (no default)          |
| led_filters      `    | search filters should |                       |
|                       | be disabled by        |                       |
|                       | default on the search |                       |
|                       | page. This will also  |                       |
|                       | restrict the filters  |                       |
|                       | for the quick search  |                       |
|                       | function. The filter  |                       |
|                       | names defined by      |                       |
|                       | default components    |                       |
|                       | are:                  |                       |
|                       | `       wiki      ` , |                       |
|                       | `       ticket      ` |                       |
|                       | ,                     |                       |
|                       | `       milestone     |                       |
|                       |   `                   |                       |
|                       | and                   |                       |
|                       | `       changeset     |                       |
|                       |   `                   |                       |
|                       | . For plugins, look   |                       |
|                       | for their             |                       |
|                       | implementation of the |                       |
|                       | ISearchSource         |                       |
|                       | interface, in the     |                       |
|                       | `       get_search_fi |                       |
|                       | lters()      `        |                       |
|                       | method, the first     |                       |
|                       | member of returned    |                       |
|                       | tuple. Once disabled, |                       |
|                       | search filters can    |                       |
|                       | still be manually     |                       |
|                       | enabled by the user   |                       |
|                       | on the search page.   |                       |
|                       | (since 0.12)          |                       |
+-----------------------+-----------------------+-----------------------+
| `       min_query_len | Minimum length of     | `       3      `      |
| gth      `            | query string allowed  |                       |
|                       | when performing a     |                       |
|                       | search.               |                       |
+-----------------------+-----------------------+-----------------------+

### `     [sendmail]    `

+-----------------------+-----------------------+-----------------------+
| `       sendmail_path | Path to the sendmail  | `       sendmail      |
|       `               | executable. The       |  `                    |
|                       | sendmail program must |                       |
|                       | accept the            |                       |
|                       | `       -i      ` and |                       |
|                       | `       -f      `     |                       |
|                       | options.              |                       |
+-----------------------+-----------------------+-----------------------+

### `     [slack]    `

+-----------------------+-----------------------+-----------------------+
| `       channel       | Channel name on Slack | `       #Trac      `  |
| `                     |                       |                       |
+-----------------------+-----------------------+-----------------------+
| `       fields      ` | Fields to include in  | `       type,componen |
|                       | Slack notification    | t,resolution      `   |
+-----------------------+-----------------------+-----------------------+
| `       username      | Username of the bot   | `       Trac-Bot      |
|  `                    | on Slack notify       |  `                    |
+-----------------------+-----------------------+-----------------------+
| `       webhook       | Incoming webhook for  | `       https://hooks |
| `                     | Slack                 | .slack.com/services/  |
|                       |                       |      `                |
+-----------------------+-----------------------+-----------------------+
| `       wiki-channel  | Channel name on Slack | `       #TracWiki     |
|      `                |                       |   `                   |
+-----------------------+-----------------------+-----------------------+
| `       wiki-username | Username of the bot   | `       Trac-Bot      |
|       `               | on Slack notify       |  `                    |
+-----------------------+-----------------------+-----------------------+
| `       wiki-webhook  | Incoming webhook for  | `       https://hooks |
|      `                | Slack                 | .slack.com/services/  |
|                       |                       |      `                |
+-----------------------+-----------------------+-----------------------+
| `       wikiadd       | Turn add notification | `       1      `      |
| `                     | on or off (defaults   |                       |
|                       | on)                   |                       |
+-----------------------+-----------------------+-----------------------+
| `       wikichange    | Turn change           | `       0      `      |
|    `                  | notification on or    |                       |
|                       | off (defaults off)    |                       |
+-----------------------+-----------------------+-----------------------+
| `       wikidel       | Turn delete           | `       1      `      |
| `                     | notification on or    |                       |
|                       | off (defaults on)     |                       |
+-----------------------+-----------------------+-----------------------+
| `       wikipages     | Regex of wiki pages   | `       .*      `     |
|   `                   | to notify on change   |                       |
|                       | of                    |                       |
+-----------------------+-----------------------+-----------------------+

### `     [smtp]    `

+-----------------------+-----------------------+-----------------------+
| `       debuglevel    | Set to 1 for useful   | `       0      `      |
|    `                  | smtp debugging on     |                       |
|                       | stdout.               |                       |
+-----------------------+-----------------------+-----------------------+
| `       password      | Password for SMTP     | (no default)          |
|  `                    | server.               |                       |
+-----------------------+-----------------------+-----------------------+
| `       port      `   | SMTP server port to   | `       25      `     |
|                       | use for email         |                       |
|                       | notification.         |                       |
+-----------------------+-----------------------+-----------------------+
| `       server      ` | SMTP server hostname  | `       localhost     |
|                       | to use for email      |   `                   |
|                       | notifications.        |                       |
+-----------------------+-----------------------+-----------------------+
| `       timeout       | SMTP server           | `       10      `     |
| `                     | connection timeout.   |                       |
|                       | (requires python-2.6) |                       |
+-----------------------+-----------------------+-----------------------+
| `       use_ssl       | Use ssl for smtp      | `       false      `  |
| `                     | connection.           |                       |
+-----------------------+-----------------------+-----------------------+
| `       use_tls       | Use SSL/TLS to send   | `       false      `  |
| `                     | notifications over    |                       |
|                       | SMTP.                 |                       |
+-----------------------+-----------------------+-----------------------+
| `       user      `   | Username for SMTP     | (no default)          |
|                       | server.               |                       |
+-----------------------+-----------------------+-----------------------+

### `     [sqlite]    `

+-----------------------+-----------------------+-----------------------+
| `       extensions    | Paths to sqlite       | (no default)          |
|    `                  | extensions, relative  |                       |
|                       | to Trac               |                       |
|                       | environment\'s        |                       |
|                       | directory or          |                       |
|                       | absolute. ( *since    |                       |
|                       | 0.12* )               |                       |
+-----------------------+-----------------------+-----------------------+

### `     [svn]    `

+-----------------------+-----------------------+-----------------------+
| `       branches      | Comma separated list  | `       trunk, branch |
|  `                    | of paths categorized  | es/*      `           |
|                       | as branches. If a     |                       |
|                       | path ends with        |                       |
|                       | \'\*\', then all the  |                       |
|                       | directory entries     |                       |
|                       | found below that path |                       |
|                       | will be included.     |                       |
|                       | Example:              |                       |
|                       | `       /trunk, /bran |                       |
|                       | ches/*, /projectAlpha |                       |
|                       | /trunk, /sandbox/*    |                       |
|                       |    `                  |                       |
+-----------------------+-----------------------+-----------------------+
| `       tags      `   | Comma separated list  | `       tags/*      ` |
|                       | of paths categorized  |                       |
|                       | as tags. If a path    |                       |
|                       | ends with \'\*\',     |                       |
|                       | then all the          |                       |
|                       | directory entries     |                       |
|                       | found below that path |                       |
|                       | will be included.     |                       |
|                       | Example:              |                       |
|                       | `       /tags/*, /pro |                       |
|                       | jectAlpha/tags/A-1.0, |                       |
|                       |  /projectAlpha/tags/A |                       |
|                       | -v1.1      `          |                       |
+-----------------------+-----------------------+-----------------------+

### `     [svn:externals]    `

The [TracBrowser](TracBrowser) for Subversion can interpret the
`     svn:externals    ` property of folders. By default, it only turns
the URLs into links as Trac can\'t browse remote repositories.

However, if you have another Trac instance (or an other repository
browser like [​ViewVC](http://www.viewvc.org/) ) configured to browse
the target repository, then you can instruct Trac which other repository
browser to use for which external URL. This mapping is done in the
`     [svn:externals]    ` section of the [TracIni](TracIni) .

Example:

    [svn:externals]
    1 = svn://server/repos1                       http://trac/proj1/browser/$path?rev=$rev
    2 = svn://server/repos2                       http://trac/proj2/browser/$path?rev=$rev
    3 = http://theirserver.org/svn/eng-soft       http://ourserver/viewvc/svn/$path/?pathrev=25914
    4 = svn://anotherserver.com/tools_repository  http://ourserver/tracs/tools/browser/$path?rev=$rev

With the above, the
`     svn://anotherserver.com/tools_repository/tags/1.1/tools    `
external will be mapped to
`     http://ourserver/tracs/tools/browser/tags/1.1/tools?rev=    ` (and
`     rev    ` will be set to the appropriate revision number if the
external additionally specifies a revision, see the [​SVN Book on
externals](http://svnbook.red-bean.com/en/1.4/svn.advanced.externals.html)
for more details).

Note that the number used as a key in the above section is purely used
as a place holder, as the URLs themselves can\'t be used as a key due to
various limitations in the configuration file parser.

Finally, the relative URLs introduced in [​Subversion
1.5](http://subversion.apache.org/docs/release-notes/1.5.html#externals)
are not yet supported.

( *since 0.11* )

### `     [tags]    `

+-----------------------+-----------------------+-----------------------+
| `       cloud_caseles | Whether the tag cloud | `       false      `  |
| s_sort      `         | should be sorted      |                       |
|                       | case-sensitive.       |                       |
+-----------------------+-----------------------+-----------------------+
| `       cloud_mincoun | Integer threshold to  | `       1      `      |
| t      `              | hide tags with        |                       |
|                       | smaller count.        |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_forma | Set the default       | `       oldlist       |
| t      `              | format for the        | `                     |
|                       | handler of the        |                       |
|                       | `       /tags      `  |                       |
|                       | domain. ||            |                       |
|                       | `       oldlist       |                       |
|                       | `                     |                       |
|                       | (default value) ||    |                       |
|                       | The original format   |                       |
|                       | with a bulleted-list  |                       |
|                       | of \"linked-id        |                       |
|                       | description (tags)\"  |                       |
|                       | || ||                 |                       |
|                       | `       compact       |                       |
|                       | `                     |                       |
|                       | || bulleted-list of   |                       |
|                       | \"linked-description\ |                       |
|                       | "                     |                       |
|                       | || ||                 |                       |
|                       | `       table      `  |                       |
|                       | || table... (see      |                       |
|                       | corresponding column  |                       |
|                       | option) ||            |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_table | Select columns and    | `       id|descriptio |
| _cols      `          | order for table       | n|tags      `         |
|                       | format using a        |                       |
|                       | \"|\"-separated list  |                       |
|                       | of column names.      |                       |
|                       | Supported columns:    |                       |
|                       | realm, id,            |                       |
|                       | description, tags     |                       |
+-----------------------+-----------------------+-----------------------+
| `       exclude_realm | Comma-separated list  | (no default)          |
| s      `              | of realms to exclude  |                       |
|                       | from tags queries by  |                       |
|                       | default, unless       |                       |
|                       | specifically included |                       |
|                       | using                 |                       |
|                       | \"realm:realm-name\"  |                       |
|                       | in a query.           |                       |
+-----------------------+-----------------------+-----------------------+
| `       ignore_closed | Do not collect tags   | `       true      `   |
| _tickets      `       | from closed tickets.  |                       |
+-----------------------+-----------------------+-----------------------+
| `       listtagged_de | Set the default       | `       oldlist       |
| fault_format      `   | format for the        | `                     |
|                       | handler of the        |                       |
|                       | `       /tags      `  |                       |
|                       | domain. ||            |                       |
|                       | `       oldlist       |                       |
|                       | `                     |                       |
|                       | (default value) ||    |                       |
|                       | The original format   |                       |
|                       | with a bulleted-list  |                       |
|                       | of \"linked-id        |                       |
|                       | description (tags)\"  |                       |
|                       | || ||                 |                       |
|                       | `       compact       |                       |
|                       | `                     |                       |
|                       | || bulleted-list of   |                       |
|                       | \"linked-description\ |                       |
|                       | "                     |                       |
|                       | || ||                 |                       |
|                       | `       table      `  |                       |
|                       | || table... (see      |                       |
|                       | corresponding column  |                       |
|                       | option) ||            |                       |
+-----------------------+-----------------------+-----------------------+
| `       listtagged_de | Select columns and    | `       id|descriptio |
| fault_table_cols      | order for table       | n|tags      `         |
|  `                    | format using a        |                       |
|                       | \"|\"-separated list  |                       |
|                       | of column names.      |                       |
|                       | Supported columns:    |                       |
|                       | realm, id,            |                       |
|                       | description, tags     |                       |
+-----------------------+-----------------------+-----------------------+
| `       listtagged_ex | Comma-separated list  | (no default)          |
| clude_realms      `   | of realms to exclude  |                       |
|                       | from tags queries by  |                       |
|                       | default, unless       |                       |
|                       | specifically included |                       |
|                       | using                 |                       |
|                       | \"realm:realm-name\"  |                       |
|                       | in a query.           |                       |
+-----------------------+-----------------------+-----------------------+
| `       listtagged_it | Number of tagged      | `       100      `    |
| ems_per_page      `   | resources displayed   |                       |
|                       | per page in tag       |                       |
|                       | queries, by default   |                       |
+-----------------------+-----------------------+-----------------------+
| `       query_exclude | Whether tagged wiki   | `       true      `   |
| _wiki_templates       | page templates should |                       |
| `                     | be queried.           |                       |
+-----------------------+-----------------------+-----------------------+
| `       revisable_rea | Comma-separated list  | `       wiki      `   |
| lms      `            | of realms requiring   |                       |
|                       | tag change history.   |                       |
+-----------------------+-----------------------+-----------------------+
| `       ticket_fields | List of ticket fields | `       keywords      |
|       `               | to expose as tags.    |  `                    |
+-----------------------+-----------------------+-----------------------+
| `       wiki_page_lin | Link a tag to the     | `       true      `   |
| k      `              | wiki page with same   |                       |
|                       | name, if it exists.   |                       |
+-----------------------+-----------------------+-----------------------+

### `     [theme]    `

+-----------------------+-----------------------+-----------------------+
| `       enable_css    | Enable or disable     | `       false      `  |
|    `                  | custom CSS from       |                       |
|                       | theme.                |                       |
+-----------------------+-----------------------+-----------------------+
| `       theme      `  | The theme to use to   | `       default       |
|                       | style this Trac.      | `                     |
+-----------------------+-----------------------+-----------------------+

### `     [ticket]    `

+-----------------------+-----------------------+-----------------------+
| `       commit_ticket | Check that the        | `       true      `   |
| _update_check_perms   | committer has         |                       |
|     `                 | permission to perform |                       |
|                       | the requested         |                       |
|                       | operations on the     |                       |
|                       | referenced tickets.   |                       |
|                       | This requires that    |                       |
|                       | the user names be the |                       |
|                       | same for Trac and     |                       |
|                       | repository            |                       |
|                       | operations.           |                       |
+-----------------------+-----------------------+-----------------------+
| `       commit_ticket | Commands that close   | `       close closed  |
| _update_commands.clos | tickets, as a         | closes fix fixed fixe |
| e      `              | space-separated list. | s      `              |
+-----------------------+-----------------------+-----------------------+
| `       commit_ticket | Commands that add a   | `       addresses re  |
| _update_commands.refs | reference, as a       | references refs see   |
|       `               | space-separated list. |     `                 |
|                       | If set to the special |                       |
|                       | value \<ALL\>, all    |                       |
|                       | tickets referenced by |                       |
|                       | the message will get  |                       |
|                       | a reference to the    |                       |
|                       | changeset.            |                       |
+-----------------------+-----------------------+-----------------------+
| `       commit_ticket | Require commands to   | (no default)          |
| _update_envelope      | be enclosed in an     |                       |
|  `                    | envelope. Must be     |                       |
|                       | empty or contain two  |                       |
|                       | characters. For       |                       |
|                       | example, if set to    |                       |
|                       | \"\[\]\", then        |                       |
|                       | commands must be in   |                       |
|                       | the form of \[closes  |                       |
|                       | [\#4](http://trac.sas |                       |
|                       | view.org/ticket/4 "de |                       |
|                       | fect: Clean up warnin |                       |
|                       | gs in C/C++ code (clo |                       |
|                       | sed: wontfix)")       |                       |
|                       | \].                   |                       |
+-----------------------+-----------------------+-----------------------+
| `       commit_ticket | Send ticket change    | `       true      `   |
| _update_notify      ` | notification when     |                       |
|                       | updating a ticket.    |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_cc    | Default cc: list for  | (no default)          |
|    `                  | newly created         |                       |
|                       | tickets.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_compo | Default component for | (no default)          |
| nent      `           | newly created         |                       |
|                       | tickets.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_descr | Default description   | (no default)          |
| iption      `         | for newly created     |                       |
|                       | tickets.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_keywo | Default keywords for  | (no default)          |
| rds      `            | newly created         |                       |
|                       | tickets.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_miles | Default milestone for | (no default)          |
| tone      `           | newly created         |                       |
|                       | tickets.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_owner | Default owner for     | `       < default >   |
|       `               | newly created         |     `                 |
|                       | tickets.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_prior | Default priority for  | `       major      `  |
| ity      `            | newly created         |                       |
|                       | tickets.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_resol | Default resolution    | `       fixed      `  |
| ution      `          | for resolving         |                       |
|                       | (closing) tickets (   |                       |
|                       | *since 0.11* ).       |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_sever | Default severity for  | (no default)          |
| ity      `            | newly created         |                       |
|                       | tickets.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_summa | Default summary       | (no default)          |
| ry      `             | (title) for newly     |                       |
|                       | created tickets.      |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_type  | Default type for      | `       defect      ` |
|      `                | newly created tickets |                       |
|                       | ( *since 0.9* ).      |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_versi | Default version for   | (no default)          |
| on      `             | newly created         |                       |
|                       | tickets.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       max_comment_s | Don\'t accept tickets | `       262144      ` |
| ize      `            | with a too big        |                       |
|                       | comment. ( *since     |                       |
|                       | 0.11.2* )             |                       |
+-----------------------+-----------------------+-----------------------+
| `       max_descripti | Don\'t accept tickets | `       262144      ` |
| on_size      `        | with a too big        |                       |
|                       | description. ( *since |                       |
|                       | 0.11* ).              |                       |
+-----------------------+-----------------------+-----------------------+
| `       preserve_newl | Whether Wiki          | `       default       |
| ines      `           | formatter should      | `                     |
|                       | respect the new lines |                       |
|                       | present in the Wiki   |                       |
|                       | text. If set to       |                       |
|                       | \'default\', this is  |                       |
|                       | equivalent to \'yes\' |                       |
|                       | for new environments  |                       |
|                       | but keeps the old     |                       |
|                       | behavior for upgraded |                       |
|                       | environments (i.e.    |                       |
|                       | \'no\'). ( *since     |                       |
|                       | 0.11* ).              |                       |
+-----------------------+-----------------------+-----------------------+
| `       restrict_owne | Make the owner field  | `       false      `  |
| r      `              | of tickets use a      |                       |
|                       | drop-down menu. Be    |                       |
|                       | sure to understand    |                       |
|                       | the performance       |                       |
|                       | implications before   |                       |
|                       | activating this       |                       |
|                       | option. See           |                       |
|                       | [Assign-to as         |                       |
|                       | Drop-Down             |                       |
|                       | List](http://trac.sas |                       |
|                       | view.org/wiki/TracTic |                       |
|                       | kets#Assign-toasDrop- |                       |
|                       | DownList)             |                       |
|                       | . Please note that    |                       |
|                       | e-mail addresses are  |                       |
|                       | **not** obfuscated in |                       |
|                       | the resulting         |                       |
|                       | drop-down menu, so    |                       |
|                       | this option should    |                       |
|                       | not be used if e-mail |                       |
|                       | addresses must remain |                       |
|                       | protected. ( *since   |                       |
|                       | 0.9* )                |                       |
+-----------------------+-----------------------+-----------------------+
| `       workflow      | Ordered list of       | `       ConfigurableT |
|  `                    | workflow controllers  | icketWorkflow      `  |
|                       | to use for ticket     |                       |
|                       | actions ( *since      |                       |
|                       | 0.11* ).              |                       |
+-----------------------+-----------------------+-----------------------+

### `     [ticket-custom]    `

In this section, you can define additional fields for tickets. See
[TracTicketsCustomFields](TracTicketsCustomFields) for more details.

### `     [ticket-workflow]    `

The workflow for tickets is controlled by plugins. By default, there\'s
only a `     ConfigurableTicketWorkflow    ` component in charge. That
component allows the workflow to be configured via this section in the
`     trac.ini    ` file. See [TracWorkflow](TracWorkflow) for more
details.

( *since 0.11* )

### `     [timeline]    `

+-----------------------+-----------------------+-----------------------+
| `       abbreviated_m | Whether               | `       true      `   |
| essages      `        | wiki-formatted event  |                       |
|                       | messages should be    |                       |
|                       | truncated or not.     |                       |
|                       | This only affects the |                       |
|                       | default rendering,    |                       |
|                       | and can be overriden  |                       |
|                       | by specific event     |                       |
|                       | providers, see their  |                       |
|                       | own documentation. (  |                       |
|                       | *Since 0.11* )        |                       |
+-----------------------+-----------------------+-----------------------+
| `       changeset_col | Whether consecutive   | `       false      `  |
| lapse_events      `   | changesets from the   |                       |
|                       | same author having    |                       |
|                       | exactly the same      |                       |
|                       | message should be     |                       |
|                       | presented as one      |                       |
|                       | event. That event     |                       |
|                       | will link to the      |                       |
|                       | range of changesets   |                       |
|                       | in the log view. (    |                       |
|                       | *since 0.11* )        |                       |
+-----------------------+-----------------------+-----------------------+
| `       changeset_lon | Whether               | `       false      `  |
| g_messages      `     | wiki-formatted        |                       |
|                       | changeset messages    |                       |
|                       | should be multiline   |                       |
|                       | or not. If this       |                       |
|                       | option is not         |                       |
|                       | specified or is false |                       |
|                       | and                   |                       |
|                       | `       wiki_format_m |                       |
|                       | essages      `        |                       |
|                       | is set to true,       |                       |
|                       | changeset messages    |                       |
|                       | will be single line   |                       |
|                       | only, losing some     |                       |
|                       | formatting (bullet    |                       |
|                       | points, etc).         |                       |
+-----------------------+-----------------------+-----------------------+
| `       changeset_sho | Number of files to    | `       0      `      |
| w_files      `        | show (                |                       |
|                       | `       -1      ` for |                       |
|                       | unlimited,            |                       |
|                       | `       0      ` to   |                       |
|                       | disable). This can    |                       |
|                       | also be               |                       |
|                       | `       location      |                       |
|                       |  `                    |                       |
|                       | , for showing the     |                       |
|                       | common prefix for the |                       |
|                       | changed files. (since |                       |
|                       | 0.11).                |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_daysb | Default number of     | `       30      `     |
| ack      `            | days displayed in the |                       |
|                       | Timeline, in days. (  |                       |
|                       | *since 0.9.* )        |                       |
+-----------------------+-----------------------+-----------------------+
| `       max_daysback  | Maximum number of     | `       90      `     |
|      `                | days (-1 for          |                       |
|                       | unlimited)            |                       |
|                       | displayable in the    |                       |
|                       | Timeline. ( *since    |                       |
|                       | 0.11* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       newticket_for | Which formatter       | `       oneliner      |
| matter      `         | flavor (e.g. \'html\' |  `                    |
|                       | or \'oneliner\')      |                       |
|                       | should be used when   |                       |
|                       | presenting the        |                       |
|                       | description for new   |                       |
|                       | tickets. If           |                       |
|                       | \'oneliner\', the     |                       |
|                       | \[timeline\]          |                       |
|                       | abbreviated\_messages |                       |
|                       | option applies. (     |                       |
|                       | *since 0.11* ).       |                       |
+-----------------------+-----------------------+-----------------------+
| `       ticket_show_d | Enable the display of | `       false      `  |
| etails      `         | all ticket changes in |                       |
|                       | the timeline, not     |                       |
|                       | only open / close     |                       |
|                       | operations ( *since   |                       |
|                       | 0.9* ).               |                       |
+-----------------------+-----------------------+-----------------------+

### `     [trac]    `

+-----------------------+-----------------------+-----------------------+
| `       auth_cookie_l | Lifetime of the       | `       0      `      |
| ifetime      `        | authentication        |                       |
|                       | cookie, in seconds.   |                       |
|                       | This value determines |                       |
|                       | how long the browser  |                       |
|                       | will cache            |                       |
|                       | authentication        |                       |
|                       | information, and      |                       |
|                       | therefore, after how  |                       |
|                       | much inactivity a     |                       |
|                       | user will have to log |                       |
|                       | in again. The default |                       |
|                       | value of 0 makes the  |                       |
|                       | cookie expire at the  |                       |
|                       | end of the browsing   |                       |
|                       | session. ( *since     |                       |
|                       | 0.12* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       auth_cookie_p | Path for the          | (no default)          |
| ath      `            | authentication        |                       |
|                       | cookie. Set this to   |                       |
|                       | the common base path  |                       |
|                       | of several Trac       |                       |
|                       | instances if you want |                       |
|                       | them to share the     |                       |
|                       | cookie. ( *since      |                       |
|                       | 0.12* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       authz_file    | The path to the       | (no default)          |
|    `                  | Subversion            |                       |
|                       | [​authorization       |                       |
|                       | (authz)               |                       |
|                       | file](http://svnbook. |                       |
|                       | red-bean.com/en/1.5/s |                       |
|                       | vn.serverconfig.pathb |                       |
|                       | asedauthz.html)       |                       |
|                       | . To enable authz     |                       |
|                       | permission checking,  |                       |
|                       | the                   |                       |
|                       | `       AuthzSourcePo |                       |
|                       | licy      `           |                       |
|                       | permission policy     |                       |
|                       | must be added to      |                       |
|                       | `       [trac] permis |                       |
|                       | sion_policies      `  |                       |
|                       | .                     |                       |
+-----------------------+-----------------------+-----------------------+
| `       authz_module_ | The module prefix     | (no default)          |
| name      `           | used in the           |                       |
|                       | `       authz_file    |                       |
|                       |    `                  |                       |
|                       | for the default       |                       |
|                       | repository. If left   |                       |
|                       | empty, the global     |                       |
|                       | section is used.      |                       |
+-----------------------+-----------------------+-----------------------+
| `       auto_preview_ | Inactivity timeout in | `       2.0      `    |
| timeout      `        | seconds after which   |                       |
|                       | the automatic wiki    |                       |
|                       | preview triggers an   |                       |
|                       | update. This option   |                       |
|                       | can contain           |                       |
|                       | floating-point        |                       |
|                       | values. The lower the |                       |
|                       | setting, the more     |                       |
|                       | requests will be made |                       |
|                       | to the server. Set    |                       |
|                       | this to 0 to disable  |                       |
|                       | automatic preview.    |                       |
|                       | The default is 2.0    |                       |
|                       | seconds. ( *since     |                       |
|                       | 0.12* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       auto_reload   | Automatically reload  | `       false      `  |
|     `                 | template files after  |                       |
|                       | modification.         |                       |
+-----------------------+-----------------------+-----------------------+
| `       backup_dir    | Database backup       | `       db      `     |
|    `                  | location              |                       |
+-----------------------+-----------------------+-----------------------+
| `       base_url      | Reference URL for the | (no default)          |
|  `                    | Trac deployment. This |                       |
|                       | is the base URL that  |                       |
|                       | will be used when     |                       |
|                       | producing documents   |                       |
|                       | that will be used     |                       |
|                       | outside of the web    |                       |
|                       | browsing context,     |                       |
|                       | like for example when |                       |
|                       | inserting URLs        |                       |
|                       | pointing to Trac      |                       |
|                       | resources in          |                       |
|                       | notification e-mails. |                       |
+-----------------------+-----------------------+-----------------------+
| `       check_auth_ip | Whether the IP        | `       false      `  |
|       `               | address of the user   |                       |
|                       | should be checked for |                       |
|                       | authentication (      |                       |
|                       | *since 0.9* ).        |                       |
+-----------------------+-----------------------+-----------------------+
| `       database      | Database connection   | `       sqlite:db/tra |
|  `                    | [string](TracEnvironm | c.db      `           |
|                       | ent#DatabaseConnectio |                       |
|                       | nStrings)             |                       |
|                       | for this project      |                       |
+-----------------------+-----------------------+-----------------------+
| `       debug_sql     | Show the SQL queries  | `       false      `  |
|   `                   | in the Trac log, at   |                       |
|                       | DEBUG level. *(Since  |                       |
|                       | 0.11.5)*              |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_chars | Charset to be used    | `       utf-8      `  |
| et      `             | when in doubt.        |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_date_ | The date format.      | (no default)          |
| format      `         | Valid options are     |                       |
|                       | \'iso8601\' for       |                       |
|                       | selecting ISO 8601    |                       |
|                       | format, or leave it   |                       |
|                       | empty which means the |                       |
|                       | default date format   |                       |
|                       | will be inferred from |                       |
|                       | the browser\'s        |                       |
|                       | default language. (   |                       |
|                       | *since 1.0* )         |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_datei | The date information  | `       relative      |
| nfo_format      `     | format. Valid options |  `                    |
|                       | are \'relative\' for  |                       |
|                       | displaying relative   |                       |
|                       | format and            |                       |
|                       | \'absolute\' for      |                       |
|                       | displaying absolute   |                       |
|                       | format. ( *since 1.0* |                       |
|                       | )                     |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_handl | Name of the component | `       WikiModule    |
| er      `             | that handles requests |    `                  |
|                       | to the base URL.      |                       |
|                       | Options include       |                       |
|                       | `       TimelineModul |                       |
|                       | e      `              |                       |
|                       | ,                     |                       |
|                       | `       RoadmapModule |                       |
|                       |       `               |                       |
|                       | ,                     |                       |
|                       | `       BrowserModule |                       |
|                       |       `               |                       |
|                       | ,                     |                       |
|                       | `       QueryModule   |                       |
|                       |     `                 |                       |
|                       | ,                     |                       |
|                       | `       ReportModule  |                       |
|                       |      `                |                       |
|                       | ,                     |                       |
|                       | `       TicketModule  |                       |
|                       |      `                |                       |
|                       | and                   |                       |
|                       | `       WikiModule    |                       |
|                       |    `                  |                       |
|                       | . The default is      |                       |
|                       | `       WikiModule    |                       |
|                       |    `                  |                       |
|                       | . ( *since 0.9* )     |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_langu | The preferred         | (no default)          |
| age      `            | language to use if no |                       |
|                       | user preference has   |                       |
|                       | been set. ( *since    |                       |
|                       | 0.12.1* )             |                       |
+-----------------------+-----------------------+-----------------------+
| `       default_timez | The default timezone  | (no default)          |
| one      `            | to use                |                       |
+-----------------------+-----------------------+-----------------------+
| `       genshi_cache_ | The maximum number of | `       128      `    |
| size      `           | templates that the    |                       |
|                       | template loader will  |                       |
|                       | cache in memory. The  |                       |
|                       | default value is 128. |                       |
|                       | You may want to       |                       |
|                       | choose a higher value |                       |
|                       | if your site uses a   |                       |
|                       | larger number of      |                       |
|                       | templates, and you    |                       |
|                       | have enough memory to |                       |
|                       | spare, or you can     |                       |
|                       | reduce it if you are  |                       |
|                       | short on memory.      |                       |
+-----------------------+-----------------------+-----------------------+
| `       htdocs_locati | Base URL for serving  | (no default)          |
| on      `             | the core static       |                       |
|                       | resources below       |                       |
|                       | `       /chrome/commo |                       |
|                       | n/      `             |                       |
|                       | . It can be left      |                       |
|                       | empty, and Trac will  |                       |
|                       | simply serve those    |                       |
|                       | resources itself.     |                       |
|                       | Advanced users can    |                       |
|                       | use this together     |                       |
|                       | with [trac-admin \... |                       |
|                       | deploy                |                       |
|                       | \<deploydir\>](TracAd |                       |
|                       | min)                  |                       |
|                       | to allow serving the  |                       |
|                       | static resources for  |                       |
|                       | Trac directly from    |                       |
|                       | the web server. Note  |                       |
|                       | however that this     |                       |
|                       | only applies to the   |                       |
|                       | `       <deploydir>/h |                       |
|                       | tdocs/common      `   |                       |
|                       | directory, the other  |                       |
|                       | deployed resources    |                       |
|                       | (i.e. those from      |                       |
|                       | plugins) will not be  |                       |
|                       | made available this   |                       |
|                       | way and additional    |                       |
|                       | rewrite rules will be |                       |
|                       | needed in the web     |                       |
|                       | server.               |                       |
+-----------------------+-----------------------+-----------------------+
| `       ignore_auth_c | Whether login names   | `       false      `  |
| ase      `            | should be converted   |                       |
|                       | to lower case (       |                       |
|                       | *since 0.9* ).        |                       |
+-----------------------+-----------------------+-----------------------+
| `       jquery_locati | Location of the       | (no default)          |
| on      `             | jQuery JavaScript     |                       |
|                       | library (version      |                       |
|                       | 1.7.2). An empty      |                       |
|                       | value loads jQuery    |                       |
|                       | from the copy bundled |                       |
|                       | with Trac.            |                       |
|                       | Alternatively, jQuery |                       |
|                       | could be loaded from  |                       |
|                       | a CDN, for example:   |                       |
|                       | [​http://code.jquery. |                       |
|                       | com/jquery-1.7.2.min. |                       |
|                       | js](http://code.jquer |                       |
|                       | y.com/jquery-1.7.2.mi |                       |
|                       | n.js)                 |                       |
|                       | ,                     |                       |
|                       | [​http://ajax.aspnetc |                       |
|                       | dn.com/ajax/jQuery/jq |                       |
|                       | uery-1.7.2.min.js](ht |                       |
|                       | tp://ajax.aspnetcdn.c |                       |
|                       | om/ajax/jQuery/jquery |                       |
|                       | -1.7.2.min.js)        |                       |
|                       | or                    |                       |
|                       | [​https://ajax.google |                       |
|                       | apis.com/ajax/libs/jq |                       |
|                       | uery/1.7.2/jquery.min |                       |
|                       | .js](https://ajax.goo |                       |
|                       | gleapis.com/ajax/libs |                       |
|                       | /jquery/1.7.2/jquery. |                       |
|                       | min.js)               |                       |
|                       | . ( *since 1.0* )     |                       |
+-----------------------+-----------------------+-----------------------+
| `       jquery_ui_loc | Location of the       | (no default)          |
| ation      `          | jQuery UI JavaScript  |                       |
|                       | library (version      |                       |
|                       | 1.8.21). An empty     |                       |
|                       | value loads jQuery UI |                       |
|                       | from the copy bundled |                       |
|                       | with Trac.            |                       |
|                       | Alternatively, jQuery |                       |
|                       | UI could be loaded    |                       |
|                       | from a CDN, for       |                       |
|                       | example:              |                       |
|                       | [​https://ajax.google |                       |
|                       | apis.com/ajax/libs/jq |                       |
|                       | ueryui/1.8.21/jquery- |                       |
|                       | ui.min.js](https://aj |                       |
|                       | ax.googleapis.com/aja |                       |
|                       | x/libs/jqueryui/1.8.2 |                       |
|                       | 1/jquery-ui.min.js)   |                       |
|                       | or                    |                       |
|                       | [​http://ajax.aspnetc |                       |
|                       | dn.com/ajax/jquery.ui |                       |
|                       | /1.8.21/jquery-ui.min |                       |
|                       | .js](http://ajax.aspn |                       |
|                       | etcdn.com/ajax/jquery |                       |
|                       | .ui/1.8.21/jquery-ui. |                       |
|                       | min.js)               |                       |
|                       | . ( *since 1.0* )     |                       |
+-----------------------+-----------------------+-----------------------+
| `       jquery_ui_the | Location of the theme | (no default)          |
| me_location      `    | to be used with the   |                       |
|                       | jQuery UI JavaScript  |                       |
|                       | library (version      |                       |
|                       | 1.8.21). An empty     |                       |
|                       | value loads the       |                       |
|                       | custom Trac jQuery UI |                       |
|                       | theme from the copy   |                       |
|                       | bundled with Trac.    |                       |
|                       | Alternatively, a      |                       |
|                       | jQuery UI theme could |                       |
|                       | be loaded from a CDN, |                       |
|                       | for example:          |                       |
|                       | [​https://ajax.google |                       |
|                       | apis.com/ajax/libs/jq |                       |
|                       | ueryui/1.8.21/themes/ |                       |
|                       | start/jquery-ui.css]( |                       |
|                       | https://ajax.googleap |                       |
|                       | is.com/ajax/libs/jque |                       |
|                       | ryui/1.8.21/themes/st |                       |
|                       | art/jquery-ui.css)    |                       |
|                       | or                    |                       |
|                       | [​http://ajax.aspnetc |                       |
|                       | dn.com/ajax/jquery.ui |                       |
|                       | /1.8.21/themes/start/ |                       |
|                       | jquery-ui.css](http:/ |                       |
|                       | /ajax.aspnetcdn.com/a |                       |
|                       | jax/jquery.ui/1.8.21/ |                       |
|                       | themes/start/jquery-u |                       |
|                       | i.css)                |                       |
|                       | . ( *since 1.0* )     |                       |
+-----------------------+-----------------------+-----------------------+
| `       mainnav       | Order of the items to | `       wiki, timelin |
| `                     | display in the        | e, roadmap, browser,  |
|                       | `       mainnav       | tickets, newticket, s |
|                       | `                     | earch      `          |
|                       | navigation bar,       |                       |
|                       | listed by IDs. See    |                       |
|                       | also                  |                       |
|                       | [TracNavigation](Trac |                       |
|                       | Navigation)           |                       |
|                       | .                     |                       |
+-----------------------+-----------------------+-----------------------+
| `       metanav       | Order of the items to | `       login, logout |
| `                     | display in the        | , prefs, help, about  |
|                       | `       metanav       |      `                |
|                       | `                     |                       |
|                       | navigation bar,       |                       |
|                       | listed by IDs. See    |                       |
|                       | also                  |                       |
|                       | [TracNavigation](Trac |                       |
|                       | Navigation)           |                       |
|                       | .                     |                       |
+-----------------------+-----------------------+-----------------------+
| `       mysqldump_pat | Location of mysqldump | `       mysqldump     |
| h      `              | for MySQL database    |   `                   |
|                       | backups               |                       |
+-----------------------+-----------------------+-----------------------+
| `       never_obfusca | Never obfuscate       | `       false      `  |
| te_mailto      `      | `       mailto:       |                       |
|                       | `                     |                       |
|                       | links explicitly      |                       |
|                       | written in the wiki,  |                       |
|                       | even if               |                       |
|                       | `       show_email_ad |                       |
|                       | dresses      `        |                       |
|                       | is false or the user  |                       |
|                       | has not the           |                       |
|                       | EMAIL\_VIEW           |                       |
|                       | permission ( *since   |                       |
|                       | 0.11.6* ).            |                       |
+-----------------------+-----------------------+-----------------------+
| `       permission_po | List of components    | `       DefaultPermis |
| licies      `         | implementing          | sionPolicy, LegacyAtt |
|                       | `       IPermissionPo | achmentPolicy      `  |
|                       | licy      `           |                       |
|                       | , in the order in     |                       |
|                       | which they will be    |                       |
|                       | applied. These        |                       |
|                       | components manage     |                       |
|                       | fine-grained access   |                       |
|                       | control to Trac       |                       |
|                       | resources. Defaults   |                       |
|                       | to the                |                       |
|                       | [DefaultPermissionPol |                       |
|                       | icy?](DefaultPermissi |                       |
|                       | onPolicy)             |                       |
|                       | (pre-0.11 behavior)   |                       |
|                       | and                   |                       |
|                       | [LegacyAttachmentPoli |                       |
|                       | cy?](LegacyAttachment |                       |
|                       | Policy)               |                       |
|                       | (map ATTACHMENT\_\*   |                       |
|                       | permissions to realm  |                       |
|                       | specific ones)        |                       |
+-----------------------+-----------------------+-----------------------+
| `       permission_st | Name of the component | `       DefaultPermis |
| ore      `            | implementing          | sionStore      `      |
|                       | `       IPermissionSt |                       |
|                       | ore      `            |                       |
|                       | , which is used for   |                       |
|                       | managing user and     |                       |
|                       | group permissions.    |                       |
+-----------------------+-----------------------+-----------------------+
| `       pg_dump_path  | Location of pg\_dump  | `       pg_dump       |
|      `                | for Postgres database | `                     |
|                       | backups               |                       |
+-----------------------+-----------------------+-----------------------+
| `       repository_di | Path to the default   | (no default)          |
| r      `              | repository. This can  |                       |
|                       | also be a relative    |                       |
|                       | path ( *since 0.11*   |                       |
|                       | ). This option is     |                       |
|                       | deprecated, and       |                       |
|                       | repositories should   |                       |
|                       | be defined in the     |                       |
|                       | [repositories](http:/ |                       |
|                       | /trac.sasview.org/wik |                       |
|                       | i/TracIni#repositorie |                       |
|                       | s-section)            |                       |
|                       | section, or using the |                       |
|                       | \"Repositories\"      |                       |
|                       | admin panel. ( *since |                       |
|                       | 0.12* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       repository_sy | List of repositories  | `       (default)     |
| nc_per_request      ` | that should be        |   `                   |
|                       | synchronized on every |                       |
|                       | page request. Leave   |                       |
|                       | this option empty if  |                       |
|                       | you have set up       |                       |
|                       | post-commit hooks     |                       |
|                       | calling               |                       |
|                       | `       trac-admin $E |                       |
|                       | NV changeset added    |                       |
|                       |    `                  |                       |
|                       | on all your           |                       |
|                       | repositories          |                       |
|                       | (recommended).        |                       |
|                       | Otherwise, set it to  |                       |
|                       | a comma-separated     |                       |
|                       | list of repository    |                       |
|                       | names. Note that this |                       |
|                       | will negatively       |                       |
|                       | affect performance,   |                       |
|                       | and will prevent      |                       |
|                       | changeset listeners   |                       |
|                       | from receiving events |                       |
|                       | from the repositories |                       |
|                       | specified here. The   |                       |
|                       | default is to         |                       |
|                       | synchronize the       |                       |
|                       | default repository,   |                       |
|                       | for backward          |                       |
|                       | compatibility. (      |                       |
|                       | *since 0.12* )        |                       |
+-----------------------+-----------------------+-----------------------+
| `       repository_ty | Default repository    | `       svn      `    |
| pe      `             | connector type. (     |                       |
|                       | *since 0.10* ) This   |                       |
|                       | is also used as the   |                       |
|                       | default repository    |                       |
|                       | type for repositories |                       |
|                       | defined in            |                       |
|                       | [TracIni\#repositorie |                       |
|                       | s-section             |                       |
|                       | repositories](http:// |                       |
|                       | trac.sasview.org/wiki |                       |
|                       | /TracIni#repositories |                       |
|                       | -section%20repositori |                       |
|                       | es)                   |                       |
|                       | or using the          |                       |
|                       | \"Repositories\"      |                       |
|                       | admin panel. ( *since |                       |
|                       | 0.12* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       request_filte | Ordered list of       | (no default)          |
| rs      `             | filters to apply to   |                       |
|                       | all requests ( *since |                       |
|                       | 0.10* ).              |                       |
+-----------------------+-----------------------+-----------------------+
| `       resizable_tex | Make                  | `       true      `   |
| tareas      `         | `       <textarea>    |                       |
|                       |    `                  |                       |
|                       | fields resizable.     |                       |
|                       | Requires JavaScript.  |                       |
|                       | ( *since 0.12* )      |                       |
+-----------------------+-----------------------+-----------------------+
| `       secure_cookie | Restrict cookies to   | `       false      `  |
| s      `              | HTTPS connections.    |                       |
|                       | When true, set the    |                       |
|                       | `       secure      ` |                       |
|                       | flag on all cookies   |                       |
|                       | so that they are only |                       |
|                       | sent to the server on |                       |
|                       | HTTPS connections.    |                       |
|                       | Use this if your Trac |                       |
|                       | instance is only      |                       |
|                       | accessible through    |                       |
|                       | HTTPS. ( *since       |                       |
|                       | 0.11.2* )             |                       |
+-----------------------+-----------------------+-----------------------+
| `       show_email_ad | Show email addresses  | `       false      `  |
| dresses      `        | instead of usernames. |                       |
|                       | If false, we          |                       |
|                       | obfuscate email       |                       |
|                       | addresses. ( *since   |                       |
|                       | 0.11* )               |                       |
+-----------------------+-----------------------+-----------------------+
| `       show_ip_addre | Show IP addresses for | `       false      `  |
| sses      `           | resource edits (e.g.  |                       |
|                       | wiki). ( *since       |                       |
|                       | 0.11.3* )             |                       |
+-----------------------+-----------------------+-----------------------+
| `       timeout       | Timeout value for     | `       20      `     |
| `                     | database connection,  |                       |
|                       | in seconds. Use \'0\' |                       |
|                       | to specify *no        |                       |
|                       | timeout* . *(Since    |                       |
|                       | 0.11)*                |                       |
+-----------------------+-----------------------+-----------------------+
| `       use_base_url_ | Optionally use        | `       false      `  |
| for_redirect      `   | `       [trac] base_u |                       |
|                       | rl      `             |                       |
|                       | for redirects. In     |                       |
|                       | some configurations,  |                       |
|                       | usually involving     |                       |
|                       | running Trac behind a |                       |
|                       | HTTP proxy, Trac      |                       |
|                       | can\'t automatically  |                       |
|                       | reconstruct the URL   |                       |
|                       | that is used to       |                       |
|                       | access it. You may    |                       |
|                       | need to use this      |                       |
|                       | option to force Trac  |                       |
|                       | to use the            |                       |
|                       | `       base_url      |                       |
|                       |  `                    |                       |
|                       | setting also for      |                       |
|                       | redirects. This       |                       |
|                       | introduces the        |                       |
|                       | obvious limitation    |                       |
|                       | that this environment |                       |
|                       | will only be usable   |                       |
|                       | when accessible from  |                       |
|                       | that URL, as          |                       |
|                       | redirects are         |                       |
|                       | frequently used.      |                       |
|                       | *(since 0.10.5)*      |                       |
+-----------------------+-----------------------+-----------------------+
| `       use_xsendfile | When true, send a     | `       false      `  |
|       `               | `       X-Sendfile    |                       |
|                       |    `                  |                       |
|                       | header and no content |                       |
|                       | when sending files    |                       |
|                       | from the filesystem,  |                       |
|                       | so that the web       |                       |
|                       | server handles the    |                       |
|                       | content. This         |                       |
|                       | requires a web server |                       |
|                       | that knows how to     |                       |
|                       | handle such a header, |                       |
|                       | like Apache with      |                       |
|                       | `       mod_xsendfile |                       |
|                       |       `               |                       |
|                       | or lighttpd. ( *since |                       |
|                       | 1.0* )                |                       |
+-----------------------+-----------------------+-----------------------+

### `     [tracmath]    `

+-----------------------+-----------------------+-----------------------+
| `       cache_dir     | The directory that    | `       tmcache       |
|   `                   | will be used to cache | `                     |
|                       | the generated images. |                       |
|                       | If not given as an    |                       |
|                       | absolute path, the    |                       |
|                       | path will be relative |                       |
|                       | to the Trac           |                       |
|                       | environment\'s        |                       |
|                       | directory.            |                       |
+-----------------------+-----------------------+-----------------------+
| `       gs_cmd      ` | Full path to the gs   | `       /usr/bin/gs   |
|                       | program (including    |     `                 |
|                       | the filename).        |                       |
+-----------------------+-----------------------+-----------------------+
| `       invalid_comma |                       | `       \newcommand,  |
| nds      `            |                       | \providecommand, \ren |
|                       |                       | ewcommand, \input, \d |
|                       |                       | ef, \edef, \gdef, \xd |
|                       |                       | ef, \loop, \csname, \ |
|                       |                       | catcode, \output, \ev |
|                       |                       | erycr, \everypar, \ev |
|                       |                       | erymath, \everyhbox,  |
|                       |                       | \everyvbox, \everyjob |
|                       |                       | , \openin, \read, \op |
|                       |                       | enout, \write, ^^     |
|                       |                       |   `                   |
+-----------------------+-----------------------+-----------------------+
| `       max_png       | The maximum number of | `       500      `    |
| `                     | files that the cache  |                       |
|                       | should contain.       |                       |
+-----------------------+-----------------------+-----------------------+
| `       pdflatex_cmd  | Full path to the      | `       /usr/bin/pdfl |
|      `                | pdflatex program      | atex      `           |
|                       | (including the        |                       |
|                       | filename).            |                       |
+-----------------------+-----------------------+-----------------------+
| `       png_resolutio | PNG resolution when   | `       110      `    |
| n      `              | rendering.            |                       |
+-----------------------+-----------------------+-----------------------+
| `       use_dollars   | Should support for    | `       false      `  |
|     `                 | dollar wiki syntax be |                       |
|                       | enabled.              |                       |
+-----------------------+-----------------------+-----------------------+

### `     [tracwysiwyg]    `

+-----------------------+-----------------------+-----------------------+
| `       templates     | List of template      | (no default)          |
|   `                   | names that the plugin |                       |
|                       | will show a WYSIWYG   |                       |
|                       | editor on each        |                       |
|                       | [TracWiki](TracWiki)  |                       |
|                       | textarea. The plugin  |                       |
|                       | shows on all pages by |                       |
|                       | default.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       wysiwyg_style | Add stylesheets to    | (no default)          |
| sheets      `         | the WYSIWYG editor    |                       |
+-----------------------+-----------------------+-----------------------+

### `     [versioncontrol]    `

+-----------------------+-----------------------+-----------------------+
| `       allowed_repos | Comma-separated list  | (no default)          |
| itory_dir_prefixes    | of allowed prefixes   |                       |
|    `                  | for repository        |                       |
|                       | directories when      |                       |
|                       | adding and editing    |                       |
|                       | repositories in the   |                       |
|                       | repository admin      |                       |
|                       | panel. If the list is |                       |
|                       | empty, all repository |                       |
|                       | directories are       |                       |
|                       | allowed. ( *since     |                       |
|                       | 0.12.1* )             |                       |
+-----------------------+-----------------------+-----------------------+

### `     [wiki]    `

+-----------------------+-----------------------+-----------------------+
| `       ignore_missin | Enable/disable        | `       false      `  |
| g_pages      `        | highlighting          |                       |
|                       | [CamelCase](CamelCase |                       |
|                       | )                     |                       |
|                       | links to missing      |                       |
|                       | pages ( *since 0.9*   |                       |
|                       | ).                    |                       |
+-----------------------+-----------------------+-----------------------+
| `       max_size      | Maximum allowed wiki  | `       262144      ` |
|  `                    | page size in bytes. ( |                       |
|                       | *since 0.11.2* )      |                       |
+-----------------------+-----------------------+-----------------------+
| `       render_unsafe | Enable/disable the    | `       false      `  |
| _content      `       | use of unsafe HTML    |                       |
|                       | tags such as          |                       |
|                       | `       <script>      |                       |
|                       |  `                    |                       |
|                       | or                    |                       |
|                       | `       <embed>       |                       |
|                       | `                     |                       |
|                       | with the HTML         |                       |
|                       | [WikiProcessor](WikiP |                       |
|                       | rocessors)            |                       |
|                       | ( *since 0.10.4* ).   |                       |
|                       | For public sites      |                       |
|                       | where anonymous users |                       |
|                       | can edit the wiki it  |                       |
|                       | is recommended to     |                       |
|                       | leave this option     |                       |
|                       | disabled (which is    |                       |
|                       | the default).         |                       |
+-----------------------+-----------------------+-----------------------+
| `       safe_schemes  | List of URI schemes   | `       cvs, file, ft |
|      `                | considered \"safe\",  | p, git, irc, http, ht |
|                       | that will be rendered | tps, news, sftp, smb, |
|                       | as external links     |  ssh, svn, svn+ssh    |
|                       | even if               |    `                  |
|                       | `       [wiki] render |                       |
|                       | _unsafe_content       |                       |
|                       | `                     |                       |
|                       | is                    |                       |
|                       | `       false      `  |                       |
|                       | . ( *since 0.11.8* )  |                       |
+-----------------------+-----------------------+-----------------------+
| `       split_page_na | Enable/disable        | `       false      `  |
| mes      `            | splitting the         |                       |
|                       | [WikiPageNames](WikiP |                       |
|                       | ageNames)             |                       |
|                       | with space characters |                       |
|                       | ( *since 0.10* ).     |                       |
+-----------------------+-----------------------+-----------------------+

### `     [wikiextras]    `

+-----------------------+-----------------------+-----------------------+
| `       done_phrases  | Analogous to          | `       DONE, DEBUGGE |
|      `                | `       FIXME      `  | D, FIXED, REVIEWED    |
|                       | -phrases, but         |    `                  |
|                       | presentation is less  |                       |
|                       | eye-catching.         |                       |
+-----------------------+-----------------------+-----------------------+
| `       fixme_phrases | A list of attentional | `       BUG, FIXME    |
|       `               | phrases or single     |    `                  |
|                       | words, separated by   |                       |
|                       | comma (               |                       |
|                       | `       ,      ` )    |                       |
|                       | that will be          |                       |
|                       | highlighted to catch  |                       |
|                       | attention. Any        |                       |
|                       | delimiter             |                       |
|                       | `       ():<>      `  |                       |
|                       | adjacent to a phrase  |                       |
|                       | will not be           |                       |
|                       | presented. (i.e. do   |                       |
|                       | not include any of    |                       |
|                       | these delimiters in   |                       |
|                       | this list). This      |                       |
|                       | makes it possible to  |                       |
|                       | naturally write, for  |                       |
|                       | example,              |                       |
|                       | `       FIXME:      ` |                       |
|                       | in a wiki text, but   |                       |
|                       | view the phrase       |                       |
|                       | highlighted without   |                       |
|                       | the colon (           |                       |
|                       | `       :      ` )    |                       |
|                       | which would not look  |                       |
|                       | natural. Use the      |                       |
|                       | `       ShowPhrases   |                       |
|                       |     `                 |                       |
|                       | macro to show a list  |                       |
|                       | of currently defined  |                       |
|                       | phrases.              |                       |
+-----------------------+-----------------------+-----------------------+
| `       icon_limit    | To prevent exhaustive | `       32      `     |
|    `                  | network traffic,      |                       |
|                       | limit the maximum     |                       |
|                       | number of icons       |                       |
|                       | generated by the      |                       |
|                       | macro                 |                       |
|                       | `       Icon      ` . |                       |
|                       | Set to 0 for          |                       |
|                       | unlimited number of   |                       |
|                       | icons (this will      |                       |
|                       | produce exhaustive    |                       |
|                       | network traffic---you |                       |
|                       | have been warned!)    |                       |
+-----------------------+-----------------------+-----------------------+
| `       lbox_width    | Width of left aligned | `       300      `    |
|    `                  | boxes (defaults to    |                       |
|                       | `       rbox_width    |                       |
|                       |    `                  |                       |
|                       | ).                    |                       |
+-----------------------+-----------------------+-----------------------+
| `       rbox_width    | Width of right        | `       300      `    |
|    `                  | aligned boxes.        |                       |
+-----------------------+-----------------------+-----------------------+
| `       shadowless_bo | Use shadowless boxes. | `       false      `  |
| xes      `            |                       |                       |
+-----------------------+-----------------------+-----------------------+
| `       shadowless_ic | Use shadowless icons. | `       false      `  |
| ons      `            |                       |                       |
+-----------------------+-----------------------+-----------------------+
| `       showicons_lim | To prevent exhaustive | `       96      `     |
| it      `             | network traffic,      |                       |
|                       | limit the maximum     |                       |
|                       | number of icons       |                       |
|                       | generated by the      |                       |
|                       | macro                 |                       |
|                       | `       ShowIcons     |                       |
|                       |   `                   |                       |
|                       | . Set to 0 for        |                       |
|                       | unlimited number of   |                       |
|                       | icons (this will      |                       |
|                       | produce exhaustive    |                       |
|                       | network traffic---you |                       |
|                       | have been warned!)    |                       |
+-----------------------+-----------------------+-----------------------+
| `       todo_phrases  | Analogous to          | `       REVIEW, TODO  |
|      `                | `       FIXME      `  |      `                |
|                       | -phrases, but         |                       |
|                       | presentation is less  |                       |
|                       | eye-catching.         |                       |
+-----------------------+-----------------------+-----------------------+
| `       wide_toc      | Right aligned boxes   | `       false      `  |
|  `                    | with table of         |                       |
|                       | contents, produced by |                       |
|                       | the                   |                       |
|                       | `       PageOutline   |                       |
|                       |     `                 |                       |
|                       | macro, are either as  |                       |
|                       | wide as ordinary      |                       |
|                       | right aligned boxes ( |                       |
|                       | `       true      ` ) |                       |
|                       | or narrow (           |                       |
|                       | `       false      `  |                       |
|                       | ).                    |                       |
+-----------------------+-----------------------+-----------------------+

### `     [wikiextras-custom-phrases]    `

Custom phrases are configurable by providing associations between a CSS
class and the list of phrases separated by comma.

Example:

    [wikiextras-custom-phrases]
    nice = NICE, COOL

### `     [wikiextras-smileys]    `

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

Use the `     ShowSmileys    ` macro to find out the current set of
icons and keywords.

+-----------------------+-----------------------+-----------------------+
| `       _remove       | Space-separated(!)    | (no default)          |
| `                     | list of keywords that |                       |
|                       | shall not be          |                       |
|                       | interpreted as        |                       |
|                       | smileys (even if      |                       |
|                       | defined in this       |                       |
|                       | section).             |                       |
+-----------------------+-----------------------+-----------------------+
| `       _remove_defau | Set to true to remove | `       false      `  |
| lts      `            | all default smileys.  |                       |
+-----------------------+-----------------------+-----------------------+

### `     [wikiextras-symbols]    `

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

Use the `     ShowSymbols    ` macro to find out the current set of
symbols and keywords.

+-----------------------+-----------------------+-----------------------+
| `       _remove       | Space-separated(!)    | (no default)          |
| `                     | list of keywords that |                       |
|                       | shall not be          |                       |
|                       | interpreted as        |                       |
|                       | symbols (even if      |                       |
|                       | defined in this       |                       |
|                       | section).             |                       |
+-----------------------+-----------------------+-----------------------+
| `       _remove_defau | Set to true to remove | `       false      `  |
| lts      `            | all default symbols.  |                       |
+-----------------------+-----------------------+-----------------------+

------------------------------------------------------------------------

See also: [TracGuide](TracGuide) , [TracAdmin](TracAdmin) ,
[TracEnvironment](TracEnvironment)
