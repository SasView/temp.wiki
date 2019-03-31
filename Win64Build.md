\<html\>\<body\>\<h1 id=\"DeveloperSetupforWindows64-bit\"\>Developer
Setup for Windows (64-bit)\</h1\>

Make sure to download 64 bit packages!

\<h2 id=\"InstallMSVisualCRedistributable\"\>Install MS Visual C
Redistributable\</h2\>

Install MSVC++ for Python from [\<span
class=\"icon\"\>​\</span\>https://www.microsoft.com/en-us/download/details.aspx?id=44266](https://www.microsoft.com/en-us/download/details.aspx?id=44266)

\<h2 id=\"InstallAnaconda\"\>Install Anaconda\</h2\>

Install Anaconda 64-bit Python 2.7 from [\<span
class=\"icon\"\>​\</span\>https://www.continuum.io/downloads](https://www.continuum.io/downloads)

\<h2 id=\"GetSasView\"\>Get SasView\</h2\>

Install Git from [\<span
class=\"icon\"\>​\</span\>https://git-scm.com/download/win](https://git-scm.com/download/win)

     git clone https://github.com/SasView/sasview.git
     git clone https://github.com/SasView/sasmodels.git

\<h2 id=\"InstallPackageDependencies\"\>Install Package
Dependencies\</h2\>

     conda install numpy scipy wxpython matplotlib pil lxml pillow pylint pyparsing sphinx reportlab pytest cffi decorator py
     pip install pyopencl xmlrunner unittest-xml-reporting xhtml2pdf html5lib
     pip install tinycc

The sphinx, bumps and periodictable Anaconda packages are not up to
date. To install the latest versions, use pip as below:

     pip install sphinx==1.3.6
     pip install bumps==0.7.5.9
     pip install periodictable==1.3.0

Notes:

-   If attempting to upgrade older versions of bumps and/or
    periodictable, first *uninstall* any versions already installed.

         pip uninstall bumps
         pip uninstall periodictable

You *may* need to issue these commands more than once to ensure that all
previous versions are cleaned out.

-   The above does not install the latex environment needed to build PDF
    docs.
-   To build the windows installer you also need innosetup and py2exe.

\<h2 id=\"BuildSasView\"\>Build SasView\</h2\>

     cd sasview
     python setup.py build

\<h2 id=\"TrytheBuild\"\>Try the Build!\</h2\>

     python run.py

\<h2 id=\"BuildingtheHelpDocs\"\>Building the Help Docs\</h2\>

The process for building the help docs has been steadily evolving. The
latest instructions might be found [here](BuildDocs)

\</body\>\</html\>
