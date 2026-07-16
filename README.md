# explicit-S-bound

Verification scripts for the note **"An improved explicit bound for S(T)"** (M. Ismail).

The note re-derives Trudgian's explicit bound for the argument function S(T) of the
Riemann zeta-function using the **validated** Hiary–Patel–Yang subconvexity input
|zeta(1/2+it)| <= 0.618 t^{1/6} log t, in place of the Cheng–Graham / Kusmin–Landau
input later found to be erroneous. At a numerically selected finite-height parameter
choice this gives, for T >= e,

    |S(T)| <= 0.1366 log T + 0.1786 loglog T + 1.305.

This is the sharpest bound of any provenance for e <= T <~ 2.13e23; beyond that the
(input-unreliable) Platt–Trudgian 2015 bound 0.110/0.290/2.290 is numerically smaller.
It is, to our knowledge, the first explicit S(T) bound resting on a validated
subconvexity input.

## Scripts
- `verify_kusmin_correction.py` — Trudgian's master inequality (6.1) at his parameters
  (0.06, 2.08): the formulas, the validation reproducing his published constants
  (0.111, 0.275, 2.450), and the corrected constant with the HPY input.
- `verify_optimized_bound.py` — the finite-height choice (0.150, 2.470): the evaluation,
  the near-optimality check, the small-height computation on [e,32], the applications,
  and the record window against the full published envelope (incl. Platt–Trudgian 2015).
- `zeta_zeros.npy` — the first 2000 nontrivial zeta zeros (imaginary parts).

## Note on rigour
High-precision floating-point computations (mpmath, 25 digits), not certified interval
arithmetic. They establish reproducibility; the stated constants carry margins absorbing
the quadrature/rounding error. A fully rigorous certification (Arb/FLINT) is future work.

## Run
    pip install mpmath numpy scipy
    python verify_kusmin_correction.py
    python verify_optimized_bound.py
