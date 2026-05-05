Welcome to the mumps_archive wiki!

_mumps_archive_ is a git repository hosting many versions (not all) of MUMPS Solver. The source code available here is based on the exact tar balls of the original project releases, but **the MUMPS developers have nothing to do with the current project.** The maintainer of this repository is not member of the MUMPS team. All credits for the MUMPS Solver go exclusively to the MUMPS team.

The officiel server is [https://mumps-solver.org/](https://mumps-solver.org/). All informations on this solver can be found there. 
MUMPS Solver is now maintained and developed by [MUMPS Technologies](https://mumps-tech.com/).

To compile MUMPS, I recommend using [https://github.com/scivision/mumps-superbuild](https://github.com/scivision/mumps-superbuild), a superbuild project that compiles MUMPS and its dependencies using CMake files.

To add a new version of mumps in this repo, I run the following script in a clone of the repo:
```
#!/usr/bin/env bash
set -ex
version="5.9.0"

# ACHTUNG ! I erase everything except the .git/ folder
rm -rf *
curl -kL https://mumps-solver.org/MUMPS_${version}.tar.gz | tar -z -x --strip 1
COMMIT_DATE=$(sed -n '2p' VERSION)
# Be careful of what is in your .gitignore_global !
git add .
GIT_COMMITTER_DATE="$COMMIT_DATE" git commit --date="$COMMIT_DATE" -m "MUMPS v${version}" --author="The MUMPS Team<contact@mumps-tech.com>"
git tag "${version}"
```

Note: this script was initially incorrect, and I discovered that some files removed from MUMPS archive in some old versions were still there up to version 5.8.2 in the initial repository (like:  `COPYRIGHT, Conditions_of_Use, test/Makefile, test/README_simpletest, test/c_example.c, test/csimpletest.F, test/dsimpletest.F, test/input_simpletest_cmplx, test/input_simpletest_real, test/ssimpletest.F, test/zsimpletest.F`). So I had to recreate almost completely the history of this repo to fix that (on may, 4th 2026).