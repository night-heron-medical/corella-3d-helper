# Corella 3D helper

Corella uses the programs in this repository's releases to calculate 3D blood flow on a Mac. This repository holds releases only. It holds no code.

## What each release holds

Each release (`helper-2`, `helper-3`, …) holds:

- A signed and notarised macOS build (Apple silicon, arm64) of each program.
- The source archive of each program that is built from source.
- Corella's 8 patches to these programs, in `corella-3d-helper-patches.tar.gz` (see [PATCHES.md](PATCHES.md)).
- `programs.json`: each program, its version, its licence and where its source comes from.
- `manifest.json`: the size and the SHA-256 of each file.
- `NOTES.md`: the release notes.

## Programs in helper-2

| Program | Version | Licence (SPDX) | Licence text |
| --- | --- | --- | --- |
| svMultiPhysics | 1.0.0.3 | BSD-3-Clause | [LICENSES/svmultiphysics-BSD-3-Clause.txt](LICENSES/svmultiphysics-BSD-3-Clause.txt) |
| METIS | 5.2.1 | Apache-2.0 | built into svMultiPhysics; [LICENSES/metis-Apache-2.0.txt](LICENSES/metis-Apache-2.0.txt) |
| GKlib | 0.0.1 | Apache-2.0 AND LGPL-2.1-or-later AND BSD-3-Clause | built into svMultiPhysics; [LICENSES/gklib-Apache-2.0-AND-LGPL-2.1-or-later-AND-BSD-3-Clause.txt](LICENSES/gklib-Apache-2.0-AND-LGPL-2.1-or-later-AND-BSD-3-Clause.txt) |
| svZeroDSolver | 3.2 | BSD-3-Clause | [LICENSES/svzerodsolver-BSD-3-Clause.txt](LICENSES/svzerodsolver-BSD-3-Clause.txt) |
| Open MPI | 5.0.11 | BSD-3-Clause | [LICENSES/openmpi-BSD-3-Clause.txt](LICENSES/openmpi-BSD-3-Clause.txt) |
| VTK | 9.7.2 | BSD-3-Clause | [LICENSES/vtk-BSD-3-Clause.txt](LICENSES/vtk-BSD-3-Clause.txt) |
| VMTK | 1.5.2 | BSD-3-Clause | [LICENSES/vmtk-BSD-3-Clause.txt](LICENSES/vmtk-BSD-3-Clause.txt) |
| Netgen | 6.2.2608 | LGPL-2.1-only | [LICENSES/netgen-LGPL-2.1-only.txt](LICENSES/netgen-LGPL-2.1-only.txt) |
| CPython | 3.12.16 | PSF-2.0 | [LICENSES/cpython-PSF-2.0.txt](LICENSES/cpython-PSF-2.0.txt) |
| NumPy | 2.5.5 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | [LICENSES/numpy-BSD-3-Clause.txt](LICENSES/numpy-BSD-3-Clause.txt) |
| ITK | 5.4.5 | Apache-2.0 | [LICENSES/itk-Apache-2.0.txt](LICENSES/itk-Apache-2.0.txt) |

METIS and GKlib have no program archive of their own. They are built into svMultiPhysics, which splits its mesh with METIS. Their source archives are in each release. The set carries no ParMETIS.

Each file in `LICENSES/` holds the program's own licence first. Then it holds the notices of the parts that the program bundles.

CPython and NumPy are not built from source. CPython comes from python-build-standalone, and NumPy comes from its wheel on PyPI. `programs.json` gives the exact download of each. Their source is at https://github.com/python/cpython and https://github.com/numpy/numpy.

## How Corella uses a release

- Corella pins one release and the SHA-256 of each of its files.
- Corella downloads the files from that release only.
- Corella checks the size and the SHA-256 of each file before it installs the set. If a file does not agree, Corella installs nothing.

## GKlib: its LGPL files

GKlib has a few files under the LGPL-2.1-or-later (its sort templates and its getopt, from the GNU C Library). METIS compiles them, and svMultiPhysics links METIS and GKlib statically. Each release holds the source archives of svMultiPhysics, METIS and GKlib and Corella's patches. You can change GKlib, build the three again with the same options, and use your own svMultiPhysics in place of the one in the release.

## Netgen: how to replace it

Netgen is under the LGPL-2.1. It is a separate library. You can build your own Netgen and use it in place of the one in the release.

1. Unpack `netgen-6.2.2608-source.tar.gz` from the release. Netgen has no Corella patch.
2. Change the source as you want.
3. Build it with CMake and these options: `-DUSE_SUPERBUILD=OFF -DUSE_GUI=OFF -DUSE_PYTHON=ON -DUSE_OCC=OFF -DUSE_MPI=OFF -DBUILD_FOR_CONDA=ON`. Use Python 3.12.
4. In the helper folder that Corella installed (its `current` folder), replace these files with your build:
   - `lib/libngcore.dylib`
   - `lib/libnglib.dylib`
   - `lib/python3.12/site-packages/netgen/`
   - `lib/python3.12/site-packages/pyngcore/`
5. Sign your new libraries and modules. An ad hoc signature is sufficient: `codesign --force --sign - <file>`.
6. Sign `python/bin/python3.12` again with no hardened runtime: `codesign --force --sign - python/bin/python3.12`. The release signs it with the hardened runtime, which loads only libraries of the release's own signer. Without the hardened runtime, it loads your Netgen.

Corella checks the SHA-256 of each file only when it installs a release. It does not check the files again when it runs.
