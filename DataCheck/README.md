# DataCheck: acceptance checks for downloaded bars

Step 2 of the data pipeline. No archive is adjusted, prepared or bundled before it passes these checks
(rule in `../DATA_PIPELINE.md`).

| Script | What it checks |
|---|---|
| `validate_intraday_demo.py` | File, grid and key checks of the 2023 H1 demo download. |

**Pass criteria for an archive:**
- the Nasdaq and other groups keep a similar median share of CRSP volume in every year (ratio between 0.7 and 1.4);
- at least 95% of last-bar closes are within 0.1% of the CRSP close.

The coverage and sale-condition check scripts that produced the numbers below were written by a teammate
and are not part of this repository.

**v1 archive measured on 2026-11-20 with `--archive`.** One session per year; the table gives the median share of CRSP volume kept.

| | 2016-01 | 2017-06 | 2018-06 | 2020-06 | 2023-06 | 2025-06 |
|---|---|---|---|---|---|---|
| other listings | 77% | 77% | 25% | 17% | 12% | 11% |
| Nasdaq-listed | 27% | 78% | 73% | 65% | 52% | 48% |

What the table shows:
- The bias changes sign: early in 2016 the Nasdaq group lost most of its volume, and from 2018 the other group did.
- The fall in the Nasdaq column tracks the rising share of odd lots, which v1 also excluded.
