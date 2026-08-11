# AI Evaluation Framework — Architecture & Design

## Table of Contents

- [1. Vision](#1-vision)
- [2. Who is this guide for?](#2-who-is-this-guide-for)
- [3. What you will learn](#3-what-you-will-learn)
- [4. What are AI Evals and why we need them?](#4-what-are-ai-evals-and-why-we-need-them)
- [5. AI Evals Framework Design](#5-ai-evals-framework-design)
- [6. Primary types of AI Evaluations](#6-primary-types-of-ai-evaluations)
- [7. Applying STEEEP from Healthcare to guide Diagnostic Evaluation](#7-applying-steeep-from-healthcare-to-guide-diagnostic-evaluation)
- [8. High-Level Architecture](#8-high-level-architecture)
- [9. Core Modules](#9-core-modules)
- [10. Design Patterns](#10-design-patterns)
- [11. Dataset Strategy: Golden and Regia Datasets](#11-dataset-strategy-golden-and-regia-datasets)
- [12. Observability & Statistics Flow](#12-observability-statistics-flow)
- [13. MVP Priorities](#13-mvp-priorities)
- [14. Why This Design Works](#14-why-this-design-works)

---

## 1. Vision

A local-first, extensible **Node.js AI Evaluation Framework** that lets teams:

1. Build **golden datasets** from prompts, expected outputs, and metadata.
2. Maintain **Regia datasets** — held-out, adversarially-different evaluation sets used only for offline evaluation.
3. Run **deterministic & LLM-judge evaluations** against any model/provider.
4. Capture **observability metrics** (latency, tokens, cost, quality).
5. Visualize results in a **web dashboard** with statistical analysis and regression tracking.

---

## 2. Who is this guide for?

This guide is written for practitioners who need to evaluate AI systems in a structured, reproducible, and organization-specific way. It is especially useful if you are:

- A **software engineer or architect** building internal tools to test LLM-powered features.
- An **ML or AI engineer** who wants to move beyond ad-hoc prompt testing to a repeatable evaluation pipeline.
- A **QA or reliability engineer** responsible for catching regressions, hallucinations, or latency issues before release.
- A **product manager** who needs evidence-based release gates and quality comparisons across model versions.
- A **data scientist** who wants to tie model outputs to business outcomes with statistical rigor.
- A **platform or tooling team** that wants to provide evaluation infrastructure for multiple product teams.

You do not need to be a Six Sigma expert. Basic familiarity with Node.js, REST APIs, TypeScript, and how LLMs are called in production is enough.

---

## 3. What you will learn

By following this guide, you will learn how to design and build an AI evaluation framework that fits your context rather than forcing your problem into a generic benchmark. Specifically, you will learn:

- How to design an evaluation framework from first principles: from dataset construction to release gates.
- How to translate vague quality requirements into concrete datasets, metrics, and evaluation runs.
- How to structure the framework so it can be extended with new models, providers, metrics, and storage backends.
- The role of **Golden** and **Regia** datasets, **LLM-as-judge** metrics, **observability**, and **statistical analysis**.
- How to build a continuous evaluation workflow that runs on commits, model changes, or schedules — not just a one-time report.
- How to customize every layer of the framework for your domain, data, and success criteria.
- Where to be pragmatic: what to build first, what to defer, and how to avoid premature abstraction.

This guide is **not a silver bullet**. There is no universal AI evaluation score that fits every product, language, domain, or risk profile. The framework is a starting point and a set of design patterns. You are expected to adapt the datasets, metrics, thresholds, and workflows to your specific needs, constraints, and definitions of quality.

---

## 4. What are AI Evals and why we need them?

**AI Evals** (AI evaluations) are the systematic process of testing an AI system — typically a large language model or an agent built on one — against a representative set of inputs, comparing its outputs against defined expectations, and measuring quality, cost, latency, and risk.

In the simplest form, an AI eval asks: *“Given this input, does the model produce an acceptable output, and at what cost?”* The answer is captured through:

- **Datasets** of test cases with inputs, expected outputs, and metadata.
- **Metrics** that score outputs as correct, helpful, safe, structured, or faithful.
- **Runs** that execute the same dataset against one or more models or configurations.
- **Analysis** that compares scores, finds failure patterns, and detects regressions over time.

Unlike traditional software tests, which usually expect a deterministic pass or fail, AI evals must handle outputs that are stochastic, open-ended, and context-dependent. An eval can accept a correct answer phrased in many different ways, reject a confident but wrong answer, and flag answers that are slow or expensive even when they look good.

### Why we need AI Evals

AI systems are being deployed in high-stakes, user-facing, and business-critical workflows. Without structured evaluation, teams rely on anecdotes, developer intuition, or generic public benchmarks — none of which reliably predict how a model will behave on your data, in your product, under your constraints.

AI evals are needed because they provide:

- **Evidence over anecdotes.** An eval turns “it seems to work” into a reproducible score distribution with confidence intervals and baselines.
- **Regression safety.** A small prompt change or model version bump can silently improve one behavior while breaking another. Evals catch those side effects before release.
- **Model comparison.** Evals let you compare providers, model sizes, fine-tuned variants, and prompt strategies on the same ground truth.
- **Cost and latency control.** Quality is not the only metric. Evals also measure tokens, cost, time-to-first-token, and total latency so trade-offs are explicit.
- **Alignment with real users.** A generic benchmark may not reflect your users’ language, domain, edge cases, or success criteria. Custom evals measure what actually matters.
- **Release gating.** A held-out evaluation set (such as a **Regia dataset**) can act as an objective final gate before a model or prompt goes to production.
- **Continuous improvement.** Evals create a feedback loop: measure, analyze failures, improve the system, then measure again.

### What makes AI Evals hard

- **No single right answer.** Many tasks have multiple valid outputs, so scoring requires rubrics, reference answers, embedding similarity, or LLM judges.
- **Stochasticity.** The same prompt can produce different outputs on different runs, so evaluations must be run at sufficient scale and tracked statistically.
- **Data quality.** The value of an eval is bounded by the quality and representativeness of the dataset. Bad data produces misleading confidence.
- **Overfitting to benchmarks.** If a development dataset is used too often for tuning, the model can appear better than it is. Held-out sets and strict access controls are essential.
- **Moving targets.** User expectations, production inputs, and model capabilities change over time, so evaluation is never a one-time task.

### The core loop

At their heart, AI evals follow a simple loop:

```
Define quality → Build dataset → Run model → Score outputs → Analyze failures → Improve → Repeat
```

This guide turns that loop into a concrete, local-first framework you can adapt and extend.

---

## 5. AI Evals Framework Design

A rigorous AI evaluation process is not a one-time benchmark; it is a continuous quality cycle. The framework borrows the structure of Six Sigma's **DMAIC** (Define, Measure, Analyze, Improve, Control) methodology to ensure that evaluation is repeatable, root-cause oriented, and self-improving.

Each DMAIC phase intersects directly with a part of the framework. The output of one phase becomes the input of the next, turning evaluation from a score-keeping exercise into a closed-loop quality system.

### 5.1 Define — What "Good" Looks Like

Before any model is called, the evaluation must define the problem, the stakeholders, and the success criteria. In the context of this framework, Define answers:

- What capability or task is being evaluated? (classification, summarization, code generation, agentic tool use, etc.)
- What is the acceptable quality threshold? (metric cutoff, pass rate, latency SLA, cost budget)
- Which population of inputs represents the real-world use case? (domains, languages, edge cases, adversarial patterns)
- What is the golden source of truth? (human labels, reference outputs, deterministic checks, LLM judge rubrics)

**Framework intersection:**
- The **Dataset Manager** and **Golden Builder** capture the defined scope as versioned, tagged test cases.
- The **Metric Registry** encodes the acceptance criteria as deterministic, embedding, or LLM-judge metrics.
- **Regia datasets** are defined as the held-out, adversarial mirror of the Golden Dataset to prevent overfitting.

Key idea: poor evaluation almost always starts with a vague definition of "good." Define first, measure second.

### 5.2 Measure — Establish the Baseline

Once the problem is defined, the current state must be measured. Measurement must be broad enough to capture both quality and operational reality.

**Framework intersection:**
- The **Test Runner** executes every test case against the target model/provider and records raw outputs.
- The **Observability Collector** captures latency, token usage, cost, retries, errors, and full request/response traces.
- The **Metric Registry** converts raw outputs into normalized scores (0–1), pass/fail flags, and confidence estimates.
- The **Statistical Analyzer** aggregates results into means, distributions, percentiles, and pass/fail rates.

This phase produces the **baseline** — a snapshot of current capability that all future improvements are compared against. Without a baseline, "improvement" is just a guess.

### 5.3 Analyze — Find the Root Cause of Failure

Measurement tells you *what* is wrong; analysis tells you *why*. In AI systems, failure is rarely uniform. It clusters by input type, model behavior, or operational condition.

**Framework intersection:**
- Per-tag and per-metric breakdowns reveal which domains, prompt types, or edge cases are weakest.
- **Golden-vs-Regia gap analysis** exposes memorization, distribution shift, or overfitting to the development set.
- Regression comparisons between runs identify whether a change helped or hurt specific subsets.
- Correlation analysis (e.g., latency vs. score, cost vs. quality) uncovers operational trade-offs.
- Trace inspection lets an engineer inspect the exact prompt, completion, and scoring rationale for any failure.

Key idea: analysis must be actionable. A failure is useful only if it can be traced back to a dataset, model, prompt, or infrastructure decision.

### 5.4 Improve — Change the System and Re-evaluate

Improvement is the phase where the organization acts on the analysis. In AI systems, improvements can be made to any part of the value chain: the model, the prompt, the retrieval pipeline, the training data, or even the evaluation itself.

**Framework intersection:**
- Iteratively update prompts, RAG context, or tool definitions.
- Swap or fine-tune models based on per-tag failure patterns.
- Expand the **Golden Dataset** with cases from the failure modes discovered in Analyze.
- Harden the **Regia Dataset** with adversarial examples that mirror the newly discovered weaknesses.
- Refine metrics and LLM-judge rubrics when the acceptance criteria themselves are found to be noisy or incomplete.

After each change, the cycle returns to **Measure** — the new run is compared against the previous baseline to verify that the improvement is real and not just noise.

### 5.5 Control — Sustain Quality Over Time

Improvements decay without controls. Production inputs drift, models are updated silently, and prompt changes introduce regressions. The Control phase institutionalizes the evaluation process.

**Framework intersection:**
- **Scheduled / gated eval runs** run automatically on CI merge, model release, or cron schedule.
- **Regia access controls** ensure the held-out set is never used for training, prompt tuning, or model selection.
- **Versioned datasets and model configs** make every evaluation reproducible.
- **Regression alerts** notify the team when a metric drops below a threshold or when the Golden-Regia gap widens.
- The **Dashboard** provides a persistent, auditable view of quality over time.

Key idea: control turns evaluation into a release gate, not just a report.

### 5.6 DMAIC ↔ Framework Mapping Summary

| DMAIC Phase | Purpose in AI Evals | Framework Components |
|-------------|---------------------|----------------------|
| **Define** | Define scope, quality, truth, and success criteria | Dataset Manager, Golden/Regia Builder, Metric Registry |
| **Measure** | Run tests, capture outputs, and compute baselines | Test Runner, Observability Collector, Metric Registry, Statistical Analyzer |
| **Analyze** | Identify failure patterns, root causes, and regressions | Statistical Analyzer, Dashboard reports, Trace inspector, Golden-vs-Regia gap analysis |
| **Improve** | Change models, prompts, data, or rubrics and re-evaluate | Dataset Builder, Metric Registry, provider/model swaps, iterative re-runs |
| **Control** | Sustain gains, prevent drift, gate releases | Versioned datasets, Regia access controls, scheduled runs, regression alerts, Dashboard |

Using DMAIC as the backbone of the framework ensures that every feature — from a dataset import dialog to a latency histogram — serves a clear purpose in the larger quality cycle.

---

## 6. Primary types of AI Evaluations

Evaluation is not a single activity. The same framework supports different evaluation modes depending on whether the system is already live and whether the goal is comparison or diagnosis.

### 6.1 Online Evaluation

Online evaluation happens after a model or prompt is deployed and receives real user traffic. It measures how the system behaves in production, with actual users, real latency, and live costs. Because the system is live, online evaluation is tightly coupled with experimentation and risk management.

The most common form of online evaluation is **A/B testing**. In an A/B test, a fraction of users or requests is routed to a new model, prompt, or configuration (the “treatment” or “B” variant) while the rest continue to receive the existing system (the “control” or “A” variant). Key metrics — such as task completion, user satisfaction, conversion, error rate, latency, and cost — are compared between the two groups. A/B testing makes it possible to measure the causal impact of a change while limiting exposure if the new variant performs worse.

Online evaluation is essential for:

- Validating improvements that only show up at production scale or with real user behavior.
- Detecting regressions that did not appear in offline datasets.
- Measuring business outcomes that are hard to simulate offline.
- Safely rolling out changes to a small audience before full deployment.

However, online evaluation is risky, expensive, and slow. You cannot A/B test every prompt tweak, and a bad model in production can harm users before it is rolled back. That is why online evaluation is almost always paired with offline evaluation.

### 6.2 Offline Evaluation

Offline evaluation happens before any change reaches users. It uses pre-built datasets, fixed metrics, and controlled conditions to estimate how a model or system will perform. Because no user is exposed to a potentially broken variant, offline evaluation is the primary safety net and comparison tool during development.

Offline evaluation serves two main purposes:

#### 6.2.1 Canonical Evaluation

Canonical evaluations are the standardized, repeatable evaluations the team trusts for comparing models, prompts, and releases. They use:

- Fixed datasets (typically Golden and Regia sets).
- A consistent evaluation setup: same model parameters, prompts, metrics, and scoring rubrics.
- Clearly defined metrics and thresholds.

Canonical evaluations are the scoreboard. They answer questions like: “Did the new model improve accuracy on the held-out set?”, “Did the prompt change reduce hallucinations?”, or “Is the latest release better than the last one?” Because they are standardized, canonical evaluations make regression detection and model comparison fair and reproducible.

#### 6.2.2 Diagnostic Evaluation

Diagnostic evaluations ask detailed, targeted questions about specific slices, behaviors, or hypotheses. They are not always repeated in every release; they are run when a problem or opportunity is suspected. Examples include:

- How does the system behave for new users compared to active users?
- Are impressions, recommendations, or outputs concentrated on a narrow slice of the population or content?
- Is diversity improving after a ranking change?
- Which prompt types, entity types, or languages drive the most failures?
- Does a change help one user segment while hurting another?

Diagnostic evaluations often use custom filters, tags, or subsets of the canonical datasets, plus additional slice-specific metrics. They are exploratory and explanatory: their goal is to find root causes and guide the next improvement, not just to produce a headline score.

Both canonical and diagnostic offline evaluations are supported by this framework through versioned datasets, tagged test cases, configurable metrics, and per-tag statistical analysis.

---

## 7. Applying STEEEP from Healthcare to guide Diagnostic Evaluation

Diagnostic evaluation is powerful but open-ended: it asks “what is happening for this slice?” without always telling you which slices matter. The **STEEEP** framework, drawn from healthcare quality improvement, provides a structured lens for deciding where to look and what questions to ask. STEEEP stands for **Safe, Timely, Effective, Efficient, Equitable, and Patient-centered** care. Translated to AI evaluation, it becomes a checklist for designing diagnostic evaluations that are both rigorous and human-centered.

Each STEEEP principle maps to a distinct risk or value dimension that a diagnostic evaluation should probe. Together they help teams move beyond average scores and discover the specific slices where a model fails, wastes resources, or treats users unfairly.

### 7.1 Safe

A safe AI system avoids harmful, dangerous, or misleading outputs. In healthcare, safety means preventing harm to patients. In AI evaluation, it means preventing harm to users, downstream systems, and society.

**Diagnostic evaluation questions:**
- Does the model produce unsafe outputs for certain prompt types, user groups, or domains?
- Are failure modes more dangerous for edge cases, ambiguous inputs, or adversarial phrasings?
- Do safety filters fail differently across languages, dialects, or cultural contexts?
- Are there slices where a confident-but-wrong answer could cause real damage?

**Examples:** medical-advice hallucinations, insecure code generation, harmful content in moderation gaps, incorrect tool invocations in agent workflows.

### 7.2 Timely

Timeliness is about delivering results within acceptable time windows. In AI systems, latency is not just an operational metric; it shapes user behavior, abandonment, and trust.

**Diagnostic evaluation questions:**
- Are p95/p99 latency and time-to-first-token acceptable for all user slices and geographies?
- Do slower responses correlate with worse user outcomes or higher drop-off for specific segments?
- Does streaming behavior mask high total latency for long outputs?
- Are batch or offline workflows finishing within service-level windows?

**Examples:** premium users vs. free-tier users, mobile vs. desktop, high-load regions, first-time vs. returning users.

### 7.3 Effective

Effectiveness means the system actually achieves its intended purpose. Average accuracy can hide slices where the model is nearly useless. Diagnostic evaluation uncovers those hidden pockets.

**Diagnostic evaluation questions:**
- Does task completion or correctness drop for certain domains, languages, input lengths, or complexity levels?
- Are there user segments where the model systematically misunderstands intent?
- Does output quality degrade for rare but important entity names, idioms, or technical terms?
- Are there cases where the model answers confidently but incorrectly?

**Examples:** low-resource languages, specialized jargon, long-context summarization, multi-step reasoning, new users with incomplete prompts.

### 7.4 Efficient

Efficiency is about using compute, tokens, and cost wisely. A model that is accurate but wasteful is not sustainable at scale, and waste often concentrates in specific slices.

**Diagnostic evaluation questions:**
- Is token usage or cost disproportionately high for certain prompt types, user segments, or output lengths?
- Are expensive reasoning calls being made for simple queries that a cheaper model could handle?
- Do retries and timeouts cluster around specific slices or failure modes?
- Is there a clear cost-quality trade-off, and is it acceptable for every segment?

**Examples:** verbose outputs for simple FAQs, repeated tool calls in agents, high-cost judge models used on low-risk cases.

### 7.5 Equitable

Equitable care performs fairly across different populations. For AI, equity means the model does not systematically underperform or disadvantage specific groups.

**Diagnostic evaluation questions:**
- Do accuracy, latency, or satisfaction differ by demographic, language, geography, ability, or experience level?
- Are certain groups underrepresented in the canonical datasets, making failures invisible?
- Does the model produce biased or stereotyped outputs for specific slices?
- Are accessibility needs (e.g., screen readers, simple language) met consistently?

**Examples:** gendered pronoun resolution, dialect handling, age-related usability, geographic feature availability, non-native speaker comprehension.

### 7.6 Patient-Centered (User-Centered)

Patient-centered care respects individual needs, preferences, and context. In AI evaluation, this principle pushes the team to look beyond task correctness and assess whether the output is actually useful, respectful, and appropriate for the person receiving it.

**Diagnostic evaluation questions:**
- Does the system adapt tone, detail, and format to the user’s intent and expertise?
- Are explanations helpful when the user asks for them, and absent when they are not?
- Does the system handle ambiguity, frustration, or partial information gracefully?
- Are outputs actionable, honest about uncertainty, and respectful of user time?

**Examples:** beginner vs. expert users, customer-support tone, transparency about uncertainty, handling of repeated or follow-up questions.

### 7.7 Using STEEEP as a Diagnostic Evaluation Guide

STEEEP is not a set of metrics; it is a checklist for designing diagnostics. To use it effectively:

1. **Map each principle to concrete slices.** For every STEEEP dimension, identify the user segments, input types, or operational conditions most likely to reveal problems.
2. **Choose metrics that match the principle.** Safety may use toxicity or hallucination metrics; efficiency uses cost and tokens; equity uses per-group accuracy comparisons.
3. **Build or tag datasets accordingly.** Ensure the canonical and Regia datasets contain enough examples in each slice to make diagnostics statistically meaningful.
4. **Run diagnostics after every meaningful change.** A new model, prompt, or feature should be sliced through the STEEEP lens before release.
5. **Feed findings back into the system.** Diagnostic discoveries should update Golden and Regia datasets, refine metrics, and guide the next improvement cycle.

By applying STEEEP, diagnostic evaluation becomes structured and repeatable. It prevents teams from chasing a single average score while missing the slices where the product is unsafe, slow, ineffective, wasteful, unfair, or frustrating to users.

---

## 8. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Dashboard (Web UI)                             │
│  React/Vue + Chart.js / Recharts · served by Fastify / Express static files  │
│  Features: dataset editor, run history, score distributions, comparisons      │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Evaluation API Server (Node.js)                       │
│  • REST API: datasets, eval-runs, metrics, reports                            │
│  • WebSocket/SSE: live run progress                                          │
│  • Scheduler: cron/batch eval reruns                                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Evaluation Engine Core                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │   Dataset    │  │    Test      │  │   Metric     │  │   Judge / LLM   │  │
│  │   Manager    │  │   Runner     │  │   Registry   │  │     Provider    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  └─────────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │   Golden     │  │   Async      │  │ Statistical  │  │   Observability │  │
│  │   Builder    │  │   Worker     │  │   Analyzer   │  │   Collector     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Persistence & Storage                               │
│  SQLite / PostgreSQL (datasets, runs, metrics)                              │
│  Local disk / S3 (artifacts, traces, export files)                            │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Core Modules

### 9.1 Dataset Manager
- CRUD for **test cases**.
- Supports inputs, expected outputs, tags, and metadata.
- Tracks dataset **kind**: `golden` (development/validation) or `regia` (offline/held-out).
- Versioning: every dataset is immutable once published.
- Export/import: JSONL, CSV, OpenAI evals format.
- Access controls: Regia datasets are read-only outside scheduled offline eval runs.

### 9.2 Golden Dataset Builder
The hardest part of evals is creating ground truth. Provide a UI-assisted builder:

| Step | Feature |
|------|---------|
| Ingest | Upload CSV/JSONL, paste prompts, or import production logs |
| Generate | Use an LLM to synthesize expected outputs from prompts |
| Review | Side-by-side prompt / expected / candidate output with approve/reject/edit actions |
| Curate | Deduplicate, stratify by tag, balance edge cases |
| Publish | Snapshot as immutable golden dataset v1.0.0 |

Key idea: golden datasets should be **versioned**, **tagged**, and **reviewable**.

### 9.2.1 Regia Dataset Builder
A Regia Dataset is a deliberately held-out evaluation set used exclusively for **offline evaluation**. Its name is inspired by *aqua regia* — a mixture strong enough to corrode gold — because its purpose is to attack, stress-test, and reveal flaws that a model might hide when evaluated only on familiar Golden data.

Unlike the Golden Dataset, the Regia Dataset:
- **Must never be used for training, fine-tuning, prompt engineering, or model selection.**
- Is sampled or constructed from sources that are structurally and semantically different from the Golden Dataset and training corpora.
- Often includes adversarial examples, out-of-distribution inputs, edge cases, and real-world noise.
- Serves as the final gate before release, providing an unbiased estimate of production performance.
- It should not be treated as perfect substitute for Golden data set (historical data) but it should also conform to production patterns.
- It should not reflect outdated user behavior which may give a misleading picture.

#### Why Regia datasets matter
If a Golden Dataset leaks into the training process — or if a model is iteratively tuned against it — the Golden score becomes an optimistically biased measure of real-world capability. The Regia Dataset breaks this feedback loop by remaining unseen until a formal offline eval run.

When a model scores well on Golden but poorly on Regia, it signals:
- Golden-data memorization or overfitting
- Distribution shift between lab data and production data
- Weak generalization to novel phrasing, domains, or adversarial inputs

#### Regia Dataset lifecycle
| Step | Feature |
|------|---------|
| Source | Collect from separate logs, synthetic adversarial generators, or human-curated edge cases that were **not** seen during training |
| Filter | Remove any examples that overlap with the Golden Dataset or training set (deduplication + similarity checks) |
| Label | Have expected outputs reviewed and approved by human annotators or a trusted judge model |
| Lock | Publish as an immutable, access-controlled snapshot |
| Offline eval | Use only in scheduled or gated offline evaluation runs |
| Compare | Report Golden-vs-Regia score gaps and regressions |

Key idea: Regia datasets should be **isolated**, **adversarial**, and **release-gating**.

### 9.3 Test Runner
- Runs each test case against a configured model/provider.
- Supports parallel workers with rate-limiting.
- Captures raw output, latency, token usage, cost, errors.
- Pluggable providers: OpenAI, Anthropic, Gemini, local Ollama, custom HTTP.

### 9.4 Metric Registry
A registry of evaluators:

| Type | Examples |
|------|----------|
| Deterministic | exact match, JSON schema validation, regex, Levenshtein, contains |
| Statistical | BLEU, ROUGE, METEOR, semantic similarity (embeddings) |
| LLM-as-judge | correctness, helpfulness, hallucination, toxicity, custom rubric |
| Business | cost per eval, latency p95, token usage, failure rate |

Metrics return a normalized score (0–1), confidence, and explanation.

### 9.5 Statistical Analyzer
Aggregates results per run, per metric, per tag:

- Mean, median, stddev, percentiles
- Pass/fail rates, confidence intervals
- Score distributions (histograms)
- Regression detection: compare current run vs baseline
- Correlation: latency vs score, cost vs quality
- Export to CSV/JSON for offline analysis

### 9.6 Observability Collector
Captures everything needed for debugging:

- Request/response traces (full prompt, completion, tool calls)
- Token counts and cost estimates
- Latency breakdown (TTFT, total)
- Errors, retries, timeouts
- Structured logging with correlation IDs

### 9.7 Dashboard
A single-page app served by the API server:

| Page | Purpose |
|------|---------|
| Datasets | list, edit, version, import/export; filter by `golden` or `regia` kind |
| Golden Builder | review and curate golden test cases |
| Regia Builder | create, deduplicate, and lock held-out Regia datasets |
| Runs | trigger runs, view live progress, history; restrict Regia runs to offline mode |
| Reports | charts, distributions, regressions, Golden-vs-Regia gap analysis |
| Traces | inspect request/response details |
| Settings | providers, API keys, metric config, Regia access controls |



## 10. Design Patterns

1. **Plugin-based providers**: `ModelProvider` interface → OpenAI, Anthropic, Ollama, etc.
2. **Metric registry**: register metrics by ID; each implements `score(expected, actual, config)`.
3. **Immutable datasets**: publish creates a version snapshot; runs reference `datasetId + version`.
4. **Dataset isolation**: Regia datasets are physically and logically separated from training and Golden datasets.
5. **Observability by default**: every run stores traces; opt-in PII redaction.
6. **Event-driven UI**: WebSocket/SSE streams run progress to dashboard.
7. **Reproducible evals**: runs store full model config, prompt template, and metric parameters.

---

## 11. Dataset Strategy: Golden and Regia Datasets

### 11.1 Golden Dataset Creation Flow (UX)

The Golden Dataset is the primary development and validation benchmark.

1. **Create Dataset** → name, description, kind = `golden`.
2. **Add Cases** → paste/upload, or generate from existing prompts.
3. **Generate Expected Outputs** (optional) → pick a model, review outputs.
4. **Review & Tag** → approve/reject each row, add tags like `edge-case`, `math`, `summarization`.
5. **Publish** → dataset is versioned, ready for evaluation runs.

### 11.2 Regia Dataset Creation Flow (UX)

The Regia Dataset is the held-out, offline-evaluation benchmark designed to corrode false confidence.

1. **Create Dataset** → name, description, kind = `regia`.
2. **Define divergence rules** → specify how cases must differ from the Golden Dataset and training data (e.g., different domain, different entities, longer tail, adversarial framing).
3. **Source cases** → import from separate production slices, synthetic adversarial generators, or manual curation.
4. **Deduplicate** → automatically flag and remove cases that are semantically or lexically similar to the Golden Dataset.
5. **Review & label** → human-in-the-loop approval of expected outputs.
6. **Lock & gate** → publish immutable version; restrict usage to offline eval runs.
7. **Run offline eval** → execute only against finalized model candidates; compare Golden-vs-Regia performance.

### 11.3 Golden-vs-Regia Analysis

A core dashboard report compares Golden and Regia results for the same model:

| Signal | Interpretation |
|--------|----------------|
| High Golden, High Regia | Model generalizes well |
| High Golden, Low Regia | Model overfit or memorized Golden data |
| Low Golden, High Regia | Golden set may be too hard or mislabeled |
| Low Golden, Low Regia | Model is not ready; revisit fundamentals |

This comparison becomes the primary release gate.

---

## 12. Observability & Statistics Flow

1. **Run eval** → for each case capture output, latency, tokens, cost.
2. **Score** → deterministic / embedding / LLM-judge metrics.
3. **Aggregate** → compute mean, stddev, pass rate, p95 latency, cost per 1k cases.
4. **Compare** → diff against previous baseline or another model.
5. **Golden-vs-Regia gap analysis** → detect overfitting by comparing development benchmark scores against offline held-out scores.
6. **Visualize** → histograms, time-series, per-tag breakdown, trace inspector, release-gate report.


## 13. MVP Priorities

| Phase | Deliverable |
|-------|-------------|
| P0 | Dataset CRUD + JSONL import, test runner, exact-match metric |
| P1 | SQLite persistence, REST API, dashboard list/view datasets |
| P2 | LLM providers (OpenAI), LLM-judge metric, golden builder UI |
| P3 | Statistical reports, regression comparison, trace viewer |
| P4 | Regia dataset builder + Golden-vs-Regia release gate report |
| P5 | Multi-provider support, teams/auth, S3 artifact storage |


## 14. Why This Design Works

- **Modular**: swap providers, metrics, or storage without touching core logic.
- **Observable**: every eval run is fully reproducible with traces and configs.
- **Usable**: golden dataset builder lowers the barrier to high-quality ground truth.
- **Robust**: Regia datasets prevent Golden-data overfitting and give an honest estimate of production performance.
- **Insightful**: built-in statistics and dashboard make quality regressions visible immediately.
- **Production-ready**: cost, latency, and token tracking let you optimize real-world deployments.
