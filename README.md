# Concrete screw pull-out, 85 mm embedment: meshes for rerunning in EdelweissFE

Axisymmetric (r-z) meshes of a concrete screw pulled out of a concrete cylinder, exported from Cubit for Abaqus in
2023/24. This repository keeps one copy of each distinct mesh and one Abaqus deck as reference for boundary conditions,
contact and loading. Results are not included.

**There is no EdelweissFE deck here yet.** Building it, with the gradient-enhanced microplane model GM7 for the
concrete, is the purpose of this repository; see "Towards EdelweissFE + GM7". The Cubit files are not in the original
archive.

![Meshes](doc/geometry.png)

## Model

- Units: N, mm, MPa, tonne, s. Axis of symmetry: r = 0; z = 0 is the concrete surface.
- Concrete: radius 255, height 255.
- Screw: tip at z = -85, top at z = +10, core radius 4.95, thread tips at radius 6.2. The thread is modelled as separate
  rings, not as a helix.
- Support ring on the concrete surface, 16 high: `narrow` r = 14 to 78, `wide` r = 170 to 234.
- `t` is the radial gap between the screw core and the borehole wall.

## Meshes

Each folder in `meshes/` holds `concrete.inp` and `steel.inp` (screw and ring). All elements are quadratic, 8-node.

| Folder | Gap t | Concrete elements | Element size near the screw | Finest zone reaches to r (at z = 0) |
|---|---|---|---|---|
| `narrow/coarse_t0.1`, `_t0.2`, `_t0.3`, `_t0.4` | 0.1 to 0.4 | 3907 | 2.2 | 90 |
| `narrow/fine_t0.4` | 0.4 | 20781 | 0.54 | 65 |
| `narrow/superfine_t0.00`, `_t0.02`, `_t0.1`, `_t0.2`, `_t0.3`, `_t0.4` | 0 to 0.4 | 33820 | 0.27 | 30 |
| `wide/coarse_t0.2` | 0.2 | 3754 | 2.5 | 180 |
| `wide/fine_t0.2` | 0.2 | 23308 | 0.62 | 175 |
| `wide/superfine_t0.2` | 0.2 | 33820 | 0.27 | 30 |

`wide/superfine_t0.2` needs care:

- Its concrete mesh is identical to `narrow/superfine_t0.2`, so the finest zone ends at r = 30, far
  inside the wide ring. `wide/fine_t0.2` is refined up to the ring.
- Its `concrete.inp` and `steel.inp` share node and element numbers. Renumber one of them before merging the two.
  In all other folders the numbers are unique.

### Sets and surfaces

| File | Names |
|---|---|
| `concrete.inp` | elements `concrete`, `dummy`; node sets `symmAx`, `concreteTop`; surfaces `toAnchor`, `toRing` |
| `steel.inp` | elements `anchor`, `ring`; node sets `symmAx`, `anchorTop`, `anchorTopCenter`, `ringTop`, `ringBottom`; surfaces `anchor`, `ringBottom` |

## Abaqus reference

`abaqus_reference/screwAnchor_85.inp` is the deck most of the original runs used. It expects the meshes in `mesh/85/` and
the concrete parameters in `incfiles/uelprops_GMCDP.inc`; the three `uelprops_GMCDP_*.inc` files are the default
parameters per mesh level. The original concrete was a user element (gradient-enhanced micropolar damage plasticity,
GMCDP), so the deck does not run in plain Abaqus.

- Loading: `anchorTop` is pulled up by 10 mm with u_r = 0. `ringTop` is fixed. u_r = 0 on the axis.
- Contact screw/concrete and ring/concrete: surface to surface, penalty 1e6, friction coefficient 0.35.
- Steel: linear elastic, E = 200000, nu = 0.3.
- Concrete: E = 30303, nu = 0.25, fcu = 28, ftu = 2.22. These are the values to calibrate GM7
  against; the other parameters belong to GMCDP.

None of the original runs reached the prescribed 10 mm; all stopped earlier.

## Towards EdelweissFE + GM7

Checked against the `master` branches of Marmot and EdelweissFE on 2026-12-22. Nothing below has been run.

1. **Missing element.** GM7 has six nonlocal fields. Marmot registers axisymmetric gradient-enhanced elements only with one
   nonlocal field (`GCAX4`, `GCAX8`, `GCAX8R`), and six-field elements only for plane stress and 3D (`G6GCPS8`,
   `G6GC3D8`, `G6GC3D20`, `G6GC3D20R`, ...). Either add and test an axisymmetric six-field element (e.g. `G6GCAX8R`) in
   Marmot, or revolve the mesh into a 3D wedge.
2. **Concrete elements.** `concrete.inp` lists every element twice on the same nodes: `dummy` (CAX8, only for Abaqus
   output) and `concrete` (Abaqus user element U023). Keep one of them and replace its type. The surfaces `toAnchor` and
   `toRing` refer to the element numbers of `dummy`.
3. **Steel elements.** `CAX8` and `CAX8R` exist in Marmot under the same names.
4. **Duplicate entries.** The element sets of the surfaces list elements several times; remove the duplicates.
5. **Contact without friction.** Axisymmetric contact exists in EdelweissFE: `*job, domain=axisymmetric` and the
   constraint `surfaceToDeformableSurfacePenalty` (example: `testfiles/marmot/AxisymmetricSurfaceContactPatch`). It is
   frictionless; Coulomb friction exists only in `nodeToDeformableSurfacePenalty`, which refuses axisymmetric models.
   The Abaqus runs used friction 0.35, so either neglect friction at first or add it.
6. **GM7 parameters** are described in Marmot under `doc/pages/features/gm7.rst`. The internal length has to fit the mesh:
   the parameter `c` is a length squared.

## Origin of the meshes

Folder names in the original archive `screw_anchor`:

| Here | Original run |
|---|---|
| `narrow/coarse_t0.1`, `_t0.2`, `_t0.3` | `template/mesh/85_confined/confined_tGap_*_coarse/modified` |
| `narrow/coarse_t0.4` | `narrow_screwAnchor_85_coarse*` |
| `narrow/fine_t0.4` | `narrow_screwAnchor_85_fine_*` |
| `narrow/superfine_t0.00` | `2023_11_30/narrow_screwAnchor_85_superFine_t0,0` |
| `narrow/superfine_t0.02` | `12_12_2023_superfine/narrow_screwAnchor_85_t_0,0` (gap is 0.02 mm, not 0) |
| `narrow/superfine_t0.1` | `2023_11_30/narrow_screwAnchor_85_superFine_t_0,1` |
| `narrow/superfine_t0.2` | `2023_11_30/narrow_screwAnchor_85_superFine_t0,2` |
| `narrow/superfine_t0.3` | `12_12_2023_superfine/narrow_screwAnchor_85_superFine_t0,3` |
| `narrow/superfine_t0.4` | `2023_11_14/narrow_screwAnchor_85_superFine_default` |
| `wide/coarse_t0.2` | `screwAnchor_85_coarse*` |
| `wide/fine_t0.2` | `screwAnchor_85` |
| `wide/superfine_t0.2` | `17_04_2024_superfine/wide_screwAnchor_85_superFine_t0,2` |

Meshes that differ only in the integration of the user element (U022 reduced, U023 full) are kept once, as U023.
