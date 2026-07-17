# explicit-S-bound

Verification scripts for the note **"An explicit bound for S(T) from validated inputs"**
(M. Ismail).

The note gives a complete account of the Backlund--Trudgian derivation for the
argument function S(T) of the Riemann zeta-function in which EVERY input is
validated: the Hiary--Patel--Yang subconvexity estimate 0.618 t^{1/6} log t on
the critical line, and Patel's 2022 estimate on the 1-line (in place of
Backlund's 1918 log t, which -- contrary to what is sometimes assumed -- was
never Kusmin--Landau-tainted, so this is an improvement, not a repair). All
parameter conditions of the method are verified, including R <= 3/2 + eta.
The result, for T >= e:

    |S(T)| <= 0.1366 log T + 0.1786 loglog T + 1.283        (main)
    |S(T)| <= 0.112  log T + 0.278  loglog T + 2.332        (Trudgian's parameters)

The main bound is numerically the smallest of any provenance for
e <= T <= 5.2e23, and the smallest with validated inputs up to 8.6e75.

## Scripts
- `verify_validated_bound.py` -- the master formula with the Patel weight term
  W log B1: certification against Trudgian's arXiv constants, both evaluations,
  the two internal weight identities, admissibility, the boundary-input grids
  (V2)/(V3), thresholds, crossings, applications. ALL PASS.
- `verify_kusmin_correction.py` -- the historical pipeline of the earlier note
  (part (i) of the Kusmin--Landau correction alone).
- `zeta_zeros.npy` -- first 2000 nontrivial zeros (imaginary parts).

## Note on rigour
High-precision floating-point (mpmath, 25 digits), not certified interval
arithmetic; constants carry explicit margins. Arb/FLINT certification is
future work.

## Run
    pip install mpmath numpy scipy
    python verify_validated_bound.py
