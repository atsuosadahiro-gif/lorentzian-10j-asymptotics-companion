# S2C-R1 — algebraic verification companion (v1.0.0)

Companion to Atsuo Sadahiro, *Global equal-weight asymptotics of normalized Lorentzian 10j integrals*, [Hexagon 2612.00603v2](https://hexagonmath.org/2612.00603v2), published 7 December 2026. This is the first companion release; the paper is revision 2. The manuscript and companion are versioned separately.

## Reproduce

Requires Python 3 (standard library only). Download and extract `S2C-R1-10j-companion-v1.0.0.zip`, then run `python verify_stationary.py` without `-O`. Expected: 136122 PASS. The script regenerates `stationary_certificate.json` (deterministic JSON); `verify.log` records the expected output.

The checker enumerates the 120 incidence minors and 50 two-root forests, derives the determinant factorization for all 24 balanced sign patterns by exact integer polynomial operations, and compares to the table in Appendix D.1. It also includes selected exact rational fixtures for Appendix D.2–D.4. The original script compared against an internal historical table; the standalone adaptation uses the table extracted from the local final manuscript, which was checked to agree on all 24 factor entries. The mathematical fields of the regenerated certificate agree exactly with the prior saved certificate; provenance-only fields differ. See `PROVENANCE.json`. The public Hexagon source was not downloaded and byte-compared with the local final manuscript.

These checks do not establish the complete analytic theorem, compute numerical quantifier-elimination exponents, or constitute independent expert peer review. Generative AI was extensively used in research, drafting and computational checks. Historical priority is not established. Internal development archives are not redistributed.

Software license: MIT (see LICENSE). The preprint is separate, CC BY 4.0.

Archive SHA-256: `daa8634517798ed41bde082d89a9f2e02a50386889dd8823223a3913a9b04db7`

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24962893.svg)](https://doi.org/10.5281/zenodo.24962893)
