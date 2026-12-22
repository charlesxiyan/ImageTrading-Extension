# ImageTrading-Extension

Chart-image models for five-minute US equity bars, and the data pipeline that feeds them: Charles Yan's own
part of the course project, from the first baseline models to the final pure-image CNN. Every file here was
written by him. The teammates' parts of the project (the vision-language-model experiments and their
data-pipeline changes) are not included.

Code and documentation only: data, prepared samples, run artifacts and model weights stay
local and are ignored by git.

**Data note.** The results in `MindFlow/` use the v4 bundle. Its download used trade filter policy version 4
(odd lots count in volume but do not set prices), a teammate's change that is not in this repository. The
download code here is Charles's policy version 3, which also lets odd lots set prices.

## Where each part of the report lives

Code behind Charles's sections of the report *CNNs and Vision-Language Models for Low-latency Trading*. Steps are the MindFlow
notebooks (`MindFlow/Step<step>_*.ipynb`); their summary results are in `MindFlow/results/`.

| Report | Code | Results |
|---|---|---|
| Data and profiling; Appendix D (data validation) | `DataDownload/`, `DataCheck/`, `PriceAdjustment/`, `Pipeline/`, [DATA_PIPELINE.md](DATA_PIPELINE.md) | acceptance numbers in `DataCheck/README.md` |
| Image-based network: from the JKX chart to the final picture | Steps 1a, 2a, 3a (JKX daily and five-minute baselines), 4a (information added to the picture), 6a (multi-day realized volatility), 6b (hybrid CNN), 6d (pure-image CNN, `pure_all`) | `step1a_*` to `step6d_*` |
| Appendix A (the 43 hand-crafted features) | `MindFlow/code/chartcnn/baselines.py` (`hand_features`, `market_features`), `MindFlow/code/regime.py` (multi-day realized volatility) | |
| Image compactness | Step 6f | `step6f_compact_images` |
| Regularization; Appendix E | Step 6g | `step6g_regularization` |
| Knowledge distillation; Appendix B | Steps 7b, 7b+ | `step7b_distillation`, `step7b_plus_pure_distillation` |
| Deployment latency; Appendix C | Step 7d | `step7d_inference_latency` |

The other MindFlow steps (1b, 2b, 3b, 4b, 5, 6c, 8a) are analyses from the same line of work that the
report does not cover. [MindFlow/README.md](MindFlow/README.md) lists every step, its question and its models.

## Layout

Data steps, in the order they run (each folder has a README with its commands):

| Step | Folder | What it does |
|---|---|---|
| 1 | `DataDownload/` | TAQ five-minute bars, index universe and CRSP reference data from WRDS (stocks 2016-2025, SPY). The trade filter is policy version 3: blank (NULL) sale conditions and odd lots are kept. |
| 2 | `DataCheck/` | Pass criteria and results of the acceptance check against CRSP daily data (prices, volume kept by listing group and year, coverage), and the 2023 H1 demo validator. The check scripts themselves are a teammate's and are not included. |
| 3 | `PriceAdjustment/` | Split, cash-dividend and share-volume adjustment into a new folder; raw bars are never changed. |
| 4 | `Pipeline/` | `us_pipeline`: audited 78-bar windows and the train, validation and test splits (`configs/`). |
| 5 | `AllData & AllModel/tools/build_alldata_bundle.py` | Packages the prepared data, SPY and `chartcnn` into the Colab zip. |

Local data layout for the current build (licensed data, never committed):

```
~/Market Data/US Equity/v3/
  01_raw/  01_raw_spy/                 step 1
  02_adjust_inputs/  02_adjusted/      step 3 (plus the same two with _spy)
  03_prepared/                         step 4
  04_bundle/alldata_bundle_v3.zip      step 5
```

Experiments and other folders:

| Path | What it is |
|---|---|
| `AllData & AllModel/` | 2016-2025 grid (image CNN, 1D CNN, HGB, with and without SPY), frozen DINOv2/CLIP probes, indicator-chart CNN. Results so far use the v1 bundle. |
| `Daily Chart Replication/` | The paper's daily I5/I20 image CNN on the same stocks. |
| `CNN-Relevant/` | Chart CNN baseline (plain and residual/ResNet variants) and a 1D CNN on raw OHLCV, executed notebook, diagnostics and run results. See its README. |
| `Multi-Target Chart CNN Baseline/` | Direction, volatility and cross-sectional direction at 5-60 minutes on the 2023 H1 demo. |
| `Pretrained Model Comparison/` | Pretrained time-series foundation models (Chronos-2, TimesFM, Moirai, Kronos) against the chart CNN on the same samples, executed notebook and results. See its README. |
| `colab/` | Earlier CNN78u Colab tests: baseline, training-repair and LR-scheduler notebooks with their runners and validators. The data bundle (`cnn78u_colab_bundle.zip`) stays local. |
| `diagnostics/` | Diagnosis of the CNN78u next-bar collapse (`BASELINE_DIAGNOSIS.md`, `check_baseline.py`). |
| `tests/` | Offline unit tests (`tests/paths.py` puts the step folders on the import path). |

Documentation:
- [DATA_PIPELINE.md](DATA_PIPELINE.md) covers the universe, the bar standard, the acceptance check and price adjustment.
- [DataDownload/US_EQUITY_ARCHIVE.md](DataDownload/US_EQUITY_ARCHIVE.md) covers the 2016-2025 archive.
- [DataDownload/INTRADAY_DEMO.md](DataDownload/INTRADAY_DEMO.md) covers the 2023 H1 demo.
- [Pipeline/US_PIPELINE.md](Pipeline/US_PIPELINE.md) covers the CNN78u pipeline.

## Latest results (2023 H1 data, April 2023 validation)

| model | parameters | `vol_h1` AUC | `xsdir_h12` AUC |
|---|---|---|---|
| Chart CNN, plain | 776,450 | 0.687 | 0.508 |
| Chart CNN, residual | 2,047,362 | 0.685 | 0.499 |
| 1D CNN on raw OHLCV (`series1d`) | 720,770 | 0.690 | 0.495 |
| HGB on 20 hand features | 14,762-18,300 tree nodes | 0.705 | 0.503 |

Volatility (`vol_h1`) is learnable, but the chart image adds nothing over the raw numbers and
hand features do best. Cross-sectional direction (`xsdir_h12`) has no signal. Zero-shot
foundation models (11M-331M parameters) do worse than the small trained models on `vol_h1`;
Kronos, at 0.699 on a validation subsample, is the closest. Details, intervals and run IDs are in
[CNN-Relevant/README.md](CNN-Relevant/README.md) and
[Pretrained Model Comparison/README.md](Pretrained%20Model%20Comparison/README.md).

## Setup

```bash
python -m pip install -r Pipeline/requirements-pipeline.txt -r DataDownload/requirements-archive.txt
python -m unittest discover -s tests -v
```

Data defaults live under `~/Market Data/`. WRDS scripts take the username from
`WRDS_USERNAME` (else the local login name); credentials are handled by the WRDS client and
are never stored in this repository.
