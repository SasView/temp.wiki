Build Instructions for Windows {#BuildInstructionsforWindows}
==============================

32-bit {#a32-bit}
------

A 32-bit build environment can be created by either specifically
installing the required Python packages or by using Anaconda. The
following options use MinGW32 to provide the GNU C compiler (gcc).

-   Early setup instructions using Python/MinGW32 can be found at
    [Win32Build](http://trac.sasview.org/wiki/Win32Build)

<!-- -->

-   Setup instructions using Anaconda/MinGW32 and the new
    [[​]{.icon}github](https://github.com/SasView/sasview){.ext-link}
    repository can be found at
    [AnacondaSetup?](http://trac.sasview.org/wiki/AnacondaSetup){.missing
    .wiki}

64-bit {#a64-bit}
------

We have experienced problems generating a 64-bit build environment using
MinGW. The following option uses the
[[​]{.icon}TinyCC](http://bellard.org/tcc/){.ext-link} C compiler
instead.

-   Setup instructions using Anaconda/TinyCC can be found at
    [Win64Build](http://trac.sasview.org/wiki/Win64Build)

Other Guides {#OtherGuides}
============

-   [Setting up a Windows IDE in
    Eclipse](http://trac.sasview.org/wiki/SettingUpEclipse)

<!-- -->

-   [[​]{.icon}How to add C models to the SasView source
    code](http://danse.chem.utk.edu/lecture_html/model_les1.html){.ext-link}
    (NB: Applies to SasView versions \<4.x)
