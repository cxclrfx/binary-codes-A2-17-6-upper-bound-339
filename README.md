# An Exact Modulo-8 Walsh-Energy Certificate for A2(17,6) <= 339

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24826824.svg)](https://doi.org/10.5281/zenodo.24826824)

This record presents a self-contained, exactly verifiable certificate excluding
a binary code of length 17, minimum Hamming distance 6, and size 340. Combined
with the established tabulated upper bound `A2(17,6) <= 340`, the certificate
proves

```text
A2(17,6) <= 339.
```

The currently established interval is

```text
260 <= A2(17,6) <= 339.
```

The proof uses standard public tools from coding theory and finite
combinatorics: even-weight normalization, Walsh character sums, Krawtchouk
polynomials, Delsarte distance distributions, congruences modulo 8, and
quadratic Boolean forms.

## Canonical publication and verification package

The complete archival release is published on Zenodo:

- **Version 1.0.0:** https://doi.org/10.5281/zenodo.24826824
- **All versions:** https://doi.org/10.5281/zenodo.24826823

The Zenodo release contains the human-readable preprint, complete LaTeX source,
machine-readable certificate, primary exact verifier, independent C++ direct
enumeration, exact stress tests, supplementary regression checks, recorded
outputs, reproducibility instructions, citation metadata, checksums, and the
controlling licence terms.

The primary verifier uses exact integer and rational arithmetic. It does not use
floating-point arithmetic or an optimization solver. The independent
enumeration checks all 56 local minima used by the certificate.

Expected primary-verifier conclusion:

```text
PASS: a (17,340,6) code is incompatible with the verified exact inequalities.
```

## Scope

This result is an upper bound. It excludes a code of size 340; it does not
construct a code of size 339 and does not determine the exact value of
`A2(17,6)`.

## Citation

Please cite the versioned Zenodo record:

```text
cxclrfx, "An Exact Modulo-8 Walsh-Energy Certificate for A2(17,6) <= 339,"
version 1.0.0, Zenodo, 4 December 2026.
https://doi.org/10.5281/zenodo.24826824
```

## Public sources

- M. R. Best, A. E. Brouwer, F. J. MacWilliams, A. M. Odlyzko, and
  N. J. A. Sloane, "Bounds for Binary Codes of Length Less Than 25,"
  *IEEE Transactions on Information Theory* 24 (1978), 81-93.
  https://doi.org/10.1109/TIT.1978.1055827
- E. Agrell, A. Vardy, and K. Zeger, "A Table of Upper Bounds for Binary
  Codes," *IEEE Transactions on Information Theory* 47 (2001), 3004-3006.
  https://doi.org/10.1109/18.959279
- A. E. Brouwer, "Small Binary Codes."
  https://aeb.win.tue.nl/codes/binary-1.html
- A. E. Brouwer, notes on the linear programming system used for the classical
  bounds.
  https://www.win.tue.nl/~aeb/codes/lpdetail.html
- V. Grauman, Zenodo record establishing `A2(16,5) >= 260` and hence
  `A2(17,6) >= 260`.
  https://doi.org/10.5281/zenodo.24542886

## Author and rights

Public author identity: `cxclrfx`.

Copyright (c) 2026 cxclrfx. All rights reserved except for permissions expressly
granted in the licence terms included in the Zenodo release.

The paper, documentation, data, and recorded results are available for
non-commercial independent research verification under the Public Research
Verification Licence v1.0. The source code is available under the
Source-Available Research Verification Licence v1.0. Commercial use,
redistribution, adaptation, integration, and application of the software to
other coding-theory parameters require prior written permission.

This GitHub repository is an indexing and discovery page. Zenodo is the
canonical source for the publication files, verification package, checksums,
and controlling licence text.
