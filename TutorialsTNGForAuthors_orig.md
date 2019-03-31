SasView Tutorials: The Next Generation - Author Instructions {#SasViewTutorials:TheNextGeneration-AuthorInstructions}
============================================================

Click
[here](http://trac.sasview.org/wiki/TutorialsTNGForAuthors#Tutorials) to
jump straight to the current list of Tutorials.

Software {#Software}
--------

You will need to install [[​]{.icon}LibreOffice
Writer](https://www.libreoffice.org/){.ext-link} if you do not already
have it installed.

LibreOffice is what used to be Open Office and is free to download and
use! We have also chosen this program because it offers an \'open\'
document format that our version control system can recognise, and
because it allows us to generate several different types of document
format from this (eg, PDF, etc).

Tutorial Template {#TutorialTemplate}
-----------------

Click
[[​]{.icon}here](http://www.sasview.org/tutorials/sasview_tutorial_template.fodt){.ext-link}
to download a Tutorial template for LibreOffice Writer.

Contributing a NEW Tutorial {#ContributingaNEWTutorial}
---------------------------

Here are some simple steps to contributing a *new* Tutorial:

-   Download the Tutorial template above

<!-- -->

-   Rename the template to something descriptive of the Tutorial you are
    about to write (but keep the filename manageable!)
    -   filenames must be lowercase
    -   separate words in filenames by underscores, nothing else please!
    -   keep the file extension as .fodt

<!-- -->

-   Open your Tutorial file in LibreOffice Writer
    -   on Page 1: give your Tutorial a title
    -   on Page 2: add your name and email address to the list of
        contributors
    -   on Page 3: state the Objective of the Tutorial

<!-- -->

-   Write your Tutorial!
    -   *Remember, a Tutorial is self-paced instruction that provides a
        step-by-step approach to some learning unit. Keep your Tutorial
        readable and goal-driven. Include screenshots, and provide some
        form of feedback or test of learning (such as through
        question-answer exercises and/or providing access to comparative
        results).*

<!-- -->

-   Save your Tutorial

What you do next depends on whether you think you will need to edit your
Tutorial (or any other Tutorials) in the future:

-   I do *not* want to edit Tutorials:
    -   simply email the Tutorial to
        [[​]{.icon}tutorials\@sasview.org](mailto:tutorials@sasview.org){.mail-link} -
        if it is a rather large file it might be an idea to zip it
        first!

<!-- -->

-   I do want to edit Tutorials:
    -   if you do not already have one, create yourself a
        [[​]{.icon}GitHub](https://github.com/join?source=header-home){.ext-link}
        account
    -   login to GitHub
    -   in the search box at the top of the window type
        \'SasView/tutorials\' (without the quotes!) and press return
        -   you should now be looking at the Tutorials repository; there
            will be a file called README.md and a green button above it
            which says \'Clone or download\'
    -   click on the button marked \'Upload files\' to the left of the
        green button
    -   drag-over or choose the Tutorial file you want to upload
    -   in the narrow box under the heading \'Commit changes\' add a
        *short* title for your upload; eg, \'Added tutorial on X\'
    -   *(optional) if you want you can add a more detailed description
        of what you are uploading in the bigger box*
    -   click the green button marked \'Commit changes\' to add your
        Tutorial file to the repository

Editing an EXISTING Tutorial {#EditinganEXISTINGTutorial}
----------------------------

IMPORTANT! Once a Tutorial file is in the repository it is available for
anyone to work on and make changes. Provided all authors *pull* a copy
of a file from the repository, make their changes, and then *push* the
changed file back to the repository, Git will ensure that one authors
changes are not compromised by another authors changes.

-   To *pull* a Tutorial file from the repository:
    -   login to GitHub
    -   navigate to the \'SasView/tutorials\' repository
    -   click on the Tutorial file you wish to edit
        -   the document contents will be displayed; in the case of a
            Tutorial file this will be a lot of XML!
    -   click the button on the right marked \'Raw\'
    -   right-click anywhere on the page and choose \'Save as...\'
    -   save the Tutorial file (as type \'OpenDocument Text\', nothing
        else please!)

*Warning: Unless you really are a [[​]{.icon}steely-eyed missile
man/woman](https://en.wiktionary.org/wiki/steely-eyed_missile_man){.ext-link}
we do not advise that you edit the XML directly*!!!

-   Edit the Tutorial in LibreOffice Writer!

<!-- -->

-   Save the Tutorial!

<!-- -->

-   To *push* the Tutorial file back to the repository:
    -   login to GitHub
    -   navigate to the \'SasView/tutorials\' repository
    -   click on the button marked \'Upload files\' to the left of the
        green button
    -   drag-over or choose the Tutorial file you want to upload
    -   in the narrow box under the heading \'Commit changes\' add a
        *short* title for your upload; eg, \'Changed/added X to the
        tutorial on Y\'
    -   *(optional) if you want you can add a more detailed description
        of what you have changed in the bigger box*
    -   click the green button marked \'Commit changes\' to add your
        Tutorial file to the repository

[]{#Tutorials .wikianchor}

Tutorials & Authors {#TutorialsAuthors}
-------------------

The following table lists required and requested tutorials, their
authors, and production status:

+-------------+-------------+-------------+-------------+-------------+
| **Tutorial* | **Type**    | **Author**  | **Status**  | **Comment** |
| *           |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Getting     | required    | Steve       | Done        |             |
| Started     |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Simple 1D   | required    | Steve       | Done        |             |
| Fitting     |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Simultaneou | required    | Steve       | Done        |             |
| s           |             |             |             |             |
| 1D Fitting  |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Batch &     | required    |             |             | Should      |
| Chain 1D    |             |             |             | include     |
| Fitting     |             |             |             | Combined    |
|             |             |             |             | Batch       |
|             |             |             |             | Fitting     |
+-------------+-------------+-------------+-------------+-------------+
| Using       | required    |             |             |             |
| Constraints |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Working     | required    |             |             |             |
| with        |             |             |             |             |
| Polydispers |             |             |             |             |
| ity         |             |             |             |             |
| Functions   |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| 2D Fitting  | required    |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Fitting     | required    |             |             |             |
| Magnetic    |             |             |             |             |
| SANS        |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Fitting     | required    |             |             |             |
| SESANS      |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| P(r)        | required    |             |             |             |
| Analysis    |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Invariant   | required    |             |             |             |
| Analysis    |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Correlation | required    | Steve       | Done        |             |
| Function    |             |             |             |             |
| Analysis    |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Writing a   | required    |             |             | Using the   |
| Simple      |             |             |             | Plug-in     |
| Plug-in     |             |             |             | Model       |
| Model       |             |             |             | Editor      |
+-------------+-------------+-------------+-------------+-------------+
| Writing an  | required    |             |             | Using       |
| Advanced    |             |             |             | Python, etc |
| Plug-in     |             |             |             |             |
| Model       |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| Working     | required    |             |             | Using the   |
| with Image  |             |             |             | Image       |
| Data        |             |             |             | Viewer Tool |
+-------------+-------------+-------------+-------------+-------------+
| Simulating  | required    |             |             | Using the   |
| 2D SANS     |             |             |             | Generic     |
| Data        |             |             |             | Scattering  |
|             |             |             |             | Calculator  |
|             |             |             |             | Tool        |
+-------------+-------------+-------------+-------------+-------------+
| Understandi | required    |             |             |             |
| ng          |             |             |             |             |
| Orientation |             |             |             |             |
| Angles      |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
| etc         |             |             |             |             |
+-------------+-------------+-------------+-------------+-------------+
