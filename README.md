# Multi-clinic nurse allocation benchmark — replication archive
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21739562.svg)](https://doi.org/10.5281/zenodo.21739562)

Companion to: "Information versus method: an oracle-referenced protocol for attributing decision regret in public-sector resource allocation, with evidence from an Indonesian public hospital" (A. Muluk & Jonrinaldi, Universitas Andalas; D. A. Ardi, PT Digdaya Solusi Sistem).

## Contents
- `code/` — full pipeline: `instances.py` (data, forecasts, scenarios), `methods.py` (MILP/SAA/PI, SA, GA),
  `llm_agent.py` (DeepSeek-V4 L1/L2 harness), `run_full.py`, `run_llm_full.py`, `run_sensitivity.py`,
  `rerun_extra.py`, `analyze_full.py`, `revise_analysis.py`, `audit_fixes.py` (v3 table generators),
  and the manuscript/cover-letter generators (`build_*.js`, Node.js + docx).
- `demand_5clinics.csv` — clinic-day demand panel (5 focal clinics, 2021–2025), as permitted by
  RSUD Embung Fatimah letter No. 4471/800.2.1.2/VI/2026.
- `full_results.csv`, `full_results_llm.csv`, `sensitivity_results.csv`, `tab_*.csv` — all result tables.
- `llm_cache.jsonl` — complete LLM request–response logs with token usage (no credentials).
- `alloc_matrices_deterministic.csv`, `alloc_matrices_metaheuristics.csv` — allocation archives.
- `fc_cache.pkl` — rolling-origin SARIMAX forecast cache.
- `ENVIRONMENT.txt` — package versions, seeds, and reproducibility caveats.
- `requirements.txt` — pinned Python dependencies (Python 3.11).
- `fig1..fig3.png` — manuscript figures.

## Reproduce
All scripts read and write data via paths relative to `code/`, so run them from inside `code/`:

    pip install -r requirements.txt
    cd code
    python3 run_full.py                                  # baselines, 51 weeks
    DEEPSEEK_API_KEY=... python3 run_llm_full.py         # LLM agents (714 attempts)
    python3 run_sensitivity.py                           # weight sensitivity
    python3 rerun_extra.py                               # K-sensitivity, all-pairs surge, absence reoptimization
    python3 revise_analysis.py && python3 audit_fixes.py # all tables and figures

Known caveat: the seeded one-pair surge selection used Python's salted hash and is not
bit-reproducible; the all-pairs surge experiment is the primary, fully reproducible design.

## License
Code is released under the MIT License (see `LICENSE`). The aggregate demand data are shared
as permitted by the hospital research permission letter cited above.
