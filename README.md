# An Exact Modulo-8 Walsh-Energy Certificate for A2(17,6) <= 339

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24826824.svg)](https://doi.org/10.5281/zenodo.24826824)

This archive contains a self-contained, exactly verifiable certificate that
excludes a binary code of length 17, minimum Hamming distance 6, and size 340.
Combined with the established tabulated upper bound `A2(17,6) <= 340`, this
gives

```text
A2(17,6) <= 339.
```

The proof uses only standard public tools from coding theory and finite
combinatorics: even-weight normalization, Walsh character sums, Krawtchouk
polynomials, Delsarte distance distributions, congruences modulo 8, and
quadratic Boolean forms. No proprietary formulas or unpublished software are
required to verify the result.

## Publication status

Version 1.0.0 was published on Zenodo on 4 December 2026. The proof and exact
certificate have passed the included verification programs, and the complete
package is available for independent checking at
https://doi.org/10.5281/zenodo.24826824. The presently established interval is

```text
260 <= A2(17,6) <= 339.
```

## Contents

- `paper/A2_17_6_339_preprint.pdf`: human-readable preprint.
- `paper/A2_17_6_339_preprint.tex`: complete LaTeX source.
- `code/verify_a176_339.py`: primary exact verifier; Python standard library only.
- `data/a176_339_certificate.json`: machine-readable certificate data.
- `code/f_table_independent.cpp`: independent direct enumeration of all 56 local minima.
- `code/stress_random_L.py`: exact stress tests of the local inequality.
- `code/brouwer_sanity_n24_even.py`: supplementary regression check against 133 tabulated cells.
- `data/nr256_codewords_17.txt`: 256-word validation code used by the stress test.
- `results/`: recorded outputs of the supplementary checks.
- `REPRODUCIBILITY.md`: commands and expected results.
- `CITATION.cff`: citation metadata.
- `.zenodo.json`: draft Zenodo metadata.
- `LICENSE.md`: component-by-component licensing notice.
- `ZENODO_UPLOAD_CHECKLIST_RU.md`: final pre-publication checklist.

No precompiled executable is included. The independent C++ verifier is built
from source during reproduction.

## Minimal verification

From the archive root:

```bash
python3 code/verify_a176_339.py data/a176_339_certificate.json
```

Expected final line:

```text
PASS: a (17,340,6) code is incompatible with the verified exact inequalities.
```

The primary verifier uses integer arithmetic and `fractions.Fraction`; it does
not use floating point arithmetic or an optimization solver.

## Independent table verification

```bash
g++ -O2 -std=c++17 code/f_table_independent.cpp -o f_table_independent
./f_table_independent
```

Expected final line:

```text
PASS: independent direct-coefficient enumeration matches all 56 f(m,s) values.
```

## Scope

The result is an upper bound. It does not construct a code of size 339 and does
not determine the exact value of `A2(17,6)`.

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
- A. E. Brouwer, notes on the linear programming system used for the
  classical bounds.
  https://www.win.tue.nl/~aeb/codes/lpdetail.html
- V. Grauman, Zenodo record establishing `A2(16,5) >= 260` and hence
  `A2(17,6) >= 260`.
  https://doi.org/10.5281/zenodo.24542886

## Author and license

Public author identity: `cxclrfx`.

Copyright (c) 2026 cxclrfx. All rights reserved except for the permissions
expressly granted in `LICENSE.md`.

The paper, documentation, data, and recorded results are available under the
Public Research Verification Licence v1.0. They may be read, cited, and used
for non-commercial independent verification, but commercial use,
redistribution, adaptation, and distributed derivative versions require prior
written permission. Any public communication relying on a permitted
verification must attribute `cxclrfx`, name this work, and cite its Zenodo DOI
or record URL.

The source code and `reproduce.sh` are available under the Source-Available
Research Verification Licence v1.0. Unmodified local execution is permitted
only for non-commercial verification of the published `A2(17,6) <= 339`
certificate. Modification, redistribution, integration, commercial use, and
application to other coding-theory parameters require a separate written
licence. Any public communication relying on the permitted inspection,
compilation, or execution must carry the same attribution and citation. See
`LICENSE.md` for the controlling terms and exact component mapping.

No ORCID, email address, affiliation, postal address, or other private contact
information is included in this package.
