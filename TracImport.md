\<html\>\<body\>\<h1 id=\"Importingticketdata\"\>Importing ticket
data\</h1\>

\<div class=\"wiki-toc\"\>

1.  [Importing ticket data](#Importingticketdata)
    1.  [TicketImportPlugin](#TicketImportPlugin)
    2.  [ExportImportXlsPlugin](#ExportImportXlsPlugin)
    3.  [Bugzilla](#Bugzilla)
    4.  [Jira](#Jira)
    5.  [Mantis](#Mantis)
    6.  [PlanetForge](#PlanetForge)
    7.  [Scarab](#Scarab)
    8.  [Sourceforge](#Sourceforge)
    9.  [Other](#Other)
        1.  [Comma delimited file - CSV](#Commadelimitedfile-CSV)

\</div\>

By means of migrating from other issue-tracking systems, perform some
external actions over tickets or simply synchronize different data
bases, there are some available tools, plug-ins or scripts which lets
you import or up-date tickets into Trac.

Below, follows a collection of some of those.

\<h2 id=\"TicketImportPlugin\"\>TicketImportPlugin\</h2\> \<dl
class=\"wiki\"\>\<dt\> [\<span
class=\"icon\"\>​\</span\>TicketImportPlugin](http://trac-hacks.org/wiki/TicketImportPlugin)
\</dt\>\<dd\>mainly, but not only, this plug-in lets you import or
up-date into Trac a series of tickets from a **CSV file** or (if the
[\<span class=\"icon\"\>​\</span\>xlrd
library](http://pypi.python.org/pypi/xlrd) is installed) from an **Excel
file** . \</dd\>\</dl\> \<h2
id=\"ExportImportXlsPlugin\"\>ExportImportXlsPlugin\</h2\> \<dl
class=\"wiki\"\>\<dt\> [\<span
class=\"icon\"\>​\</span\>ExportImportXlsPlugin](http://trac-hacks.org/wiki/ExportImportXlsPlugin)
\</dt\>\<dd\>this plug-in add an admin panel for export and import
tickets via **XLS file** .

-   It depends on the python packages xlwt/rxld.

\</dd\>\</dl\> \<h2 id=\"Bugzilla\"\>Bugzilla\</h2\> \<dl
class=\"wiki\"\>\<dt\> [\<span
class=\"icon\"\>​\</span\>BugzillaIssueTrackingPlugin](http://trac-hacks.org/wiki/BugzillaIssueTrackingPlugin)
\</dt\>\<dd\>integrates Bugzilla into Trac keeping
[TracLinks](TracLinks) \</dd\>\</dl\>

Ticket data can be imported from Bugzilla using the [\<span
class=\"icon\"\>​\</span\>bugzilla2trac.py](http://trac.edgewall.org/browser/trunk/contrib/bugzilla2trac.py)
script, available in the contrib/ directory of the Trac distribution.

    $ bugzilla2trac.py
    bugzilla2trac - Imports a bug database from Bugzilla into Trac.

    Usage: bugzilla2trac.py [options]

    Available Options:
      --db <MySQL dbname>              - Bugzilla's database
      --tracenv /path/to/trac/env      - full path to Trac db environment
      -h | --host <MySQL hostname>     - Bugzilla's DNS host name
      -u | --user <MySQL username>     - effective Bugzilla's database user
      -p | --passwd <MySQL password>   - Bugzilla's user password
      -c | --clean                     - remove current Trac tickets before importing
      --help | help                    - this help info

    Additional configuration options can be defined directly in the script.

Currently, the following data is imported from Bugzilla:

-   bugs
-   bug activity (field changes)
-   bug attachments
-   user names and passwords (put into a htpasswd file)

The script provides a number of features to ease the conversion, such
as:

-   PRODUCT\_KEYWORDS: Trac doesn\'t have the concept of products, so
    the script provides the ability to attach a ticket keyword instead.

<!-- -->

-   IGNORE\_COMMENTS: Don\'t import Bugzilla comments that match a
    certain regexp.

<!-- -->

-   STATUS\_KEYWORDS: Attach ticket keywords for the Bugzilla statuses
    not available in Trac. By default, the \'VERIFIED\' and \'RELEASED\'
    Bugzilla statuses are translated into Trac keywords.

For more details on the available options, see the configuration section
at the top of the script.

\<h2 id=\"Jira\"\>Jira\</h2\> \<dl class=\"wiki\"\>\<dt\> [\<span
class=\"icon\"\>​\</span\>JiraToTracIntegration](http://trac-hacks.org/wiki/JiraToTracIntegration)
\</dt\>\<dd\>provides tools to import Atlassian Jira backup files into
Trac. The plug-in consists of a Python 3.1 commandline tool that:

-   Parses the Jira backup XML file
-   Sends the imported Jira data and attachments to Trac using the
    [\<span
    class=\"icon\"\>​\</span\>XmlRpcPlugin](http://trac-hacks.org/wiki/XmlRpcPlugin)
-   Generates a htpasswd file containing the imported Jira users and
    their SHA-512 base64 encoded passwords

\</dd\>\</dl\> \<h2 id=\"Mantis\"\>Mantis\</h2\> \<dl
class=\"wiki\"\>\<dt\> [\<span
class=\"icon\"\>​\</span\>MantisImportScript](http://trac-hacks.org/wiki/MantisImportScript)
\</dt\>\<dd\>script to import from Mantis into Trac the following data:

-   bugs
-   bug comments
-   bug activity (field changes)
-   attachments (as long as the files live in the mantis db, not on the
    filesystem) .

\</dd\>\</dl\> \<h2 id=\"PlanetForge\"\>PlanetForge\</h2\> \<dl
class=\"wiki\"\>\<dt\> [\<span
class=\"icon\"\>​\</span\>PlanetForgeImportExportPlugin](http://trac-hacks.org/wiki/PlanetForgeImportExportPlugin)
\</dt\>\<dd\>this plugin exports Trac data (wiki, tickets, compoments,
permissions, repositories, etc.) using the open format designed by the
COCLICO project. It extends the webadmin panel and the \'trac admin
...\' command. Still has no \'import\' feature. \</dd\>\</dl\> \<h2
id=\"Scarab\"\>Scarab\</h2\> \<dl class=\"wiki\"\>\<dt\> [\<span
class=\"icon\"\>​\</span\>ScarabToTracScript](http://trac-hacks.org/wiki/ScarabToTracScript)
\</dt\>\<dd\>script that migrates Scarab issues to Trac tickets

-   Requires [\<span
    class=\"icon\"\>​\</span\>XmlRpcPlugin](http://trac-hacks.org/wiki/XmlRpcPlugin)

\</dd\>\</dl\> \<h2 id=\"Sourceforge\"\>Sourceforge\</h2\> \<dl
class=\"wiki\"\>\<dt\> [\<span
class=\"icon\"\>​\</span\>SfnToTracScript](http://trac-hacks.org/wiki/SfnToTracScript)
\</dt\>\<dd\>importer of SourceForge\'s new backup file (originated from
\#Trac3521) \</dd\>\</dl\>

Also, ticket data can be imported from Sourceforge using the [\<span
class=\"icon\"\>​\</span\>sourceforge2trac.py](http://trac.edgewall.org/browser/trunk/contrib/sourceforge2trac.py)
script, available in the contrib/ directory of the Trac distribution.

\<h2 id=\"Other\"\>Other\</h2\>

Since trac uses a SQL database to store the data, you can import from
other systems by examining the database tables. Just go into [\<span
class=\"icon\"\>​\</span\>sqlite](http://www.sqlite.org/sqlite.html)
command line to look at the tables and import into them from your
application.

\<h3 id=\"Commadelimitedfile-CSV\"\>Comma delimited file - CSV\</h3\>

See [\<span
class=\"icon\"\>​\</span\>csv2trac.2.py](http://trac.edgewall.org/attachment/wiki/TracSynchronize/csv2trac.2.py)
for details. This approach is particularly useful if one needs to enter
a large number of tickets by hand. (note that the ticket type type
field, (task etc...) is also needed for this script to work with more
recent Trac releases) Comments on script: The script has an error on
line 168, (\'Ticket\' needs to be \'ticket\'). Also, the listed values
for severity and priority are swapped.

\<hr /\>

See also:

-   to import/export wiki pages: [TracAdmin](TracAdmin) ,
-   to export tickets: [TracTickets](TracTickets) ,
    [TracQuery](TracQuery)

\</body\>\</html\>
