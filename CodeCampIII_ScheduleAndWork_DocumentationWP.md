\<html\>\<body\>

Documentation is an ongoing (never ending) process. Initial plans were
drawn up in Code camp II to overhaul the infrastructure for developing
and maintaining documentation and that infrastructure was mostly
completed in code camp III along with an update to the usage
documentation (not inclusive of the model documentation). At code camp
IV the model documentation was overhauled as part of the process of
moving to the sasmodels package and a plan for documentation in general
was started as described in:

Documentation [Rework
Proposal](http://trac.sasview.org/wiki/Rework%20Proposal)

Model [Documentation
Checks](http://trac.sasview.org/wiki/Documentation%20Checks)

\<h2 id=\"DocumentationTasksCodeCampIII\"\>Documentation Tasks Code Camp
III\</h2\>

Proper documentation has long been identified as a critical, yet often
overlooked, component for usable and sustainable software. Currently (as
of 3.0) most of the developer docs which are in the files as docstrings
do not get scrapped properly. Moreover the docs strings are extremely
limited and sometimes unhelpful. From the user documentation perspective
there is a lot of poorly written and confusing documentation as well as
obsolete documentation. Editing this is currently a nightmare as it is
in a big html file generated from a word file containing tons of
extraneous characters. Further the equations are given as images making
them either large files or poor (and ugly - non professional) quality)
and more importantly hard to change if an error is found. This has
essentially frozen and documentation fixing and additions. Thus
finishing the documentation infrastructure is identified as a critical
task for SasView code camp III

At code camp II it was agreed that we would move to using Sphinx to
generate all documentation. First getting sphinx to build the developer
documentation properly. For user documentation we would turn all HTML
help docs into ReST format. Equations should be converted to TeX format.
Then a sphinx script made to generate an html output from those files
with each build allowing for simple editing of documentation and
constant updated documentation available both on the web and in the GUI.

Unfortunately to do the above requires moving to Wx3.0 which has proper
html support

\<div\>\<dl class=\"wiki compact\"\>\<dt\>
[\#19](/ticket/19 "Model documentation needs reviewing")
\</dt\>\<dd\>Model documentation needs reviewing\</dd\>\<dt\>
[\#20](/ticket/20 "General help needs writing") \</dt\>\<dd\>General
help needs writing\</dd\>\<dt\>
[\#32](/ticket/32 "Documentation needs to be reviewed and updated")
\</dt\>\<dd\>Documentation needs to be reviewed and updated\</dd\>\<dt\>
[\#33](/ticket/33 "Smearing documentation could be improved")
\</dt\>\<dd\>Smearing documentation could be improved\</dd\>\<dt\>
[\#202](/ticket/202 "Fix auto build of sphinx documentation")
\</dt\>\<dd\>Fix auto build of sphinx documentation\</dd\>\<dt\>
[\#221](/ticket/221 "Restructure documentation infrastructure - implement")
\</dt\>\<dd\>Restructure documentation infrastructure -
implement\</dd\>\<dt\>
[\#226](/ticket/226 "Provide description of NIST 2D formats read by SasView")
\</dt\>\<dd\>Provide description of NIST 2D formats read by
SasView\</dd\>\<dt\> [\#240](/ticket/240 "Fix License.txt")
\</dt\>\<dd\>Fix License.txt\</dd\>\<dt\>
[\#257](/ticket/257 "about page on web needs updating")
\</dt\>\<dd\>about page on web needs updating\</dd\>\<dt\>
[\#297](/ticket/297 "Non Model Documentation needs to be ported to ReST")
\</dt\>\<dd\>Non Model Documentation needs to be ported to
ReST\</dd\>\<dt\>
[\#318](/ticket/318 "Integration of sasmodels documentation with SasView")
\</dt\>\<dd\>Integration of sasmodels documentation with
SasView\</dd\>\<dt\>
[\#323](/ticket/323 "Fix access to online documentation")
\</dt\>\<dd\>Fix access to online documentation\</dd\>\<dt\>
[\#326](/ticket/326 "clean up Jae-Hie's old website") \</dt\>\<dd\>clean
up Jae-Hie\'s old website\</dd\>\<dt\>
[\#327](/ticket/327 "Need to update wiki pages") \</dt\>\<dd\>Need to
update wiki pages\</dd\>\<dt\>
[\#337](/ticket/337 "Fix broken help on load image") \</dt\>\<dd\>Fix
broken help on load image\</dd\>\<dt\>
[\#338](/ticket/338 "Remove help_panel files and calls thereto")
\</dt\>\<dd\>Remove help\_panel files and calls thereto\</dd\>\<dt\>
[\#339](/ticket/339 "get models Detail button pointing to proper sphinx documentation")
\</dt\>\<dd\>get models Detail button pointing to proper sphinx
documentation\</dd\>\<dt\>
[\#355](/ticket/355 "Finish porting old html help docs to rst")
\</dt\>\<dd\>Finish porting old html help docs to rst\</dd\>\<dt\>
[\#356](/ticket/356 "Proof read Sphinx help docs") \</dt\>\<dd\>Proof
read Sphinx help docs\</dd\>\<dt\>
[\#360](/ticket/360 "Several model file docstrings are incorrectly formatted")
\</dt\>\<dd\>Several model file docstrings are incorrectly
formatted\</dd\>\<dt\>
[\#364](/ticket/364 "Possible inconsistency in Poly_GaussCoil model")
\</dt\>\<dd\>Possible inconsistency in Poly\_GaussCoil
model\</dd\>\<dt\>
[\#367](/ticket/367 "Add panel help to each too item") \</dt\>\<dd\>Add
panel help to each too item\</dd\>\<dt\>
[\#378](/ticket/378 "Add documentation for BUMPS usage and integrate rst files to SasView from ...")
\</dt\>\<dd\>Add documentation for BUMPS usage and integrate rst files
to SasView from BUMPS repo\</dd\>\<dt\>
[\#387](/ticket/387 "Need new tutorial documentation") \</dt\>\<dd\>Need
new tutorial documentation\</dd\>\<dt\>
[\#388](/ticket/388 "Need BUMPS usage documentation") \</dt\>\<dd\>Need
BUMPS usage documentation\</dd\>\<dt\>
[\#389](/ticket/389 "Missing documentation about residual plot (and fit plot)")
\</dt\>\<dd\>Missing documentation about residual plot (and fit
plot)\</dd\>\<dt\>
[\#404](/ticket/404 "Missing documentation for custom  model editors")
\</dt\>\<dd\>Missing documentation for custom model editors\</dd\>\<dt\>
[\#412](/ticket/412 "Do we use libxml2?") \</dt\>\<dd\>Do we use
libxml2?\</dd\>\<dt\>
[\#422](/ticket/422 "Enhance help (non model) documentation")
\</dt\>\<dd\>Enhance help (non model) documentation\</dd\>\<dt\>
[\#436](/ticket/436 "Restructure top level of documentation window in application")
\</dt\>\<dd\>Restructure top level of documentation window in
application\</dd\>\<dt\>
[\#479](/ticket/479 "simultaneous/constrained fit page does not have help button")
\</dt\>\<dd\>simultaneous/constrained fit page does not have help
button\</dd\>\<dt\>
[\#510](/ticket/510 "Build PDF documentation along with HTML")
\</dt\>\<dd\>Build PDF documentation along with HTML\</dd\>\<dt\>
[\#511](/ticket/511 "Restructure Document tree in User Documentation")
\</dt\>\<dd\>Restructure Document tree in User
Documentation\</dd\>\<dt\>
[\#512](/ticket/512 "Add Menu Help to User Documentation")
\</dt\>\<dd\>Add Menu Help to User Documentation\</dd\>\<dt\>
[\#513](/ticket/513 "Remove all references to "perspective" from User Documentation")
\</dt\>\<dd\>Remove all references to \"perspective\" from User
Documentation\</dd\>\<dt\>
[\#514](/ticket/514 "Review User Documentation") \</dt\>\<dd\>Review
User Documentation\</dd\>\<dt\>
[\#515](/ticket/515 "SasView Menu bar clarity") \</dt\>\<dd\>SasView
Menu bar clarity\</dd\>\<dt\>
[\#516](/ticket/516 "Add Pr Tutorial module") \</dt\>\<dd\>Add Pr
Tutorial module\</dd\>\<dt\>
[\#517](/ticket/517 "Add Invariant Tutorial Module") \</dt\>\<dd\>Add
Invariant Tutorial Module\</dd\>\<dt\>
[\#518](/ticket/518 "Add 1D model fitting tutorial") \</dt\>\<dd\>Add 1D
model fitting tutorial\</dd\>\<dt\>
[\#519](/ticket/519 "Add 2D model fitting Tutorial") \</dt\>\<dd\>Add 2D
model fitting Tutorial\</dd\>\<dt\>
[\#520](/ticket/520 "Add constrained fit Tutorial") \</dt\>\<dd\>Add
constrained fit Tutorial\</dd\>\<dt\>
[\#521](/ticket/521 "Add simultaneous fitting tutorial")
\</dt\>\<dd\>Add simultaneous fitting tutorial\</dd\>\<dt\>
[\#522](/ticket/522 "Add Batch Fitting Tutorial") \</dt\>\<dd\>Add Batch
Fitting Tutorial\</dd\>\<dt\>
[\#528](/ticket/528 "What should we do with the (short) model description?")
\</dt\>\<dd\>What should we do with the (short) model
description?\</dd\>\<dt\>
[\#545](/ticket/545 "Integrated documentation tocs need manual updating when new models are ...")
\</dt\>\<dd\>Integrated documentation tocs need manual updating when new
models are added\</dd\>\<dt\>
[\#546](/ticket/546 "Get rid of .copy files when happy with docs")
\</dt\>\<dd\>Get rid of .copy files when happy with docs\</dd\>\<dt\>
[\#550](/ticket/550 "Upgrade Sphinx version used in docs builds")
\</dt\>\<dd\>Upgrade Sphinx version used in docs builds\</dd\>\<dt\>
[\#554](/ticket/554 "sasmodels docs should not refer to documentation in SasView")
\</dt\>\<dd\>sasmodels docs should not refer to documentation in
SasView\</dd\>\<dt\>
[\#555](/ticket/555 "build_sphinx.py needs cleanup")
\</dt\>\<dd\>build\_sphinx.py needs cleanup\</dd\>\<dt\>
[\#597](/ticket/597 "Need to document Combine Batch Fit")
\</dt\>\<dd\>Need to document Combine Batch Fit\</dd\>\<dt\>
[\#606](/ticket/606 "surface fractal I(q) < 0") \</dt\>\<dd\>surface
fractal I(q) \< 0\</dd\>\<dt\>
[\#621](/ticket/621 "update plotting documentation to reflect new range option and text box ...")
\</dt\>\<dd\>update plotting documentation to reflect new range option
and text box positioning\</dd\>\<dt\>
[\#646](/ticket/646 "Check all model documentation for standardization")
\</dt\>\<dd\>Check all model documentation for
standardization\</dd\>\<dt\>
[\#647](/ticket/647 "Pr documentation standardization and updating")
\</dt\>\<dd\>Pr documentation standardization and updating\</dd\>\<dt\>
[\#651](/ticket/651 "Need to add minimum documentation on writing new models")
\</dt\>\<dd\>Need to add minimum documentation on writing new
models\</dd\>\<dt\>
[\#668](/ticket/668 "Update plugin model documentation and testing")
\</dt\>\<dd\>Update plugin model documentation and testing\</dd\>\<dt\>
[\#680](/ticket/680 "Write/enhance gpu_computation.rst")
\</dt\>\<dd\>Write/enhance gpu\_computation.rst\</dd\>\<dt\>
[\#692](/ticket/692 "Update About window") \</dt\>\<dd\>Update About
window\</dd\>\<dt\> [\#693](/ticket/693 "Update Acknowledgement window")
\</dt\>\<dd\>Update Acknowledgement window\</dd\>\<dt\>
[\#699](/ticket/699 "Push new documentation to the website")
\</dt\>\<dd\>Push new documentation to the website\</dd\>\<dt\>
[\#709](/ticket/709 "Update data_formats.rst when File Converter branch merged")
\</dt\>\<dd\>Update data\_formats.rst when File Converter branch
merged\</dd\>\<dt\>
[\#710](/ticket/710 "Update the test data documentation")
\</dt\>\<dd\>Update the test data documentation\</dd\>\<dt\>
[\#720](/ticket/720 "Incorporate instructions for running the SESANS GUI")
\</dt\>\<dd\>Incorporate instructions for running the SESANS
GUI\</dd\>\<dt\>
[\#734](/ticket/734 "Review new GPU and OpenCL documentation")
\</dt\>\<dd\>Review new GPU and OpenCL documentation\</dd\>\<dt\>
[\#735](/ticket/735 "Review new Corfunc documentation")
\</dt\>\<dd\>Review new Corfunc documentation\</dd\>\<dt\>
[\#736](/ticket/736 "Review new File Converter documentation")
\</dt\>\<dd\>Review new File Converter documentation\</dd\>\<dt\>
[\#772](/ticket/772 "Link to documentation on available library routines")
\</dt\>\<dd\>Link to documentation on available library
routines\</dd\>\<dt\> [\#833](/ticket/833 "Improve smearing help")
\</dt\>\<dd\>Improve smearing help\</dd\>\<dt\>
[\#834](/ticket/834 "sin(alpha) documentation issues for some cylinder types")
\</dt\>\<dd\>sin(alpha) documentation issues for some cylinder
types\</dd\>\<dt\>
[\#882](/ticket/882 "Add notes to doc about fitting integer parameters")
\</dt\>\<dd\>Add notes to doc about fitting integer
parameters\</dd\>\<dt\>
[\#883](/ticket/883 "Add link to source code of each model to model documentation")
\</dt\>\<dd\>Add link to source code of each model to model
documentation\</dd\>\<dt\>
[\#886](/ticket/886 "Sort out developer documentation / wiki")
\</dt\>\<dd\>Sort out developer documentation / wiki\</dd\>\<dt\>
[\#897](/ticket/897 "DOC: SlitlengthCalculator needs to be documented")
\</dt\>\<dd\>DOC: SlitlengthCalculator needs to be
documented\</dd\>\<dt\>
[\#913](/ticket/913 "Need to add Diamond developer and logo in relevant places")
\</dt\>\<dd\>Need to add Diamond developer and logo in relevant
places\</dd\>\<dt\>
[\#928](/ticket/928 "Provide new tutorial materials")
\</dt\>\<dd\>Provide new tutorial materials\</dd\>\<dt\>
[\#934](/ticket/934 "Slurp tutorial repo for tutorials")
\</dt\>\<dd\>Slurp tutorial repo for tutorials\</dd\>\<dt\>
[\#935](/ticket/935 "Build new tutorials as PDF") \</dt\>\<dd\>Build new
tutorials as PDF\</dd\>\<dt\>
[\#936](/ticket/936 "Build new tutorials as HTML") \</dt\>\<dd\>Build
new tutorials as HTML\</dd\>\<dt\>
[\#937](/ticket/937 "Build new tutorials as eBook") \</dt\>\<dd\>Build
new tutorials as eBook\</dd\>\<dt\>
[\#947](/ticket/947 "Include sasmodels api docs in sasview developer documentation")
\</dt\>\<dd\>Include sasmodels api docs in sasview developer
documentation\</dd\>\<dt\>
[\#955](/ticket/955 "Consider releasing new tutorial in 4.1.1")
\</dt\>\<dd\>Consider releasing new tutorial in 4.1.1\</dd\>\<dt\>
[\#956](/ticket/956 "Possible problem with new doc build process")
\</dt\>\<dd\>Possible problem with new doc build process\</dd\>\<dt\>
[\#1003](/ticket/1003 "Should we use Dispersity instead of Polydispersity/Monodispersity?")
\</dt\>\<dd\>Should we use Dispersity instead of
Polydispersity/Monodispersity?\</dd\>\<dt\>
[\#1021](/ticket/1021 "add PDF documentation to website and document in wiki release process")
\</dt\>\<dd\>add PDF documentation to website and document in wiki
release process\</dd\>\<dt\>
[\#1054](/ticket/1054 "Check plugin & orientation descriptions in full docs once SasModels PR #57 ...")
\</dt\>\<dd\>Check plugin & orientation descriptions in full docs once
SasModels PR \#57 is merged\</dd\>\<dt\>
[\#1108](/ticket/1108 ""Writing a Plugin Model" does not explain function "random"")
\</dt\>\<dd\>\"Writing a Plugin Model\" does not explain function
\"random\"\</dd\>\<dt\>
[\#1128](/ticket/1128 "AutoPlot generation for model documentation does not include background")
\</dt\>\<dd\>AutoPlot generation for model documentation does not
include background\</dd\>\<dt\>
[\#1139](/ticket/1139 "Missing Docs and Help for new Batch Slicing")
\</dt\>\<dd\>Missing Docs and Help for new Batch Slicing\</dd\>\<dt\>
[\#1141](/ticket/1141 "Intro to scripting.rst needs improvement")
\</dt\>\<dd\>Intro to scripting.rst needs improvement\</dd\>\<dt\>
[\#1148](/ticket/1148 "Documentation for S(Q) models need updating")
\</dt\>\<dd\>Documentation for S(Q) models need updating\</dd\>\<dt\>
[\#1167](/ticket/1167 "Clarify the documentation for the Spinodal Model")
\</dt\>\<dd\>Clarify the documentation for the Spinodal
Model\</dd\>\<dt\>
[\#1175](/ticket/1175 "Need to rethink Tutorial option in GUI Help menu")
\</dt\>\<dd\>Need to rethink Tutorial option in GUI Help
menu\</dd\>\<dt\>
[\#1187](/ticket/1187 "S(Q) models need function descriptions in documentation")
\</dt\>\<dd\>S(Q) models need function descriptions in
documentation\</dd\>\<dt\>
[\#1190](/ticket/1190 "documentation for magnetism need update")
\</dt\>\<dd\>documentation for magnetism need update\</dd\>\<dt\>
[\#1225](/ticket/1225 "Update correlation function documentation re non-Lorentz-corrected data")
\</dt\>\<dd\>Update correlation function documentation re
non-Lorentz-corrected data\</dd\>\<dt\>
[\#1227](/ticket/1227 "Copy over pdfs of updated correlation function tutorial before 4.2.1 ...")
\</dt\>\<dd\>Copy over pdfs of updated correlation function tutorial
before 4.2.1 release\</dd\>\<dt\>
[\#1228](/ticket/1228 "RELEASE.html needs updating before 4.2.1 release")
\</dt\>\<dd\>RELEASE.html needs updating before 4.2.1
release\</dd\>\<dt\>
[\#1229](/ticket/1229 "Copy updated corfunc_help to Github for new website docs")
\</dt\>\<dd\>Copy updated corfunc\_help to Github for new website
docs\</dd\>\<dt\>
[\#1240](/ticket/1240 "Many models do not have their equation in the documentation")
\</dt\>\<dd\>Many models do not have their equation in the
documentation\</dd\>\<dt\>
[\#1253](/ticket/1253 "Clarify no longer any pure python orientation/magnetism plugin support in ...")
\</dt\>\<dd\>Clarify no longer any pure python orientation/magnetism
plugin support in docs\</dd\>\<dt\>
[\#1263](/ticket/1263 "Change source links in model docs to local paths")
\</dt\>\<dd\>Change source links in model docs to local
paths\</dd\>\</dl\>\</div\>

Tasks - **ALL \<span class=\"wikiextras phrase done\"\>DONE\</span\>**

-   Move to Wx3.0 - **\<span class=\"wikiextras phrase
    done\"\>DONE\</span\>**
-   Get Sphinx to properly build all the docstrings and produce user
    documentation pushed to website at every build - **Peter Parker:
    \<span class=\"wikiextras phrase done\"\>DONE\</span\>**
-   Clean up and add developer documentation to modules. This will be a
    *forever* ongoing maintenance task. However the initial
    restructuring and implementation is - **\<span class=\"wikiextras
    phrase done\"\>DONE\</span\>**
-   Get Sphinx to collect all RST documentation in various folders and
    create user documentation pushed to website on every build AND
    available in [SasView?](CodeCampIII_ScheduleAndWork_SasView)
    application directly - **Peter Parker: \<span class=\"wikiextras
    phrase done\"\>DONE\</span\>**
-   copy all model documentation to ReST files - **Steve King: \<span
    class=\"wikiextras phrase done\"\>DONE\</span\>**
-   copy all remaining documentation into ReST files (except for PDF
    tutorial for now which will need rewriting) - **Steve King (lead)
    and Paul Butler: \<span class=\"wikiextras phrase
    done\"\>DONE\</span\>**
-   convert eqations from images to TeX - Peter Parker to do first then
    **Paul Kienzle: \<span class=\"wikiextras phrase
    done\"\>DONE\</span\>**
-   Split the models documentation --- wait to see how new model
    structure works. - **\<span class=\"wikiextras phrase
    done\"\>DONE\</span\>**
-   Integrate into GUI - **Paul Kienzle Plus all developers: \<span
    class=\"wikiextras phrase done\"\>DONE\</span\>**
-   For models make example/test data/output self generate from the
    model itself. This will be a *forever* ongoing maintenance task.
    However the initial restructuring and implementation is - **\<span
    class=\"wikiextras phrase done\"\>DONE\</span\>**

\<h2 id=\"Developers\"\>Developers\</h2\>

-   Steve King
-   Peter Parker
-   Paul Butler
-   SAS models refactoring team???

\</body\>\</html\>
