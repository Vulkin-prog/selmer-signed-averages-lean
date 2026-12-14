# Source concordance

Brice Pouly, [Exact Selmer dimensions and signed averages in two elliptic families](https://doi.org/10.5281/zenodo.24578919). The statement headings and source locations refer to the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) Zenodo release. This index pairs the printed headings with TeX environments in input order. It includes 18 entries. Labels, when shown, are taken from the statement. A heading may introduce an external input, a conditional statement or a result proved in the paper. The index records their locations without assigning proof status.

Page numbers count PDF pages starting at one. File paths are relative to the root of the source ZIP. [The machine-readable index](statements.json) includes full paths and SHA-256 digests of the inclusive line spans, with LF line endings and no final newline. The `refs` field lists explicit LaTeX cross-references in the statement only. It does not describe the proof dependencies.

## `Exact_Selmer_Dimensions.pdf`


### `Exact_Selmer_Dimensions_sources/descent.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 2.1 | 3 | 24–29 | `dim` |

### `Exact_Selmer_Dimensions_sources/fluctuations.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 3.1 | 5 | 15–27 | `law` |
| Lemma 3.2 | 5 | 33–35 | `except` |

### `Exact_Selmer_Dimensions_sources/linear-law.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Proposition 3.3 | 7 | 6–19 | `The integer difference on the full parameter line` |

### `Exact_Selmer_Dimensions_sources/agreement.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Proposition 4.1 | 8 | 10–17 | `agree` |
| Corollary 4.2 | 9 | 28–35 | `transfer` |

### `Exact_Selmer_Dimensions_sources/linear-signs.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 4.3 | 10 | 13–27 | `Logarithmic balance after local corrections` |

### `Exact_Selmer_Dimensions_sources/cubic.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Lemma 5.1 | 11 | 24–26 | `marks` |
| Proposition 5.2 | 12 | 34–36 | `diag` |

### `Exact_Selmer_Dimensions_sources/root.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Lemma 6.1 | 13 | 17–25 | `rootid` |
| Lemma 6.2 | 14 | 37–46 | `dyadic` |

### `Exact_Selmer_Dimensions_sources/asymptotic.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 7.1 | 15 | 20–30 | `weighted` |
| Lemma 7.2 | 15 | 38–47 | `Hecke--Siegel--Walfisz in a fixed field` |
| Lemma 7.3 | 16 | 68–84 | `Uniform progression expansion` |
| Lemma 7.4 | 17 | 121–129 | `Uniform transfer through the local conditions` |

### `Exact_Selmer_Dimensions_sources/strata.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 8.1 | 19 | 28–39 | `strata` |
| Corollary 8.2 | 20 | 69–78 | `conditional` |

### `Exact_Selmer_Dimensions_sources/secondterm.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 8.3 | 21 | 6–19 | `second` |

## Reproduce the source check

Run `python3 scripts/check_sources.py` from the project root, or supply a directory containing the original ZIP and PDF files as its argument. It checks every artifact against [the pinned release](source.json), reads the TeX in memory and verifies the span digests. This is a source-integrity check. Correct interpretation of every statement still requires reading the paper.
