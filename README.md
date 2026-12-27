# README #

CATHY main repository. MP

DISCLAIMER

CATHY (CATchment HYdrology) is an open-source research code, written in Fortran, for simulating coupled
surface and subsurface hydrological processes involving water flow and solute transport.
The code is provided on the understanding that it should be used ONLY for research purposes.
The persons to contact for additional information are:
Matteo Camporese (University of Padova, Italy; matteo.camporese@unipd.it);
Stefano Orlandini (University of Modena and Reggio Emilia, Italy; orlandinis@unimore.it);
Claudio Paniconi (INRS-ETE, Université du Québec, Canada; claudio.paniconi@ete.inrs.ca);
Mario Putti (University of Padova, Italy; putti@math.unipd.it).

### What is this repository for? ###

* Quick summary: a copy of the CATHY source code, used by [pyCATHY](https://github.com/BenjMy/pycathy_wrapper),
  with the user guide, the primer and the Weill et al. (2011) test case.
* Version: December 2026, commit [`9c54016`](https://github.com/matteo-camporese/CATHY/commit/9c54016) of Matteo
  Camporese's repository, **with two corrections** (see below). `runs/` differs only in `runs/weilletal/input/soil`.
  The unmodified copy is in the `main` branch once the December 2026 update is merged.
* Reference repositories, with the full history and the latest version:
  [GitHub](https://github.com/matteo-camporese/CATHY) and [Bitbucket](https://bitbucket.org/cathy1_0/cathy).

### Corrections in this branch ###

These corrections are not part of Matteo Camporese's version.

* `src/recharge.f`: the total water storage (`fort.333`, `fort.888`) was NaN or too low, because the bottom layer was used
  before it was calculated.
* `src/cathy_main.f`: the outlet discharge had artificial peaks after a time step was shortened, because the remainder of
  the surface-subsurface exchange was added to the next step all at once. It is now applied at its own rate. The volume
  is unchanged. Rises of about 5% in one step remain with `DTMAX = 100` s in the Weill case.

Known problem, not corrected: with heavy rain on a dry slope and long time steps, infiltration can take more water than
the surface cells hold, and the water balance is wrong. It was not seen with `DTMAX = 10` s.

### What changed since the February 2022 version? ###

The December 2026 changes are described in the revision history at the top of `src/cathy_main.f`, with the suggested
settings for coupled runs. They have been checked for coupled flow only, not with transport.

* Surface-subsurface coupling: the exchange is passed to the routing as a volume, and water films and negative cell
  volumes are tracked.
* Surface routing: the outflow of a cell is limited by the water available, with two fixes to the Muskingum-Cunge scheme.
* Van Genuchten curves with air entry (Ippisch et al., 2006), active if `IVGHU = 0` and `-1 < HUPSIA < 0` in the soil file.
* Time steps land exactly on the output times `TIMPRT`.
* Recharge and storage: `recharge.f` rewritten, with new outputs `fort.333` and `fort.888`. The surface mass balance of
  coupled runs is written to `fort.901`.
* `hgatmsf`: the `RET. FLUX` column is now the infiltration at saturated or ponded surface nodes minus the return flow,
  so return flow has a negative sign. The column header has not changed.

The February 2022 version is commit
[`ef54607`](https://github.com/CATHY-Org/CATHY_src_org/tree/ef54607df776dbb6f7d974329e5f72a276403d5c) of this repository.

### How do I get set up? ###

* Summary of set up
* Configuration
* Dependencies
* Database configuration
* How to run tests
* Deployment instructions

### Contribution guidelines ###

* Writing tests
* Code review
* Other guidelines

### Who do I talk to? ###

* Repo owner or admin
* Other community or team contact