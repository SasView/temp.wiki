Documentation is an ongoing (never ending) process. Initial plans were drawn up in Code camp II to overhaul the infrastructure for developing and maintaining documentation and that infrastructure was mostly completed in code camp III along with an update to the usage documentation (not inclusive of the model documentation). At code camp IV the model documentation was overhauled as part of the process of moving to the sasmodels package and a plan for documentation in general was started as described in:

Documentation [Rework Proposal](http://trac.sasview.org/wiki/Rework%20Proposal)

Model [Documentation Checks](http://trac.sasview.org/wiki/Documentation%20Checks)

Documentation Tasks Code Camp III
---------------------------------

Proper documentation has long been identified as a critical, yet often overlooked, component for usable and sustainable software. Currently (as of 3.0) most of the developer docs which are in the files as docstrings do not get scrapped properly. Moreover the docs strings are extremely limited and sometimes unhelpful. From the user documentation perspective there is a lot of poorly written and confusing documentation as well as obsolete documentation. Editing this is currently a nightmare as it is in a big html file generated from a word file containing tons of extraneous characters. Further the equations are given as images making them either large files or poor (and ugly - non professional) quality) and more importantly hard to change if an error is found. This has essentially frozen and documentation fixing and additions. Thus finishing the documentation infrastructure is identified as a critical task for SasView code camp III

At code camp II it was agreed that we would move to using Sphinx to generate all documentation. First getting sphinx to build the developer documentation properly. For user documentation we would turn all HTML help docs into ReST format. Equations should be converted to TeX format. Then a sphinx script made to generate an html output from those files with each build allowing for simple editing of documentation and constant updated documentation available both on the web and in the GUI.

Unfortunately to do the above requires moving to Wx3.0 which has proper html support

 [\#19](/ticket/19 "Model documentation needs reviewing") 
:   Model documentation needs reviewing

 [\#20](/ticket/20 "General help needs writing") 
:   General help needs writing

 [\#32](/ticket/32 "Documentation needs to be reviewed and updated") 
:   Documentation needs to be reviewed and updated

 [\#33](/ticket/33 "Smearing documentation could be improved") 
:   Smearing documentation could be improved

 [\#202](/ticket/202 "Fix auto build of sphinx documentation") 
:   Fix auto build of sphinx documentation

 [\#221](/ticket/221 "Restructure documentation infrastructure - implement") 
:   Restructure documentation infrastructure - implement

 [\#226](/ticket/226 "Provide description of NIST 2D formats read by SasView") 
:   Provide description of NIST 2D formats read by SasView

 [\#240](/ticket/240 "Fix License.txt") 
:   Fix License.txt

 [\#257](/ticket/257 "about page on web needs updating") 
:   about page on web needs updating

 [\#297](/ticket/297 "Non Model Documentation needs to be ported to ReST") 
:   Non Model Documentation needs to be ported to ReST

 [\#318](/ticket/318 "Integration of sasmodels documentation with SasView") 
:   Integration of sasmodels documentation with SasView

 [\#323](/ticket/323 "Fix access to online documentation") 
:   Fix access to online documentation

 [\#326](/ticket/326 "clean up Jae-Hie's old website") 
:   clean up Jae-Hie\'s old website

 [\#327](/ticket/327 "Need to update wiki pages") 
:   Need to update wiki pages

 [\#337](/ticket/337 "Fix broken help on load image") 
:   Fix broken help on load image

 [\#338](/ticket/338 "Remove help_panel files and calls thereto") 
:   Remove help\_panel files and calls thereto

 [\#339](/ticket/339 "get models Detail button pointing to proper sphinx documentation") 
:   get models Detail button pointing to proper sphinx documentation

 [\#355](/ticket/355 "Finish porting old html help docs to rst") 
:   Finish porting old html help docs to rst

 [\#356](/ticket/356 "Proof read Sphinx help docs") 
:   Proof read Sphinx help docs

 [\#360](/ticket/360 "Several model file docstrings are incorrectly formatted") 
:   Several model file docstrings are incorrectly formatted

 [\#364](/ticket/364 "Possible inconsistency in Poly_GaussCoil model") 
:   Possible inconsistency in Poly\_GaussCoil model

 [\#367](/ticket/367 "Add panel help to each too item") 
:   Add panel help to each too item

 [\#378](/ticket/378 "Add documentation for BUMPS usage and integrate rst files to SasView from ...") 
:   Add documentation for BUMPS usage and integrate rst files to SasView from BUMPS repo

 [\#387](/ticket/387 "Need new tutorial documentation") 
:   Need new tutorial documentation

 [\#388](/ticket/388 "Need BUMPS usage documentation") 
:   Need BUMPS usage documentation

 [\#389](/ticket/389 "Missing documentation about residual plot (and fit plot)") 
:   Missing documentation about residual plot (and fit plot)

 [\#404](/ticket/404 "Missing documentation for custom  model editors") 
:   Missing documentation for custom model editors

 [\#412](/ticket/412 "Do we use libxml2?") 
:   Do we use libxml2?

 [\#422](/ticket/422 "Enhance help (non model) documentation") 
:   Enhance help (non model) documentation

 [\#436](/ticket/436 "Restructure top level of documentation window in application") 
:   Restructure top level of documentation window in application

 [\#479](/ticket/479 "simultaneous/constrained fit page does not have help button") 
:   simultaneous/constrained fit page does not have help button

 [\#510](/ticket/510 "Build PDF documentation along with HTML") 
:   Build PDF documentation along with HTML

 [\#511](/ticket/511 "Restructure Document tree in User Documentation") 
:   Restructure Document tree in User Documentation

 [\#512](/ticket/512 "Add Menu Help to User Documentation") 
:   Add Menu Help to User Documentation

 [\#513](/ticket/513 "Remove all references to "perspective" from User Documentation") 
:   Remove all references to \"perspective\" from User Documentation

 [\#514](/ticket/514 "Review User Documentation") 
:   Review User Documentation

 [\#515](/ticket/515 "SasView Menu bar clarity") 
:   SasView Menu bar clarity

 [\#516](/ticket/516 "Add Pr Tutorial module") 
:   Add Pr Tutorial module

 [\#517](/ticket/517 "Add Invariant Tutorial Module") 
:   Add Invariant Tutorial Module

 [\#518](/ticket/518 "Add 1D model fitting tutorial") 
:   Add 1D model fitting tutorial

 [\#519](/ticket/519 "Add 2D model fitting Tutorial") 
:   Add 2D model fitting Tutorial

 [\#520](/ticket/520 "Add constrained fit Tutorial") 
:   Add constrained fit Tutorial

 [\#521](/ticket/521 "Add simultaneous fitting tutorial") 
:   Add simultaneous fitting tutorial

 [\#522](/ticket/522 "Add Batch Fitting Tutorial") 
:   Add Batch Fitting Tutorial

 [\#528](/ticket/528 "What should we do with the (short) model description?") 
:   What should we do with the (short) model description?

 [\#545](/ticket/545 "Integrated documentation tocs need manual updating when new models are ...") 
:   Integrated documentation tocs need manual updating when new models are added

 [\#546](/ticket/546 "Get rid of .copy files when happy with docs") 
:   Get rid of .copy files when happy with docs

 [\#550](/ticket/550 "Upgrade Sphinx version used in docs builds") 
:   Upgrade Sphinx version used in docs builds

 [\#554](/ticket/554 "sasmodels docs should not refer to documentation in SasView") 
:   sasmodels docs should not refer to documentation in SasView

 [\#555](/ticket/555 "build_sphinx.py needs cleanup") 
:   build\_sphinx.py needs cleanup

 [\#597](/ticket/597 "Need to document Combine Batch Fit") 
:   Need to document Combine Batch Fit

 [\#606](/ticket/606 "surface fractal I(q) < 0") 
:   surface fractal I(q) \< 0

 [\#621](/ticket/621 "update plotting documentation to reflect new range option and text box ...") 
:   update plotting documentation to reflect new range option and text box positioning

 [\#646](/ticket/646 "Check all model documentation for standardization") 
:   Check all model documentation for standardization

 [\#647](/ticket/647 "Pr documentation standardization and updating") 
:   Pr documentation standardization and updating

 [\#651](/ticket/651 "Need to add minimum documentation on writing new models") 
:   Need to add minimum documentation on writing new models

 [\#668](/ticket/668 "Update plugin model documentation and testing") 
:   Update plugin model documentation and testing

 [\#680](/ticket/680 "Write/enhance gpu_computation.rst") 
:   Write/enhance gpu\_computation.rst

 [\#692](/ticket/692 "Update About window") 
:   Update About window

 [\#693](/ticket/693 "Update Acknowledgement window") 
:   Update Acknowledgement window

 [\#699](/ticket/699 "Push new documentation to the website") 
:   Push new documentation to the website

 [\#709](/ticket/709 "Update data_formats.rst when File Converter branch merged") 
:   Update data\_formats.rst when File Converter branch merged

 [\#710](/ticket/710 "Update the test data documentation") 
:   Update the test data documentation

 [\#720](/ticket/720 "Incorporate instructions for running the SESANS GUI") 
:   Incorporate instructions for running the SESANS GUI

 [\#734](/ticket/734 "Review new GPU and OpenCL documentation") 
:   Review new GPU and OpenCL documentation

 [\#735](/ticket/735 "Review new Corfunc documentation") 
:   Review new Corfunc documentation

 [\#736](/ticket/736 "Review new File Converter documentation") 
:   Review new File Converter documentation

 [\#772](/ticket/772 "Link to documentation on available library routines") 
:   Link to documentation on available library routines

 [\#833](/ticket/833 "Improve smearing help") 
:   Improve smearing help

 [\#834](/ticket/834 "sin(alpha) documentation issues for some cylinder types") 
:   sin(alpha) documentation issues for some cylinder types

 [\#882](/ticket/882 "Add notes to doc about fitting integer parameters") 
:   Add notes to doc about fitting integer parameters

 [\#883](/ticket/883 "Add link to source code of each model to model documentation") 
:   Add link to source code of each model to model documentation

 [\#886](/ticket/886 "Sort out developer documentation / wiki") 
:   Sort out developer documentation / wiki

 [\#897](/ticket/897 "DOC: SlitlengthCalculator needs to be documented") 
:   DOC: SlitlengthCalculator needs to be documented

 [\#913](/ticket/913 "Need to add Diamond developer and logo in relevant places") 
:   Need to add Diamond developer and logo in relevant places

 [\#928](/ticket/928 "Provide new tutorial materials") 
:   Provide new tutorial materials

 [\#934](/ticket/934 "Slurp tutorial repo for tutorials") 
:   Slurp tutorial repo for tutorials

 [\#935](/ticket/935 "Build new tutorials as PDF") 
:   Build new tutorials as PDF

 [\#936](/ticket/936 "Build new tutorials as HTML") 
:   Build new tutorials as HTML

 [\#937](/ticket/937 "Build new tutorials as eBook") 
:   Build new tutorials as eBook

 [\#947](/ticket/947 "Include sasmodels api docs in sasview developer documentation") 
:   Include sasmodels api docs in sasview developer documentation

 [\#955](/ticket/955 "Consider releasing new tutorial in 4.1.1") 
:   Consider releasing new tutorial in 4.1.1

 [\#956](/ticket/956 "Possible problem with new doc build process") 
:   Possible problem with new doc build process

 [\#1003](/ticket/1003 "Should we use Dispersity instead of Polydispersity/Monodispersity?") 
:   Should we use Dispersity instead of Polydispersity/Monodispersity?

 [\#1021](/ticket/1021 "add PDF documentation to website and document in wiki release process") 
:   add PDF documentation to website and document in wiki release process

 [\#1054](/ticket/1054 "Check plugin & orientation descriptions in full docs once SasModels PR #57 ...") 
:   Check plugin & orientation descriptions in full docs once SasModels PR \#57 is merged

 [\#1108](/ticket/1108 ""Writing a Plugin Model" does not explain function "random"") 
:   \"Writing a Plugin Model\" does not explain function \"random\"

 [\#1128](/ticket/1128 "AutoPlot generation for model documentation does not include background") 
:   AutoPlot generation for model documentation does not include background

 [\#1139](/ticket/1139 "Missing Docs and Help for new Batch Slicing") 
:   Missing Docs and Help for new Batch Slicing

 [\#1141](/ticket/1141 "Intro to scripting.rst needs improvement") 
:   Intro to scripting.rst needs improvement

 [\#1148](/ticket/1148 "Documentation for S(Q) models need updating") 
:   Documentation for S(Q) models need updating

 [\#1167](/ticket/1167 "Clarify the documentation for the Spinodal Model") 
:   Clarify the documentation for the Spinodal Model

 [\#1175](/ticket/1175 "Need to rethink Tutorial option in GUI Help menu") 
:   Need to rethink Tutorial option in GUI Help menu

 [\#1187](/ticket/1187 "S(Q) models need function descriptions in documentation") 
:   S(Q) models need function descriptions in documentation

 [\#1190](/ticket/1190 "documentation for magnetism need update") 
:   documentation for magnetism need update

 [\#1225](/ticket/1225 "Update correlation function documentation re non-Lorentz-corrected data") 
:   Update correlation function documentation re non-Lorentz-corrected data

 [\#1227](/ticket/1227 "Copy over pdfs of updated correlation function tutorial before 4.2.1 ...") 
:   Copy over pdfs of updated correlation function tutorial before 4.2.1 release

 [\#1228](/ticket/1228 "RELEASE.html needs updating before 4.2.1 release") 
:   RELEASE.html needs updating before 4.2.1 release

 [\#1229](/ticket/1229 "Copy updated corfunc_help to Github for new website docs") 
:   Copy updated corfunc\_help to Github for new website docs

 [\#1240](/ticket/1240 "Many models do not have their equation in the documentation") 
:   Many models do not have their equation in the documentation

 [\#1253](/ticket/1253 "Clarify no longer any pure python orientation/magnetism plugin support in ...") 
:   Clarify no longer any pure python orientation/magnetism plugin support in docs

 [\#1263](/ticket/1263 "Change source links in model docs to local paths") 
:   Change source links in model docs to local paths

Tasks - **ALL DONE**

-   Move to Wx3.0 - **DONE**
-   Get Sphinx to properly build all the docstrings and produce user documentation pushed to website at every build - **Peter Parker: DONE**
-   Clean up and add developer documentation to modules. This will be a *forever* ongoing maintenance task. However the initial restructuring and implementation is - **DONE**
-   Get Sphinx to collect all RST documentation in various folders and create user documentation pushed to website on every build AND available in [SasView?](CodeCampIII_ScheduleAndWork_SasView) application directly - **Peter Parker: DONE**
-   copy all model documentation to ReST files - **Steve King: DONE**
-   copy all remaining documentation into ReST files (except for PDF tutorial for now which will need rewriting) - **Steve King (lead) and Paul Butler: DONE**
-   convert eqations from images to TeX - Peter Parker to do first then **Paul Kienzle: DONE**
-   Split the models documentation --- wait to see how new model structure works. - **DONE**
-   Integrate into GUI - **Paul Kienzle Plus all developers: DONE**
-   For models make example/test data/output self generate from the model itself. This will be a *forever* ongoing maintenance task. However the initial restructuring and implementation is - **DONE**

Developers
----------

-   Steve King
-   Peter Parker
-   Paul Butler
-   SAS models refactoring team???
