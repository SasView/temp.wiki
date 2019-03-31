Model Documentation Checks
==========================

All models added to SasView need to be properly documented. This means
there should be (in order):

a **model name** :

-   this is the *name* string in the *.py* file

<!-- -->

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

<!-- -->

-   the *.py* file also contains a *description* string: this becomes
    the short description of the model in the GUI

a model **parameter table** :

-   this will be auto-generated from the *parameters* in the *.py* file

<!-- -->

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

<!-- -->

-   every parameter should have units (or the word *None* )
-   units should be properly formatted; ie, using sub-/super-scripts and
    using negative exponents rather than / operators
-   fancy units markup are contained in the variable RST\_UNITS in
    sasmodels/generate.py
-   if necessary, add new units to RST\_UNITS, use the macros defined in
    doc/rst\_prolog, or add your own

<!-- -->

-   every parameter must have a default value

a **long description** :

-   this is the RST text enclosed between the r\"\"\" and \"\"\"
    delimiters in the *.py* file

a **definition** of the model:

-   as part of the **long description**

a **formula** defining the function the model calculates:

-   as part of the **long description**

<!-- -->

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

the **name of the author **

-   as part of the **long description**

<!-- -->

-   the *.py* file should also contain a comment identifying *who*
    converted/created the model file

------------------------------------------------------------------------

**This table indicates the status of documentation compliance with the
above rules (Y = compliant / . = status pending):**

<table>
<thead>
<tr class="header">
<th>SasView name</th>
<th>sasmodels name</th>
<th>short_desc</th>
<th>param_table</th>
<th>long_desc</th>
<th>definition</th>
<th>formula</th>
<th>param_desc</th>
<th>plot</th>
<th>ref</th>
<th>attribution</th>
<th>Assigned</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>HayterMSAStructure</td>
<td>hayter_msa</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>n/a</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>BarBellModel</td>
<td>barbell</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>BCCrystalModel</td>
<td>bcc_paracrystal</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>BEPolyelectrolyte</td>
<td>be_polyelectrolyte</td>
<td>Y</td>
<td>x</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>BroadPeakModel</td>
<td>broad_peak</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>n/a</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>CappedCylinderModel</td>
<td>capped_cylinder</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>CoreShellBicelleModel</td>
<td>core_shell_bicelle</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>CoreShellCylinderModel</td>
<td>core_shell_cylinder</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>n/a</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>CoreShellEllipsoidModel</td>
<td>core_shell_ellipsoid</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>CoreShellEllipsoidXTModel</td>
<td>core_shell_ellipsoid_xt</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>CoreShellModel</td>
<td>core_shell_sphere</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>CorrLength</td>
<td>correlation_length</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>CSParallelepipedModel</td>
<td>core_shell_parallelepiped</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>CylinderModel</td>
<td>cylinder</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>n/a</td>
<td>Y</td>
<td>.</td>
<td>n/a</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>DABModel</td>
<td>dab</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>EllipsoidModel</td>
<td>ellipsoid</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>EllipticalCylinderModel</td>
<td>elliptical_cylinder</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>FCCrystalModel</td>
<td>fcc_paracrystal</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>FlexibleCylinderModel</td>
<td>flexible_cylinder</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>FlexCylEllipXModel</td>
<td>flexible_cylinder_elliptical</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>FractalCoreShell</td>
<td>fractal_core_shell</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>FuzzySphereModel</td>
<td>fuzzy_sphere</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>PeakGaussModel</td>
<td>gaussian_peak</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>n/a</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>GaussLorentzGel</td>
<td>gauss_lorentz_gel</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>GelFitModel</td>
<td>gel_fit</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>Guinier</td>
<td>guinier</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>GuinierPorod</td>
<td>guinier_porod</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>HardsphereStructure</td>
<td>hardsphere</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>n/a</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>HollowCylinderModel</td>
<td>hollow_cylinder</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>n/a</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>LamellarModel</td>
<td>lamellar</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>LamellarPSModel</td>
<td>lamellar_stack_caille</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>LamellarPSHGModel</td>
<td>lamellar_hg_stack_caille</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>LamellarFFHGModel</td>
<td>lamellar_hg</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>LamellarPCrystallModel</td>
<td>lamellar_stack_paracrystal</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>LineModel</td>
<td>line</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>n/a</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>LinearPearlsModel</td>
<td>linear_pearls</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>Lorentz</td>
<td>lorentz</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>MassFractalModel</td>
<td>mass_fractal</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>MassSurfaceFractal</td>
<td>mass_surface_fractal</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>MicelleSphCore</td>
<td>polymer_micelle</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>x</td>
<td>x</td>
<td>x</td>
<td>Y</td>
<td>Y</td>
<td>x</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>MultiShellModel</td>
<td>multi_shell</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="even">
<td>ParallelepipedModel</td>
<td>parallelepiped</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>PeakLorentzModel</td>
<td>peak_lorentz</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>PearlNecklaceModel</td>
<td>pearl_necklace</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>PolyExclVolume</td>
<td>polymer_excl_volume</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>PorodModel</td>
<td>porod</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>n/a</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>!AbsolutePower_Law</td>
<td>power_law</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>x</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>RectangularPrismModel</td>
<td>rectangular_prism</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>RectangularHollowPrismModel</td>
<td>hollow_rectangular_prism</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>RectangularHollowPrismInfThinWallsModel</td>
<td>hollow_rectangular_prism_thin_walls</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>SCCrystalModel</td>
<td>sc_paracrystal</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>SphereModel</td>
<td>sphere</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>StackedDisksModel</td>
<td>stacked_disk</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>StarPolymer</td>
<td>star_polymer</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>StickyHSStructure</td>
<td>stickyhardsphere</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>n/a</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="even">
<td>SurfaceFractalModel</td>
<td>surface_fractal</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>TeubnerStrey</td>
<td>teubner_strey</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="even">
<td>TriaxialEllipsoidModel</td>
<td>triaxial_ellipsoid</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>TwoLorentzian</td>
<td>two_lorentzian</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>PDB</td>
</tr>
<tr class="even">
<td>TwoPowerLaw</td>
<td>two_power_law</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>PDB</td>
</tr>
<tr class="odd">
<td>VesicleModel</td>
<td>vesicle</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>PDB</td>
</tr>
<tr class="even">
<td>BinaryHSModel</td>
<td>binary_hard_sphere</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>*</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>PDB</td>
</tr>
<tr class="odd">
<td>Core2ndMomentModel</td>
<td>adsorbed_layer</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>SMK</td>
</tr>
<tr class="even">
<td>CoreMultiShellModel</td>
<td>core_multi_shell</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="odd">
<td>Debye</td>
<td>mono_gauss_coil</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>SMK</td>
</tr>
<tr class="even">
<td>FractalModel</td>
<td>fractal</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>PDB</td>
</tr>
<tr class="odd">
<td>MultiplicationModel</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="even">
<td>OnionExpShellModel</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="odd">
<td>Poly_GaussCoil</td>
<td>poly_gauss_coil</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>SMK</td>
</tr>
<tr class="even">
<td>PringleModel</td>
<td>pringle</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>PDB</td>
</tr>
<tr class="odd">
<td>RaspBerryModel</td>
<td>raspberry</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>AJJ</td>
</tr>
<tr class="even">
<td>ReflectivityModel</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="odd">
<td>ReflectivityIIModel</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="even">
<td>RPA10Model</td>
<td>rpa [unfinished]</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="odd">
<td>SphericalSLDModel</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="even">
<td>SquareWellStructure</td>
<td>squarewell</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>n/a</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>n/a</td>
<td>RKH</td>
</tr>
<tr class="odd">
<td>UnifiedPowerRg</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="even">
<td>sum_p1_p2</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="odd">
<td>sum_Ap1_1_Ap2</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="even">
<td>polynomial5</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="odd">
<td>sph_bessel_jn</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="even">
<td>testmodel</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
<tr class="odd">
<td>testmodel_2</td>
<td></td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
</tr>
</tbody>
</table>

-   = code not completely verified against equations in paper. Doc
    equations verified.
