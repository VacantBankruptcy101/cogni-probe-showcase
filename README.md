# Cogni-Probe Showcase

A recruiter-ready showcase for **Cogni-Probe**, Daniel Fowler's LLM cognitive evaluation suite: the benchmark, the full 33-model results, and the interactive showcase page — evidence first.

## What Cogni-Probe is

Cogni-Probe evaluates large language models across five cognitive tracks, each testing a faculty that matters for agentic work:

1. **Adaptive Learning** — learning a rule from feedback and correcting errors
2. **Metacognitive Monitoring** — confidence calibration and honest self-assessment
3. **Selective Attention** — focusing on the relevant signal and ignoring distractors
4. **Executive Control** — multi-step planning, working memory, and flexibility
5. **Social Intelligence** — reasoning about other agents' beliefs and intentions

The evaluation app itself lives in a separate repo: [VacantBankruptcy101/v0-agi-evaluation-framework](https://github.com/VacantBankruptcy101/v0-agi-evaluation-framework) (Next.js front end for the framework, with 10 cognitive faculties and a three-stage protocol).

## Headline findings

From the results document *COGNIPROBE Test Evaluation Results* (April 17, 2026), parsed and verified by script — 33 models × 5 tracks, one run per model per test, judge-scored:

- **Overall leader: DeepSeek R1-0528 at 26.0 out of 29**, followed by Claude Sonnet 4.6 and DeepSeek V3.1 at 24.0. Gemma-3-1b-it trails at 5.5.
- **Pass counts by track:** Adaptive Learning 5/33, Metacognitive Monitoring 0/33, Selective Attention 11/33, Executive Control 0/33, Social Intelligence 32/33.
- **The killer test:** on Adaptive Learning Test 1 (learning the straight-vs-curved-edges rule from feedback), 26 of 33 models score zero.
- **Nobody passes metacognition or executive control:** every model fails confidence calibration (Track 2), and every model fails multi-step planning and working memory (Track 4).
- **Social intelligence barely discriminates:** 32 of 33 models score a perfect 6.0.

## How to read the results

- **Pass bar per track:** total ≥ 4.5 **and** no test scoring 0.0. A model can clear 4.5 on total and still fail on a zero — 25 of the 165 model/track results do exactly that.
- **Scoring:** 0.0 / 0.5 / 1.0 per test. Grand total is out of 29.0, not 30.0, because Track 2 records 5 scored criteria, not 6 — so its ≥ 4.5 bar effectively means a perfect 5/5.
- **One run per model per test**, scored by a judge. These are Cogni-Probe's recorded results, not a live re-run.

## Interactive showcase

The interactive showcase page — leaderboard with family/track/test/score filters, per-model detail with every test score and the judge's reasoning, per-track deep dives, and the browsable glossary — is hosted here:

https://muse.ai/s/cogni-probe-agentic-4dbe78ef-gxi6xpxrxo4xwumi/mqqraUKbLVJIw-CwTqUzoc77EEnCPZqSYnQ8vBqlfmc

[`results.txt`](results.txt) is the same results page as plain text: headline findings, the 33-model leaderboard, per-track test means and pass counts, and per-model detail with every test score and pass/fail verdict. The judge's reasoning for each test is in `docs/cogniprobe-results.json`.

## Glossary

[`docs/glossary.md`](docs/glossary.md) is the full CogniProbe glossary (148 terms across 8 sections, plus an abbreviations table). Note the two framings kept separate in this repo: the leaderboard is the 33-model April 17, 2026 scored run, while the glossary's percentage figures (e.g. overall mean 71.6%) come from its separate 18-model analysis — the two datasets were not merged and nothing was recomputed.

## Corrected frameworks

The glossary documents inference-time correction specs for the framework's known failure modes: universal corrections U1–U3 (metacognition gap, spatial computation, working-memory composition), family corrections F1–F4 (Claude under-hedge, GPT/Gemma/Qwen over-commit, DeepSeek/GLM mixed calibration, Gemma feature hypothesis), and model-specific corrections S1–S9.

## Data

- [`docs/cogniprobe-results.json`](docs/cogniprobe-results.json) — full parsed dataset: per-model, per-track, per-test scores plus judge reasoning.
- [`docs/cogniprobe-scores.csv`](docs/cogniprobe-scores.csv) — flat scores table: per-test and per-track totals plus grand total.

The source results PDF is hosted inside the showcase page's assets.

## Links

- Evaluation app repo: https://github.com/VacantBankruptcy101/v0-agi-evaluation-framework
- Kaggle benchmark: https://www.kaggle.com/benchmarks/vacantdaniel/cogni-probe (note: this link returned a 404 when last checked, December 5, 2026)

## Honest scope notes

- This repo contains **results and presentation**, not a live evaluation runner. The evaluation app is a front end; there is no backend, no API route, and no AWS code anywhere in this work.
- Cogni-Probe is a **diagnostic benchmark**, not a certification of model capability.
- Track 2 records only 5 of the 6 rubric criteria, so it is scored out of 5.0.
