\<html\>\<body\>\<h2 id=\"BuildServers\"\>Build Servers\</h2\>

Builds of [SasView?](DevNotes_Obsolete_SasView) , both release and
trunk, are automated using Jenkins [\<span
class=\"icon\"\>​\</span\>http://www.jenkins-ci.org](http://www.jenkins-ci.org)
on a number of servers:

-   Windows (XP, Python 2.6) build and installer build hosted at UTK (
    [\<span
    class=\"icon\"\>​\</span\>http://build.sasview.org](http://build.sasview.org)
    )
-   Mac OS (Snow Leopard 10.6, Python 2.6) build and installer build
    hosted at ISIS ( [\<span
    class=\"icon\"\>​\</span\>http://download.mantidproject.org/jenkins/view/All/job/sasview\_snowleopard\_32bit/](http://download.mantidproject.org/jenkins/view/All/job/sasview_snowleopard_32bit/)
    )
-   RHEL 6 build and installer build hosted at SNS ( [\<span
    class=\"icon\"\>​\</span\>https://builds.sns.gov/view/Other%20Software/view/SasView/job/sasview\_rhel6/](https://builds.sns.gov/view/Other%20Software/view/SasView/job/sasview_rhel6/)
    )
-   Ubuntu (10.04, Python 2.6) egg build hosted at UTK ( [\<span
    class=\"icon\"\>​\</span\>http://build.sasview.org](http://build.sasview.org)
    )
-   Ubuntu (12.04, Python 2.7) egg build hosted at UTK ( [\<span
    class=\"icon\"\>​\</span\>http://build.sasview.org](http://build.sasview.org)
    )

\<h2 id=\"Access\"\>Access\</h2\> \<h3 id=\"Jenkins\"\>Jenkins\</h3\>

-   UTK hosted - talk to Andrew, Mathieu, Tobias or Peter. You can have
    a Jenkins account if you need one for setting up jobs, configuring
    the builds etc.
-   SNS hosted - talk to Mathieu
-   ISIS hosted - talk to Peter

\<h3 id=\"WindowsBuilds\"\>Windows Builds\</h3\>

The windows builds are done on a virtualbox VM running on
danse2.chem.utk.edu.

To access this you must have an account on danse.chem.utk.edu (talk to
Andrew). You can then connect to the VM as follows:

Set up an ssh tunnel to the server. The command line approach is

    $ ssh -LXXXX:danse2.chem.utk.edu:3389 username@danse.chem.utk.edu

where \<tt\>XXXX\</tt\> is the local port you wish to use (e.g. 3389)
and \<tt\>username\</tt\> is your username.

Then connect your RDP client (Remote Desktop) to \<tt\>localhost\</tt\>
on the port you chose (e.g. 3389).

\<h2 id=\"FuturePlans\"\>Future Plans\</h2\>

Move all builds to servers at ESS data centre in Denmark.

\</body\>\</html\>
