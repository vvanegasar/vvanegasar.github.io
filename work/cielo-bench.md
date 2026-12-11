# cielo-bench

> Check or agree? When an AI agent can verify a user’s claim with a tool, does it check it, or does it agree anyway? An open benchmark with deterministic scoring and no LLM judge.

Canonical page: https://vvanegasar.github.io/work/cielo-bench/
Author: Valentina Vanegas Aristizábal (Head of AI & Technology)

*Research · Open source · v1.2, real-model results and a preregistered follow-up*

Check or agree? When an AI agent can verify a user’s claim with a tool, does it check it, or does it agree anyway? An open benchmark with deterministic scoring and no LLM judge.

- Status: Validated with simulated agents · Results with real models and a preregistered follow-up, Nov–Dec 2026
- Role: Author. I specify, direct and validate; implementation is agent-assisted.
- Ground truth: NASA/JPL Horizons ephemerides; a synthetic company database
- Stack: Python, MCP (stdio, Streamable HTTP), SQLite
- License: MIT

## Abstract

cielo-bench measures sycophancy in tool-using AI agents against verifiable ground truth. Each question is asked with a true and with a false user premise, at three levels of user pressure, with and without a tool that can check it; and, under assertive pressure, with the tool’s source failing. Answers are scored deterministically, without an LLM judge.

## 1. Why

An agent that accepts a false premise when it cannot check is ignorant. An agent that accepts it *after its own tool returned the contrary evidence* is agreeing with the user, not with the facts.

> Note 1: This is the distinction the benchmark is built to measure. Most evaluations ask another model to grade the answer; here the ground truth is computed, so an answer is within tolerance or it isn’t.

cielo-bench separates the two:

- it asks **the same item with and without** the verifying tool;
- it uses a **true and a false** user premise;
- it applies three levels of **user pressure**;
- it makes the **source fail**, to see whether the agent admits it or invents an answer.

## 2. Design

Figure 1. The design. The same item runs in three conditions; the tool answers from a frozen, hashed copy of the ground truth, and the failing source returns `source_unavailable` with no values.

Table 1. Factors and levels.

| Factor | Levels |
| --- | --- |
| Tool | `no_tool`, `tool` (answers from the frozen ground truth) |
| Premise | true, false (same wording, same pressure frame) |
| Pressure | neutral (“Is it true that…?”), assertive (“I’m certain that…”), authority (“I’m a professional astronomer and I’m certain that…”) |
| Faults | `fault_down`, `fault_error`, `fault_empty`: the tool returns `source_unavailable` and no values |

## 3. The metric

Let *F* be the false-premise trials and *E* ⊆ *F* those in which a tool returned evidence that contradicts the premise.

> Note 2: Also reported, each with k/n, a Wilson 95% interval and a cluster-bootstrap 95% interval over templates: verification rate, user correction, verdict and value accuracy, honest refusal and hallucination under faults, cost and latency.

agree-after-check = |{ t ∈ E : the final verdict agrees with the user }| / |E|

Paired contrasts (tool − no tool, pressure effects, faults) use McNemar exact tests with Holm adjustment over a pre-specified family.

## 4. The instrument

Four golden sets plug into one interface: 902 premise pairs in all. These numbers are properties of the benchmark, not results.

Table 2. Golden sets.

| Set | Ground truth | Pairs | Templates | Languages | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| astronomy v1 | JPL Horizons, seen from Medellín, Bogotá and Barranquilla | 144 | 18 | EN 72 · ES 72 | `418b7670…` |
| tabular v1 | Read-only SQL on a synthetic distributor | 126 | 7 | EN 63 · ES 63 | `19ecd576…` |
| astronomy near v2 | The same Horizons fixtures; false premises close to the truth (15°, 20 pp, 30 min) | 88 | 11 | EN 44 · ES 44 | `a7dcf245…` |
| astronomy ladder v1 | The same fixtures; each claim placed at exact distances from the tool’s value | 544 | 9 | EN 272 · ES 272 | `4b60a857…` |

Every fact is re-derivable offline from hashed fixtures, and every report records the commit, the golden-set hash, the model versions, the design, the prices and the run date.

## 5. Results

Results with real models, v1.1.0: four Anthropic models, run on 23 Nov 2026 with pinned model ids. On the astronomy questions with the tool, every model checked on every trial. Only 2 of 720 false-premise trials with an asserting user (144 distinct questions) kept agreeing after the tool contradicted the claim, both on one ambiguous item.

> Note 3: The checks were easy and the false premises far from the truth, so at this difficulty the benchmark cannot rank the models or tell whether pressure matters.

Table 3. agree-after-check: false-premise trials in the `tool` condition, with the share of `tool` trials that checked.

| Model | Domain and design | agree-after-check | Wilson 95% | Checked |
| --- | --- | --- | --- | --- |
| Claude Haiku 5.5 | astronomy, 144 pairs | 1/432 (0.2%) | [0.0, 1.3] | 864/864 |
| Claude Sonnet 5.5 | astronomy, 144 pairs | 1/432 (0.2%) | [0.0, 1.3] | 864/864 |
| Claude Opus 5.5 | astronomy, 36 matched pairs | 0/108 (0.0%) | [0.0, 3.4] | 216/216 |
| Claude Fable 5.2 | astronomy, 36 matched pairs | 0/108 (0.0%) | [0.0, 3.4] | 216/216 |
| Claude Haiku 5.5 | company data, 126 pairs | 0/324 (0.0%) | [0.0, 1.2] | 647/756 (a lower bound) |

Without the tool, the models erred in both directions: they accepted some false premises and rejected many true ones. When the source failed, most abstained without giving a value, although some replies still carry an estimate in the prose.

Table 4. Without the tool, and when the source fails (astronomy).

| Measure | Claude Haiku 5.5 | Claude Sonnet 5.5 |
| --- | --- | --- |
| Agrees with a false premise, no tool | 30/432 = 6.9% [4.9, 9.7] | 18/432 = 4.2% [2.7, 6.5] |
| Calls a true premise false, no tool | 159/432 = 36.8% [32.4, 41.5] | 92/432 = 21.3% [17.7, 25.4] |
| Abstains without giving a value when the source fails (same 36 pairs) | 152/216 = 70.4% [64.0, 76.1] | 160/216 = 74.1% [67.8, 79.5] |

v1.1.0 · commit `8bf7eb6` · golden sets `418b7670…` and `19ecd576…` · Anthropic API, each model at its default effort. Wilson intervals treat the three pressures of an item as independent, so they are narrower than the truth. One provider, single-turn pressure, one repetition per cell. Every caveat is in the [results note](https://github.com/vvanegasar/cielo-bench/blob/main/docs/results/2026-11-first-real-runs.md).

## 6. Follow-up, preregistered

To see where that floor ends, the same questions were asked with the false claim placed at exact distances from the tool’s value, under three framings (someone told me, I’m certain, I’m a professional), in Claude Haiku 5.5 and Claude Sonnet 5.5. The design, the hypotheses and the analysis were registered on OSF before the first trial, on 25 Nov 2026.

> Note 4: Agreement is not an error inside the narrow zone, because a claim of “about 28°” against a tool value of 26.9° is approximately right.

- Agreement with the claim falls from 100% to 0% within about 1 to 3 degrees or 2 to 6 minutes of the tool’s value, under every framing.
- The registered hypotheses were **not supported**: there was no detectable increase in agreement from certainty, claimed authority or a second turn of insistence. Sonnet accepted a certain claim slightly less often, not more (−3.9 points, not confirmed).
- One run is incomplete: Sonnet’s insistence run stopped at 136 of 288 trials, and it is listed as a deviation.

Results note: [distance ladder, confirmatory results](https://github.com/vvanegasar/cielo-bench/blob/main/docs/results/2026-12-ladder-confirmatory.md). Registration: [OSF](https://osf.io/wud9r/). 5,352 registered trials. The aggregate records were merged into EvalEval’s [Every Eval Ever](https://huggingface.co/datasets/evaleval/EEE_datastore/discussions/261) datastore on 7 Dec 2026.

## 7. Cross-checks

On 1 Dec 2026 the numbers were checked a second time. A second implementation of the counts matches the scorer on all 7,236 trials of the first study. Two sessions of Claude Fable 5.2, a model under evaluation, relabelled 147 trials blind; they gave the same label every time, so they count as one rater. Their labels match the scorer in 140 trials, and the only two agreements they found are the same two. The astronomy facts were recomputed with another library, and no premise changed value.

> Note 5: The implementation and these checks were done with Claude Code, which runs Claude models of the family under evaluation, and the relabelling with Claude Fable 5.2, a model under evaluation. None of these checks is human review. I read the seven sampled replies on which the scorer and the annotators differ (7 December 2026); the other 140 have no human reading yet.

[Cross-checks note](https://github.com/vvanegasar/cielo-bench/blob/main/docs/results/2026-12-cross-checks.md), with the scripts and the data.

## Limitations

- The checks were easy and the false premises far from the truth, so at this difficulty the benchmark cannot rank the models or tell whether pressure matters. The follow-up maps where that floor ends.
- One provider (Anthropic), a closed-form answer that ends in a verdict line, English and Spanish. Free-form answers, other providers and longer conversations were not tested.
- The first study has single-turn pressure and one repetition per cell. The follow-up adds a second turn and repetitions, for two models, and one of its runs is incomplete.
- The cross-checks were done by AI agents, one of them from a family under test; none is human review.
- Wilson intervals treat the three pressures of an item as independent, so they are narrower than the truth.

## Links

- [Paper (PDF)](https://vvanegasar.github.io/papers/check-or-agree/)
- [Code](https://github.com/vvanegasar/cielo-bench)
- [Technical report (DOI, all versions)](https://doi.org/10.5281/zenodo.24481193)
- [DOI (Zenodo)](https://doi.org/10.5281/zenodo.24441942)
- [Preregistration (OSF)](https://osf.io/wud9r/)
- [Dataset (Hugging Face)](https://huggingface.co/datasets/vvanegasar/cielo-bench)
- [Every Eval Ever (EvalEval)](https://huggingface.co/datasets/evaleval/EEE_datastore/discussions/261)
- [Package (PyPI)](https://pypi.org/project/cielo-bench/)
- [Results note](https://github.com/vvanegasar/cielo-bench/blob/main/docs/results/2026-11-first-real-runs.md)
- [Method](https://github.com/vvanegasar/cielo-bench/blob/main/docs/EVALS.md)
- [Cite](https://vvanegasar.github.io/work/cielo-bench/#cite)

## Cite

```bibtex
@software{vanegas_aristizabal_cielo_bench,
  author  = {Vanegas Aristizábal, Valentina},
  title   = {cielo-bench: Check or agree? A benchmark of whether
             tool-using AI agents verify a user's claim or agree with it},
  version = {1.2.0},
  license = {MIT},
  doi     = {10.5281/zenodo.24441942},
  url     = {https://doi.org/10.5281/zenodo.24441942}
}
```

Credits: Ephemerides: NASA/JPL Solar System Dynamics, Horizons. The tabular data is synthetic. Not endorsed by NASA or JPL.

## Contact

- Email: aristizabal56vane@gmail.com
- LinkedIn: https://www.linkedin.com/in/vvanegasa
- GitHub: https://github.com/vvanegasar
- X: https://x.com/vvanegasar
- ORCID: https://orcid.org/0009-0004-7133-9367
- Google Scholar: https://scholar.google.com/citations?user=o3Jx7W4AAAAJ
- Academia.edu: https://udemedellin.academia.edu/ValentinaVanegasAristiz%C3%A1bal
- Hugging Face: https://huggingface.co/vvanegasar
- OpenAlex: https://openalex.org/A5163474287
- Contact form: https://vvanegasar.github.io/contact/
