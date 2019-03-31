Model Documentation Checks {#ModelDocumentationChecks}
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
    -   use the live demo Mathjax page ( [[ ​ ]{.icon}
        http://www.mathjax.org/](http://www.mathjax.org/){.ext-link} )
        to make sure the equation looks as expected
    -   or copy the Latex code from Paul Kienzle\'s document ( [[ ​
        ]{.icon}
        http://sasview.org/attachment/wiki/SasModels%20Work%20Package/Equations.docx.pdf](http://sasview.org/attachment/wiki/SasModels%20Work%20Package/Equations.docx.pdf){.ext-link}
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
<th style="text-align: left;">SasView name</th>
<th style="text-align: left;">sasmodels name</th>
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
<td style="text-align: left;">HayterMSAStructure</td>
<td style="text-align: left;">hayter_msa</td>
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
<td style="text-align: left;">BarBellModel</td>
<td style="text-align: left;">barbell</td>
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
<td style="text-align: left;">BCCrystalModel</td>
<td style="text-align: left;">bcc_paracrystal</td>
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
<td style="text-align: left;">BEPolyelectrolyte</td>
<td style="text-align: left;">be_polyelectrolyte</td>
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
<td style="text-align: left;">BroadPeakModel</td>
<td style="text-align: left;">broad_peak</td>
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
<td style="text-align: left;">CappedCylinderModel</td>
<td style="text-align: left;">capped_cylinder</td>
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
<td style="text-align: left;">CoreShellBicelleModel</td>
<td style="text-align: left;">core_shell_bicelle</td>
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
<td style="text-align: left;">CoreShellCylinderModel</td>
<td style="text-align: left;">core_shell_cylinder</td>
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
<td style="text-align: left;">CoreShellEllipsoidModel</td>
<td style="text-align: left;">core_shell_ellipsoid</td>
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
<td style="text-align: left;">CoreShellEllipsoidXTModel</td>
<td style="text-align: left;">core_shell_ellipsoid_xt</td>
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
<td style="text-align: left;">CoreShellModel</td>
<td style="text-align: left;">core_shell_sphere</td>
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
<td style="text-align: left;">CorrLength</td>
<td style="text-align: left;">correlation_length</td>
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
<td style="text-align: left;">CSParallelepipedModel</td>
<td style="text-align: left;">core_shell_parallelepiped</td>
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
<td style="text-align: left;">CylinderModel</td>
<td style="text-align: left;">cylinder</td>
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
<td style="text-align: left;">DABModel</td>
<td style="text-align: left;">dab</td>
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
<td style="text-align: left;">EllipsoidModel</td>
<td style="text-align: left;">ellipsoid</td>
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
<td style="text-align: left;">EllipticalCylinderModel</td>
<td style="text-align: left;">elliptical_cylinder</td>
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
<td style="text-align: left;">FCCrystalModel</td>
<td style="text-align: left;">fcc_paracrystal</td>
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
<td style="text-align: left;">FlexibleCylinderModel</td>
<td style="text-align: left;">flexible_cylinder</td>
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
<td style="text-align: left;">FlexCylEllipXModel</td>
<td style="text-align: left;">flexible_cylinder_elliptical</td>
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
<td style="text-align: left;">FractalCoreShell</td>
<td style="text-align: left;">fractal_core_shell</td>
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
<td style="text-align: left;">FuzzySphereModel</td>
<td style="text-align: left;">fuzzy_sphere</td>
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
<td style="text-align: left;">PeakGaussModel</td>
<td style="text-align: left;">gaussian_peak</td>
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
<td style="text-align: left;">GaussLorentzGel</td>
<td style="text-align: left;">gauss_lorentz_gel</td>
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
<td style="text-align: left;">GelFitModel</td>
<td style="text-align: left;">gel_fit</td>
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
<td style="text-align: left;">Guinier</td>
<td style="text-align: left;">guinier</td>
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
<td style="text-align: left;">GuinierPorod</td>
<td style="text-align: left;">guinier_porod</td>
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
<td style="text-align: left;">HardsphereStructure</td>
<td style="text-align: left;">hardsphere</td>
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
<td style="text-align: left;">HollowCylinderModel</td>
<td style="text-align: left;">hollow_cylinder</td>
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
<td style="text-align: left;">LamellarModel</td>
<td style="text-align: left;">lamellar</td>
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
<td style="text-align: left;">LamellarPSModel</td>
<td style="text-align: left;">lamellar_stack_caille</td>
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
<td style="text-align: left;">LamellarPSHGModel</td>
<td style="text-align: left;">lamellar_hg_stack_caille</td>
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
<td style="text-align: left;">LamellarFFHGModel</td>
<td style="text-align: left;">lamellar_hg</td>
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
<td style="text-align: left;">LamellarPCrystallModel</td>
<td style="text-align: left;">lamellar_stack_paracrystal</td>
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
<td style="text-align: left;">LineModel</td>
<td style="text-align: left;">line</td>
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
<td style="text-align: left;">LinearPearlsModel</td>
<td style="text-align: left;">linear_pearls</td>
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
<td style="text-align: left;">Lorentz</td>
<td style="text-align: left;">lorentz</td>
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
<td style="text-align: left;">MassFractalModel</td>
<td style="text-align: left;">mass_fractal</td>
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
<td style="text-align: left;">MassSurfaceFractal</td>
<td style="text-align: left;">mass_surface_fractal</td>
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
<td style="text-align: left;">MicelleSphCore</td>
<td style="text-align: left;">polymer_micelle</td>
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
<td style="text-align: left;">MultiShellModel</td>
<td style="text-align: left;">multi_shell</td>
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
<td style="text-align: left;">ParallelepipedModel</td>
<td style="text-align: left;">parallelepiped</td>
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
<td style="text-align: left;">PeakLorentzModel</td>
<td style="text-align: left;">peak_lorentz</td>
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
<td style="text-align: left;">PearlNecklaceModel</td>
<td style="text-align: left;">pearl_necklace</td>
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
<td style="text-align: left;">PolyExclVolume</td>
<td style="text-align: left;">polymer_excl_volume</td>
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
<td style="text-align: left;">PorodModel</td>
<td style="text-align: left;">porod</td>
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
<td style="text-align: left;">!AbsolutePower_Law</td>
<td style="text-align: left;">power_law</td>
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
<td style="text-align: left;">RectangularPrismModel</td>
<td style="text-align: left;">rectangular_prism</td>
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
<td style="text-align: left;">RectangularHollowPrismModel</td>
<td style="text-align: left;">hollow_rectangular_prism</td>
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
<td style="text-align: left;">RectangularHollowPrismInfThinWallsModel</td>
<td style="text-align: left;">hollow_rectangular_prism_thin_walls</td>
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
<td style="text-align: left;">SCCrystalModel</td>
<td style="text-align: left;">sc_paracrystal</td>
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
<td style="text-align: left;">SphereModel</td>
<td style="text-align: left;">sphere</td>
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
<td style="text-align: left;">StackedDisksModel</td>
<td style="text-align: left;">stacked_disk</td>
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
<td style="text-align: left;">StarPolymer</td>
<td style="text-align: left;">star_polymer</td>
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
<td style="text-align: left;">StickyHSStructure</td>
<td style="text-align: left;">stickyhardsphere</td>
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
<td style="text-align: left;">SurfaceFractalModel</td>
<td style="text-align: left;">surface_fractal</td>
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
<td style="text-align: left;">TeubnerStrey</td>
<td style="text-align: left;">teubner_strey</td>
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
<td style="text-align: left;">TriaxialEllipsoidModel</td>
<td style="text-align: left;">triaxial_ellipsoid</td>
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
<td style="text-align: left;">TwoLorentzian</td>
<td style="text-align: left;">two_lorentzian</td>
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
<td style="text-align: left;">TwoPowerLaw</td>
<td style="text-align: left;">two_power_law</td>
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
<td style="text-align: left;">VesicleModel</td>
<td style="text-align: left;">vesicle</td>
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
<td style="text-align: left;">BinaryHSModel</td>
<td style="text-align: left;">binary_hard_sphere</td>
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
<td style="text-align: left;">Core2ndMomentModel</td>
<td style="text-align: left;">adsorbed_layer</td>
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
<td style="text-align: left;">CoreMultiShellModel</td>
<td style="text-align: left;">core_multi_shell</td>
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
<td style="text-align: left;">Debye</td>
<td style="text-align: left;">mono_gauss_coil</td>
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
<td style="text-align: left;">FractalModel</td>
<td style="text-align: left;">fractal</td>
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
<td style="text-align: left;">MultiplicationModel</td>
<td style="text-align: left;"></td>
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
<td style="text-align: left;">OnionExpShellModel</td>
<td style="text-align: left;"></td>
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
<td style="text-align: left;">Poly_GaussCoil</td>
<td style="text-align: left;">poly_gauss_coil</td>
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
<td style="text-align: left;">PringleModel</td>
<td style="text-align: left;">pringle</td>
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
<td style="text-align: left;">RaspBerryModel</td>
<td style="text-align: left;">raspberry</td>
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
<td style="text-align: left;">ReflectivityModel</td>
<td style="text-align: left;"></td>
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
<td style="text-align: left;">ReflectivityIIModel</td>
<td style="text-align: left;"></td>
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
<td style="text-align: left;">RPA10Model</td>
<td style="text-align: left;">rpa [unfinished]</td>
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
<td style="text-align: left;">SphericalSLDModel</td>
<td style="text-align: left;"></td>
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
<td style="text-align: left;">SquareWellStructure</td>
<td style="text-align: left;">squarewell</td>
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
<td style="text-align: left;">UnifiedPowerRg</td>
<td style="text-align: left;"></td>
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
<td style="text-align: left;">sum_p1_p2</td>
<td style="text-align: left;"></td>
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
<td style="text-align: left;">sum_Ap1_1_Ap2</td>
<td style="text-align: left;"></td>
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
<td style="text-align: left;">polynomial5</td>
<td style="text-align: left;"></td>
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
<td style="text-align: left;">sph_bessel_jn</td>
<td style="text-align: left;"></td>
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
<td style="text-align: left;">testmodel</td>
<td style="text-align: left;"></td>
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
<td style="text-align: left;">testmodel_2</td>
<td style="text-align: left;"></td>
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
