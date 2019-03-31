Building and Running Sasview on Linux {#BuildingandRunningSasviewonLinux}
-------------------------------------

There are currently no packaged releases of SasView for Linux. Thus some
familiarity with linux command line tools is required. The following
instructions concern Ubuntu 16.04 but should provide sufficient
guidelines for any linux distribution. These instructions obviously
reference the package manger on Debian based system (apt), so you should
replace such commands with the correct ones for your distro.

### Download source code for SasView and SasModels {#DownloadsourcecodeforSasViewandSasModels}

-   To obtain the source code you need to have git running. if you
    haven\'t already got it, it can be obtained from Ubuntu repository

    ``` {.wiki}
    sudo apt-get install git
    ```

-   The easy way to download the SasView and SasModels code is by simply
    cloning a git repository

    ``` {.wiki}
    mkdir sasview-code
    cd sasview-code
    git clone https://github.com/SasView/sasview
    git clone https://github.com/SasView/sasmodels
    ```

-   This will create a sasview-code folder in your current directory and
    then check out the latest version of the sasview and sasmodels code.
    However, we need to use a stable version and not the developer
    version. So we need to then do

    ``` {.wiki}
    cd sasview
    git checkout v4.1.2
    cd ../sasmodels
    git checkout v0.96
    ```

-   Each of SasView and SasModels should now be checked out at the
    current release version.

### Install OpenCL Drivers {#InstallOpenCLDrivers}

-   Currently SasView/sasmodels requires OpenCL drivers on Linux. You
    can install the relevant ones for your graphics card or the generic
    Intel ones for your CPU. Possible sources are:

<!-- -->

-   Intel :
    [[​]{.icon}https://software.intel.com/en-us/articles/opencl-drivers](https://software.intel.com/en-us/articles/opencl-drivers){.ext-link}
-   NVIDIA:
    [[​]{.icon}https://developer.nvidia.com/opencl](https://developer.nvidia.com/opencl){.ext-link}
    (either install the correct video drivers or you might need to
    install the CUDA developers kit)
-   AMD :
    [[​]{.icon}http://support.amd.com/en-us/kb-articles/Pages/OpenCL2-Driver.aspx](http://support.amd.com/en-us/kb-articles/Pages/OpenCL2-Driver.aspx){.ext-link}

### Install dependencies using apt-get {#Installdependenciesusingapt-get}

-   Scientific python packages (numpy, scipy) together with matplotlib,
    pylint and wxgtk3.0 can be installed by running

    ``` {.wiki}
    sudo apt-get install python-numpy python-scipy python-matplotlib pylint python-wxgtk3.0 python-pyopencl sphinx-common
    ```

### Install pip {#Installpip}

-   The remaining dependencies can be installed using pip, which if it
    is not already installed, can be obtained by running the following:

    ``` {.wiki}
    wget https://bootstrap.pypa.io/get-pip.py
    sudo python get-pip.py
    ```

### Install dependencies using pip {#Installdependenciesusingpip}

-   Once pip is obtained the remaining dependencies are installed by:

    ``` {.wiki}
    sudo pip install unittest-xml-reporting
    sudo pip install bumps
    sudo pip install periodictable
    ```

### Run SasView {#RunSasView}

-   Then one can navigate to a SasView source directory (most likely
    \"cd sasview\") and simply run

    ``` {.wiki}
    python run.py
    ```

-   This should then build SasModels as needed and run SasView.

Compile and install SasView {#CompileandinstallSasView}
---------------------------

-   Then one can navigate to a SasView source directory (most likely
    \"cd sasview\") and simply run

    ``` {.wiki}
    python setup.py build      # will build the package underneath 'build/'
    python setup.py install    # will install the package
    ```

-   A similar process should be used for SasModels
-   sudo commnand might be required for a global installation

Building the Help Docs {#BuildingtheHelpDocs}
----------------------

The process for building the help docs has been steadily evolving. The
latest instructions might be found
[here](http://trac.sasview.org/wiki/BuildDocs)
