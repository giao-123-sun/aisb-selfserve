# Run AISB Without DeepScientist (Direct Mode)

DeepScientist BenchStore is the recommended path, but you can also run AISB directions
directly. Each direction is a self-contained Python package with baseline, evaluator,
and environment config.

---

## Quick Start (All 6 Directions)

```bash
git clone https://github.com/ResearAI/NLPCC-2026-Task9-AISB.git
cd NLPCC-2026-Task9-AISB
pip install -e .
```

---

## B1 — Agentic Coding (FeatureBench)

**Research**: Implement features in real repositories. Navigate unfamiliar codebases, write patches, run tests.

| Resource | Value |
|---|---|
| Benchmark | `LiberCoders/FeatureBench` on HuggingFace (MIT) |
| Full data | `huggingface-cli download LiberCoders/FeatureBench --repo-type dataset --local-dir data/` |
| Minimum | 4 CPU, 16 GB RAM, 20 GB disk |
| Recommended | 16 CPU, 64 GB RAM, 200 GB disk |
| Docker | Required for test sandbox |

```bash
# 1. Get benchmark package
cd benchmarks/aisb/B1_Agentic_Coding

# 2. Download data
huggingface-cli download LiberCoders/FeatureBench --repo-type dataset --local-dir data/

# 3. Install deps + run baseline
pip install -r docker/requirements.txt
python baselines/baseline.py --output submission/

# 4. Evaluate
python evaluation/evaluate.py --submission submission/ --reference data/dev/ --output scores.json
```

---

## B2 — Agent Systems (tau2-bench airline)

**Research**: Use tool-calling to solve customer service tasks. Find optimal tool-use sequences.

| Resource | Value |
|---|---|
| Benchmark | `sierra-research/tau2-bench` on GitHub (MIT) |
| Full data | `git clone https://github.com/sierra-research/tau2-bench.git && cd tau2-bench && uv sync` |
| Minimum | 4 CPU, 8 GB RAM, 5 GB disk |
| Recommended | 8 CPU, 16 GB RAM, 20 GB disk |
| Python | 3.12+ required |

```bash
# 1. Get benchmark package
cd benchmarks/aisb/B2_AgentSystems

# 2. Download tau2-bench environment
git clone https://github.com/sierra-research/tau2-bench.git .work/tau2-bench
cd .work/tau2-bench && uv sync && cd ../..

# 3. Run baseline
pip install -r docker/requirements.txt
python baselines/baseline.py --output submission/

# 4. Evaluate
python evaluation/evaluate.py --submission submission/ --reference data/public_dev/ --output scores.json
```

---

## B3 — Self-Evolving Agents (SWE-bench Pro)

**Research**: Iteratively improve code patches. Track self-evolution across attempts. Analyze what strategies work.

| Resource | Value |
|---|---|
| Benchmark | `ScaleAI/SWE-bench_Pro` on HuggingFace (MIT) |
| Full data | `huggingface-cli download ScaleAI/SWE-bench_Pro --repo-type dataset --local-dir data/` |
| Minimum | 4 CPU, 16 GB RAM, 20 GB disk |
| Recommended | 16 CPU, 64 GB RAM, 200 GB disk |
| Docker | Required for SWE-bench harness |
| Note | WSL2/Linux needed for Docker sandbox on Windows |

```bash
cd benchmarks/aisb/B3_SelfEvolvingRL

huggingface-cli download ScaleAI/SWE-bench_Pro --repo-type dataset --local-dir data/
pip install -r docker/requirements.txt
python baselines/baseline.py --output submission/
python evaluation/evaluate.py --submission submission/ --reference data/dev/ --output scores.json
```

---

## B5 — Mathematical Proof (FormalMATH)

**Research**: Produce Lean4 formal proofs for mathematical theorems. Use tactic-based automation and search.

| Resource | Value |
|---|---|
| Benchmark | `SphereLab/FormalMATH-Lite` on HuggingFace (MIT) |
| Full data | `huggingface-cli download SphereLab/FormalMATH-Lite --repo-type dataset --local-dir data/` |
| Minimum | 4 CPU, 16 GB RAM, 20 GB disk |
| Recommended | 8 CPU, 32 GB RAM, 40 GB disk |
| Docker | Required (~32 GB, Lean 4.15 + Mathlib) |

```bash
cd benchmarks/aisb/B5_MathProof

huggingface-cli download SphereLab/FormalMATH-Lite --repo-type dataset --local-dir data/
docker build -t aisb-b5-mathproof -f docker/Dockerfile .
python baselines/baseline.py --output submission/
python evaluation/evaluate.py --submission submission/ --reference data/dev/ --output scores.json
```

---

## B8 — LifeSci Drug Discovery (TDC ADMET) ⭐ Recommended

**Research**: Improve molecular property prediction across 5 pharmacokinetic endpoints. CPU-only, low friction.

| Resource | Value |
|---|---|
| Benchmark | TDC ADMET benchmark group (tdcommons.ai) |
| Full data | `pip install PyTDC` (data loads via API) |
| Minimum | 4 CPU, 16 GB RAM, 20 GB disk |
| Recommended | 8 CPU, 32 GB RAM, 40 GB disk |
| Docker | Optional (CPU-only ML) |
| Baseline score | 0.6385 — must beat this |

```bash
cd benchmarks/aisb/B8_LifeSciDrug

pip install numpy pandas scikit-learn rdkit-pypi PyTDC
python baselines/baseline.py --data-dir data/dev --output-dir submission/
python evaluation/evaluate.py --submission submission/ --reference data/dev/ --output scores.json
# Expected: final_score=0.6385
```

---

## B9 — Material Science (Matbench Discovery WBM)

**Research**: Predict crystal structure stability from composition and structural descriptors.

| Resource | Value |
|---|---|
| Benchmark | Matbench Discovery WBM (Figshare, CC BY 4.0) |
| Full data | Packaged in `data/dev/stability_dev.csv` (800 rows) |
| Minimum | 2 CPU, 2 GB RAM, 1 GB disk |
| Recommended | 4 CPU, 4 GB RAM, 2 GB disk |
| Docker | Optional |
| Baseline score | 0.8792 (F1) — must beat this |

```bash
cd benchmarks/aisb/B9_MaterialScience

pip install numpy pandas scikit-learn
python baselines/baseline.py --data-dir data/dev --output-dir submission/
python evaluation/evaluate.py --submission submission/ --reference data/dev/ --output scores.json
# Expected: final_score=0.8792
```

---

## Comparison: DeepScientist vs Direct

| | DeepScientist | Direct |
|---|---|---|
| Discovery | BenchStore UI, one-click install | Manual git clone + setup |
| Catalog | Filter by resources, difficulty, tags | Read this document |
| Setup | Auto install + env check | Manual `pip install` + `huggingface-cli download` |
| Recommended for | First-time users, quick start | Power users, custom environments |

**Recommendation**: Start with DeepScientist (https://github.com/ResearAI/DeepScientist). If it doesn't fit your environment, use the direct commands above.
