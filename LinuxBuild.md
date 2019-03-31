\<html\>\<body\>\<h2 id=\"BuildingandRunningSasviewonLinux\"\>Building
and Running Sasview on Linux\</h2\>

There are currently no packaged releases of SasView for Linux. Thus some
familiarity with linux command line tools is required. The following
instructions concern Ubuntu 16.04 but should provide sufficient
guidelines for any linux distribution. These instructions obviously
reference the package manger on Debian based system (apt), so you should
replace such commands with the correct ones for your distro.

\<h3 id=\"DownloadsourcecodeforSasViewandSasModels\"\>Download source
code for SasView and SasModels\</h3\>

-   To obtain the source code you need to have git running. if you
    haven\'t already got it, it can be obtained from Ubuntu repository

        sudo apt-get install git

-   The easy way to download the SasView and SasModels code is by simply
    cloning a git repository

        mkdir sasview-code
        cd sasview-code
        git clone https://github.com/SasView/sasview
        git clone https://github.com/SasView/sasmodels

-   This will create a sasview-code folder in your current directory and
    then check out the latest version of the sasview and sasmodels code.
    However, we need to use a stable version and not the developer
    version. So we need to then do

        cd sasview
        git checkout v4.1.2
        cd ../sasmodels
        git checkout v0.96

-   Each of SasView and SasModels should now be checked out at the
    current release version.

\<h3 id=\"InstallOpenCLDrivers\"\>Install OpenCL Drivers\</h3\>

-   Currently SasView/sasmodels requires OpenCL drivers on Linux. You
    can install the relevant ones for your graphics card or the generic
    Intel ones for your CPU. Possible sources are:

<!-- -->

-   Intel : [\<span
    class=\"icon\"\>​\</span\>https://software.intel.com/en-us/articles/opencl-drivers](https://software.intel.com/en-us/articles/opencl-drivers)
-   NVIDIA: [\<span
    class=\"icon\"\>​\</span\>https://developer.nvidia.com/opencl](https://developer.nvidia.com/opencl)
    (either install the correct video drivers or you might need to
    install the CUDA developers kit)
-   AMD : [\<span
    class=\"icon\"\>​\</span\>http://support.amd.com/en-us/kb-articles/Pages/OpenCL2-Driver.aspx](http://support.amd.com/en-us/kb-articles/Pages/OpenCL2-Driver.aspx)

\<h3 id=\"Installdependenciesusingapt-get\"\>Install dependencies using
apt-get\</h3\>

-   Scientific python packages (numpy, scipy) together with matplotlib,
    pylint and wxgtk3.0 can be installed by running

        sudo apt-get install python-numpy python-scipy python-matplotlib pylint python-wxgtk3.0 python-pyopencl sphinx-common

\<h3 id=\"Installpip\"\>Install pip\</h3\>

-   The remaining dependencies can be installed using pip, which if it
    is not already installed, can be obtained by running the following:

        wget https://bootstrap.pypa.io/get-pip.py
        sudo python get-pip.py

\<h3 id=\"Installdependenciesusingpip\"\>Install dependencies using
pip\</h3\>

-   Once pip is obtained the remaining dependencies are installed by:

        sudo pip install unittest-xml-reporting
        sudo pip install bumps
        sudo pip install periodictable

\<h3 id=\"RunSasView\"\>Run SasView\</h3\>

-   Then one can navigate to a SasView source directory (most likely
    \"cd sasview\") and simply run

        python run.py

-   This should then build SasModels as needed and run SasView.

\<h2 id=\"CompileandinstallSasView\"\>Compile and install SasView\</h2\>

-   Then one can navigate to a SasView source directory (most likely
    \"cd sasview\") and simply run

        python setup.py build      # will build the package underneath 'build/'
        python setup.py install    # will install the package

-   A similar process should be used for SasModels
-   sudo commnand might be required for a global installation

\<h2 id=\"BuildingtheHelpDocs\"\>Building the Help Docs\</h2\>

The process for building the help docs has been steadily evolving. The
latest instructions might be found [here](BuildDocs)

\</body\>\</html\>
