Code Camp VI Initial Working Groups
===================================

Top priority for Release 4.2
----------------------------

### Orientation (sasmodels)

+-----------------------------------+-----------------------------------+
| -   Orientation - propose and     | -   Paul Kienzle                  |
|     finalise approach then        | -   Dirk Honecker                 |
|     implement.                    | -   Richard Heenan                |
| -   Polarized/magnetic scattering |                                   |
+-----------------------------------+-----------------------------------+

### sasmodels cleanup

+-----------------------------------+-----------------------------------+
| -   Complete the separation of    | -   Paul Kienzle                  |
|     sasmodels from sasview        | -   Tim Snow                      |
|     (remove shim code)            |                                   |
| -   sum and product models        |                                   |
+-----------------------------------+-----------------------------------+

### sasview and sascalc enhancements

+-----------------------------------+-----------------------------------+
| -   Batch slicer                  | -   Jeff Krzywon                  |
| -   Key enhancements from ticket  | -   Ricardo Leal                  |
|     list                          | -   Paul Butler                   |
| -   Finish separation of GUI      | -   Tim Snow                      |
|     (Tim)                         |                                   |
+-----------------------------------+-----------------------------------+

High long term priority (for a later release)
---------------------------------------------

### New GUI

+-----------------------------------+-----------------------------------+
| -   Introduce new gui to all      | -   Piotr Rozyczko                |
|     developers.                   | -   Jeff Krzywon                  |
| -   Identify existing tickets     |                                   |
|     best developed in new GUI     |                                   |
| -   Approach to non-desktop GUIs  |                                   |
+-----------------------------------+-----------------------------------+

### SasFit

+-----------------------------------+-----------------------------------+
| -   Integration / collaboration   | -   Wojciech Potrzebowski         |
|     with SasFit                   | -   Joachim Kohlbrecher           |
|                                   | -   Sylvain Prevost               |
|                                   | -   Paul Kienzle                  |
|                                   | -   [Andrew                       |
|                                   |     Jackson](CodeCampVI_Planning_ |
|                                   | WorkingGroups_AJJNotes)           |
+-----------------------------------+-----------------------------------+

### Documentation & Training

+-----------------------------------+-----------------------------------+
| -   Tutorial - what style? How to | -   Steve King                    |
|     write?                        | -   Richard Heenan                |
| -   Creating a \"manual\"         | -   Paul Butler                   |
| -   Dealing with documentation    | -   Wojciech Potrzebowski         |
|     tickets                       |                                   |
|                                   |                                   |
| Documentation [Rework             |                                   |
| Proposal](http://trac.sasview.org |                                   |
| /wiki/Rework%20Proposal)          |                                   |
|                                   |                                   |
| Model [Documentation              |                                   |
| Checks](http://trac.sasview.org/w |                                   |
| iki/Documentation%20Checks)       |                                   |
+-----------------------------------+-----------------------------------+

### [SESANS?](http://trac.sasview.org/wiki/CodeCampVI/Planning/SESANS%20Analysis)

+-----------------------------------+-----------------------------------+
| -   Data format (discuss Nexus    | -   Wim Bouwman                   |
|     with AJJ)                     | -   Jurrian Bakker                |
| -   Validation                    | -   Adam Washington               |
| -   Alternative transforms        | -   Joachim Kohlbrecher           |
| -   Documentation / Article       |                                   |
|     preparation (part of SasView  |                                   |
|     paper?)                       |                                   |
+-----------------------------------+-----------------------------------+

### Admin and Ops

+-----------------------------------+-----------------------------------+
| -   Plan for migration from trac  | -   [Andrew                       |
|     to Github Issues - how? pros? |     Jackson](CodeCampVI_Planning_ |
|     cons?                         | WorkingGroups_AJJNotes)           |
| -   Marketplace functioning       | -   Miguel Gonzalez               |
|     properly (server issues)      |                                   |
| -   Server admin issues (e.g.     |                                   |
|     Trac problems)                |                                   |
| -   Release scripts               |                                   |
| -   Admin tickets                 |                                   |
| -   Standardised testing - set of |                                   |
|     saved projects to load        |                                   |
+-----------------------------------+-----------------------------------+

Release 4.2
-----------

### Model checking and validation (sasmodels)

+-----------------------------------+-----------------------------------+
| -   Checking models for           | -   Richard Heenan                |
|     correctness                   | -   Paul Butler                   |
| -   Parameter name normalization  |                                   |
| -   Checking documentation        |                                   |
| -   Limiting cases                |                                   |
+-----------------------------------+-----------------------------------+

### sasmodels enhancements

+-----------------------------------+-----------------------------------+
| -   Constraints                   | -   Wojciech Potrzebowski         |
| -   Resolution                    | -   Richard Heenan                |
| -   Execution model on remote     | -   Tim Snow                      |
|     resources - multi-CPU,        | -   [Andrew                       |
|     multi-GPU                     |     Jackson](CodeCampVI_Planning_ |
| -   OpenCL optimisation (Tim)     | WorkingGroups_AJJNotes)           |
| -   Adaptive integration          |                                   |
+-----------------------------------+-----------------------------------+

### sasmodels new models

+-----------------------------------+-----------------------------------+
| -   Implement new models          | -   Sylvain Prevost               |
|                                   |     ![](http://trac.sasview.org/c |
|                                   | hrome/wikiextras-icons-16/questio |
|                                   | n.png)                            |
|                                   | -   Lionel Porcar                 |
|                                   |     ![](http://trac.sasview.org/c |
|                                   | hrome/wikiextras-icons-16/questio |
|                                   | n.png)                            |
|                                   | -   Paavo Penttila                |
+-----------------------------------+-----------------------------------+
