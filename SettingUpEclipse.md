\<html\>\<body\>\<h1 id=\"SettingupaWindowsIDEinEclipse\"\>Setting up a
Windows IDE in Eclipse\</h1\>

(with thanks to Pete Jemian, APS)

NB: Eclipse requires Java SE!

-   This section is optional, if you want to use an IDE like [\<span
    class=\"icon\"\>​\</span\>Eclipse](http://www.eclipse.org) and not a
    text editor like [\<span
    class=\"icon\"\>​\</span\>Vim](http://www.vim.org) then carry on
    reading.

<!-- -->

-   Read the instruction on how I did it below or follow this simple
    [\<span
    class=\"icon\"\>​\</span\>guide](https://confluence.aps.anl.gov/download/attachments/2523138/PyDev.pdf?version=1&modificationDate=1305235496000)
    by Pete Jemian.

<!-- -->

-   This section will explain how to set up SasView in Eclipse because
    it\'s the most commonly used open-source IDE. Get a copy and install
    it on your computer. [\<span
    class=\"icon\"\>​\</span\>http://www.eclipse.org/downloads/](http://www.eclipse.org/downloads/)

<!-- -->

-   Now you will need to download the PyDev plugin for Eclipse in order
    to get the python to work. [\<span
    class=\"icon\"\>​\</span\>https://sourceforge.net/projects/pydev/files/](https://sourceforge.net/projects/pydev/files/)

<!-- -->

-   Once these are installed load up Eclipse. It will ask for a
    workspace directory to store the project files in, you can choose
    anywhere.

<!-- -->

-   Make sure that you are in PyDev mode. You can see this in the top
    right corner of Eclipse.

<!-- -->

-   Setup a new project. *File ‣ New ‣ PyDev Project* . Name it
    something sensible like [SasView?](SasView) Project. Leave all
    options as default but make sure the option \"Create \'src\' folder
    and add it to the PYTHONPATH\" is selected.

<!-- -->

-   Then, you have to go to *File ‣ Import* , and choose the File System
    option:

[\<img
src=\"http://1.bp.blogspot.com/\_SDci0Pf3tzU/SVokhZBDNfI/AAAAAAAAEbg/\_2sVRjA-PCM/s400/Import+Eclipse.jpg\"
alt=\"http://1.bp.blogspot.com/\_SDci0Pf3tzU/SVokhZBDNfI/AAAAAAAAEbg/\_2sVRjA-PCM/s400/Import+Eclipse.jpg\"
title=\"http://1.bp.blogspot.com/\_SDci0Pf3tzU/SVokhZBDNfI/AAAAAAAAEbg/\_2sVRjA-PCM/s400/Import+Eclipse.jpg\"
/\>](http://1.bp.blogspot.com/_SDci0Pf3tzU/SVokhZBDNfI/AAAAAAAAEbg/_2sVRjA-PCM/s400/Import+Eclipse.jpg)

-   Select the directory where your files are located and the input
    Folder, and click finish.

<!-- -->

-   Add the directory where the external packages are stored to the
    PyDev settings. *Window ‣ Preferences ‣ PyDev ‣ Interpreter-Python ‣
    Libraries ‣ New Folder* .

<!-- -->

-   If you still have errors with wxPython then remove your interpreter
    and add it again. After a restart of Eclipse the errors should have
    disappeared.

<!-- -->

-   Finally right click on the project, properties and then change the
    PyDev PYTHONPATH so that it contains the build directory. This is
    needed for debugging purposes.

<!-- -->

-   Open sansview.py and hit the run button.

[\<img width=\"800px\" alt=\"http://i.imgur.com/DTu5A.png\"
title=\"http://i.imgur.com/DTu5A.png\"
src=\"http://i.imgur.com/DTu5A.png\" /\>](http://i.imgur.com/DTu5A.png)

\</body\>\</html\>
