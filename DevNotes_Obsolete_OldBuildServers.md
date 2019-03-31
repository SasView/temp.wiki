Build Servers {#BuildServers}
-------------

Builds of [SasView?](DevNotes_Obsolete_SasView){.missing .wiki} , both
release and trunk, are automated using Jenkins [[ ​ ]{.icon}
http://www.jenkins-ci.org](http://www.jenkins-ci.org){.ext-link} on a
number of servers:

-   Windows (XP, Python 2.6) build and installer build hosted at UTK (
    [[ ​ ]{.icon}
    http://build.sasview.org](http://build.sasview.org){.ext-link} )
-   Mac OS (Snow Leopard 10.6, Python 2.6) build and installer build
    hosted at ISIS ( [[ ​ ]{.icon}
    http://download.mantidproject.org/jenkins/view/All/job/sasview\_snowleopard\_32bit/](http://download.mantidproject.org/jenkins/view/All/job/sasview_snowleopard_32bit/){.ext-link}
    )
-   RHEL 6 build and installer build hosted at SNS ( [[ ​ ]{.icon}
    https://builds.sns.gov/view/Other%20Software/view/SasView/job/sasview\_rhel6/](https://builds.sns.gov/view/Other%20Software/view/SasView/job/sasview_rhel6/){.ext-link}
    )
-   Ubuntu (10.04, Python 2.6) egg build hosted at UTK ( [[ ​ ]{.icon}
    http://build.sasview.org](http://build.sasview.org){.ext-link} )
-   Ubuntu (12.04, Python 2.7) egg build hosted at UTK ( [[ ​ ]{.icon}
    http://build.sasview.org](http://build.sasview.org){.ext-link} )

Access {#Access}
------

### Jenkins {#Jenkins}

-   UTK hosted - talk to Andrew, Mathieu, Tobias or Peter. You can have
    a Jenkins account if you need one for setting up jobs, configuring
    the builds etc.
-   SNS hosted - talk to Mathieu
-   ISIS hosted - talk to Peter

### Windows Builds {#WindowsBuilds}

The windows builds are done on a virtualbox VM running on
danse2.chem.utk.edu.

To access this you must have an account on danse.chem.utk.edu (talk to
Andrew). You can then connect to the VM as follows:

Set up an ssh tunnel to the server. The command line approach is

``` {.wiki}
$ ssh -LXXXX:danse2.chem.utk.edu:3389 username@danse.chem.utk.edu
```

where `     XXXX    ` is the local port you wish to use (e.g. 3389) and
`     username    ` is your username.

Then connect your RDP client (Remote Desktop) to `     localhost    ` on
the port you chose (e.g. 3389).

Future Plans {#FuturePlans}
------------

Move all builds to servers at ESS data centre in Denmark.
