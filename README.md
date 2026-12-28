# LWFA experiment database

An interactive database of published laser wakefield accelerator experiments: 621 records from 283 papers, 2004-2026.

- `index.html` is the website. GitHub Pages serves it from the top level of this repository.
- `plotly.min.js` is the plotting library the site needs. Keep it next to `index.html`.
- `data/LWFA_database_v3.csv` is the full database.

Hand-entered records come from the database behind S.P.D. Mangles, [arXiv:1705.10588](https://arxiv.org/abs/1705.10588). The rest were extracted from papers with a large language model and have not yet been reviewed individually. Check the original paper before relying on a value.

Explore it at https://sm297.github.io/LWFA-database/

## How to cite

S.P.D. Mangles, LWFA experiment database, Zenodo (2026), https://doi.org/10.5281/zenodo.25685230

This DOI covers all versions and leads to the newest one. To cite version 3.0 exactly, use https://doi.org/10.5281/zenodo.25685231

## Reading the CSV

Each row is one record; a paper can have several, sharing a `paper_id`. Units are in the column names (`n_e_cm3`, `E_e_MeV`, `tau_fs`). Empty cells mean the value was not recorded.

- `source`: `v1 manual` was entered by hand, `v3 extracted` came from a language model.
- `preferred`: `False` marks extracted duplicates of papers, or of individual shots, already entered by hand.
- `is_headline`: the main result of the paper.
- `value_type`: whether the paper reports a best shot, a typical value or a range.
- `quote_check`: whether every supporting quote was found word for word in the paper (`found` or `some_not_found`). Empty for hand-entered records and a few extracted ones with no quote.
- `qc_flags`: automatic checks the record failed, and the column concerned.
- `lambda_um`: 0.8 is assumed where the wavelength was not recorded.
- `P_TW_calc`, `a0_calc`: calculated from other columns, not stated in the paper.

## Licence

The database is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); the full text is in `LICENSE`. Please credit it using the citation above.

The licence does not cover `plotly.min.js`, which has its own MIT licence.
