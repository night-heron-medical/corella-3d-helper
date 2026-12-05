# Patches

Each release holds Corella's changes to the programs in one archive: `corella-3d-helper-patches.tar.gz`. There are 8 patches. Each patch is under the licence of the program it changes.

| Patch | Program | What it does | Licence |
| --- | --- | --- | --- |
| `openmpi-oob-include-loopback.patch` | Open MPI 5.0.11 (its bundled PRRTE) | The launcher uses and listens on the loopback interface only. | BSD-3-Clause |
| `svZeroDSolver-pinned-dependencies.patch` | svZeroDSolver 3.2 (62aecfe) | Pins each download that its configure step takes. | BSD-3-Clause |
| `svMultiPhysics-c-mpi-datatypes.patch` | svMultiPhysics 1.0.0.3 (88f85b9) | Uses the C and C++ MPI data types, not the Fortran ones. | BSD-3-Clause |
| `svMultiPhysics-split-with-metis.patch` | svMultiPhysics 1.0.0.3 (88f85b9) | Splits the mesh with METIS (METIS_PartMeshDual on rank 0), not ParMETIS. ParMETIS is not in the set. | BSD-3-Clause |
| `svMultiPhysics-no-tetgen.patch` | svMultiPhysics 1.0.0.3 (88f85b9) | Builds the program without TetGen. | BSD-3-Clause |
| `svMultiPhysics-zerod-time-on-restart.patch` | svMultiPhysics 1.0.0.3 (88f85b9) | On a restart, starts the svZeroDSolver clock at the restart time. | BSD-3-Clause |
| `itk-no-source-path.patch` | ITK 5.4.5 (f51594a) | Compiles no source folder path into the VXL test library. | Apache-2.0 |
| `vmtk-no-tetgen-io.patch` | VMTK 1.5.2 (66b068a) | Builds VMTK without the TetGen file reader and writer. | BSD-3-Clause |

Netgen, METIS, GKlib, CPython and NumPy have no patch.

To apply a patch, unpack the program's source archive from the same release. Then, in its top folder, run `git apply <patch>` (or `patch -p1 < <patch>`).
