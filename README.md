# Toward a Multi-Factor Coral Bleaching Risk Score
## Design Document

A design document and literature/theory groundwork for a *planned* multi-factor coral
bleaching risk model — extending the temperature-only NOAA CRW baseline by incorporating
light stress, water clarity, carbonate chemistry, thermal history, and prior bleaching
exposure as predictors of observed bleaching prevalence.

**Status:** Design document only. No model is implemented. No data is fetched.
The implementation notebook comes after this one — this one earns the right to write it.

**Builds from:**
[Exploring Coral Bleaching Risk (DHW)](https://github.com/velezf/coral-bleaching-dhw) ·
[2026 Super El Niño Watch](https://github.com/velezf/el-nino-watch-2026)

---

## What This Is — and What It Isn't

This repository is a design document, not an analysis. It exists because every major
modeling decision — response variable, predictors, data sources, model family,
imputation strategy, validation approach, honest limitations — deserves a written record
before any pipeline code is written.

No data is fetched here. No models are fit. MVP code cells appear throughout the notebook
to make the methodology concrete rather than aspirational; every one of them is marked
`#| eval: false` and is never executed. That directive also carries over cleanly when
this migrates to `.qmd` at Stage 2.

The two prior projects in this portfolio are built on a single variable: thermal stress
from NOAA Coral Reef Watch Degree Heating Weeks. That baseline is well-validated and
operationally useful. It is also incomplete — light stress, water clarity, carbonate
chemistry, and reef history all modulate bleaching outcomes in the published literature
in ways that DHW alone cannot capture. This document maps that literature and lays out
a methodology for testing whether those additional signals improve prediction of
observed bleaching prevalence at a reef site.

---

## What the Notebook Contains

### Literature Map

Four clusters of prior work shape the design decisions here:

- **NOAA CRW temperature-only baseline** — CoralTemp SST record, HotSpot, DHW, Bleaching
  Alert Levels (Skirving et al. 2020; Liu et al. 2014; Heron et al. 2016). The default
  benchmark against which everything else is compared.
- **In-situ statistical models** — global Reef Check analyses showing that local
  conditions (turbidity, thermal variability, bleaching history) explain variance in
  bleaching outcomes that thermal stress alone misses (Sully et al. 2019; Donovan et al.
  2021; Muniz-Castillo et al. 2024).
- **Machine learning and explainable ML** — recent XGBoost and interpretable ML work
  demonstrating multi-factor improvement over DHW-only baselines, including the
  CoralBleachRisk global projection system (Cheung et al. 2025; Kiefer et al. 2025;
  Mellin et al. 2025).
- **Thermal adaptation** — experimental and field evidence for community-level thermal
  tolerance shifts driven by repeated exposure and symbiont community change (Palumbi
  et al. 2014; Lachs et al. 2023; Palacio-Castro et al. 2023).

### Six Proposed Predictors

| Predictor | Mechanism | Source |
|---|---|---|
| **DHW peak, integral, trajectory** | Accumulated thermal stress; rate of rise matters separately from magnitude | NOAA CRW CoralTemp |
| **Thermal history & adaptive capacity** | Long-record interannual variability as a proxy for selection pressure; short-window diel variance as acclimatization signal | NOAA CRW Thermal History |
| **PAR — photosynthetically available radiation** | Light amplifies heat damage through Photosystem II breakdown; heat × light interaction is non-additive | NASA MODIS Aqua via ERDDAP |
| **Water clarity (Kd490)** | Moderate turbidity attenuates PAR and may reduce bleaching risk; non-linear U-shaped relationship identified in Sully & van Woesik (2020) | NASA MODIS Aqua via ERDDAP |
| **Aragonite saturation (Ω_ar)** | Ocean acidification reduces carbonate availability for skeletal maintenance; acidification stress compounds thermal stress | Jiang et al. (2015) NCEI OCADS climatology |
| **Prior bleaching history** | Competing vulnerability vs. selection hypotheses; years since last Alert Level 2 exceedance used as a right-censored time-to-event variable | NOAA CRW Thermal History + GCBD |

### Modeling Approach — Beta Regression

The outcome variable is **bleaching prevalence**: the percentage of coral colonies
showing visible bleaching at a survey site, bounded between 0 and 100%. OLS is out
(unbounded predictions). Standard logistic regression is out (designed for binary
outcomes, not continuous proportions). Beta regression (Ferrari & Cribari-Neto 2004)
is the appropriate model family for a continuous bounded proportion with right-skewed
distribution.

The design specifies beta regression with cluster-robust standard errors as the primary
fit, with zero-inflated beta regression via `glmmTMB` as a sensitivity check for the
case where exact zeros in the Caribbean subset require separate handling. The MVP R
cells in the notebook run on synthetic placeholder data only — the real analysis dataset
(`multi_factor_risk_v1.parquet`) does not exist yet.

### Missing-Data Strategy — and the Open Handoff

The six predictor streams have different spatial coverage, temporal resolution, and
missing-data mechanisms. The design document maps each stream's expected gaps and
proposes a labeling schema (stream, mechanism, fraction per row) so the eventual
analysis-ready parquet file is fully documented before any imputation decisions are made.

This is the explicit handoff point: Phase 1 (pipeline build) ends with a clean,
documented, version-pinned dataset. Phase 2 (analysis) begins with a biostatistician
and a marine scientist making the imputation decisions collaboratively with full
visibility into exactly what is missing and why. The design doc names this explicitly
as the pattern from clinical informatics — the data engineer builds the pipe and
documents the missingness; the domain expert and the statistician decide what to do
with it.

### Validation Strategy

Three levels in increasing order of demand:

1. **Temporal holdout** — fit on GCBD records 1980–2014, predict on 2015–2020. The
   2015–16 global bleaching event sits in the test window, making this a meaningful test.
2. **Geographic holdout** — fit on Atlantic/Caribbean, predict on Indo-Pacific. A
   model that generalizes across ocean basins is a different claim than one fit on a
   single region.
3. **Literature benchmark** — compare RMSE and Pseudo-R² against published DHW-only
   baselines and the Sully et al. (2019) global analysis.

### Honest Limitations

The design document lists these at full length; abbreviated here:

- **Observation bias in the outcome dataset.** The Global Coral Bleaching Database
  (van Woesik & Kratochwill 2022) reflects where monitoring programs operate. Caribbean,
  GBR, and Indian Ocean are densely sampled; remote Pacific reefs and much of the African
  coast are sparse. The model cannot be a global generalization.
- **Depth attenuation.** All satellite predictors are surface measurements. A coral at
  15 m experiences different conditions than the pixel represents. Shared limitation with
  the entire CRW product suite.
- **Collinearity among predictors.** DHW, PAR, and Kd490 co-vary with season and
  geography. The design proposes ridge regularization and VIF checks, not a guarantee.
- **Beta regression variance assumptions.** The model family has technical assumptions
  about how dispersion relates to the mean that require diagnostic plots before any
  results are reported — flagged explicitly as a collaboration checkpoint.
- **Zero-inflation decision cannot be made without the data.** Whether to use standard
  betareg or the zero-inflated glmmTMB fit depends on how many exact zeros appear in
  the Caribbean subset.

### Build Sequence

**Phase 1 — Pipeline build** (solo work, starting after this document is finalized):
fetch functions per data source → temporal alignment to survey date → per-row
missingness flags → versioned parquet with build script → documented handoff dataset.
Same pattern as the prior portfolio projects, scaled to a multi-source join.

**Phase 2 — Analysis** (collaboration): imputation strategy with domain expert and
biostatistician → beta regression fit → sensitivity checks → validation → reporting.
An open invitation to collaborate on Phase 2 is written into the design document.

---

## Setup

**Prerequisites:**

- [uv](https://docs.astral.sh/uv/) and Python 3.11
- **A system R installation** — the environment includes `rpy2`, which is the Python
  binding for R. `uv sync` installs the Python binding but **not R itself**. Without R,
  the `rpy2` import fails and the `%%R` magic cells in the notebook will not run.

  Install R before syncing:
  ```bash
  brew install r           # macOS with Homebrew
  # or download from https://cran.r-project.org/
  ```

  The R packages used in the MVP cells (`betareg`, `glmmTMB`, `sandwich`, `lmtest`,
  `arrow`) will be installed from CRAN the first time the `%%R` cell runs. All MVP
  cells are marked `#| eval: false` — R is only needed if you choose to run them
  manually.

### Clone and run

```bash
git clone https://github.com/velezf/multi-factor-bleaching-risk.git
cd multi-factor-bleaching-risk
```

```bash
uv sync
```

```bash
uv run jupyter notebook multi_factor_bleaching_risk_design_doc.ipynb
```

The notebook contains no live data fetches and no executed model fits. Every code cell
is either a utility-pattern example (`#| eval: false`) or the `%load_ext rpy2.ipython`
/ `%%R` MVP cells that run only on synthetic placeholder data.

> **Note:** There is no deployed portfolio page for this project yet. The design document
> will migrate to `.qmd` at Stage 2, at which point it will be rendered and published via
> the [velezf.github.io](https://github.com/velezf/velezf.github.io) site repo.

---

## Repository Structure

```
multi-factor-bleaching-risk/
├── README.md
├── LICENSE
├── .gitignore
├── .python-version                               # Python 3.11 pin
├── pyproject.toml                                # uv project config and dependencies
├── uv.lock                                       # Pinned dependency lock file
├── multi_factor_bleaching_risk_design_doc.ipynb  # Design document notebook
├── references.bib                                # BibTeX citations (26 entries)
│
├── data/
│   └── raw/                                      # Placeholder — no data committed
│
└── figures/
    └── reef-tank-parameters.jpg                  # Reef keeper parameter table (notebook fig)
```

---

## Key References

Design decisions in the notebook are grounded in these 26 works; full entries in
`references.bib`.

1. Skirving, W., et al. (2020). CoralTemp and the Coral Reef Watch Coral Bleaching Heat Stress Product Suite Version 3.1. *Remote Sensing, 12*(23), 3856.
2. Liu, G., et al. (2014). Reef-scale thermal stress monitoring of coral ecosystems: New 5-km global products from NOAA Coral Reef Watch. *Remote Sensing, 6*(11), 11579–11606.
3. Heron, S. F., et al. (2016). Validation of reef-scale thermal stress satellite products for coral bleaching monitoring. *Remote Sensing, 8*(1), 59.
4. Sully, S., et al. (2019). A global analysis of coral bleaching over the past two decades. *Nature Communications, 10*, 1264.
5. Donovan, M. K., et al. (2021). Local conditions magnify coral loss after marine heatwaves. *Science, 372*(6545), 977–980.
6. Cheung, M. W. M., et al. (2025). Moving beyond temperature metrics in coral bleaching prediction using interpretable machine learning. *Nature Communications.*
7. Kiefer, M. C., et al. (2025). An explainable machine learning prediction system for early warning of heat stress on Florida's Coral Reef.
8. Mellin, C., et al. (2025). CoralBleachRisk — Global projections of coral bleaching risk in the 21st century.
9. Palumbi, S. R., et al. (2014). Mechanisms of reef coral resistance to future climate change. *Science, 344*(6186), 895–898.
10. Lachs, L., et al. (2023). Emergent increase in coral thermal tolerance reduces mass bleaching under climate change. *Nature Communications, 14*, 4939.
11. van Woesik, R. & Kratochwill, C. (2022). A global coral-bleaching database, 1980–2020. *Scientific Data, 9*, 426.
12. Ferrari, S. L. P. & Cribari-Neto, F. (2004). Beta regression for modelling rates and proportions. *Journal of Applied Statistics, 31*(7), 799–815.
13. Sully, S. & van Woesik, R. (2020). Turbid reefs moderate coral bleaching under climate-related temperature stress. *Global Change Biology, 26*(3), 1367–1373.
14. Jiang, L.-Q., et al. (2015). Climatological distribution of aragonite saturation state in the global oceans. *Global Biogeochemical Cycles, 29*(10), 1656–1673.

---

## License

MIT — see [LICENSE](LICENSE).

---

*Part of a marine science and environmental data science portfolio.*  
*Built with Python · R · Jupyter · uv*
