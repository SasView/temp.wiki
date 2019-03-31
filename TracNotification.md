\<html\>\<body\>\<h1 id=\"EmailNotificationofTicketChanges\"\>Email
Notification of Ticket Changes\</h1\>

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

Trac supports notification of ticket changes via email.

Email notification is useful to keep users up-to-date on tickets/issues
of interest, and also provides a convenient way to post all ticket
changes to a dedicated mailing list. For example, this is how the
[\<span
class=\"icon\"\>​\</span\>Trac-tickets](http://lists.edgewall.com/archive/trac-tickets/)
mailing list is set up.

Disabled by default, notification can be activated and configured in
[trac.ini](TracIni) .

\<h2 id=\"ReceivingNotificationMails\"\>Receiving Notification
Mails\</h2\>

When reporting a new ticket or adding a comment, enter a valid email
address or your username in the *reporter* , *assigned to/owner* or *cc*
field. Trac will automatically send you an email when changes are made
to the ticket (depending on how notification is configured).

This is useful to keep up-to-date on an issue or enhancement request
that interests you.

\<h3 id=\"Howtouseyourusernametoreceivenotificationmails\"\>How to use
your username to receive notification mails\</h3\>

To receive notification mails, you can either enter a full email address
or your username. To get notified with a simple username or login, you
need to specify a valid email address in the *Preferences* page.

Alternatively, a default domain name (
**\<tt\>smtp\_default\_domain\</tt\>** ) can be set in the
[TracIni](TracIni) file (see [Configuration
Options](TracNotification#ConfigurationOptions) below). In this case,
the default domain will be appended to the username, which can be useful
for an \"Intranet\" kind of installation.

When using apache and mod\_kerb for authentication against Kerberos /
Active Directory, usernames take the form (
**\<tt\>username\@EXAMPLE.LOCAL\</tt\>** ). To avoid this being
interpreted as an email address, add the Kerberos domain to (
**\<tt\>ignore\_domains\</tt\>** ).

\<h2 id=\"ConfiguringSMTPNotification\"\>Configuring SMTP
Notification\</h2\>

**Important:** For [TracNotification](TracNotification) to work
correctly, the \<tt\>\[trac\] base\_url\</tt\> option must be set in
[trac.ini](TracIni) .

\<h3 id=\"ConfigurationOptions\"\>Configuration Options\</h3\>

These are the available options for the \<tt\>\[notification\]\</tt\>
section in trac.ini.

-   **\<tt\>smtp\_enabled\</tt\>** : Enable email notification.
-   **\<tt\>smtp\_from\</tt\>** : Email address to use for *Sender*
    -headers in notification emails.
-   **\<tt\>smtp\_from\_name\</tt\>** : Sender name to use for *Sender*
    -headers in notification emails.
-   **\<tt\>smtp\_from\_author\</tt\>** : ( *since 1.0* ) Use the author
    of a change (the reporter of a new ticket, or the author of a
    comment) as the \<tt\>From:\</tt\> header value in notification
    e-mails (default: false). If the author hasn\'t set an e-mail
    address, \<tt\>smtp\_from\</tt\> and \<tt\>smtp\_from\_name\</tt\>
    are used instead.
-   **\<tt\>smtp\_replyto\</tt\>** : Email address to use for *Reply-To*
    -headers in notification emails.
-   **\<tt\>smtp\_default\_domain\</tt\>** : ( *since 0.10* ) Append the
    specified domain to addresses that do not contain one. Fully
    qualified addresses are not modified. The default domain is appended
    to all username/login for which an email address cannot be found
    from the user settings.
-   **\<tt\>smtp\_always\_cc\</tt\>** : List of email addresses to
    always send notifications to. *Typically used to post ticket changes
    to a dedicated mailing list.*
-   **\<tt\>smtp\_always\_bcc\</tt\>** : ( *since 0.10* ) List of email
    addresses to always send notifications to, but keeps addresses not
    visible from other recipients of the notification email
-   **\<tt\>smtp\_subject\_prefix\</tt\>** : ( *since 0.10.1* ) Text
    that is inserted before the subject of the email. Set to
    \"\_\_default\_\_\" by default.
-   **\<tt\>always\_notify\_reporter\</tt\>** : Always send
    notifications to any address in the reporter field (default: false).
-   **\<tt\>always\_notify\_owner\</tt\>** : ( *since 0.9* ) Always send
    notifications to the address in the owner field (default: false).
-   **\<tt\>always\_notify\_updater\</tt\>** : ( *since 0.10* ) Always
    send a notification to the updater of a ticket (default: true).
-   **\<tt\>use\_public\_cc\</tt\>** : ( *since 0.10* ) Addresses in To:
    (owner, reporter) and Cc: lists are visible by all recipients
    (default is *Bcc:* - hidden copy).
-   **\<tt\>use\_short\_addr\</tt\>** : ( *since 0.10* ) Enable delivery
    of notifications to addresses that do not contain a domain (i.e. do
    not end with *@\<domain.com\>* ).This option is useful for
    intranets, where the SMTP server can handle local addresses and map
    the username/login to a local mailbox. See also
    \<tt\>smtp\_default\_domain\</tt\>. Do not use this option with a
    public SMTP server.
-   **\<tt\>ignore\_domains\</tt\>** : Comma-separated list of domains
    that should not be considered part of email addresses (for usernames
    with Kerberos domains).
-   **\<tt\>mime\_encoding\</tt\>** : ( *since 0.10* ) This option
    allows selecting the MIME encoding scheme. Supported values:
    -   \<tt\>none\</tt\>: default value, uses 7bit encoding if the text
        is plain ASCII, or 8bit otherwise.
    -   \<tt\>base64\</tt\>: works with any kind of content. May cause
        some issues with touchy anti-spam/anti-virus engines.
    -   \<tt\>qp\</tt\> or \<tt\>quoted-printable\</tt\>: best for
        european languages (more compact than base64) if 8bit encoding
        cannot be used.
-   **\<tt\>ticket\_subject\_template\</tt\>** : ( *since 0.11* ) A
    [\<span class=\"icon\"\>​\</span\>Genshi text
    template](http://genshi.edgewall.org/wiki/Documentation/text-templates.html)
    snippet used to get the notification subject.
-   **\<tt\>email\_sender\</tt\>** : ( *since 0.12* ) Name of the
    component implementing \<tt\>IEmailSender\</tt\>. This component is
    used by the notification system to send emails. Trac currently
    provides the following components:
    -   \<tt\>SmtpEmailSender\</tt\>: connects to an SMTP server
        (default).
    -   \<tt\>SendmailEmailSender\</tt\>: runs a
        \<tt\>sendmail\</tt\>-compatible executable.

Either **\<tt\>smtp\_from\</tt\>** or **\<tt\>smtp\_replyto\</tt\>** (or
both) *must* be set, otherwise Trac refuses to send notification mails.

The following options are specific to email delivery through SMTP.

-   **\<tt\>smtp\_server\</tt\>** : SMTP server used for notification
    messages.
-   **\<tt\>smtp\_port\</tt\>** : ( *since 0.9* ) Port used to contact
    the SMTP server.
-   **\<tt\>smtp\_user\</tt\>** : ( *since 0.9* ) User name for
    authentication SMTP account.
-   **\<tt\>smtp\_password\</tt\>** : ( *since 0.9* ) Password for
    authentication SMTP account.
-   **\<tt\>use\_tls\</tt\>** : ( *since 0.10* ) Toggle to send
    notifications via a SMTP server using [\<span
    class=\"icon\"\>​\</span\>TLS](http://en.wikipedia.org/wiki/Transport_Layer_Security)
    , such as GMail.

The following option is specific to email delivery through a
\<tt\>sendmail\</tt\>-compatible executable.

-   **\<tt\>sendmail\_path\</tt\>** : ( *since 0.12* ) Path to the
    sendmail executable. The sendmail program must accept the
    \<tt\>-i\</tt\> and \<tt\>-f\</tt\> options.

\<h3 id=\"ExampleConfigurationSMTP\"\>Example Configuration
(SMTP)\</h3\>

    [notification]
    smtp_enabled = true
    smtp_server = mail.example.com
    smtp_from = notifier@example.com
    smtp_replyto = myproj@projects.example.com
    smtp_always_cc = ticketmaster@example.com, theboss+myproj@example.com

\<h3 id=\"ExampleConfigurationsendmail\"\>Example Configuration
(\<tt\>sendmail\</tt\>)\</h3\>

    [notification]
    smtp_enabled = true
    email_sender = SendmailEmailSender
    sendmail_path = /usr/sbin/sendmail
    smtp_from = notifier@example.com
    smtp_replyto = myproj@projects.example.com
    smtp_always_cc = ticketmaster@example.com, theboss+myproj@example.com

\<h3 id=\"Customizingthee-mailsubject\"\>Customizing the e-mail
subject\</h3\>

The e-mail subject can be customized with the
\<tt\>ticket\_subject\_template\</tt\> option, which contains a [\<span
class=\"icon\"\>​\</span\>Genshi text
template](http://genshi.edgewall.org/wiki/Documentation/text-templates.html)
snippet. The default value is:

    $prefix #$ticket.id: $summary

The following variables are available in the template:

-   \<tt\>env\</tt\>: The project environment (see [\<span
    class=\"icon\"\>​\</span\>env.py](http://trac.edgewall.org/intertrac/source%3A/trunk/trac/env.py "source:/trunk/trac/env.py in Trac project trac")
    ).
-   \<tt\>prefix\</tt\>: The prefix defined in
    \<tt\>smtp\_subject\_prefix\</tt\>.
-   \<tt\>summary\</tt\>: The ticket summary, with the old value if the
    summary was edited.
-   \<tt\>ticket\</tt\>: The ticket model object (see [\<span
    class=\"icon\"\>​\</span\>model.py](http://trac.edgewall.org/intertrac/source%3A/trunk/trac/ticket/model.py "source:/trunk/trac/ticket/model.py in Trac project trac")
    ). Individual ticket fields can be addressed by appending the field
    name separated by a dot, e.g. \<tt\>\$ticket.milestone\</tt\>.

\<h3 id=\"Customizingthee-mailcontent\"\>Customizing the e-mail
content\</h3\>

The notification e-mail content is generated based on
\<tt\>ticket\_notify\_email.txt\</tt\> in \<tt\>trac/templates\</tt\>.
You can add your own version of this template by adding a
\<tt\>ticket\_notify\_email.txt\</tt\> to the templates directory of
your environment. The default looks like this:

    $ticket_body_hdr
    $ticket_props
    {% choose ticket.new %}\
    {%   when True %}\
    $ticket.description
    {%   end %}\
    {%   otherwise %}\
    {%     if changes_body %}\
    ${_('Changes (by %(author)s):', author=change.author)}

    $changes_body
    {%     end %}\
    {%     if changes_descr %}\
    {%       if not changes_body and not change.comment and change.author %}\
    ${_('Description changed by %(author)s:', author=change.author)}
    {%       end %}\
    $changes_descr
    --
    {%     end %}\
    {%     if change.comment %}\

    ${changes_body and _('Comment:') or _('Comment (by %(author)s):', author=change.author)}

    $change.comment
    {%     end %}\
    {%   end %}\
    {% end %}\

    -- 
    ${_('Ticket URL: <%(link)s>', link=ticket.link)}
    $project.name <${project.url or abs_href()}>
    $project.descr

\<h2 id=\"SampleEmail\"\>Sample Email\</h2\>

    #42: testing
    ---------------------------+------------------------------------------------
           Id:  42             |      Status:  assigned                
    Component:  report system  |    Modified:  Fri Apr  9 00:04:31 2004
     Severity:  major          |   Milestone:  0.9                     
     Priority:  lowest         |     Version:  0.6                     
        Owner:  anonymous      |    Reporter:  jonas@example.com               
    ---------------------------+------------------------------------------------
    Changes:
      * component:  changset view => search system
      * priority:  low => highest
      * owner:  jonas => anonymous
      * cc:  daniel@example.com =>
             daniel@example.com, jonas@example.com
      * status:  new => assigned

    Comment:
    I'm interested too!

    --
    Ticket URL: <http://example.com/trac/ticket/42>
    My Project <http://myproj.example.com/>

\<h2 id=\"Customizinge-mailcontentforMSOutlook\"\>Customizing e-mail
content for MS Outlook\</h2\>

Out-of-the-box, MS Outlook normally presents plain text e-mails with a
variable-width font; the ticket properties table will most certainly
look like a mess in MS Outlook. This can be fixed with some
customization of the [e-mail
template](http://trac.sasview.org/wiki/TracNotification#Customizingthee-mailcontent)
.

Replace the following second row in the template:

    $ticket_props

with this instead ( *requires Python 2.6 or later* ):

    --------------------------------------------------------------------------
    {% with
       pv = [(a[0].strip(), a[1].strip()) for a in [b.split(':') for b in
             [c.strip() for c in 
              ticket_props.replace('|', '\n').splitlines()[1:-1]] if ':' in b]];
       sel = ['Reporter', 'Owner', 'Type', 'Status', 'Priority', 'Milestone', 
              'Component', 'Severity', 'Resolution', 'Keywords'] %}\
    ${'\n'.join('%s\t%s' % (format(p[0]+':', ' <12'), p[1]) for p in pv if p[0] in sel)}
    {% end %}\
    --------------------------------------------------------------------------

The table of ticket properties is replaced with a list of a selection of
the properties. A tab character separates the name and value in such a
way that most people should find this more pleasing than the default
table, when using MS Outlook.

\<div style=\"margin: 1em 1.75em; border:1px dotted\"
class=\"wikipage\"\>\#42: testing\<br /\>
\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\<br
/\>

\<tbody\>

Reporter:

jonas\@example.com

Owner:

anonymous

Type:

defect

Status:

assigned

Priority:

lowest

Milestone:

0.9

Component:

report system

Severity:

major

Resolution:

Keywords:

\</tbody\>

\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\<br
/\> Changes:\<br /\> \<br /\>   \* component:  changset view =\> search
system\<br /\>   \* priority:  low =\> highest\<br /\>   \* owner:
 jonas =\> anonymous\<br /\>   \* cc:  daniel\@example.com =\>\<br /\>
          daniel\@example.com, jonas\@example.com\<br /\>   \* status:
 new =\> assigned\<br /\> \<br /\> Comment:\<br /\> I\'m interested
too!\<br /\> \<br /\> \--\<br /\> Ticket URL:
\<http://example.com/trac/ticket/42\>\<br /\> My Project
\<http://myproj.example.com/\>\<br /\> \</div\>

**Important** : Only those ticket fields that are listed in
\<tt\>sel\</tt\> are part of the HTML mail. If you have defined custom
ticket fields which shall be part of the mail they have to be added to
\<tt\>sel\</tt\>, example:

       sel = ['Reporter', ..., 'Keywords', 'Custom1', 'Custom2']

However, it\'s not as perfect as an automatically HTML-formatted e-mail
would be, but presented ticket properties are at least readable by
default in MS Outlook...

\<h2 id=\"UsingGMailastheSMTPrelayhost\"\>Using GMail as the SMTP relay
host\</h2\>

Use the following configuration snippet

    [notification]
    smtp_enabled = true
    use_tls = true
    mime_encoding = base64
    smtp_server = smtp.gmail.com
    smtp_port = 587
    smtp_user = user
    smtp_password = password

where *user* and *password* match an existing GMail account, *i.e.* the
ones you use to log in on [\<span
class=\"icon\"\>​\</span\>http://gmail.com](http://gmail.com)

Alternatively, you can use \<tt\>smtp\_port = 25\</tt\>.\<br /\> You
should not use \<tt\>smtp\_port = 465\</tt\>. It will not work and your
ticket submission may deadlock. Port 465 is reserved for the SMTPS
protocol, which is not supported by Trac. See
[\#7107](http://trac.sasview.org/ticket/7107#comment:2 "Comment 2 for Ticket #7107")
for details.

\<h2 id=\"Filteringnotificationsforonesownchanges\"\>Filtering
notifications for one\'s own changes\</h2\>

In Gmail, use the filter:

    from:(<smtp_from>) (("Reporter: <username>" -Changes) OR "Changes (by <username>)")

For Trac .10, use the filter:

    from:(<smtp_from>) (("Reporter: <username>" -Changes -Comment) OR "Changes (by <username>)" OR "Comment (by <username>)")

to delete these notifications.

In Thunderbird, there is no such solution if you use IMAP (see [\<span
class=\"icon\"\>​\</span\>http://kb.mozillazine.org/Filters\_(Thunderbird)\#Filtering\_the\_message\_body](http://kb.mozillazine.org/Filters_(Thunderbird)#Filtering_the_message_body)
).

The best you can do is to set \"always\_notify\_updater\" in
conf/trac.ini to false. You will however still get an email if you
comment a ticket that you own or have reported.

You can also add this plugin: [\<span
class=\"icon\"\>​\</span\>http://trac-hacks.org/wiki/NeverNotifyUpdaterPlugin](http://trac-hacks.org/wiki/NeverNotifyUpdaterPlugin)

\<h2 id=\"Troubleshooting\"\>Troubleshooting\</h2\>

If you cannot get the notification working, first make sure the log is
activated and have a look at the log to find if an error message has
been logged. See [TracLogging](TracLogging) for help about the log
feature.

Notification errors are not reported through the web interface, so the
user who submit a change or a new ticket never gets notified about a
notification failure. The Trac administrator needs to look at the log to
find the error trace.

\<h3 id=\"Permissiondeniederror\"\> *Permission denied* error\</h3\>

Typical error message:

      ...
      File ".../smtplib.py", line 303, in connect
        raise socket.error, msg
      error: (13, 'Permission denied')

This error usually comes from a security settings on the server: many
Linux distributions do not let the web server (Apache, ...) to post
email message to the local SMTP server.

Many users get confused when their manual attempts to contact the SMTP
server succeed:

    telnet localhost 25

The trouble is that a regular user may connect to the SMTP server, but
the web server cannot:

    sudo -u www-data telnet localhost 25

In such a case, you need to configure your server so that the web server
is authorized to post to the SMTP server. The actual settings depend on
your Linux distribution and current security policy. You may find help
browsing the Trac [\<span
class=\"icon\"\>​\</span\>MailingList](http://trac.edgewall.org/intertrac/MailingList "MailingList in Trac project trac")
archive.

Relevant ML threads:

-   SELinux: [\<span
    class=\"icon\"\>​\</span\>http://article.gmane.org/gmane.comp.version-control.subversion.trac.general/7518](http://article.gmane.org/gmane.comp.version-control.subversion.trac.general/7518)

For SELinux in Fedora 10:

    $ setsebool -P httpd_can_sendmail 1

\<h3 id=\"Suspectedspamerror\"\> *Suspected spam* error\</h3\>

Some SMTP servers may reject the notification email sent by Trac.

The default Trac configuration uses Base64 encoding to send emails to
the recipients. The whole body of the email is encoded, which sometimes
trigger *false positive* SPAM detection on sensitive email servers. In
such an event, it is recommended to change the default encoding to
\"quoted-printable\" using the \<tt\>mime\_encoding\</tt\> option.

Quoted printable encoding works better with languages that use one of
the Latin charsets. For Asian charsets, it is recommended to stick with
the Base64 encoding.

\<h3 id=\"a5015.5.4InvalidAddresserror\"\> *501, 5.5.4 Invalid Address*
error\</h3\>

On IIS 6.0 you could get a

    Failure sending notification on change to ticket #1: SMTPHeloError: (501, '5.5.4 Invalid Address')

in the trac log. Have a look [\<span
class=\"icon\"\>​\</span\>here](http://support.microsoft.com/kb/291828)
for instructions on resolving it.

\<hr /\>

See also: [TracTickets](TracTickets) , [TracIni](TracIni) ,
[TracGuide](TracGuide)

\</body\>\</html\>
