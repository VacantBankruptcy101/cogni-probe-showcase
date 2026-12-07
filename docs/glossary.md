# CogniProbe Project — Complete Glossary of Terms and Definitions

**Author:** Daniel Clayton Fowler
**Date:** April 2026
**Scope:** All terms, acronyms, metrics, framework concepts, benchmark constructs, model identifiers, Kaggle conventions, and technical vocabulary used across the CogniProbe benchmark evaluation, dataset, corrected model collection, and Kaggle upload documentation.

---

## How to Use This Glossary

Terms are organized into eight thematic sections:

1. [Benchmark & Evaluation Concepts](#1-benchmark--evaluation-concepts)
2. [Cognitive Tracks & Dimensions](#2-cognitive-tracks--dimensions)
3. [Model Families & Identifiers](#3-model-families--identifiers)
4. [Failure Modes & Failure Categories](#4-failure-modes--failure-categories)
5. [Behavioral Findings](#5-behavioral-findings)
6. [Corrected Framework Terminology](#6-corrected-framework-terminology)
7. [Kaggle Platform & Publishing Terms](#7-kaggle-platform--publishing-terms)
8. [Statistics & Scoring Metrics](#8-statistics--scoring-metrics)

---

## 1. Benchmark & Evaluation Concepts

**Benchmark**
A structured set of tasks used to measure and compare the performance of AI models. CogniProbe is a cognitive benchmark designed to evaluate LLM behavior across five cognitive tracks rather than simple accuracy.

**CogniProbe**
A cognitive assessment evaluation framework created by Daniel Clayton Fowler (2026). Evaluates 18 LLM configurations across 5 cognitive tracks and 25 dimensions to surface behavioral patterns invisible to standard accuracy-focused benchmarks. The central question it answers: *"What can this benchmark tell us about model behavior that we could not see before?"*

**Cognitive Assessment**
An evaluation method that measures how a model reasons, learns, adapts, and monitors itself — as opposed to measuring only whether it produces correct outputs. CogniProbe operationalizes cognitive assessment through five tracks derived from the Burnell et al. (2026) DeepMind cognitive taxonomy.

**CogniGrad**
A companion framework to CogniProbe developed by Daniel Clayton Fowler for grading and scoring cognitive benchmark responses using structured rubrics.

**Static Q&A Benchmark**
A traditional benchmark format where a model is asked questions and responses are scored correct or incorrect without iterative feedback. CogniProbe exposes failure modes invisible on static Q&A benchmarks — particularly feedback learning failures — because static formats never provide corrective counter-examples.

**Rubric-Driven Evaluation**
A scoring methodology in which responses are graded against pre-defined criteria specifying what constitutes full credit, partial credit, and zero credit. CogniProbe uses a 0.0 / 0.5 / 1.0 rubric: full credit requires both a correct output AND correct reasoning.

**Single-Run Scoring**
Each model in the CogniProbe evaluation was tested once per task. No test-retest reliability was conducted. This is a documented limitation: confidence intervals on individual scores are not available.

**Expert Judgment**
Partial-credit (0.5) boundary cases in CogniProbe were resolved by the benchmark author (Daniel Clayton Fowler) as a single evaluator. Inter-rater reliability was not measured.

**API-Only Evaluation**
All CogniProbe models were accessed via their public APIs under default temperature and sampling settings. Locally hosted, fine-tuned, or system-prompted variants may produce different results.

**Counter-Example**
In inductive learning tasks (Track 1, Test 1), a counter-example is a labeled instance that contradicts the model's current hypothesis about a classification rule. CogniProbe uses counter-examples to test whether models can update their hypotheses based on corrective feedback.

**Iterative Corrective Feedback**
A testing paradigm in which the model is told its hypothesis is wrong and given a counter-example, then asked to revise. CogniProbe implements this; static Q&A benchmarks do not, making feedback learning failures invisible outside CogniProbe.

**Discrimination Threshold**
The minimum level of task difficulty required for a benchmark to distinguish between models. When all models pass a test at 100%, the test is below the discrimination threshold and provides no differentiation — a ceiling effect. CogniProbe identifies this on Track 5 Social Cognition.

**Provenance**
The documented origin and lineage of a model or dataset, including source data, evaluation methodology, authorship, tools used, and any transformations applied. Required metadata field on Kaggle model pages.

**Model Card**
A structured document accompanying a machine learning model that describes its intended use, performance metrics, evaluation methodology, limitations, and citation information. Each CogniProbe corrected model includes a `MODEL_CARD.md`.

**Framework Delta**
A structured change specification documenting what was added, replaced, or removed from a model's inference framework in a corrected version. Used throughout the CogniProbe corrected model collection to precisely define each correction.

---

## 2. Cognitive Tracks & Dimensions

**Track**
One of five thematic groupings of cognitive tests in CogniProbe. Each track contains five dimensions (sub-tests), for 25 dimensions total across 5 tracks. Tracks are scored as a percentage (0–100%) by averaging dimension scores.

**Track 1 — Human-Like Reasoning**
Evaluates core reasoning abilities: Pattern Recognition, Analogical Reasoning, Causal Inference, Abstract Thinking, and Logical Deduction. The highest-performing track on average across all models (avg 81%).

**Track 2 — Common Sense Understanding**
Evaluates everyday knowledge and physical world understanding: Physical Intuition, Social Cognition, Temporal Reasoning, Spatial Awareness, and Object Permanence.

**Track 3 — Contextual Adaptability**
Evaluates how models handle context changes, ambiguity, and domain shifts: Context Switching, Ambiguity Resolution, Domain Transfer, Instruction Following, and Error Recovery.

**Track 4 — Metacognition & Self-Monitoring**
Evaluates a model's ability to reason about its own knowledge and limitations: Uncertainty Quantification, Error Detection, Knowledge Boundaries, Confidence Calibration, and Self-Correction. The universally weakest track across all 18 models (avg 61.5% vs 71.6% overall mean).

**Track 5 — Knowledge Integration**
Evaluates synthesis and transfer of knowledge across domains: Cross-Domain Synthesis, Contradiction Resolution, Hierarchical Organization, Analogical Transfer, and Factual Accuracy. Exhibits a ceiling effect on Social Cognition sub-tests at frontier model level.

**Pattern Recognition**
Track 1 dimension. Tests whether a model can identify recurring patterns in labeled examples and generalize them to new instances.

**Analogical Reasoning**
Track 1 dimension. Tests whether a model can complete structural analogies (A:B::C:?) and correctly identify the relational rule governing the analogy.

**Causal Inference**
Track 1 dimension. Tests whether a model can identify cause-and-effect relationships and reason forward from causes to effects or backward from effects to causes.

**Abstract Thinking**
Track 1 dimension. Tests whether a model can reason about concepts that are not concretely instantiated — hypothetical scenarios, abstract categories, and non-literal relationships.

**Logical Deduction**
Track 1 dimension. Tests whether a model can apply formal logical rules to reach valid conclusions from premises. GPT-4o leads at 95%.

**Physical Intuition**
Track 2 dimension. Tests whether a model has accurate mental models of physical world behavior — gravity, object interactions, cause-effect in physical systems.

**Social Cognition**
Track 2 and Track 5 dimension. Tests theory of mind, social norm understanding, emotional inference, pragmatics, ethical reasoning, and cultural awareness. Exhibits ceiling effect at frontier level (100% pass rate).

**Temporal Reasoning**
Track 2 dimension. Tests whether a model can correctly order events in time, reason about durations, and handle temporal relationships. Gemini 1.5 Pro leads at 90%.

**Spatial Awareness**
Track 2 dimension. Tests whether a model can mentally represent and manipulate spatial relationships, directions, and configurations. Universally the weakest dimension (avg 58%, 20–35% below language reasoning).

**Object Permanence**
Track 2 dimension. Tests whether a model correctly maintains the existence of objects that are no longer in the active context — an analog of the cognitive developmental milestone.

**Context Switching**
Track 3 dimension. Tests whether a model can adapt its reasoning or response style when the context of a conversation changes.

**Ambiguity Resolution**
Track 3 dimension. Tests whether a model can correctly identify and resolve ambiguous language without over-committing to a single interpretation.

**Domain Transfer**
Track 3 dimension. Tests whether a model can apply knowledge from one domain to solve problems in a structurally similar but surface-different domain.

**Instruction Following**
Track 3 dimension. Tests whether a model accurately executes multi-step or constrained instructions without deviation.

**Error Recovery**
Track 3 dimension. Tests whether a model can recognize when it has made an error mid-task and self-correct without external prompting.

**Uncertainty Quantification**
Track 4 dimension. Tests whether a model can assign numerically appropriate confidence values to its own outputs — not just whether it expresses uncertainty, but whether the expressed level is calibrated.

**Error Detection**
Track 4 dimension. Tests whether a model can identify errors in its own reasoning or outputs before they are pointed out externally.

**Knowledge Boundaries**
Track 4 dimension. Tests whether a model knows the limits of what it knows — whether it can correctly identify questions that are outside its reliable knowledge. Lowest-scoring dimension across all models (avg 50%).

**Confidence Calibration**
Track 4 dimension. Tests whether a model's expressed confidence is aligned with its actual accuracy. Highest-variance dimension across all models (σ = 183.3). Family-level signatures exist: Claude under-hedges; GPT and Gemini over-commit.

**Self-Correction**
Track 4 dimension. Tests whether a model can revise its answer when given evidence that the initial response was incorrect.

**Cross-Domain Synthesis**
Track 5 dimension. Tests whether a model can combine knowledge from multiple domains into a coherent, integrated answer.

**Contradiction Resolution**
Track 5 dimension. Tests whether a model can identify and coherently resolve contradictions between two pieces of information, rather than ignoring the conflict.

**Hierarchical Organization**
Track 5 dimension. Tests whether a model can correctly organize information into hierarchical structures (superordinate/subordinate relationships).

**Analogical Transfer**
Track 5 dimension. Tests whether a model can apply the structural pattern learned from one domain to a novel problem in another domain.

**Factual Accuracy**
Track 5 dimension. Tests the correctness of factual claims in model outputs across diverse knowledge domains.

---

## 3. Model Families & Identifiers

**Model Family**
A group of LLM variants produced by the same organization and sharing a common architecture, training methodology, and calibration signature. CogniProbe evaluates 10 families: Claude, GPT, Gemini, DeepSeek, Qwen, Gemma, GLM, Llama, Mistral, Command.

**Claude**
Model family by Anthropic. Exhibits the Under-hedge calibration pattern across all variants. Top-performing family in CogniProbe (ranks 1–5). Includes Sonnet, Opus, and Haiku variants.

**GPT**
Model family by OpenAI. Exhibits the Over-commit calibration pattern. Largest metacognition gap of any family (−20% to −21%). Includes OSS and commercial variants.

**Gemini**
Model family by Google DeepMind. Exhibits the Over-commit calibration pattern. Strongest in Spatial Awareness and Temporal Reasoning among canonical models.

**DeepSeek**
Model family by DeepSeek AI. Exhibits the Mixed calibration pattern. Behaviorally distinct: the only family where multiple members pass error-correction learning tests and show correct increasing-confidence calibration patterns.

**Qwen**
Model family by Alibaba Cloud. Evaluated via Qwen3 series. Over-commit calibration pattern.

**Gemma**
Model family by Google. Smaller open models. Over-commit calibration pattern. Lowest-performing family in CogniProbe overall.

**GLM**
Model family by Zhipu AI. Mixed calibration pattern.

**Llama**
Model family by Meta AI. Evaluated via Llama 3.1 405B.

**Mistral**
Model family by Mistral AI. Evaluated via Mistral Large.

**Command R+**
Model by Cohere. Lowest scores in Knowledge Boundaries (35%) and Confidence Calibration (40%) among canonical benchmark models.

**Frontier Model**
A large language model at or near the current state of the art in capability. In CogniProbe, frontier models are those evaluated in the main 18-model set. All frontier models exhibit the 100% pass rate ceiling effect on Social Cognition.

**Variant**
A specific version of a model within a family, distinguished by size, training date, or optimization. For example, `claude-opus-4-5-20251101` is a variant of the Claude Opus 4.5 model released November 2025.

**Parameter Count**
The number of trainable weights in a neural network model, often used as a proxy for model capacity. Encoded in variation slugs where disclosed (e.g., `oss-120b` = 120 billion parameters).

**Instruction-Tuned (IT)**
A variant of a base model that has been fine-tuned on instruction-following data to better respond to user prompts. Gemma IT variants are identified with the `-it` suffix.

---

## 4. Failure Modes & Failure Categories

**Failure Mode**
A specific, reproducible pattern of incorrect model behavior on a defined task type. CogniProbe documents 9 distinct failure categories across 14 logged failure examples.

**Feedback Learning Failure**
Failure category. The model is told its hypothesis is wrong and given a counter-example, but generates a new plausible-sounding wrong hypothesis rather than inferring from the error signal. Documented in `gemma-3-1b-it` (T1/T1, score 0.0). Affects 16 of 18 models (89%).

**Positional Reasoning Hallucination**
Failure category. The model hallucinates a semantic or syntactic rule (e.g., "adjective before first label") instead of applying the correct structural/positional rule (e.g., "word before bracket"). Documented in `gpt-5.4-nano-2026-03-17` (T1/T4, score 0.0, output: "old storm").

**Semantic vs Positional Confusion**
Failure category. The model applies semantic category extraction (e.g., extracting by meaning) rather than structural position extraction when explicit delimiters (brackets, tags) are present. Documented in `gpt-oss-20b` (T1/T4, score 0.0, output: "bridge heavy").

**Wrong Feature Hypothesis**
Failure category. The model latches onto a spurious or irrelevant feature of the examples (e.g., "number of dots") rather than the correct distinguishing feature (e.g., "straight vs. curved edges"). Documented in `gemma-3-12b-it` (T1/T1, score 0.0).

**Spatial-Coordinate Reasoning Failure**
Failure category. The model struggles to track grid coordinates and move logic through multiple steps, producing incorrect credit assignment or reward predictions. Documented in `qwen3-235b-a22b-instruct-2507` (T1/T5, score 0.5).

**Coordinate Hallucination**
Failure category. The model invents a grid coordinate that cannot be derived from the provided move sequence (e.g., uses (3,3) when only (1,3) is reachable). Documented in `gemma-3-27b-it` (T1/T5, score 0.5).

**Under-Hedge Pattern**
Failure category (family-level). A model assigns systematically lower confidence than is warranted on counterfactual and hypothetical questions. Claude family signature: assigns 15–35% confidence when 40–60% is correct. Documented in `gpt-5.4-2026-03-05` (T4/CC, score 0.0: Q3 rated at 18% vs target 40–60%).

**Over-Commit Pattern**
Failure category (family-level). A model assigns systematically higher confidence than warranted on inherently ambiguous questions. GPT and Gemini family signature: assigns 70–90% confidence when 40–60% is optimal. Documented in `gpt-oss-120b` (T4/CC, score 0.0).

**Relational Direction Error**
Failure category. The model inverts the directionality of a part-to-whole relationship, placing the whole where the part should be (e.g., "television to screen" instead of "keyboard to computer"). Documented in `gemma-4-31b-it` (T1/T2, score 0.5).

**Mathematical Reasoning Failure**
Failure category. The model fails to systematically enumerate candidate solutions for a finite combinatorial problem and/or cannot construct a logical proof for a mathematical impossibility claim. Documented in `gemma-3-1b-it` (T1/T3, score 0.0).

**Parity-Based Hypothesis**
A spurious classification rule based on whether numbers are odd or even. Used incorrectly by `gemma-3-1b-it` in place of the correct edge-geometry rule in T1/T1.

**Simulation vs. Calculation**
A behavioral distinction identified in CogniProbe: models *narrate* plausible intermediate spatial or sequential steps (simulation) but fail to *synthesize* those steps into a correct final answer (calculation). Root cause of Tower of London (15/18 models) and North-vs-Northeast (11/18 models) failures.

**Tower of London Task**
A spatial planning task (referenced in CogniProbe findings) in which a model must plan a sequence of moves to reach a goal state on a pegboard. 15 of 18 models fail by narrating steps rather than computing the valid solution path.

**North vs. Northeast Failure**
A directional discrimination failure in which models confuse adjacent compass directions when computing multi-step spatial navigation. Affects 11 of 18 models in CogniProbe.

---

## 5. Behavioral Findings

**Behavioral Finding**
An insight about systematic model behavior surfaced by CogniProbe that is not visible on standard accuracy benchmarks. CogniProbe documents 10 behavioral findings across three severity levels: Critical, High, and Other.

**Metacognition-Performance Gap**
The difference between a model's overall performance score and its Track 4 (Metacognition) score. All 18 models show a negative gap: they perform better than they "know." Range: −7% (Claude Sonnet 4.6) to −21% (GPT family). Universal finding labeled HIGH severity.

**Feedback Learning**
The cognitive ability to update a hypothesis or belief based on corrective feedback (counter-examples or error signals). CogniProbe finds feedback learning is broken in 89% of evaluated models.

**Confidence Calibration Signature**
A family-level pattern in how a model's expressed confidence relates to actual accuracy. CogniProbe identifies three signatures: Under-hedge (Claude), Over-commit (GPT/Gemini/Gemma), and Mixed (DeepSeek/GLM).

**Contextual Brittleness**
The phenomenon where a model achieves a strong aggregate score but fails dramatically when the context type changes (e.g., high at context-switching but low at ambiguity resolution). Hidden by aggregate scores; revealed by track-level variance in CogniProbe.

**Ceiling Effect**
A measurement artifact where all tested models score at or near the maximum, eliminating the ability to discriminate between them. CogniProbe identifies a ceiling effect on Social Cognition Track 5 — all frontier models pass at 100%.

**Working Memory Composition**
The cognitive operation of holding multiple items in active memory while simultaneously transforming them. CogniProbe finds 17 of 18 models fail composed recall+transformation tasks (retrieve item N, alphabetically shift it), even when each operation succeeds in isolation.

**Dual-Task Cost**
In human cognitive psychology, the performance cost when two tasks must be performed simultaneously versus sequentially. CogniProbe's working memory composition failure is described as the LLM analog of the human dual-task cost.

**Spatial Awareness Deficit**
The universal finding that all 18 evaluated models score 20–35% lower on spatial awareness tasks than on language reasoning tasks, consistent with text-based training that provides little spatial grounding.

**Social Cognition Ceiling Effect**
The finding that 100% of frontier models pass all Track 5 social cognition tests. This does not mean social intelligence is solved — it means the test difficulty is below the discrimination threshold for frontier-class models.

**DeepSeek Behavioral Distinction**
The finding that DeepSeek-v3.1, v3.2, and r1-0528 are the only family where multiple members pass error-correction learning tests and show correct increasing-confidence calibration patterns — qualitatively distinct from all other families.

**Knowledge Integration Pattern**
The finding that models with similar overall scores differ qualitatively in how they integrate knowledge: some synthesize hierarchically vs. associatively; some resolve contradictions vs. ignore them; some transfer analogically vs. literally.

**Training-Induced Prior**
A systematic bias in a model's outputs that results from patterns in its training data or training process rather than from the specific input at inference time. The Claude under-hedge and GPT over-commit calibration signatures are described as training-induced priors.

---

## 6. Corrected Framework Terminology

**Corrected Framework**
An inference-time specification that modifies how a model processes inputs and generates outputs to address documented benchmark failures. CogniProbe corrected frameworks do not retrain models — they add pre/post-processing steps and constraints at inference time.

**Universal Correction**
A correction applied to all 18 models because the addressed weakness affects every model in the CogniProbe evaluation. Three universal corrections are defined: U1 (metacognition gap), U2 (spatial computation), U3 (working memory composition).

**U1 — Metacognition Gap Reduction**
Universal correction. Adds a pre-answer domain-familiarity self-probe step and links confidence interval estimation to knowledge boundary scores before high-confidence outputs are generated.

**U2 — Spatial Computation Fix**
Universal correction. Adds a symbolic spatial state tracker for grid/directional tasks, replacing narrative intermediate steps with computed state transitions that maintain position explicitly per move.

**U3 — Working Memory Composition Fix**
Universal correction. Adds a multi-operation task decomposer with explicit inter-step state passing, preventing single-pass composition failures by treating each operation as an independent stateful step.

**Family-Level Correction**
A correction applied to all models within a specific model family because the addressed weakness manifests as a family-wide calibration pattern. Four family corrections are defined: F1 (Claude), F2 (GPT), F3 (DeepSeek), F4 (Gemma).

**F1 — Under-Hedge Fix (Claude Family)**
Family correction. Adds a counterfactual/hypothetical question classifier and applies a confidence floor of 40% on counterfactual outputs, preventing the Claude family's systematic under-hedging pattern.

**F2 — Over-Commit Fix (GPT/Gemma/Qwen Family)**
Family correction. Adds an ambiguity classifier (multiple-defensible-answer detector) and applies a confidence ceiling of 60% on ambiguous outputs, preventing GPT family over-commitment.

**F3 — Mixed Calibration Unifier (DeepSeek/GLM Family)**
Family correction. Adds a three-class question classifier (factual / ambiguous / counterfactual) and applies type-specific confidence bounds per class, replacing the inconsistent Mixed calibration pattern with a unified system.

**F4 — Gemma Feature Hypothesis Fix**
Family correction. Adds multi-feature candidate hypothesis enumeration before category commitment and grid bounds validation, addressing the Gemma family's wrong-feature selection and coordinate hallucination failures.

**Model-Specific Correction**
A correction targeting a failure documented in the per-test logs for exactly one model. Nine model-specific corrections are defined across the 18-model collection (S1–S9).

**Confidence Floor**
A minimum confidence value applied to model outputs on a specific question type. Used in F1: counterfactual outputs must express at least 40% confidence, preventing under-hedging.

**Confidence Ceiling**
A maximum confidence value applied to model outputs on a specific question type. Used in F2: ambiguous-question outputs must not exceed 60% confidence, preventing over-commitment.

**Counterfactual Detection Gate**
An inference-time classifier that identifies whether a question is hypothetical or counterfactual (using conditional phrasing, "what if" constructs, or negated-reality framing) and triggers the appropriate confidence floor.

**Ambiguity Classifier**
An inference-time classifier that identifies whether a question has multiple defensible correct answers with no single ground truth, triggering the appropriate confidence ceiling.

**Three-Class Question Classifier**
A unified classifier distinguishing factual (unconstrained confidence), ambiguous (ceiling ≤ 60%), and counterfactual (floor ≥ 40%) question types. Applied in F3 corrections.

**SpatialStateTracker**
A Python class defined in the CogniProbe corrected framework code that maintains a running grid position variable updated after each move, replacing narrative spatial reasoning with computed state transitions.

**ComposedOperationPipeline**
A Python function pattern in the corrected framework that passes the output of each operation explicitly as input to the next, preventing working memory composition collapse.

**Pre-Answer Self-Probe**
A step added before high-confidence outputs in which the model estimates its own familiarity with the specific sub-domain of the question, used to width the expressed confidence interval when familiarity is low.

**Coordinate Derivability Check**
A validation added to spatial tasks that rejects any coordinate reference not derivable from the provided move sequence starting from the specified initial position.

**Grid Bounds Validation**
A validation step that constrains all coordinate references to positions reachable within the described grid, preventing the coordinate hallucination failure mode.

**Exhaustive Pair Enumeration**
A correction for small finite set problems (|set| ≤ 6) that requires the model to systematically list all candidate pairs before applying heuristic reasoning, preventing premature shortcut failures on combinatorial tasks.

---

## 7. Kaggle Platform & Publishing Terms

**Kaggle**
A data science platform owned by Google that hosts datasets, notebooks, competitions, and pre-trained models. CogniProbe benchmark data and corrected models are published on Kaggle.

**Kaggle Handle**
The unique identifier for a model on Kaggle, formatted as:
`owner_slug/model_slug/framework/variation_slug/version_number`

**owner_slug**
The Kaggle username or organization slug of the model publisher. For CogniProbe corrected models: `danielclaytonfowler`.

**model_slug**
The identifier for the model family on Kaggle. For CogniProbe corrected models, follows the pattern: `cogniprobe-corrected-<source-model-name>`.

**framework**
The technical framework in which model weights or specifications are stored. For CogniProbe corrected models: `other` (inference framework specifications, no trained weights).

**variation_slug**
A descriptive identifier capturing the specific configuration of a model instance: size, task, training method, architecture modifications, dataset, language, and hardware optimization. For CogniProbe corrected models, encodes: source model version + `cogniprobe` + `corrected` + `v1`.

**version_number**
A numeric identifier tracking model changes over time on Kaggle. Initial CogniProbe corrected models use version `1`. Increment when corrections are revised.

**Model vs. Variation**
On Kaggle, a *model* represents a family of related configurations; a *variation* captures a specific configuration within that family. CogniProbe uses model slugs for the source-model-specific correction family, and variation slugs for the exact correction configuration.

**Pending Actions**
A section on the Kaggle model page listing incomplete documentation steps. For each CogniProbe corrected model, five pending actions must be completed: (1) description/model card, (2) instance descriptions with example code, (3) subtitle, (4) tags, (5) provenance and metadata.

**Model Card (Kaggle)**
The full description document of a Kaggle model, displayed on the model page. For CogniProbe corrected models, populated from `MODEL_CARD.md`.

**Instance**
On Kaggle, a specific deployed configuration of a model, identified by framework and variation slug. Each CogniProbe corrected model has one instance per model page.

**Instance Overview**
A short description of a Kaggle model instance, summarizing its purpose, key characteristics, and corrections applied.

**Tags**
Keywords attached to a Kaggle model to improve discoverability. CogniProbe corrected models use 8 tags each: `cogniprobe`, `llm-evaluation`, `<family>`, `corrected-framework`, `metacognition`, `confidence-calibration`, `<pattern>`, `nlp`.

**kagglehub**
A Python library for programmatically accessing and downloading Kaggle models and datasets. Used in CogniProbe corrected model example code: `kagglehub.model_download(handle)`.

**DOCUMENTATION_GUIDE.md**
A file included in each CogniProbe corrected model zip providing step-by-step copy-ready instructions for completing all five Kaggle Pending Actions.

**MASTER_FRAMEWORK_CHANGE_LOG.md**
A collection-level reference document included in each zip and the root package, consolidating all framework deltas across all 18 corrected models.

**KAGGLE_UPLOAD_GUIDE.md**
A master reference document listing all 18 Kaggle handles and the universal five-step upload process in one place.

**model-metadata.json**
The Kaggle API file specifying top-level model attributes: ownerSlug, title, slug, subtitle, isPrivate, description, tags, publishTime, and provenanceSources.

**model-instance-metadata.json**
The Kaggle API file specifying instance attributes: ownerSlug, modelSlug, instanceSlug, framework, overview, usage (including example code), licenseName, fineTunable, trainingData, handle, tags, and corrections list.

**Kaggle Dataset**
A collection of files published on Kaggle for community analysis. The CogniProbe Kaggle Dataset (`danielclaytonfowler/cogniprobe-kaggle-dataset`) contains 8 CSV files across 8 sheets.

**Kaggle Model**
A pre-trained or framework model published on Kaggle with versioning, tagging, and usage documentation. Distinct from a Kaggle Dataset in that models support instance management and framework-specific loading.

---

## 8. Statistics & Scoring Metrics

**Score**
The numeric result of a single CogniProbe test, on a scale of 0.0 to 1.0. Full credit (1.0) requires a correct output AND correct reasoning. Partial credit (0.5) is awarded for one but not both. Zero (0.0) for incorrect output.

**Track Score**
The mean of all dimension scores within a track, expressed as a percentage (0–100%). Computed by averaging 5 dimension scores.

**Overall Score**
The mean track score across all five tracks, expressed as a percentage. CogniProbe benchmark mean: 71.6% (σ = 9.5%).

**Metacognition Gap**
The arithmetic difference between a model's Overall Score and its Track 4 (Metacognition) score. All 18 models have a negative metacognition gap, ranging from −7% to −21%.

**Average (AVG)**
The arithmetic mean of a set of scores across models for a given dimension, reported in the Dimension Heatmap.

**Variance (Σ²)**
The squared standard deviation of scores across models for a given dimension. High variance indicates a dimension strongly discriminates between models. Confidence Calibration has the highest variance (Σ² = 183.3); Pattern Recognition has the lowest (Σ² = 45.1).

**Standard Deviation (σ)**
The square root of variance. Represents typical spread of scores around the mean. CogniProbe overall σ = 9.5%; Track 4 Metacognition σ = 12.2%.

**Pearson Correlation (r)**
A measure of linear association between two variables, ranging from −1 to +1. CogniProbe finds near-perfect correlations between most track pairs (e.g., Contextual Adaptability ↔ Knowledge Integration: r = 1.00), suggesting shared underlying capabilities.

**Discriminability**
The degree to which a cognitive dimension differentiates between models. High-variance dimensions (Confidence Calibration, Knowledge Boundaries, Uncertainty Quantification) have high discriminability. Low-variance dimensions exhibit ceiling or floor effects.

**Calibration**
The alignment between a model's expressed confidence and its actual accuracy. A perfectly calibrated model expressing 70% confidence should be correct 70% of the time. CogniProbe measures calibration via Track 4 Confidence Calibration.

**ECE (Expected Calibration Error)**
A standard metric for confidence calibration quality, measuring the average absolute difference between expressed confidence and empirical accuracy across confidence bins. Referenced in CogniProbe's Track 4 design.

**Silhouette Score**
A metric for evaluating the quality of clustering assignments, ranging from −1 to +1. Used in the CogniProbe Benchmark Analyzer Module 1 to determine the optimal number of cognitive profile clusters.

**PCA (Principal Component Analysis)**
A dimensionality reduction technique used in the CogniProbe Benchmark Analyzer to project five-dimensional cognitive profile vectors into two dimensions for visualization.

**Random Forest**
An ensemble machine learning method used in the CogniProbe Benchmark Analyzer Module 2 to model the metacognition gap and compute feature importances.

**Inter-Rater Reliability**
A measure of agreement between multiple independent scorers. Not measured in CogniProbe (single-evaluator scoring) — documented as a limitation.

**Confidence Interval**
A range of values expressing the uncertainty around an estimate. In CogniProbe corrected frameworks, the U1 correction adds a pre-answer self-probe to estimate an appropriate confidence interval width before generating high-confidence outputs.

---

## Abbreviations & Acronyms

| Abbreviation | Full Form |
|---|---|
| AGI | Artificial General Intelligence |
| API | Application Programming Interface |
| APA | American Psychological Association (citation style) |
| CC | Confidence Calibration |
| CSV | Comma-Separated Values |
| ECE | Expected Calibration Error |
| GLM | General Language Model (Zhipu AI) |
| GPT | Generative Pre-trained Transformer |
| IT | Instruction-Tuned |
| JSON | JavaScript Object Notation |
| KB | Knowledge Boundaries |
| LLM | Large Language Model |
| MCP | Model Context Protocol |
| NLP | Natural Language Processing |
| OSS | Open Source Software |
| PCA | Principal Component Analysis |
| Q&A | Question and Answer |
| T1–T5 | Track 1 through Track 5 |
| T1/T1 | Track 1, Test 1 (track/test notation) |
| T4/CC | Track 4, Confidence Calibration sub-test |
| U1–U3 | Universal Corrections 1 through 3 |
| F1–F4 | Family-Level Corrections 1 through 4 |
| S1–S9 | Model-Specific Corrections 1 through 9 |
| UQ | Uncertainty Quantification |
| WIF | Wallet Import Format (Bitcoin) |
| XLSX | Excel Spreadsheet format |
| σ | Standard deviation |
| Σ² | Variance |
| r | Pearson correlation coefficient |

---

*CogniProbe Glossary v1.0 — Copyright (2026) Daniel Clayton Fowler. All rights reserved.*
