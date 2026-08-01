# Multi-clinic nurse allocation benchmark — replication archive
Companion to: "Stochastic programming, metaheuristics, and large language model agents for
demand-driven multi-clinic nurse allocation: a multi-metric evaluation on real hospital data"
(A. Muluk & Jonrinaldi, Universitas Andalas).

## Contents
- `code/` — full pipeline: `instances.py` (data, forecasts, scenarios), `methods.py` (MILP/SAA/PI, SA, GA),
  `llm_agent.py` (DeepSeek-V4 L1/L2 harness), `run_full.py`, `run_llm_full.py`, `run_sensitivity.py`,
  `rerun_extra.py`, `analyze_full.py`, `revise_analysis.py`, `audit_fixes.py` (v3 table generators),
  `build_orhc_v31.js` (manuscript generator).
- `demand_5clinics.csv` — clinic-day demand panel (5 focal clinics, 2021–2025), as permitted by
  RSUD Embung Fatimah letter No. 4471/800.2.1.2/VI/2026.
- `full_results.csv`, `full_results_llm.csv`, `sensitivity_results.csv`, `tab_*.csv` — all result tables.
- `llm_cache.jsonl` — complete LLM request–response logs with token usage (no credentials).
- `alloc_matrices_deterministic.csv`, `alloc_matrices_metaheuristics.csv` — allocation archives.
- `fc_cache.pkl` — rolling-origin SARIMAX forecast cache.
- `ENVIRONMENT.txt` — package versions, seeds, and reproducibility caveats.
- `fig1..fig3.png` — manuscript figures.

## Reproduce
python3 code/run_full.py            # baselines, 51 weeks
DEEPSEEK_API_KEY=... python3 code/run_llm_full.py
python3 code/rerun_extra.py         # K-sensitivity, all-pairs surge, absence reoptimization
python3 code/revise_analysis.py && python3 code/audit_fixes.py   # all tables/figures

Known caveat: the seeded one-pair surge selection used Python's salted hash and is not
bit-reproducible; the all-pairs surge experiment is the primary, fully reproducible design.
