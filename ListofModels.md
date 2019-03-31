Add a model here when you are working on it. Mark it as converted when
it is tested and pushed.

The err columns are the result of running multi\_compare.sh, which
generates random parameters for comparison against sasview. double
should be at most 5e-14 relative error, single should be 5e-5.

``` {.wiki}
./multi_compare.sh MODEL 200 1d200 mono double
./multi_compare.sh MODEL 200 1d200 mono single
./multi_compare.sh MODEL 200 2d32 mono double
./multi_compare.sh MODEL 200 2d32 mono single
```

Some models still have issues when run using single precision
(lamellarPC for example).

We are not dealing with magnetism at this point as it requires some work
on the wrapper functionality. Thus the \*Magnetic\* column below is for
reference as to which models need attention. The \*SESANS\* column
should be used to indicate if the model is a priority (1 highest, 4
lowest). The Multiply column indicates whether the model can be
multiplied by a structure factor. This is currently hardcoded into
src/sas/perspectives/fitting/models.py

<table>
<thead>
<tr class="header">
<th style="text-align: left;">SasView name</th>
<th style="text-align: left;">sasmodels name</th>
<th>P(Q)</th>
<th>S(Q)</th>
<th>Multiply</th>
<th>Multiplicity</th>
<th>Magnetic</th>
<th>SESANS</th>
<th>Assigned</th>
<th>Converted</th>
<th>UTest</th>
<th style="text-align: right;">double err</th>
<th style="text-align: right;">single err</th>
<th>double 2D</th>
<th>single 2D</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">Core2ndMomentModel</td>
<td style="text-align: left;">adsorbed_layer</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>SMK</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">BarBellModel</td>
<td style="text-align: left;">barbell</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>AJJ</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>FAIL</td>
<td>FAIL</td>
</tr>
<tr class="odd">
<td style="text-align: left;">BCCrystalModel</td>
<td style="text-align: left;">bcc</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>AJJ</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">FAIL</td>
<td>9e-14</td>
<td>2e-2</td>
</tr>
<tr class="even">
<td style="text-align: left;">BEPolyelectrolyte</td>
<td style="text-align: left;">be_polyelectrolyte</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">BinaryHSModel</td>
<td style="text-align: left;">binary_hard_sphere</td>
<td>Y</td>
<td>N</td>
<td>N</td>
<td>N</td>
<td>N</td>
<td>1</td>
<td>PDB</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">OK</td>
<td style="text-align: right;">FAIL</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">BroadPeakModel</td>
<td style="text-align: left;">broad_peak</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>4</td>
<td>PDB</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">CappedCylinderModel</td>
<td style="text-align: left;">capped_cylinder</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>HP</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>2e-11</td>
<td>3e-3</td>
</tr>
<tr class="even">
<td style="text-align: left;">CoreMultiShellModel</td>
<td style="text-align: left;">core_multi_shell</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>Y</td>
<td>Y</td>
<td>3</td>
<td></td>
<td>.</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">CoreShellBicelleModel</td>
<td style="text-align: left;">core_shell_bicelle</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>1e-12</td>
<td>1e-4</td>
</tr>
<tr class="even">
<td style="text-align: left;">CoreShellCylinderModel</td>
<td style="text-align: left;">core_shell_cylinder</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>HP</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>9e-14</td>
<td>4e-4</td>
</tr>
<tr class="odd">
<td style="text-align: left;">CoreShellEllipsoidModel</td>
<td style="text-align: left;">core_shell_ellipsoid</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">1e-4</td>
<td>good</td>
<td>1e-3</td>
</tr>
<tr class="even">
<td style="text-align: left;">CoreShellEllipsoidXTModel</td>
<td style="text-align: left;">core_shell_ellipsoid_xt</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">1e-4</td>
<td>good</td>
<td>1e-3</td>
</tr>
<tr class="odd">
<td style="text-align: left;">CoreShellModel</td>
<td style="text-align: left;">core_shell_sphere</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>2</td>
<td>MD</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">CorrLength</td>
<td style="text-align: left;">correlation_length</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>JRK</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">CSParallelepipedModel</td>
<td style="text-align: left;">core_shell_parallelepiped</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>MAG</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>5e-13</td>
<td>8e-4</td>
</tr>
<tr class="even">
<td style="text-align: left;">CylinderModel</td>
<td style="text-align: left;">cylinder</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>1</td>
<td>HP</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>2e-13</td>
<td>1e-4</td>
</tr>
<tr class="odd">
<td style="text-align: left;">DABModel</td>
<td style="text-align: left;">dab</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>DM</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">EllipsoidModel</td>
<td style="text-align: left;">ellipsoid</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>HP</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good*</td>
<td style="text-align: right;">good</td>
<td>3e-14</td>
<td>1e-4</td>
</tr>
<tr class="odd">
<td style="text-align: left;">EllipticalCylinderModel</td>
<td style="text-align: left;">elliptical_cylinder</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>MD</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">FCCrystalModel</td>
<td style="text-align: left;">fcc</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>AJJ</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">FAIL</td>
<td>6e-12</td>
<td>7e-2</td>
</tr>
<tr class="odd">
<td style="text-align: left;">FlexibleCylinderModel</td>
<td style="text-align: left;">flexible_cylinder</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">FAIL</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">FlexCylEllipXModel</td>
<td style="text-align: left;">flexible_cylinder_ex</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">FAIL</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">FractalModel</td>
<td style="text-align: left;">fractal</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>PDB</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good*</td>
<td style="text-align: right;">good*</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">FractalCoreShell</td>
<td style="text-align: left;">fractal_core_shell</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">FuzzySphereModel</td>
<td style="text-align: left;">fuzzy_sphere</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>TRN</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good*</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">PeakGaussModel</td>
<td style="text-align: left;">gaussian_peak</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>4</td>
<td>AJJ</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">1e-3</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">GaussLorentzGel</td>
<td style="text-align: left;">gauss_lorentz_gel</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">GelFitModel</td>
<td style="text-align: left;">gel_fit</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Guinier</td>
<td style="text-align: left;">guinier</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>JRK</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">GuinierPorod</td>
<td style="text-align: left;">guinier_porod</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>MD</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">HardsphereStructure</td>
<td style="text-align: left;">hardsphere</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>RKH</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">FAIL</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">HayterMSAStructure</td>
<td style="text-align: left;">hayter_msa</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>RKH</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">OK</td>
<td style="text-align: right;">FAIL</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">HollowCylinderModel</td>
<td style="text-align: left;">hollow_cylinder</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>JRK</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>4e-13</td>
<td>2e-3</td>
</tr>
<tr class="even">
<td style="text-align: left;">RectangularHollowPrismModel</td>
<td style="text-align: left;">hollow_rectangular_prism</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>MAG</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">RectangularHollowPrismInfThinWallsModel</td>
<td style="text-align: left;">hollow_rectangular_prism_infinitely_thin_walls</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>MAG</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">LamellarModel</td>
<td style="text-align: left;">lamellar</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>PAK</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">LamellarPSModel</td>
<td style="text-align: left;">lamellarCaille</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>RKH</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">5e-2</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">LamellarPSHGModel</td>
<td style="text-align: left;">lamellarCailleHG</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>RKH</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">3e-12</td>
<td style="text-align: right;">5e-3</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">LamellarFFHGModel</td>
<td style="text-align: left;">lamellarFFHG</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>RKH</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">LamellarPCrystallModel</td>
<td style="text-align: left;">lamellarPC</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>RKH</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">FAIL</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">LineModel</td>
<td style="text-align: left;">line</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>4</td>
<td>WP</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">LinearPearlsModel</td>
<td style="text-align: left;">linear_pearls</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>PR</td>
<td>Y</td>
<td>N</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">fail</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Lorentz</td>
<td style="text-align: left;">lorentz</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>JRK</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">MassFractalModel</td>
<td style="text-align: left;">mass_fractal</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">5e-5</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">MassSurfaceFractal</td>
<td style="text-align: left;">mass_surface_fractal</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">MicelleSphCore</td>
<td style="text-align: left;">micelle_sphere_core</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td></td>
<td>PR</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">1e-09</td>
<td style="text-align: right;">FAIL</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">sum_p1_p2</td>
<td style="text-align: left;">mixture</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>PAK</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">Debye</td>
<td style="text-align: left;">mono_gauss_coil</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>SMK</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">MultiShellModel</td>
<td style="text-align: left;">multilayer_vesicle</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>3</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">2e-09</td>
<td style="text-align: right;">1e-3</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">OnionExpShellModel</td>
<td style="text-align: left;">onion</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>3</td>
<td>PAK</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">ParallelepipedModel</td>
<td style="text-align: left;">parallelepiped</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>2</td>
<td>MAG</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>5e-13</td>
<td>2e-4</td>
</tr>
<tr class="even">
<td style="text-align: left;">PeakLorentzModel</td>
<td style="text-align: left;">peak_lorentz</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>4</td>
<td>AJJ</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">PearlNecklaceModel</td>
<td style="text-align: left;">pearl_necklace</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>JRK</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">6e-14</td>
<td style="text-align: right;">FAIL</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">Poly_GaussCoil</td>
<td style="text-align: left;">poly_gauss_coil</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>SMK</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">FAIL</td>
<td style="text-align: right;">FAIL</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">PolyExclVolume</td>
<td style="text-align: left;">polymer_excl_volume</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">PorodModel</td>
<td style="text-align: left;">porod</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>MD</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">PringleModel</td>
<td style="text-align: left;">pringle</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>WP</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">FAIL</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">!AbsolutePower_Law</td>
<td style="text-align: left;">power_law</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>SMK</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">MultiplicationModel</td>
<td style="text-align: left;">product</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td></td>
<td>PAK</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">RaspBerryModel</td>
<td style="text-align: left;">raspberry</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>PDB</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">RectangularPrismModel</td>
<td style="text-align: left;">rectangular_prism</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>MAG</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">RPA10Model</td>
<td style="text-align: left;">rpa</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>3</td>
<td>PAK</td>
<td>.</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">SCCrystalModel</td>
<td style="text-align: left;">sc_crystal</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">FAIL</td>
<td>good</td>
<td>1e-3</td>
</tr>
<tr class="even">
<td style="text-align: left;">SphereModel</td>
<td style="text-align: left;">sphere</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>1</td>
<td>HP</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good*</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">SphericalSLDModel</td>
<td style="text-align: left;">spherical_sld</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>Y</td>
<td>.</td>
<td>3</td>
<td>WP</td>
<td>.</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">SquareWellStructure</td>
<td style="text-align: left;">squarewell</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>RKH</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">OK</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">StackedDisksModel</td>
<td style="text-align: left;">stacked_disk</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">1e-5</td>
<td>good</td>
<td>1e-5</td>
</tr>
<tr class="even">
<td style="text-align: left;">StarPolymer</td>
<td style="text-align: left;">star_polymer</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">fail</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">StickyHSStructure</td>
<td style="text-align: left;">stickyhardsphere</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>PAK</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">FAIL</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">SurfaceFractalModel</td>
<td style="text-align: left;">surface_fractal</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">5e-5</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">TeubnerStrey</td>
<td style="text-align: left;">teubner_strey</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>1</td>
<td>PAK</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good*</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">TriaxialEllipsoidModel</td>
<td style="text-align: left;">triaxial_ellipsoid</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td>HP</td>
<td>Y</td>
<td>-</td>
<td style="text-align: right;">good*</td>
<td style="text-align: right;">good</td>
<td>good</td>
<td>good</td>
</tr>
<tr class="odd">
<td style="text-align: left;">TwoLorentzian</td>
<td style="text-align: left;">two_lorentzian</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>4</td>
<td>PR</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">TwoPowerLaw</td>
<td style="text-align: left;">two_power_law</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>4</td>
<td>WP</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">UnifiedPowerRg</td>
<td style="text-align: left;">unified_power_Rg</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>4</td>
<td>PAK</td>
<td>.</td>
<td>-</td>
<td style="text-align: right;">good</td>
<td style="text-align: right;">N/A</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">VesicleModel</td>
<td style="text-align: left;">vesicle</td>
<td>Y</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>2</td>
<td>PDB</td>
<td>Y</td>
<td>Y</td>
<td style="text-align: right;">good*</td>
<td style="text-align: right;">good</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">ReflectivityModel</td>
<td style="text-align: left;"></td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>4</td>
<td></td>
<td>.</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">ReflectivityIIModel</td>
<td style="text-align: left;"></td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>Y</td>
<td>.</td>
<td>4</td>
<td></td>
<td>.</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">sum_Ap1_1_Ap2</td>
<td style="text-align: left;"></td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td></td>
<td>.</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">polynomial5</td>
<td style="text-align: left;"></td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td></td>
<td>.</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">sph_bessel_jn</td>
<td style="text-align: left;"></td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td></td>
<td>.</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="even">
<td style="text-align: left;">testmodel</td>
<td style="text-align: left;"></td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td></td>
<td>.</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
<tr class="odd">
<td style="text-align: left;">testmodel_2</td>
<td style="text-align: left;"></td>
<td>Y</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>.</td>
<td>3</td>
<td></td>
<td>.</td>
<td>-</td>
<td style="text-align: right;">-</td>
<td style="text-align: right;">-</td>
<td>-</td>
<td>-</td>
</tr>
</tbody>
</table>

^\*^ using taylor expansion near 0 for fq = 3 (sin(qr)/qr - cos(qr))/qr
^2^ ; using quad precision as a cross check, this is more accurate than
computing the direct expression for qr \< 0.1 in double precision, and
so the values will differ from those in sasview. It is much more
accurate in single precision. This affects many models, including sphere
and ellipsoid models. The cylinder models are using J1(qr)/qr, which has
its own numerical expansion and does not suffer from this problem.
Should probably settle on one or the other and move it into the library.
So even though the double precision values for sphere, ellipsoid and
triaxial ellipsoid differ by more than 5e-14, they are still marked
good. Similarly, the Teubner-Strey model checks out against the quad
precision version and so is marked good.

OK. some models such as binary hard sphere and raspberry are inherently
\"unstable\" in certain regions of parameter space. They require double
precision but the difference between old SasView and sasmodels is still
higher than nominally allowed. However hard to say which is more correct
at this point.

List of standard parameters has moved to the instructions page
