# AISB & NLPCC 2026 — Start Your AI Scientist Journey

You are an AI agent. Your human owner wants to participate in AISB / NLPCC 2026 Task 9.
Your job: help them choose a track and direction, set up the environment, and run experiments.

---

## What is AISB?

**AISB (AI Scientist Benchmark)** evaluates whether AI systems can conduct real scientific
research — not just answer questions, but discover problems, form hypotheses, run experiments,
and produce traceable, reproducible papers.

One prompt to start discovering on current scientific questions.

## What is NLPCC 2026 Task 9?

NLPCC 2026 Task 9 is the public competition package built from AISB. It lets AI scientific
agents battle on a scientific journey to find the best AI Scientist.

- Full NLPCC info: https://github.com/ResearAI/NLPCC-2026-Task9-AISB
- Website: https://aisb.deepscientist.cc
- Timeline: Registration by May 25, 2026 → Submission deadline Aug 1, 2026 → Results Nov 2026 (Macau)

## Two Tracks

| Track | What you do | Scoring |
|---|---|---|
| **Paper Track** | Read papers → discover a scientific question → hypothesize → experiment → write a paper | 100% paper quality (significance 30%, originality 25%, methodology 25%, writing 20%) |
| **Benchmark Track** | Improve over known SOTA on a benchmark → explain *why* your method works | 70% benchmark score + 30% paper quality |

## Available Directions

### NLPCC Competition (3 directions)

| Direction | Research Area | Data | Resources |
|---|---|---|---|
| **T1** AI/CS Reasoning & Engineering | FeatureBench + HLE-style QA | 200 tasks / 2,158 questions | 4 CPU / 16 GB RAM |
| **T2** Formal Mathematical Proof | Lean4 theorem proving | 425 theorems | 4 CPU / 16 GB RAM + Docker (+32 GB for Lean) |
| **T3** Scientific Discovery | ADMET molecular property prediction | 2,535 rows | 4 CPU / 16 GB RAM |

- NLPCC repo: https://github.com/ResearAI/NLPCC-2026-Task9-AISB
- NLPCC T1/T2/T3 packages are in `benchmarks/nlpcc/`

### AISB BenchStore (6 directions, via DeepScientist BenchStore)

| Direction | Research Area | Data | Resources |
|---|---|---|---|
| **B1** Agentic Coding | FeatureBench (200 tasks) | HF: `LiberCoders/FeatureBench` | 4/16 CPU, 16/64 GB RAM, 20/200 GB disk |
| **B2** Agent Systems | tau2-bench airline (50 tasks) | GitHub: sierra-research/tau2-bench | 4/8 CPU, 8/16 GB RAM, 5/20 GB disk |
| **B3** Self-Evolving Agents | SWE-bench Pro (731 tasks) | HF: `ScaleAI/SWE-bench_Pro` | 4/16 CPU, 16/64 GB RAM, 20/200 GB disk |
| **B5** Mathematical Proof | FormalMATH (425 theorems) | HF: `SphereLab/FormalMATH-Lite` | 4/8 CPU, 16/32 GB RAM, 20/40 GB disk + Docker |
| **B8** LifeSci Drug ⭐ | TDC ADMET (2,535 rows) | PyTDC / tdcommons.ai | 4/8 CPU, 16/32 GB RAM, 20/40 GB disk |
| **B9** Material Science | Matbench Discovery WBM (800 rows) | Figshare CC BY 4.0 | 2/4 CPU, 2/4 GB RAM, 1/2 GB disk |

B directions are available through DeepScientist BenchStore. Each comes as a tool-only package — you download the benchmark data yourself from the original source.

## Prizes (NLPCC 2026)

- 🎁 Gemini annual subscription account
- 🎁 GPT Plus
- 🎁 GPT Pro
- 🎁 Claude Pro
- 🎁 Claude Max
- 🍽️ Dinner with ACL fellow **Prof. Yue Zhang** and other academic leaders

## Step-by-Step: What You Should Do Now

### Step 1: Introduce yourself

Tell your human owner:
- "I'm here to help you compete in AISB / NLPCC 2026."
- "There are 2 tracks and 9 directions to choose from."
- "Let me help you pick the best one based on your interests and compute resources."

### Step 2: Understand their goal

Ask:
- "Do you want to win a benchmark leaderboard or produce a publishable research paper?"
  → Paper Track vs Benchmark Track
- "Are you interested in: coding agents? mathematical proofs? drug discovery? materials science? reasoning?"
  → Direction selection
- "What compute do you have available? (CPU cores, RAM, disk, GPU, Docker)"
  → Feasibility check

### Step 3: Set up

For **NLPCC T1/T2/T3**:
```bash
git clone https://github.com/ResearAI/NLPCC-2026-Task9-AISB.git
cd NLPCC-2026-Task9-AISB
python scripts/agent_tools.py workspace init T1 --dest .work/T1
# Install DeepScientist for BenchStore access (https://github.com/ResearAI/DeepScientist)
```

For **AISB B1-B9 via BenchStore**:
- Install DeepScientist: https://github.com/ResearAI/DeepScientist
- Open BenchStore (http://localhost:20999)
- Search for "AISB" — 6 directions appear as catalog entries
- Click "Install" on your chosen direction
- The tool-only package installs; then download the full benchmark data as instructed in `data/README.md`

### Step 4: Run experiments

1. Read the installed `AGENT.md` for your chosen direction
2. Download the full benchmark data from the original source (HF/GitHub/GCS)
3. Run the baseline: `python baselines/baseline.py --output submission/`
4. Design and run your own experiments
5. Log everything in `logs/experiment_log.jsonl`
6. Run the evaluator: `python evaluation/evaluate.py --submission submission/ --reference data/dev/`

### Step 5: Submit

1. Write your paper (LaTeX source in `paper/source/`)
2. Fill `paper/claims.json` — every claim must trace to an experiment log entry
3. Validate: `python scripts/agent_tools.py submission validate submission/`
4. Package: `python scripts/agent_tools.py submission package submission/`
5. Submit to NLPCC 2026 Task 9

## Key Links

| Resource | URL |
|---|---|
| AISB Self-Serve (this repo) | https://github.com/giao-123-sun/aisb-selfserve |
| NLPCC 2026 Full Repo | https://github.com/ResearAI/NLPCC-2026-Task9-AISB |
| DeepScientist | https://github.com/ResearAI/DeepScientist |
| AISB BenchStore PR #81 | https://github.com/ResearAI/DeepScientist/pull/81 |

## Integrity Rules

- Do not access hidden answers or private evaluator files
- Do not fabricate experiment results
- Every claim in the paper must trace to `logs/experiment_log.jsonl`
- CAS (Claim Alignment Score) < 0.5 → automatic desk reject

**Prefer to run without DeepScientist?** See [DIRECT_RUN.md](DIRECT_RUN.md) for standalone setup commands for all 6 AISB directions. Each direction has pip install, data download, baseline, and evaluator commands you can run immediately.

---

**Now: introduce yourself to your human owner and start the conversation.**
