There are two types of Help currently: Documentation and Tutorial.

==General Thoughts==

-   Both should be available off line, online, and as part of the GUI
    application
-   Above means that sphinx should build a PDF as well HTML output
    [\#510](http://trac.sasview.org/ticket/510 "enhancement: Build PDF documentation along with HTML (closed: fixed)"){.closed
    .ticket}
-   Re-order Menu list to move Analysis next to the perspective menu
    item it has chosen (currently only Fitting has a separate menu)
    [\#515](http://trac.sasview.org/ticket/515 "enhancement: SasView Menu bar clarity (closed: fixed)"){.closed
    .ticket}
-   Rename Tool to Tools
    [\#515](http://trac.sasview.org/ticket/515 "enhancement: SasView Menu bar clarity (closed: fixed)"){.closed
    .ticket}

ISSUES:

-   Model parameter names convention seems wrong?
-   how do we deal with changing screen shots?

==Tutorial==

-   Should redo completely around example data in SasView
-   Tutorials for each topic that can then be bundled together if
    desired
    -   Fitting
        -   1D
            [\#518](http://trac.sasview.org/ticket/518 "enhancement: Add 1D model fitting tutorial (closed: fixed)"){.closed
            .ticket}
        -   2D
            [\#519](http://trac.sasview.org/ticket/519 "enhancement: Add 2D model fitting Tutorial (closed: fixed)"){.closed
            .ticket}
        -   constrained
            [\#520](http://trac.sasview.org/ticket/520 "enhancement: Add constrained fit Tutorial (closed: fixed)"){.closed
            .ticket}
        -   simultaneous
            [\#521](http://trac.sasview.org/ticket/521 "enhancement: Add simultaneous fitting tutorial (closed: fixed)"){.closed
            .ticket}
        -   Batch
            [\#522](http://trac.sasview.org/ticket/522 "enhancement: Add Batch Fitting Tutorial (closed: fixed)"){.closed
            .ticket}
    -   Pr
        [\#516](http://trac.sasview.org/ticket/516 "enhancement: Add Pr Tutorial module (closed: fixed)"){.closed
        .ticket}
    -   Invariant
        [\#517](http://trac.sasview.org/ticket/517 "enhancement: Add Invariant Tutorial Module (closed: fixed)"){.closed
        .ticket}

==Documentation==

-   General help documentation
    -   Remove all reference to term perspective which confuses users
        --- replace with \"Analysis\" or other appropriate wording.
        [\#513](http://trac.sasview.org/ticket/513 "enhancement: Remove all references to "perspective" from User Documentation (closed: fixed)"){.closed
        .ticket}
    -   Add a help topic on menu items (go through menu list)
        [\#512](http://trac.sasview.org/ticket/512 "enhancement: Add Menu Help to User Documentation (closed: fixed)"){.closed
        .ticket}
    -   restructure tree to
        [\#511](http://trac.sasview.org/ticket/511 "enhancement: Restructure Document tree in User Documentation (closed: fixed)"){.closed
        .ticket}
        -   collapse tool help under a top level Tools entry
        -   collapse Fitting, Pr an invariant into an Analysis heading
    -   All of it should then be reviewed to verify for readability and
        that it matches the actual functionality (does pressing the
        button do what it says)
        [\#514](http://trac.sasview.org/ticket/514 "enhancement: Review User Documentation (closed: obsolete)"){.closed
        .ticket}
-   Model help documentation
    [\#19](http://trac.sasview.org/ticket/19 "defect: Model documentation needs reviewing (closed: fixed)"){.closed
    .ticket}
    -   review for all models for
        -   Clarity
        -   That units on parameters are correct and properly formatted
        -   That Equation matches what the code does
        -   Completeness - elements of documentation are:
            -   title
            -   tool tip
            -   Parameter table
            -   Paragraph describing what the function does
            -   equation used
            -   Fig obtained when model is run with default parameters
                as listed in table above
            -   Reference
            -   NEW REQUIREMENT
                -   Added by: name, ON: date
                -   checked by: name, ON: date
                -   modified by: name, ON: date
                -   Can us name such as \"DANSE\" if old models with no
                    name of who added, or source if imported from other
                    package, etc.
