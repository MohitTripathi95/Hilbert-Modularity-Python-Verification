# Hilbert Modularity — Python Verification

Supplementary computational material for the manuscript **Hilbert Modularity of Rank-2 Finite-Field Hypergeometric Functions with Odd Prime-Power Denominators**, by Mohit Tripathi.

## Scope

The script reproduces exact arithmetic checks for Appendix C (boundary calculations at $p=5$, $N=25$), including coefficient valuations, Newton polygons, discriminants and ramified reductions. It is independent of the Lean formalization repository. These computations check the arithmetic used in the manuscript; they are not a formal verification of its geometric proofs or modularity theorems.

## Reproduce the calculations

Requires Python 3 and SymPy. From a terminal in the repository directory, run:

```sh
python -m pip install -r requirements.txt
python "HILBERT MODULARITY OF RANK-2 FINITE-FIELD HYPERGEOMETRIC FUNCTIONS WITH ODD PRIME-POWER DENOMINATORS.py"
```

The script uses assertions for its computational checks. An assertion failure indicates a failed check.

## Citation

Please cite the accompanying manuscript and the repository commit corresponding to the version of the computational material used.
