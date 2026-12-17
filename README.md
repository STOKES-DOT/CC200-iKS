# CC200-iKS

CC200-iKS contains exchange–correlation energies and inverse Kohn–Sham (iKS) reference states for **200 atoms, molecules, ions and molecular complexes**. It includes 100 closed-shell and 100 open-shell systems, with elements from H through Cl. The reference calculations use all-electron CCSD(T) and its spin-unrestricted counterpart.

Each system has two energy labels, a correlated one-particle density matrix and an inverse orbital representation. The labels share the same quadruple-zeta density and inverse orbitals. This pairing lets users vary the energy target while keeping the electronic inputs fixed.

## Repository contents

| File | Contents |
|---|---|
| [CC200_dataset.csv](CC200_dataset.csv) | Reference energies, spin populations, inversion method and density error for systems 001–200 |
| [molecule_mapping.txt](molecule_mapping.txt) | System IDs, species, charges, multiplicities and geometry source IDs |
| [CC200_structures.zip](CC200_structures.zip) | One XYZ file per system, in ångström |
| [iKS_potentials/](iKS_potentials/) | Inverse XC and full KS potential matrices in the QZ AO basis, one NPZ file per system |
| [CC_derived_KS_AO_density_matrices/](CC_derived_KS_AO_density_matrices/) | Spin-summed inverse KS density matrices in the numbered `Paoks` files |
| [metadata/](metadata/) | AO labels, basis definitions, nuclear repulsion, electronic energies and inversion diagnostics |
| [CC200_diagnostics.csv](CC200_diagnostics.csv) | Spin diagnostics, triples corrections, grid levels and numerical residuals |
| [DATA_FORMAT.md](DATA_FORMAT.md) | Array definitions, conventions and a NumPy example |
| [public_sources.csv](public_sources.csv) | Geometry provenance, vertical ionizations, composition groups and benchmark overlaps |
| [ATTRIBUTION.md](ATTRIBUTION.md) | Original sources, citations, changes and licensing information |

### Downloading the electronic data

The [v1.0.0 release](https://github.com/STOKES-DOT/CC200-iKS/releases/tag/v1.0.0) contains the spin-resolved CC densities and grid derivatives, complete occupied and virtual inverse orbitals, and available HF orbitals and CCSD amplitudes. Each archive covers the inclusive ID range in its filename. See [the download index](DOWNLOADS.md) for individual files, sizes and SHA-256 checksums.

## Dataset columns

All energies, including the occupation-smearing parameter, are in Hartree. TZ and QZ denote cc-pCVTZ and cc-pCVQZ, respectively. H and He use the corresponding cc-pVTZ and cc-pVQZ bases. The AO basis uses real spherical functions.

| Column | Definition |
|---|---|
| `System` | Three-digit identifier, preserved as a string |
| `Species`, `Charge`, `Multiplicity` | Species label, net charge in units of the elementary charge and target spin multiplicity |
| `N_alpha`, `N_beta`, `NAO_QZ` | Electron populations and number of spatial QZ basis functions |
| `E_HF_TZ`, `E_HF_QZ` | Hartree–Fock total energies including nuclear repulsion |
| `TZ_correlation`, `QZ_correlation` | CCSD(T) correlation energy relative to the corresponding HF total energy |
| `E_CCSD_T_TZ`, `E_CCSD_T_QZ` | Direct CCSD(T) total energies at each basis level |
| `delta_QZ_to_comp` | Two-point extrapolation correction added to the QZ energy |
| `E_comp` | Composite total energy |
| `Exc_QZ`, `Exc_comp` | Exchange–correlation labels derived from the direct QZ and composite total energies |
| `Inversion` | Regularized Wu–Yang, spin-density matching or finite-temperature iUKS |
| `kBT` | Occupation-smearing energy. Zero denotes integer filling |
| `Relative_density_L2` | Relative grid density residual for the archived inversion |

## Energy definitions

For correlation energy $C_X = E_{\mathrm{CCSD(T)}}^X - E_{\mathrm{HF}}^X$, the two-point estimate retains the QZ Hartree–Fock energy and extrapolates the correlation contribution with an inverse-cubic law.

$$
E_{\mathrm{comp}} = E_{\mathrm{HF}}^Q + \frac{64 C_Q - 27 C_T}{37}.
$$

For either reference energy $E_X$, the label is

$$
E_{\mathrm{xc}}^X = E_X - E_{\mathrm{nn}} -
\operatorname{Tr}\left[D_s\left(T+V_{\mathrm{ext}}+\tfrac12 J[D_s]\right)\right].
$$

Here $D_s$ is the spin-summed density matrix reconstructed from the QZ inverse orbitals and occupations. Both labels use that matrix. Consequently, `Exc_comp - Exc_QZ` equals `E_comp - E_CCSD_T_QZ` to rounding precision. The composite label is a finite-basis estimate. No density extrapolation or vibrational correction enters it.

## Structures and system IDs

The structure archive contains `001.xyz` through `200.xyz`. Preserve the atom order when constructing AO integrals. Repeated formulas can refer to different geometries, charges or spin states. Use the system ID for joins and [composition groups](public_sources.csv) to keep related samples together in a data split.

## Inverse KS potentials

The files preserve the AO matrix elements of the local potentials. For example, [062](iKS_potentials/062.npz) is PN and [181](iKS_potentials/181.npz) is CS⁺. The open-shell arrays have separate α and β blocks.

```python
import numpy as np

with np.load("iKS_potentials/181.npz", allow_pickle=False) as data:
    vxc_alpha, vxc_beta = data["v_xc"]
    fock = data["kinetic"] + data["v_s"]
    overlap = data["overlap"]
```

The potential gauge is the one used in the inversion. The [format guide](DATA_FORMAT.md) describes the Hartree convention, finite-basis limitations, and how to verify the KS eigenproblem.

## Reference methods

Closed shells use RHF and restricted CCSD(T). Open shells use UHF and UCCSD(T). The correlated QZ density is an unrelaxed, Λ-based one-particle density matrix. Single-electron systems use the HF limit. Two-electron systems have a zero triples contribution.

KSPies regularized Wu–Yang inversion with a PBE guide was used for the 100 closed shells. GradSCF used spin-density matching for 86 open shells and fixed-spin Fermi occupations at 100 K for 14. The finite-temperature cases use the same electronic energy definition as the integer cases.

### Scope and diagnostics

The acceptance threshold for relative density L2 error is 0.001 for closed shells and 0.012 for open shells. Closed-shell recovery used extra tight auxiliary functions on third-period atoms. The orbital basis was unchanged. Each [metadata file](metadata/) records the accepted method and its diagnostics.

The HF reference may be spin contaminated. For example, the QZ UHF reference for CS⁺ (181) has ⟨S²⟩ = 1.476 for a target doublet (0.75). The table reports the UHF-based result consistently for open shells. The density fit and KS eigenproblem checks do not certify the accuracy of the underlying many-electron state. Inspect the spin and density diagnostics when selecting systems.

## Citation and provenance

Please cite this repository and the version used. The organization follows [XC100](https://github.com/ZimmermanGroup/XC100) by Vaibhav Khanna and Paul M. Zimmerman, [Phys. Chem. Chem. Phys. (2026)](https://doi.org/10.1039/d6cp03822k). The selected geometries also draw on [GMTKN55](https://doi.org/10.1039/C7CP04913G), NIST and other sources. See [structure sources and attribution](ATTRIBUTION.md) for the per-system credits and terms.

The CC200-iKS calculations used [PySCF](https://pyscf.org/), [KSPies](https://github.com/ssnam92/KSPies) and [GradSCF](https://github.com/STOKES-DOT/GradSCF). The two-point extrapolation follows the inverse-power form discussed by [Helgaker et al., J. Chem. Phys. 106, 9639 (1997)](https://doi.org/10.1063/1.473863).
