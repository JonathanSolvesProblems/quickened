# Quickened

This repository holds only the built pages of Quickened, served at
https://jonathansolvesproblems.github.io/quickened/.

Quickened works out depths, water-surface elevations and channel capacities in open channels by
the method of QUICK-2 v1.0, a 1995 program. It is an independent rebuild of QUICK-2 v1.0. It is
not a FEMA product and is not accepted by FEMA: FEMA's list of accepted models names QUICK-2, not
Quickened. Use it as a cross-check.

The source, the tests, the recorded answers it is checked against and the build log are in the
Oracle Bones repository, https://github.com/JonathanSolvesProblems/oracle-bones. Nothing here is
edited by hand: the files are the output of `npm run build` in that repository's `app/` folder,
and `BUILD.txt` names the commit they were built from.
