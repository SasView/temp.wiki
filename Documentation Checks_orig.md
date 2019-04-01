Model Documentation Checks {#ModelDocumentationChecks}
==========================

All models added to SasView need to be properly documented. This means there should be (in order):

a **model name**:

-   this is the *name* string in the *.py* file

<!-- -->

-   titles should be:
    -   all in *lower* case
    -   without spaces (use underscores to separate words instead)
    -   without any capitalization or CamelCase
    -   without incorporating the word \'model\'
    -   examples: *barbell* **not** *BarBell*; *broad\_peak* **not** *BroadPeak*; *barbell* **not** *BarBellModel*

a **short description**:

-   this is the *title* string in the *.py* file: this becomes a tooltip in the GUI

<!-- -->

-   the *.py* file also contains a *description* string: this becomes the short description of the model in the GUI

a model **parameter table**:

-   this will be auto-generated from the *parameters* in the *.py* file

<!-- -->

-   *scale* and *background* are implicit to all models, they do not need to be added separately
-   **parameter names should follow the mathematical convention; eg, *radius\_core* not *core\_radius*, or *sld\_solvent* not *solvent\_sld***
-   use *python -m sasmodels.list\_pars* to see all the parameter names currently in use: *re-use* as many as possible!!!
-   model parameter names should be consistent between different models, so *sld\_solvent*, for example, should have exactly the same name in every model

<!-- -->

-   every parameter should have units (or the word *None*)
-   units should be properly formatted; ie, using sub-/super-scripts and using negative exponents rather than / operators
-   fancy units markup are contained in the variable RST\_UNITS in sasmodels/generate.py
-   if necessary, add new units to RST\_UNITS, use the macros defined in doc/rst\_prolog, or add your own

<!-- -->

-   every parameter must have a default value

a **long description**:

-   this is the RST text enclosed between the r\"\"\" and \"\"\" delimiters in the *.py* file

a **definition** of the model:

-   as part of the **long description**

a **formula** defining the function the model calculates:

-   as part of the **long description**

<!-- -->

-   images of math functions should be replaced with Latex equivalents:
    -   use the live demo Mathjax page ( [[​]{.icon}http://www.mathjax.org/](http://www.mathjax.org/){.ext-link}) to make sure the equation looks as expected
    -   or copy the Latex code from Paul Kienzle\'s document ( [[​]{.icon}http://sasview.org/attachment/wiki/SasModels%20Work%20Package/Equations.docx.pdf](http://sasview.org/attachment/wiki/SasModels%20Work%20Package/Equations.docx.pdf){.ext-link})

an **explanation of the parameters**:

-   as part of the **long description**
-   explaining how the symbols in the formula map to the model parameters

a **plot** of the function

-   using the default parameters

a **figure caption**:

-   as part of the **long description**
-   the figure number is auto-generated

at least one **reference**:

-   as part of the **long description**
-   specifying where the reader can obtain more information about the model

the **name of the author **

-   as part of the **long description**

<!-- -->

-   the *.py* file should also contain a comment identifying *who* converted/created the model file

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**This table indicates the status of documentation compliance with the above rules (Y = compliant / . = status pending):**

| SasView name                            | sasmodels name                          | short\_desc | param\_table | long\_desc | definition | formula | param\_desc | plot | ref | attribution | Assigned |
|:----------------------------------------|:----------------------------------------|-------------|--------------|------------|------------|---------|-------------|------|-----|-------------|----------|
| HayterMSAStructure                      | hayter\_msa                             | Y           | Y            | Y          | Y          | n/a     | Y           | .    | Y   | n/a         | RKH      |
| BarBellModel                            | barbell                                 | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| BCCrystalModel                          | bcc\_paracrystal                        | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| BEPolyelectrolyte                       | be\_polyelectrolyte                     | Y           | x            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| BroadPeakModel                          | broad\_peak                             | Y           | Y            | Y          | Y          | Y       | Y           | Y    | n/a | n/a         | RKH      |
| CappedCylinderModel                     | capped\_cylinder                        | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| CoreShellBicelleModel                   | core\_shell\_bicelle                    | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| CoreShellCylinderModel                  | core\_shell\_cylinder                   | Y           | Y            | Y          | Y          | n/a     | Y           | .    | Y   | n/a         | RKH      |
| CoreShellEllipsoidModel                 | core\_shell\_ellipsoid                  | Y           | Y            | Y          | Y          | Y       | Y           | .    | Y   | n/a         | RKH      |
| CoreShellEllipsoidXTModel               | core\_shell\_ellipsoid\_xt              | Y           | Y            | Y          | Y          | Y       | Y           | .    | Y   | n/a         | RKH      |
| CoreShellModel                          | core\_shell\_sphere                     | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| CorrLength                              | correlation\_length                     | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| CSParallelepipedModel                   | core\_shell\_parallelepiped             | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| CylinderModel                           | cylinder                                | Y           | Y            | Y          | Y          | n/a     | Y           | .    | n/a | n/a         | RKH      |
| DABModel                                | dab                                     | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| EllipsoidModel                          | ellipsoid                               | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| EllipticalCylinderModel                 | elliptical\_cylinder                    | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| FCCrystalModel                          | fcc\_paracrystal                        | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| FlexibleCylinderModel                   | flexible\_cylinder                      | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| FlexCylEllipXModel                      | flexible\_cylinder\_elliptical          | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| FractalCoreShell                        | fractal\_core\_shell                    | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| FuzzySphereModel                        | fuzzy\_sphere                           | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| PeakGaussModel                          | gaussian\_peak                          | Y           | Y            | Y          | Y          | Y       | Y           | n/a  | Y   | .           | RKH      |
| GaussLorentzGel                         | gauss\_lorentz\_gel                     | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| GelFitModel                             | gel\_fit                                | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| Guinier                                 | guinier                                 | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| GuinierPorod                            | guinier\_porod                          | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| HardsphereStructure                     | hardsphere                              | Y           | Y            | Y          | Y          | n/a     | Y           | .    | Y   | n/a         | RKH      |
| HollowCylinderModel                     | hollow\_cylinder                        | Y           | Y            | Y          | Y          | n/a     | Y           | .    | Y   | n/a         | RKH      |
| LamellarModel                           | lamellar                                | Y           | Y            | Y          | Y          | Y       | Y           | .    | Y   | n/a         | RKH      |
| LamellarPSModel                         | lamellar\_stack\_caille                 | Y           | Y            | Y          | Y          | Y       | Y           | .    | Y   | n/a         | RKH      |
| LamellarPSHGModel                       | lamellar\_hg\_stack\_caille             | Y           | Y            | Y          | Y          | Y       | Y           | .    | Y   | n/a         | RKH      |
| LamellarFFHGModel                       | lamellar\_hg                            | Y           | Y            | Y          | Y          | Y       | Y           | .    | Y   | n/a         | RKH      |
| LamellarPCrystallModel                  | lamellar\_stack\_paracrystal            | Y           | Y            | Y          | Y          | Y       | Y           | .    | Y   | n/a         | RKH      |
| LineModel                               | line                                    | Y           | Y            | Y          | Y          | Y       | Y           | Y    | n/a | n/a         | RKH      |
| LinearPearlsModel                       | linear\_pearls                          | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| Lorentz                                 | lorentz                                 | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| MassFractalModel                        | mass\_fractal                           | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| MassSurfaceFractal                      | mass\_surface\_fractal                  | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| MicelleSphCore                          | polymer\_micelle                        | Y           | Y            | Y          | x          | x       | x           | Y    | Y   | x           | RKH      |
| MultiShellModel                         | multi\_shell                            | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| ParallelepipedModel                     | parallelepiped                          | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| PeakLorentzModel                        | peak\_lorentz                           | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| PearlNecklaceModel                      | pearl\_necklace                         | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| PolyExclVolume                          | polymer\_excl\_volume                   | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| PorodModel                              | porod                                   | Y           | Y            | Y          | Y          | Y       | Y           | Y    | n/a | Y           | RKH      |
| !AbsolutePower\_Law                     | power\_law                              | Y           | Y            | Y          | Y          | Y       | Y           | Y    | x   | Y           | RKH      |
| RectangularPrismModel                   | rectangular\_prism                      | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| RectangularHollowPrismModel             | hollow\_rectangular\_prism              | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| RectangularHollowPrismInfThinWallsModel | hollow\_rectangular\_prism\_thin\_walls | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| SCCrystalModel                          | sc\_paracrystal                         | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| SphereModel                             | sphere                                  | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| StackedDisksModel                       | stacked\_disk                           | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | RKH      |
| StarPolymer                             | star\_polymer                           | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| StickyHSStructure                       | stickyhardsphere                        | Y           | Y            | Y          | Y          | n/a     | Y           | .    | Y   | n/a         | RKH      |
| SurfaceFractalModel                     | surface\_fractal                        | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| TeubnerStrey                            | teubner\_strey                          | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| TriaxialEllipsoidModel                  | triaxial\_ellipsoid                     | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | .           | RKH      |
| TwoLorentzian                           | two\_lorentzian                         | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | PDB      |
| TwoPowerLaw                             | two\_power\_law                         | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | PDB      |
| VesicleModel                            | vesicle                                 | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | PDB      |
| BinaryHSModel                           | binary\_hard\_sphere                    | Y           | Y            | Y          | Y          | \*      | Y           | Y    | Y   | Y           | PDB      |
| Core2ndMomentModel                      | adsorbed\_layer                         | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | SMK      |
| CoreMultiShellModel                     | core\_multi\_shell                      | Y           | Y            | Y          | Y          | .       | .           | .    | .   | .           | .        |
| Debye                                   | mono\_gauss\_coil                       | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | SMK      |
| FractalModel                            | fractal                                 | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | PDB      |
| MultiplicationModel                     |                                         | .           | .            | .          | .          | .       |             | .    | .   | .           | .        |
| OnionExpShellModel                      |                                         | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| Poly\_GaussCoil                         | poly\_gauss\_coil                       | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | SMK      |
| PringleModel                            | pringle                                 | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | PDB      |
| RaspBerryModel                          | raspberry                               | Y           | Y            | Y          | Y          | Y       | Y           | Y    | Y   | Y           | AJJ      |
| ReflectivityModel                       |                                         | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| ReflectivityIIModel                     |                                         | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| RPA10Model                              | rpa \[unfinished\]                      | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| SphericalSLDModel                       |                                         | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| SquareWellStructure                     | squarewell                              | Y           | Y            | Y          | Y          | n/a     | Y           | .    | Y   | n/a         | RKH      |
| UnifiedPowerRg                          |                                         | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| sum\_p1\_p2                             |                                         | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| sum\_Ap1\_1\_Ap2                        |                                         | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| polynomial5                             |                                         | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| sph\_bessel\_jn                         |                                         | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| testmodel                               |                                         | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |
| testmodel\_2                            |                                         | .           | .            | .          | .          | .       | .           | .    | .   | .           | .        |

-   = code not completely verified against equations in paper. Doc equations verified.
