Model Documentation Checks
==========================

All models added to SasView need to be properly documented. This means
there should be (in order):

a **model name** :

-   this is the *name* string in the *.py* file
-   titles should be:
    -   all in *lower* case
    -   without spaces (use underscores to separate words instead)
    -   without any capitalization or CamelCase
    -   without incorporating the word \'model\'
    -   examples: *barbell* **not** *BarBell* ; *broad\_peak* **not**
        *BroadPeak* ; *barbell* **not** *BarBellModel*

a **short description** :

-   this is the *title* string in the *.py* file: this becomes a tooltip
    in the GUI
-   the *.py* file also contains a *description* string: this becomes
    the short description of the model in the GUI

a model **parameter table** :

-   this will be auto-generated from the *parameters* in the *.py* file
-   *scale* and *background* are implicit to all models, they do not
    need to be added separately
-   **parameter names should follow the mathematical convention; eg,
    *radius\_core* not *core\_radius* , or *sld\_solvent* not
    *solvent\_sld***
-   use *python -m sasmodels.list\_pars* to see all the parameter names
    currently in use: *re-use* as many as possible!!!
-   model parameter names should be consistent between different models,
    so *sld\_solvent* , for example, should have exactly the same name
    in every model
-   every parameter should have units (or the word *None* )
-   units should be properly formatted; ie, using sub-/super-scripts and
    using negative exponents rather than / operators
-   fancy units markup are contained in the variable RST\_UNITS in
    sasmodels/generate.py
-   if necessary, add new units to RST\_UNITS, use the macros defined in
    doc/rst\_prolog, or add your own
-   every parameter must have a default value

a **long description** :

-   this is the RST text enclosed between the r\"\"\" and \"\"\"
    delimiters in the *.py* file

a **definition** of the model:

-   as part of the **long description**

a **formula** defining the function the model calculates:

-   as part of the **long description**
-   images of math functions should be replaced with Latex equivalents:
    -   use the live demo Mathjax page (
        [​http://www.mathjax.org/](http://www.mathjax.org/) ) to make
        sure the equation looks as expected
    -   or copy the Latex code from Paul Kienzle\'s document (
        [​http://sasview.org/attachment/wiki/SasModels%20Work%20Package/Equations.docx.pdf](http://sasview.org/attachment/wiki/SasModels%20Work%20Package/Equations.docx.pdf)
        )

an **explanation of the parameters** :

-   as part of the **long description**
-   explaining how the symbols in the formula map to the model
    parameters

a **plot** of the function

-   using the default parameters

a **figure caption** :

-   as part of the **long description**
-   the figure number is auto-generated

at least one **reference** :

-   as part of the **long description**
-   specifying where the reader can obtain more information about the
    model

the **name of the author**

-   as part of the **long description**
-   the *.py* file should also contain a comment identifying *who*
    converted/created the model file

------------------------------------------------------------------------

**This table indicates the status of documentation compliance with the
above rules (Y = compliant / . = status pending):**

SasView namesasmodels name short\_desc param\_table long\_desc
definition formula param\_desc plot ref attribution Assigned
HayterMSAStructure hayter\_msa YYYYn/aY.Yn/aRKH BarBellModel barbell
YYYYYYYYYRKH BCCrystalModel bcc\_paracrystal YYYYYYYYYRKH
BEPolyelectrolyte be\_polyelectrolyte YxYYYYYY.RKHinvestigate contrast
factor BroadPeakModel broad\_peak YYYYYYYn/an/aRKH CappedCylinderModel
capped\_cylinder YYYYYYYYYRKH CoreShellBicelleModel core\_shell\_bicelle
YYYYYYYYYRKH CoreShellCylinderModel
core\_shell\_cylinderYYYYn/aY.Yn/aRKH
CoreShellEllipsoidModelcore\_shell\_ellipsoidYYYYYY.Yn/aRKH
CoreShellEllipsoidXTModelcore\_shell\_ellipsoid\_xtYYYYYY.Yn/aRKH
CoreShellModel core\_shell\_sphere YYYYYYYYYRKH CorrLength
correlation\_length YYYYYYYY.RKH CSParallelepipedModel
core\_shell\_parallelepipedYYYYYYYYYRKH CylinderModel cylinder
YYYYn/aY.n/an/aRKH DABModel dab YYYYYYYYYRKH EllipsoidModel ellipsoid
YYYYYYYYYRKH EllipticalCylinderModel elliptical\_cylinderYYYYYYYYYRKH
FCCrystalModel fcc\_paracrystal YYYYYYYYYRKH FlexibleCylinderModel
flexible\_cylinder YYYYYYYYYRKH FlexCylEllipXModel
flexible\_cylinder\_ellipticalYYYYYYYYYRKH FractalCoreShell
fractal\_core\_shell YYYYYYYYYRKH FuzzySphereModel fuzzy\_sphere
YYYYYYYY.RKH PeakGaussModel gaussian\_peak YYYYYYn/aY.RKH
GaussLorentzGel gauss\_lorentz\_gel YYYYYYYY.RKH GelFitModel gel\_fit
YYYYYYYY.RKH Guinier guinier YYYYYYYY.RKH GuinierPorod guinier\_porod
YYYYYYYY.RKH HardsphereStructure hardsphere YYYYn/aY.Yn/aRKH
HollowCylinderModel hollow\_cylinder YYYYn/aY.Yn/aRKH LamellarModel
lamellar YYYYYY.Yn/aRKH LamellarPSModel lamellar\_stack\_caille
YYYYYY.Yn/aRKH LamellarPSHGModel lamellar\_hg\_stack\_caille
YYYYYY.Yn/aRKH LamellarFFHGModel lamellar\_hg YYYYYY.Yn/aRKH
LamellarPCrystallModel lamellar\_stack\_paracrystal YYYYYY.Yn/aRKH
LineModel line YYYYYYYn/an/aRKH LinearPearlsModel linear\_pearls
YYYYYYYYYRKH Lorentz lorentz YYYYYYYYYRKH MassFractalModel mass\_fractal
YYYYYYYY.RKH MassSurfaceFractal mass\_surface\_fractalYYYYYYYY.RKH
MicelleSphCore polymer\_micelleYYYxxxYYxRKH - needs investigation
MultiShellModel multi\_shell \...\...\.... ParallelepipedModel
parallelepiped YYYYYYYY.RKH PeakLorentzModel peak\_lorentz YYYYYYYY.RKH
PearlNecklaceModel pearl\_necklace YYYYYYYY.RKH PolyExclVolume
polymer\_excl\_volumeYYYYYYYY.RKH PorodModel porod YYYYYYYn/aYRKH
!AbsolutePower\_Law power\_law YYYYYYYxYRKH RectangularPrismModel
rectangular\_prism YYYYYYYY.RKH
RectangularHollowPrismModelhollow\_rectangular\_prismYYYYYYYY.RKH
RectangularHollowPrismInfThinWallsModelhollow\_rectangular\_prism\_thin\_walls
YYYYYYYY.RKH SCCrystalModel sc\_paracrystal YYYYYYYYYRKH SphereModel
sphere YYYYYYYY.RKH StackedDisksModel stacked\_disk YYYYYYYYYRKH
StarPolymer star\_polymer YYYYYYYY.RKH issues at extreme low Q
StickyHSStructure stickyhardsphere YYYYn/aY.Yn/aRKH SurfaceFractalModel
surface\_fractal YYYYYYYY.RKH TeubnerStrey teubner\_strey \...\...\....
TriaxialEllipsoidModel triaxial\_ellipsoid YYYYYYYY.RKH check linked fig
TwoLorentzian two\_lorentzian YYYYYYYYYPDB TwoPowerLaw two\_power\_law
YYYYYYYYYPDB VesicleModel vesicle YYYYYYYYYPDB BinaryHSModel
binary\_hard\_sphere YYYY\*YYYYPDB Core2ndMomentModel adsorbed\_layer
YYYYYYYYYSMK CoreMultiShellModel core\_multi\_shell YYYY\...\... Debye
mono\_gauss\_coil YYYYYYYYYSMK FractalModel fractal YYYYYYYYYPDB
MultiplicationModel \..... \.... OnionExpShellModel \...\...\....
Poly\_GaussCoil poly\_gauss\_coil YYYYYYYYYSMK PringleModel pringle
YYYYYYYYYPDB RaspBerryModel raspberry YYYYYYYYYAJJ ReflectivityModel
\...\...\.... ReflectivityIIModel \...\...\.... RPA10Model rpa
\[unfinished\] \...\...\.... SphericalSLDModel \...\...\....
SquareWellStructure squarewell YYYYn/aY.Yn/aRKH UnifiedPowerRg
\...\...\.... sum\_p1\_p2 \...\...\.... sum\_Ap1\_1\_Ap2 \...\...\....
polynomial5 \...\...\.... sph\_bessel\_jn \...\...\.... testmodel
\...\...\.... testmodel\_2 \...\...\....

-   = code not completely verified against equations in paper. Doc
    equations verified.
