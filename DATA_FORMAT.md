# CC200-iKS data format

Use the three-digit system ID across tables, coordinates and arrays. The scalar table and AO operators are distributed with the repository. Larger arrays are in [versioned ZIP files](https://github.com/STOKES-DOT/CC200-iKS/releases/tag/v1.0.0). Unzip the desired ID ranges at the repository root. The files use NumPy NPZ with numeric arrays and can be read with `allow_pickle=False`.

## Conventions

- Geometry in the XYZ files is in ångström. Coordinates inside the arrays are in bohr. Weights are in bohr³, densities in electrons per bohr³, gradients in electrons per bohr⁴ and Laplacians in electrons per bohr⁵.
- Matrix elements, orbital energies and total energies use Hartree. The overlap is dimensionless. All orbital and density matrices are real, double precision and in the QZ basis.
- Each system has $n$ spatial AOs in PySCF/libcint real spherical order. See `metadata/NNN.json` for the atom list, the exact contracted QZ basis and the ordered AO labels. Preserve atom order. The overlap $S$ is generally nonorthogonal.
- Restricted arrays have no spin axis. Occupations are 2 or 0 and the density includes both spins. Unrestricted arrays have a leading axis of length 2 in α, β order. Occupations lie in [0,1] for each spin. In a restricted calculation split a total density equally to obtain the two spin blocks.
- Inverse orbital columns are ordered by increasing energy within each spin. Signs and rotations within degenerate subspaces are arbitrary. Occupied and virtual orbitals are included.

## iKS potentials

`iKS_potentials/NNN.npz` contains the following arrays. The symbol $M$ denotes $(n,n)$ for closed shells or $(2,n,n)$ for open shells.

| Key | Shape | Definition |
|---|---|---|
| `v_xc` | $M$ | XC potential using the Hartree term of the spin-summed inverse density |
| `v_s` | $M$ | Full KS potential including the nuclear attraction, Hartree and XC terms |
| `v_xc_cc` | $M$ | Same KS potential with nuclear attraction and the Hartree term of the correlated target subtracted |
| `kinetic` | $(n,n)$ | AO kinetic energy matrix $T$ |
| `overlap` | $(n,n)$ | AO overlap matrix $S$ |

Let $D_s$ be the spin-summed inverse density, $D_c$ the spin-summed CC density and $V_{\rm ext}$ the nuclear attraction. The two XC decompositions are

$$
V_{\rm xc}^{(s)}=V_s - V_{\rm ext} - J[D_s], \qquad
V_{\rm xc}^{(c)}=V_s - V_{\rm ext} - J[D_c].
$$

Use `v_xc` with $J[D_s]$ and `v_xc_cc` with $J[D_c]$. The full KS matrix in both cases is $F_s=T+V_s$. Reusing the Hartree term twice changes the eigenproblem.

The saved matrices represent the inverted local potential projected into the finite AO basis. The archives preserve the original inversion gauge. No asymptotic offset has been imposed in postprocessing. At fixed spin populations a constant shift in a spin channel adds $c_\sigma S$ to its AO potential and $c_\sigma$ to its eigenvalues. Align gauges before comparing potentials. Finite-basis matrix elements alone do not determine a unique pointwise function. The real-space grids below contain coordinates and density data. Pointwise potential values and the auxiliary potential coefficients are unavailable.

## Density matrices and orbital files

`CC_derived_KS_AO_density_matrices/NNN/Paoks` stores the spin-summed **inverse KS** density in plain text. The first line is `Pao_ks:`. The first column is the zero-based row index. The remaining $n$ entries in each row are the AO matrix elements.

The release archives extract into the following directories.

### CC200_inverse/NNN.npz

| Key | Meaning |
|---|---|
| `mo_coeff`, `mo_energy`, `mo_occ` | Complete inverse KS orbitals, energies and occupations. Coefficients have shape $M$. Vectors have length $n$ per channel. |
| `inverse_dm`, `correlated_dm` | Inverse orbital density and independent CC target, both of shape $M$ |
| `ao_xc_potential` | Same array as `v_xc` |
| `overlap`, `ao_kinetic`, `ao_nuclear`, `ao_hartree_inverse` | $S,T,V_{\rm ext},J[D_s]$, each $(n,n)$ |
| `target_dm`, `ao_hartree`, `fixed_target_ao_xc_potential` | Archived evaluation convention. Restricted uses the inverse density and unrestricted uses the correlated spin density. The Hartree and XC operators follow this choice. |
| `grid_coords_bohr`, `grid_weights` | Inversion quadrature, $(g,3)$ and $(g,)$ |
| `reference_xc_energy_hartree` | Composite XC label |

When evaluating orbital-dependent semilocal descriptors, construct the density, its derivatives and the positive kinetic energy density from the same inverse orbitals and occupations. Use the correlated density separately when evaluating a density residual.

### CC200_density/NNN.npz

This is the correlated QZ density archive. The unrelaxed CCSD(T) one-body density includes the Λ contribution. The grid can differ from the inversion grid. Use the coordinates and weights in the same file as the fields.

| Key | Meaning |
|---|---|
| `density`, `density_alpha`, `density_beta` | Total and spin AO densities, $(n,n)$ |
| `overlap`, `kinetic`, `nuclear`, `hartree` | $S,T,V_{\rm ext},J[D_c]$ |
| `atom_coords_bohr`, `atom_charges` | Nuclear positions and atomic numbers |
| `grid_coords_bohr`, `grid_weights` | Correlated density grid, $(g,3)$ and $(g,)$ |
| `rho`, `grad_rho`, `laplacian_rho` | Total density, gradient and Laplacian. The gradient has shape $(g,3)$ |
| `rho_spin`, `grad_rho_spin`, `laplacian_rho_spin` | Same fields with a leading α, β spin axis |
| `spherical_to_cartesian`, `density_cartesian` | Transformation $A$ of shape $(n_{\rm cart},n)$ and $A D_c A^\mathsf{T}$ |
| `source_density`, `source_to_canonical` | Original spherical density and identity transformation retained for compatibility |

### CC200_amplitudes/NNN.npz

These files contain HF orbitals and converged CCSD right-hand amplitudes in the QZ HF orbital basis. They are separate from the inverse KS orbitals. Each system with at least two electrons has one file. The four single-electron systems 013, 140, 141 and 199 require no CC amplitudes.

- `mo_coeff`, `mo_occ`, `mo_energy` hold HF data. `e_hf`, `e_ccsd`, `triples` are the HF total, CCSD total and additive perturbative triples increment, respectively.
- For restricted references, `t1_0` and `t2_0` are spatial-orbital amplitudes with index order $ia$ and $ijab$.
- For unrestricted references, the spin order of `t1_0`, `t1_1` is α, β. The order of `t2_0`, `t2_1`, `t2_2` is αα, αβ, ββ. The occupied indices precede the virtual indices.
- No explicit six-index triples tensor or Λ-amplitude archive is distributed.

## Inversion and quality checks

The correlated density grid uses PySCF level 5. Open-shell inversions use the independently generated GradSCF level-4 quadrature. Use the stored weights with the matching coordinates. The diagnostic density residual is the square root of the weighted squared error divided by the weighted squared norm of the target, using the total density for closed shells and spin channels for open shells.

The closed-shell fits maximize a regularized Wu–Yang objective with a PBE guide. The atom-centered auxiliary basis contains s through h shells with Gaussian exponents 0.03, 0.08, 0.2, 0.5, 1.2, 3, 8, 21 and 55 in inverse square bohr. Selected bond midpoints carry s through f functions. For 14 systems the accepted fit uses added tight auxiliary s and p functions on third-period atoms, detailed in `extra_shells`. These functions expand the potential only. The electron basis stays fixed.

For spin density matching, the two spin populations are held fixed. In 14 cases a finite-temperature iUKS inversion at 100 K resolved occupations. The two counts of 14 describe different subsets.

In [CC200_diagnostics.csv](CC200_diagnostics.csv), the columns have the following meanings.

| Columns | Meaning |
|---|---|
| `S2_HF_TZ`, `S2_HF_QZ`, `S2_target` | Spin expectation for the two HF determinants and the ideal target value S(S + 1) |
| `CCSD_TZ`, `CCSD_QZ` | Total CCSD energies in Hartree |
| `Triples_TZ`, `Triples_QZ` | Additive (T) energies in Hartree |
| `DensityGrid` | Correlated density grid level |
| `Gap_Ha` | Frontier gap from the accepted inverse state in Hartree |
| `MaxEigenResidual_Ha` | Largest absolute element of the generalized eigenproblem residual |
| `TraceError`, `GridCountError` | Maximum absolute spin population error from the overlap trace or quadrature, in electrons |
| `InversionSelfGap_Ha` | Recomputed variational gap of the inverse operator against its own orbital state, in Hartree |

The self-gap tests orbital consistency. Compare densities to the independent CC target using `Relative_density_L2`. In `metadata/NNN.json`, `inverse_wu_yang_hartree` retains the original archive convention. It is the occupied spectral sum less the potential trace against `target_dm`, with the electronic entropy term subtracted for thermal occupations.

## Verification example

After extracting the inverse archive for a system, this example checks the inverse density and KS equation for either spin layout.

```python
from pathlib import Path
import numpy as np

tag = "181"
p = np.load(Path("iKS_potentials") / f"{tag}.npz", allow_pickle=False)
a = np.load(Path("CC200_inverse") / f"{tag}.npz", allow_pickle=False)
C, f, eps = a["mo_coeff"], a["mo_occ"], a["mo_energy"]
S, F = p["overlap"], p["kinetic"] + p["v_s"]
D = (C * f[..., None, :]) @ C.swapaxes(-1, -2)
np.testing.assert_allclose(D, a["inverse_dm"], rtol=0, atol=1e-9)
np.testing.assert_allclose(F @ C, (S @ C) * eps[..., None, :], rtol=0, atol=1e-7)
print("Electron count", np.einsum("...ij,ji->...", D, S).sum())

path = Path("CC_derived_KS_AO_density_matrices") / tag / "Paoks"
P = np.loadtxt(path, skiprows=1)[:, 1:]
np.testing.assert_allclose(P, D if D.ndim == 2 else D.sum(axis=0), rtol=0, atol=1e-9)
```
