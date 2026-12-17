# CC200-iKS downloads

The main repository includes the [energy table](CC200_dataset.csv), [structures](CC200_structures.zip), [inverse KS potentials](iKS_potentials/), [density matrices](CC_derived_KS_AO_density_matrices/) and [basis metadata](metadata/). Download the archives for the system IDs you need. Each ZIP is independent. Extract them in a common directory and read the arrays with NumPy. See [data format and verification](DATA_FORMAT.md).

The **inverse** archives provide the full orbital eigensystems, including occupied and virtual orbitals, together with the operators and quadrature. The **density** archives provide the underlying CC density, its spatial derivatives and the density grid. The **amplitudes** archives contain the HF orbitals and CCSD right amplitudes. The density and inverse archives each cover all 200 systems. The amplitudes cover the 196 systems with more than one electron.

For example, for CS⁺ (181) use the inverse archive for IDs 151–200, the density archive for 176–200 and, if required, the amplitudes archive for 177–200. For the XC potential alone, use [181.npz](iKS_potentials/181.npz).

## Verification

[SHA256SUMS](SHA256SUMS) lists all release archives with paths relative to the download directory. To verify a full download on macOS, run `shasum -a 256 -c SHA256SUMS`. On Linux, run `sha256sum -c SHA256SUMS`. For an individual archive compare its SHA-256 to the matching line. [Repository data checksums](REPOSITORY_SHA256SUMS) cover the tabular, geometry, metadata, potential and density files stored directly on the main branch.

## Inverse KS orbitals and operators

| Archive | Systems | Size (MiB) |
|---|---:|---:|
| [CC200_inverse_001-050.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_inverse_001-050.zip) | 50 | 130.5 |
| [CC200_inverse_051-100.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_inverse_051-100.zip) | 50 | 295.4 |
| [CC200_inverse_101-150.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_inverse_101-150.zip) | 50 | 192.0 |
| [CC200_inverse_151-200.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_inverse_151-200.zip) | 50 | 120.6 |

## Correlated densities and grid fields

| Archive | Systems | Size (MiB) |
|---|---:|---:|
| [CC200_density_001-025.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_density_001-025.zip) | 25 | 189.3 |
| [CC200_density_026-050.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_density_026-050.zip) | 25 | 240.5 |
| [CC200_density_051-075.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_density_051-075.zip) | 25 | 453.1 |
| [CC200_density_076-100.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_density_076-100.zip) | 25 | 415.9 |
| [CC200_density_101-125.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_density_101-125.zip) | 25 | 366.5 |
| [CC200_density_126-150.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_density_126-150.zip) | 25 | 240.9 |
| [CC200_density_151-175.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_density_151-175.zip) | 25 | 205.8 |
| [CC200_density_176-200.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_density_176-200.zip) | 25 | 235.9 |

## HF orbitals and CCSD amplitudes

| Archive | Systems | Size (MiB) |
|---|---:|---:|
| [CC200_amplitudes_001-031.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_amplitudes_001-031.zip) | 30 | 516.0 |
| [CC200_amplitudes_032-051.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_amplitudes_032-051.zip) | 20 | 496.2 |
| [CC200_amplitudes_052-062.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_amplitudes_052-062.zip) | 11 | 565.1 |
| [CC200_amplitudes_063-064.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_amplitudes_063-064.zip) | 2 | 627.8 |
| [CC200_amplitudes_065-070.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_amplitudes_065-070.zip) | 6 | 556.6 |
| [CC200_amplitudes_071-085.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_amplitudes_071-085.zip) | 15 | 613.0 |
| [CC200_amplitudes_086-101.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_amplitudes_086-101.zip) | 16 | 583.4 |
| [CC200_amplitudes_102-123.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_amplitudes_102-123.zip) | 22 | 579.3 |
| [CC200_amplitudes_124-149.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_amplitudes_124-149.zip) | 24 | 526.2 |
| [CC200_amplitudes_150-176.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_amplitudes_150-176.zip) | 27 | 540.8 |
| [CC200_amplitudes_177-200.zip](https://github.com/STOKES-DOT/CC200-iKS/releases/download/v1.0.0/CC200_amplitudes_177-200.zip) | 23 | 468.4 |
