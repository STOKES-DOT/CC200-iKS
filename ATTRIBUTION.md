# Structure sources and attribution

CC200-iKS uses published nuclear geometries and atomic-state information. The CCSD(T) reference calculations, density matrices, Kohn–Sham inversions and derived energy labels were generated for CC200-iKS. All 200 systems were assigned new three-digit identifiers. The [source table](public_sources.csv) links each identifier to its upstream geometry, including the original electronic state when it differs from the state calculated here.

## XC100

**22 systems** use coordinates from [XC100](https://github.com/ZimmermanGroup/XC100/tree/8cfcad40210838d93e09a4868f118f9df45cc639). The atom order and Cartesian coordinates match the corresponding XYZ files in the source archive. CC200-iKS selects and renumbers these geometries and supplies new electronic data. Its file organization also follows the example of XC100.

Vaibhav Khanna and Paul M. Zimmerman, *XC100: A Wavefunction-Derived Exchange-Correlation Energy Dataset for Atomic and Molecular Species*, [Physical Chemistry Chemical Physics (2026)](https://doi.org/10.1039/d6cp03822k). See also [arXiv:2609.22490](https://arxiv.org/abs/2609.22490).

The XC100 material is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the [XC100 license and attribution notice](https://github.com/ZimmermanGroup/XC100/blob/8cfcad40210838d93e09a4868f118f9df45cc639/LICENSE.txt). XC100 is provided as is, without warranties. Attribution does not imply endorsement by the authors or their institutions.

## GMTKN55

**153 systems** use coordinates from [GMTKN55 v2](https://github.com/grimme-lab/GMTKN55/tree/ccabc16c8c4677fc60c19870ae96ac25405844a2), including three vertical cations. The coordinates were selected, converted from bohr to ångström and renumbered. The source table links to individual geometry records. CC200-iKS uses its own electronic calculations for these structures.

© 2017 Lars Goerigk, Andreas Hansen, Christoph Bauer, Stephan Ehrlich, Asim Najibi, Stefan Grimme and co-authors. The GMTKN55 dataset is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the [GMTKN55 license](https://github.com/grimme-lab/GMTKN55/blob/ccabc16c8c4677fc60c19870ae96ac25405844a2/LICENSE).

Lars Goerigk, Andreas Hansen, Christoph Bauer, Stephan Ehrlich, Asim Najibi and Stefan Grimme, *A look at the density functional theory zoo with the advanced GMTKN55 database for general main group thermochemistry, kinetics and noncovalent interactions*, [Physical Chemistry Chemical Physics **19**, 32184–32215 (2017)](https://doi.org/10.1039/C7CP04913G).

## Other sources

- **16 systems** use geometry data from the [NIST Computational Chemistry Comparison and Benchmark Database](https://cccbdb.nist.gov/), including [experimental diatomic distances](https://cccbdb.nist.gov/diatomicexpbondx.asp). The source table distinguishes the calculated HBO geometry and links to individual polyatomic records. Where only internal coordinates were available, we constructed Cartesian coordinates in ångström.
- **Four isolated atoms** use ground terms from the [NIST Handbook of Basic Atomic Spectroscopic Data](https://physics.nist.gov/PhysRefData/Handbook/atomic_number.htm). Each atom is at the origin.
- **024, BF⁺**, uses the calculated bond length of 1.216 Å from the [photoelectron study](https://doi.org/10.1039/C9CP06010C). **147, H₂S⁺**, uses the CCSD(T)/cc-pV(T+d)Z geometry from [MNRAS **480**, 3483 (2018)](https://academic.oup.com/mnras/article/480/3/3483/5067313).
- **103, LiNC**, uses the effective ground-vibrational-state structural parameters from [J. J. van Vaals (1983), Table IV](https://mbp.science.ru.nl/publ/theses/1983-JohannesJacobusvanVaals13Dec1983HighResolutionMolecularBeamStudyofAlkaliCyanides.pdf#page=91). **105, LiOH**, uses the [1974 JANAF linear model](https://srd.nist.gov/jpcrdreprint/1.3253143.pdf#page=127) with an assumed O–H distance of 0.97 Å.
- **123, LiH**, uses the MP2(full)/6-31G(d) geometry listed in the [ASE 3.24.0 G2-1 collection](https://gitlab.com/ase/ase/-/blob/3.24.0/ase/data/g2_1.py). See the [G2/97 reference](https://doi.org/10.1063/1.477422).

## Interpreting the source table

Each row identifies the source of the nuclear geometry. The numbered systems count separately even when they share a geometry. Five vertical cations retain the coordinates of their neutral parents, with no geometry relaxation after electron removal.

| System | Cation | Neutral geometry |
|---|---|---|
| 058 | MgH⁺ | 043, MgH |
| 060 | MgF⁺ | 131, MgF |
| 080 | CH₃⁺ | 133, CH₃ |
| 082 | CF⁺ | 150, CF |
| 155 | BH⁺ | GMTKN55 W4-11/bh, BH |

`SourceCharge` and `SourceMultiplicity` refer to the species providing the coordinates. For the charges and multiplicities used in the calculations, consult the CC200-iKS system records. `NeutralParent` is populated for vertical ions whose neutral parents occur in CC200-iKS. `CompositionGroup` is the alphabetically sorted list of element symbols with repetitions. It groups the dataset into 129 compositions irrespective of charge, spin and conformation. Keep related geometries and charge states together when a split requires independence across compositions.

`W4_11Geometry` records a geometric overlap screen for molecules. We matched elemental composition and compared sorted interatomic distances within each element-pair class, using a maximum difference of 0.0002 Å. Twenty-six records matched W4-11 geometries. Of those, 24 also share the W4-11 charge and spin. Systems 082 and 155 have the geometry of a neutral W4-11 entry but carry a positive charge here. Account for these overlaps in benchmark comparisons.

Upstream notices and licenses apply to the identified source material. This attribution file does not assign a license to the newly calculated data.
