Add a model here when you are working on it. Mark it as converted when
it is tested and pushed.

The err columns are the result of running multi\_compare.sh, which
generates random parameters for comparison against sasview. double
should be at most 5e-14 relative error, single should be 5e-5.

./multi\_compare.sh MODEL 200 1d200 mono double ./multi\_compare.sh
MODEL 200 1d200 mono single ./multi\_compare.sh MODEL 200 2d32 mono
double ./multi\_compare.sh MODEL 200 2d32 mono single

Some models still have issues when run using single precision
(lamellarPC for example).

We are not dealing with magnetism at this point as it requires some work
on the wrapper functionality. Thus the \*Magnetic\* column below is for
reference as to which models need attention. The \*SESANS\* column
should be used to indicate if the model is a priority (1 highest, 4
lowest). The Multiply column indicates whether the model can be
multiplied by a structure factor. This is currently hardcoded into
src/sas/perspectives/fitting/models.py

SasView namesasmodels name P(Q) S(Q) Multiply Multiplicity Magnetic
SESANS Assigned Converted UTest double err single err double 2D single
2D Core2ndMomentModel adsorbed\_layer Y\....3SMKY - good good - -
BarBellModel barbell Y\....3AJJY - good good FAIL FAIL BCCrystalModel
bcc Y\....3AJJY - good FAIL 9e-14 2e-2 BEPolyelectrolyte
be\_polyelectrolyte Y\....3PR Y Y good good - - BinaryHSModel
binary\_hard\_sphere YNNNN1PDBY Y OK FAIL - - BroadPeakModel broad\_peak
Y\....4PDBY - good good - - CappedCylinderModel capped\_cylinder
Y\....3HP Y - good good 2e-11 3e-3 CoreMultiShellModel
core\_multi\_shell Y.YYY3 . - - - - - CoreShellBicelleModel
core\_shell\_bicelle Y.Y..2PR Y Y good good 1e-12 1e-4
CoreShellCylinderModel core\_shell\_cylinderY.Y..3HP Y - good good 9e-14
4e-4 CoreShellEllipsoidModelcore\_shell\_ellipsoidY.Y..3PR Y Y good 1e-4
good 1e-3 CoreShellEllipsoidXTModelcore\_shell\_ellipsoid\_xtY.Y..3PRYY
good 1e-4 good 1e-3 CoreShellModel core\_shell\_sphere Y.Y.Y2MD Y Y good
good - - CorrLength correlation\_length Y\....3JRKY Y good good - -
CSParallelepipedModel core\_shell\_parallelepipedY.Y..3MAGY Y good good
5e-13 8e-4 CylinderModel cylinder Y.Y.Y1HP Y - good good 2e-13 1e-4
DABModel dab Y\....1DM Y - good good - - EllipsoidModel ellipsoid
Y.Y..1HP Y - good\* good 3e-14 1e-4 EllipticalCylinderModel
elliptical\_cylinderY.Y..3MD Y Y good good - - FCCrystalModel fcc
Y\....3AJJY - good FAIL 6e-12 7e-2 FlexibleCylinderModel
flexible\_cylinder Y\....2PR Y Y good FAIL - - FlexCylEllipXModel
flexible\_cylinder\_exY\....3PR Y Y good FAIL - - FractalModel fractal
Y\....1PDBY Y good\* good\* - - FractalCoreShell fractal\_core\_shell
Y\....3PR Y Y good good - - FuzzySphereModel fuzzy\_sphere Y.Y..2TRNY Y
good\* good - - PeakGaussModel gaussian\_peak Y\....4AJJY - good 1e-3 -
- GaussLorentzGel gauss\_lorentz\_gel Y\....2PR Y Y good good - -
GelFitModel gel\_fit Y\....1PR Y Y good good - - Guinier guinier
Y\....1JRKY Y good good - - GuinierPorod guinier\_porod Y\....2MD Y Y
good good - - HardsphereStructure hardsphere .Y\...1RKHY Y good FAIL - -
HayterMSAStructure hayter\_msa .Y\...1RKHY Y OK FAIL - -
HollowCylinderModel hollow\_cylinder Y.Y..2JRKY Y good good 4e-13 2e-3
RectangularHollowPrismModelhollow\_rectangular\_prismY.Y..3MAGY Y good
good - -
RectangularHollowPrismInfThinWallsModelhollow\_rectangular\_prism\_infinitely\_thin\_walls
Y\....3MAGY Y good good - - LamellarModel lamellar Y\....2PAKY Y good
good - - LamellarPSModel lamellarCaille Y\....3RKHY Y good 5e-2 - -
LamellarPSHGModel lamellarCailleHG Y\....3RKHY Y 3e-12 5e-3 - -
LamellarFFHGModel lamellarFFHG Y\....3RKHY Y good good - -
LamellarPCrystallModel lamellarPC Y\....3RKHY Y good FAIL - - LineModel
line Y\....4WP Y Y good good - - LinearPearlsModel linear\_pearls
Y\....3PR Y N good fail - - Lorentz lorentz Y\....1JRKY Y good good - -
MassFractalModel mass\_fractal Y\....1PR Y Y good 5e-5 - -
MassSurfaceFractal mass\_surface\_fractalY\....1PR Y Y good good - -
MicelleSphCore micelle\_sphere\_coreY.Y.. PR Y - 1e-09 FAIL - -
sum\_p1\_p2 mixture Y\....3PAKY - - - - - Debye mono\_gauss\_coil
Y\....1SMKY Y good good - - MultiShellModel multilayer\_vesicle Y.YY.3PR
Y Y 2e-09 1e-3 - - OnionExpShellModel onion Y.YY.3PAKY - - - - -
ParallelepipedModel parallelepiped Y.Y.Y2MAGY Y good good 5e-13 2e-4
PeakLorentzModel peak\_lorentz Y\....4AJJY Y good good - -
PearlNecklaceModel pearl\_necklace Y\....3JRKY Y 6e-14 FAIL - -
Poly\_GaussCoil poly\_gauss\_coil Y\....2SMKY Y FAIL FAIL - -
PolyExclVolume polymer\_excl\_volumeY\....3PR Y Y good good - -
PorodModel porod Y\....3MD Y Y good good - - PringleModel pringle
Y\....3WP Y Y FAIL good - - !AbsolutePower\_Law power\_law Y\....3SMKY Y
good good - - MultiplicationModel product \..... PAKY - - - - -
RaspBerryModel raspberry Y\....2PDBY Y good good - -
RectangularPrismModel rectangular\_prism Y.Y..2MAGY Y good good - -
RPA10Model rpa Y..Y.3PAK. - - - - - SCCrystalModel sc\_crystal Y\....3PR
Y Y good FAIL good 1e-3 SphereModel sphere Y.Y.Y1HP Y - good\* good - -
SphericalSLDModel spherical\_sld Y.YY.3WP . - - - - -
SquareWellStructure squarewell .Y\...1RKHY Y good OK - -
StackedDisksModel stacked\_disk Y.Y..2PR Y Y good 1e-5 good 1e-5
StarPolymer star\_polymer Y\....2PR Y Y good fail - - StickyHSStructure
stickyhardsphere .Y\...1PAKY Y good FAIL - - SurfaceFractalModel
surface\_fractal Y\....1PR Y Y good 5e-5 - - TeubnerStrey teubner\_strey
Y\....1PAKY - good\* good - - TriaxialEllipsoidModel triaxial\_ellipsoid
Y.Y..3HP Y - good\* good good good TwoLorentzian two\_lorentzian
Y\....4PR Y Y good good - - TwoPowerLaw two\_power\_law Y\....4WP Y Y
good good - - UnifiedPowerRg unified\_power\_Rg Y..Y.4PAK. - good N/A -
- VesicleModel vesicle Y.Y..2PDBY Y good\* good - - ReflectivityModel
Y..Y.4 . - - - - - ReflectivityIIModel Y..Y.4 . - - - - -
sum\_Ap1\_1\_Ap2 Y\....3 . - - - - - polynomial5 Y\....3 . - - - - -
sph\_bessel\_jn Y\....3 . - - - - - testmodel Y\....3 . - - - - -
testmodel\_2 Y\....3 . - - - - -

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
