# Decision models: source summaries

These 33 research papers and 26 web sources follow a deceptively simple idea: give a model an explicit set of answers and ask how much probability it assigns to each. To see both the appeal and the risk, start with two widely cited evaluations in this collection. [Deußer et al., *Evaluating and Benchmarking the System One Model Jev*](#deusser-benchmark), measure what a single answer gets right across 37 datasets. [Li et al., *JEV-as-a-Judge*](#jev-judge), ask when a second, more expensive judge is worth calling. The collection’s Zotero notes dated 28 October 2026 record 39 Google Scholar citations for *JEV-as-a-Judge* and 31 for the Deußer study, the two highest available paper-level counts. The counts are historical and coverage is incomplete.

Two newer studies change the unit of evaluation. [Shen et al., *MMDM*](#mmdm-measuring-massive-multitask-decision-making), score complete sets and distributions, where a correct top choice can conceal a poor answer. [Haochen Liu et al., *Actor, Judge, or Teacher?*](#actor-judge-or-teacher-understanding-decision-models-in-long-horizon-agents), score what a policy learns from a judge that can see a finished trajectory. For model specifications use the [release comparison](DECISION_MODELS.md). For the argument connecting the studies use the [synthesis](SYNTHESIS.md).

Paper entries follow the date of the filed version. The [manifest](papers/manifest.json) retains Zotero publication dates and provenance. Numerical results belong to the cited study. Model cards and release posts describe their developers’ claims.

## Overview table

| Date | Authors | Title | Method and headline result | PDF |
|---|---|---|---|---|
| 2026-09 | Liu et al. | Decision 1.0: Towards Open Decision Foundation Models | Six open models implement the same typed questions with either a bidirectional encoder or a causal decoder. Lux leads on two panels and trails Jev overall. | [pdf](papers/2026/09_Liu_et_al._Decision_1.0_Towards_Open_Decision_Foundation_Models.pdf) |
| 2026-09 | Li et al. | Beyond Calibration: Do a Typed-Decision Model's Probabilities Obey the Probability Axioms? | Label-free coherence battery over three-label partitions: Jev's negation violation is 0.064 vs 0.293 (Qwen first-token) and 0.122 (verbalized), but its single-label probabilities sum to 1.14. | [pdf](papers/2026/09_Li_et_al._Beyond_Calibration_Do_a_Typed_Decision_Models_Probabilities_Obey_the_Probability_Axioms.pdf) |
| 2026-09 | Zhang et al. | AnyJev Technical Report | Training-free readout of frozen LLMs (label-token restriction, label-prior division, cyclic option rotations): flip rate 0.33 to 0.14–0.18 on 20-option tasks, no accuracy gain on JevBench, adaptive rotations give 2.22× throughput when the same states set and certify the threshold. This run lacks an independent error bound. | [pdf](papers/2026/09_Zhang_et_al._AnyJev_Technical_Report.pdf) |
| 2026-10 | Rafe and Das | Benchmarking System One decision models against trained classifiers and language models for automated decision gates | Supervised DeBERTa wins most tasks. With a 5% risk limit at 90% confidence, Learn-then-Test accepts 52.8% of Jev decisions on CLINC-150 and 8.3% on typed decisions. A separate gate fitted on in-scope data accepts 31% of out-of-scope requests. | [pdf](papers/2026/10_Rafe_and_Das_Benchmarking_System_One_decision_models_against_trained_classifiers_and_language_models_for_automated_decision_gates.pdf) |
| 2026-10 | Xu et al. | JevOut: Natural Context Can Flip Decision Models | Probability-guided search for answer-preserving context additions (≤64 accepted target calls) redirects 61.4–73.2% of initially correct decisions to a fixed wrong option, including 45.5% of confident Jev decisions; contexts transfer across models. | [pdf](papers/2026/10_Xu_et_al._JevOut_Natural_Context_Can_Flip_Decision_Models.pdf) |
| 2026-10 | Sharma et al. | TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models | Seven policy-labelled generators and nine suites test six checkpoints: rewording the rule moves Jev 24 points, calibration is judged against a null ECE, and acting on Jev's probabilities instead of its top answer raises asymmetric cost (2,300 vs 1,080 per 10⁴ on ticket priority). | [pdf](papers/2026/10_Sharma_et_al._TypedBench_A_Benchmark_for_Calibration_Framing_Sensitivity_and_Cost_in_System_One_Decision_Models.pdf) |
| 2026-10 | Duan et al. | General Decision Models: Benchmarking and Insights Beyond Jev | JEVal (11,257 bilingual items, 25 configurations), analytic probability probes and agent/simulation tests show Jev picks the mode but overstates it (89% vs 36% true mass) and lowers τ-bench success when it selects actions (77.6% to 66.1%); self-distilled SII-Decision-27B reaches 79.2% at the lowest ECE. | [pdf](papers/2026/10_Duan_et_al._General_Decision_Models_Benchmarking_and_Insights_Beyond_Jev.pdf) |
| 2026-10 | Rao and Callison-Burch | Decision Models vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places | Jev and Decider are inexpensive rubric judges, but correlated errors limit confidence cascades even with stronger fallback models. | [pdf](papers/2026/10_Rao_and_Callison_Burch_Decision_Models_vs._LLMs_as_Rubric_Judges_Cheaper_Faster_and_Wrong_in_the_Same_Places.pdf) |
| 2026-10 | Li and Wagle | LLM-as-Jev: LLMs Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them | Prefix-free numbered-suffix scoring turns frozen LLMs into decision models for any option count (Qwen3.5-4B 81.4% on public JevBench); KL-anchored LoRA reaches 84.0% and budgeted thinking 94.8%. | [pdf](papers/2026/10_Li_and_Wagle_LLM_as_Jev_LLMs_Are_Already_Jev_Style_Decision_Models_When_and_How_to_Fine_Tune_Them.pdf) |
| 2026-10 | Imperatrice et al. | Are AI Decision Models Biased? A Case Study of Jev | 41,500 Jev calls on classic bias paradigms with original/edited scenarios: choices mostly unbiased, but probabilities shift under anchors, framing and answer order, and an edited conjunction item is wrong in all 500 calls. | [pdf](papers/2026/10_Imperatrice_et_al._Are_AI_Decision_Models_Biased_A_Case_Study_of_Jev.pdf) |
| 2026-10 | Zhang et al. | Typed Decision Models on Tabular Data | Four decision models and three LLMs under 21 information-preserving rewrites on three tabular tasks: decision models match LLMs more cheaply and resist option rewrites (except GPT-6 Luna Decisions), but table rewrites flip about a third of every model's row decisions; low confidence flags them. | [pdf](papers/2026/10_Zhang_et_al._Typed_Decision_Models_on_Tabular_Data.pdf) |
| 2026-10 | Zhu et al. | Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling | Placeholder fields in a JSON skeleton are read from shifted LM-head logits in one causal pass; the 4B model averages 90.0% over seven suites (Jev 88.7%) at 44 ms per request, with a separate known-distribution pilot and handoff study. | [pdf](papers/2026/10_Zhu_et_al._Intern_Decision_Efficient_Multimodal_Decision_Making_with_Autoregressive_Masked_Language_Modeling.pdf) |
| 2026-10 | Chen et al. | System1-Arena: Which Decisions Can Be Left to System 1? | Shared typed requests over 92k static questions and 138 closed loops for 30 models: Jev and Decision-2.0-Vega-27B match fast closed LLMs (72.6–73.0% vs 71.2%) with better Brier scores, but equal step accuracy yields 5.7–26.5% loop success. | [pdf](papers/2026/10_Chen_et_al._System1_Arena_Which_Decisions_Can_Be_Left_to_System_1.pdf) |
| 2026-10 | Yang et al. | What Can't Jev Decide? Probing the Limits of One-Pass Decision Models | Controlled state-tracking and real-task probes distinguish accurate lookup from multi-step state reconstruction; confidence misses errors inherited from stale summaries. | [pdf](papers/2026/10_Yang_et_al._What_Cant_Jev_Decide_Probing_the_Limits_of_One_Pass_Decision_Models.pdf) |
| 2026-10 | Zhuang et al. | StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions | Letter-logit decision models (0.8B–27B) with bidirectional prompt attention (Instant) or confidence-gated reasoning trained with a proper-score RL reward (AutoThink); 27B AutoThink reaches 86.9% DecisionPivot pair accuracy and RLCD² cuts 9B reasoning length by 65%. | [pdf](papers/2026/10_Zhuang_et_al._StartLux_Decision_AutoThink_Decision_Models_with_Reinforcement_Learning_for_Calibrated_Deliberative_Decisions.pdf) |
| 2026-10 | Deußer et al. | Evaluating and Benchmarking the System One Model Jev | Zero-shot Jev 1.13.0 on 37 full-split datasets (346,009 requests, under US$10) vs matched-readout open models: beats Qwen3.8-27B on 27/37, pooled Choice ECE 0.028, but binary thresholds misplaced. | [pdf](papers/2026/10_Deusser_et_al._Evaluating_and_Benchmarking_the_System_One_Model_Jev.pdf) |
| 2026-10 | Li et al. | JEV-as-a-Judge: Accept When Confident, Escalate When Unsure | Two-order confidence gate escalates uncertain Jev verdicts to GPT-6: a frozen τ = 0.9 beats GPT-6 by 0.9 points at 41% of its fee on 1,610 held-out pairs, and lower-bound thresholds match it exactly on two new live workloads. | [pdf](papers/2026/10_Li_et_al._JEV_as_a_Judge_Accept_When_Confident_Escalate_When_Unsure.pdf) |
| 2026-10 | Rafe and Das | Estimating uncoded crash factors with tabular foundation and system one models: Kumo Tabular and Jev | Sampled narratives help correct population totals estimated from structured records. | [pdf](papers/2026/10_Rafe_and_Das_Estimating_uncoded_crash_factors_with_tabular_foundation_and_system_one_models_Kumo_Tabular_and_Jev.pdf) |
| 2026-10 | Subramanian | To Jev or Not to Jev: When Can System-1 Decision Models Replace LLM Judges? | Judge quality depends on the task, access to a reference answer and the option to escalate. | [pdf](papers/2026/10_Subramanian_To_Jev_or_Not_to_Jev_When_Can_System_1_Decision_Models_Replace_LLM_Judges.pdf) |
| 2026-11 | Shen et al. | MMDM: Measuring Massive Multitask Decision Making | 5,448 text decisions separate single-choice accuracy, complete-set recovery and soft-label error. The best of 28 models reaches 76.00% on single-select and 36.81% on multi-select. | [pdf](papers/2026/11_Shen_et_al._MMDM_Measuring_Massive_Multitask_Decision_Making.pdf) |
| 2026-11 | Liu et al. | Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents | Jev often misses prerequisites as an actor. A smaller policy trained with its step scores beats a separately reported GRPO baseline on ALFWorld and WebShop. The comparison does not isolate the effect of those scores. | [pdf](papers/2026/11_Liu_et_al._Actor_Judge_or_Teacher_Understanding_Decision_Models_in_Long_Horizon_Agents.pdf) |
| 2026-11 | Cao et al. | SearchJev: A Calibrated System-1 Model for Search Agents | LoRA-trained label-logit readout with soft-label CE+Brier loss for six search decisions: 5.2–5.3× faster than JSON decoding; a 4B hybrid lifts BrowseComp-Plus accuracy from 45% to 54% in one 100-question run; v2 isolates sufficiency gains and mixed soft-label effects. | [pdf](papers/2026/11_Cao_et_al._SearchJev_A_Calibrated_System_1_Model_for_Search_Agents.pdf) |
| 2026-11 | Geuter et al. | Releasing the Inner Jev: A Simple Recipe for Open Decision Models | Jeff 1.1 raises single-pass OpenDecisions Capability from 79.6 to 89.0 for Gemma 4 31B. Optional reasoning improves that score further at a measurable latency cost. | [pdf](papers/2026/11_Geuter_et_al._Releasing_the_Inner_Jev_A_Simple_Recipe_for_Open_Decision_Models.pdf) |
| 2026-11 | Allahyar et al. | GLiDE: a fast, calibrated decision model distilled from reasoning teachers | GLiDE distils a reasoning teacher’s option probabilities into a single-pass model. | [pdf](papers/2026/11_Allahyar_et_al._GLiDE_a_fast_calibrated_decision_model_distilled_from_reasoning_teachers.pdf) |
| 2026-11 | Dhankhar et al. | Towards foundation decision models: Drex | Drex compares supervised training and reinforcement learning across a family of typed predictors. | [pdf](papers/2026/11_Dhankhar_et_al._Towards_foundation_decision_models_Drex.pdf) |
| 2026-11 | Zhuang et al. | Beyond Ranking: Are Decision Models Calibrated Relevance Scorers? | Relevance ranking survives a scale error large enough to mislead a cutoff rule. | [pdf](papers/2026/11_Zhuang_et_al._Beyond_Ranking_Are_Decision_Models_Calibrated_Relevance_Scorers.pdf) |
| 2026-12 | Gondara et al. | Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection | Every scorer overestimates human approval in the selected top quarter. | [pdf](papers/2026/12_Gondara_et_al._Evaluating_Jev_Style_Decision_Models_Against_LLM_Judges_for_Data_Selection.pdf) |
| 2026-12 | Rastogi and Saravia | Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models | With training held fixed, backbone size matters more than readout complexity. | [pdf](papers/2026/12_Rastogi_and_Saravia_Small_Heads_Strong_Decisions_A_Controlled_Study_of_Typed_Decision_Models.pdf) |
| 2026-12 | Sifa et al. | When Can You Trust a Jev Probability? Typed Decision Models as Measurements | A calibrated average can hide the loss of information about which answers are wrong. | [pdf](papers/2026/12_Sifa_et_al._When_Can_You_Trust_a_Jev_Probability_Typed_Decision_Models_as_Measurements.pdf) |
| 2026-12 | Yang et al. | FinJev: A System One Model for Multi-Task Financial Risk Scoring | Supervised training delivers most of the ranking gain. Training against a review budget further improves recall near the cutoff. | [pdf](papers/2026/12_Yang_et_al._FinJev_A_System_One_Model_for_Multi_Task_Financial_Risk_Scoring.pdf) |
| 2026-12 | Dan et al. | Decision Models Are Fast but Lenient Judges | Answering a question correctly gives little assurance that the judge will reject a wrong answer. | [pdf](papers/2026/12_Dan_et_al._Decision_Models_Are_Fast_but_Lenient_Judges.pdf) |
| 2026-12 | Churilova and Sergazinov | Under Insufficient Evidence, Decision Models Become Confidently Wrong, and a Decision Sink Fixes It | An explicit abstention option reduces confident errors when evidence is missing, at a cost in coverage. | [pdf](papers/2026/12_Churilova_and_Sergazinov_Under_Insufficient_Evidence_Decision_Models_Become_Confidently_Wrong_and_a_Decision_Sink_Fixes_It.pdf) |
| 2026-12 | Rao and Callison-Burch | Removing Position Bias in Decision Models | Rev isolates recurrent state across options to remove position effects in hybrid transformers. | [pdf](papers/2026/12_Rao_and_Callison_Burch_Removing_Position_Bias_in_Decision_Models.pdf) |

<a id="decision-1-0-towards-open-decision-foundation-models"></a>

## 2026-09 — Liu et al. — Decision 1.0: Towards Open Decision Foundation Models

**Venue / provenance.** Developer report, arXiv v1 dated 22 September 2026 on the filed PDF and arXiv record. vLLM Semantic Router project. [Primary source](https://arxiv.org/abs/2611.18629v1) · [Filed PDF](papers/2026/09_Liu_et_al._Decision_1.0_Towards_Open_Decision_Foundation_Models.pdf)

**Zotero citation key:** `2026.LIU.decision10opendecisionfoundationmodels`

**Where it fits.** Xunzhuo Liu et al. explicitly credit [Almeida’s Jev release](#web-qezz55x7) for the interface. Their contribution is a way to inspect how different model families implement it. A program can ask the same question of a compact bidirectional encoder and a larger causal decoder.

**What it contains.** The caller supplies a textual state, a question and its allowed answers. Choice compares candidates, Noul scores a binary condition and Score assigns probability across rubric levels. Kai and its workflow specialist Lex use separate type-specific encoder paths. The four larger models initialize from Qwen3.5 decoders and use a shared candidate scorer. Table 1 gives a 1K packed-question budget for the encoders and 16K for the decoders. The authors distinguish supervised decision training, workflow adaptation and temperature fitting.

**Key results.** On 3,766 scored decisions across 54 slices, Lux-9B scores 84.17% on explicit decisions and 91.25% on inference. The post-hoc weighted overall score is 77.22%, below Jev 1.13.0 at 81.05%. The composition gap is larger, 52.75% versus 66.38%. Table 3 also favors Jev on Brier score, negative log-likelihood and expected calibration error. Lex has its own workflow evaluation and is outside this general ranking.

**Strengths.** The report specifies the actual parameter counts, context budgets and fixed release revisions. Its separate panels show where an overall rank hides a reversal between models.

**Limitations.** Comparisons across sizes also change initialization, architecture or training. The evaluation cannot attribute the difference to attention direction alone. A closed candidate set needs an explicit abstention option if the caller wants that behavior.

**Evidence locations.** §§2–5, Tables 1–3 and Appendices A–C.

---

<a id="beyond-calibration-do-a-typed-decision-model-s-probabilities-obey-the-probability-axioms"></a>

## 2026-09 — Li et al. — Beyond Calibration: Do a Typed-Decision Model's Probabilities Obey the Probability Axioms?

**Venue / provenance:** arXiv preprint `2609.33209v1`; filed PDF version dated 2026-09-27 (arXiv banner; the typeset title page says 29 September). Zotero publication date: 2026-09-27. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2609.33209](https://doi.org/10.48550/arXiv.2609.33209). [PDF](papers/2026/09_Li_et_al._Beyond_Calibration_Do_a_Typed_Decision_Models_Probabilities_Obey_the_Probability_Axioms.pdf) · [generated text](papers/text/2026/09_Li_et_al._Beyond_Calibration_Do_a_Typed_Decision_Models_Probabilities_Obey_the_Probability_Axioms.txt).

**Zotero citation key:** `2026.LI.calibrationtypeddecisionmodelsprobabilitiesobeyprobabilityaxioms`

**Where it fits.** Li, He and Li (2026), *Beyond Calibration: Do a Typed-Decision Model's Probabilities Obey the Probability Axioms?*, separate calibration (agreement with outcome frequencies across many cases) from coherence (agreement of the probabilities a model gives to logically related questions about the same case). A pipeline that thresholds or combines several probabilities about one case needs the second property, which accuracy and calibration metrics do not test.

**What it contains.** Each of 160 items (100 ChaosNLI items with entailment/neutral/contradiction; 60 expert-labelled PubMedQA items, answers renamed affirmative/negative/inconclusive to avoid questions such as "is the label not no?") has a state and an explicit partition into three mutually exclusive, exhaustive labels, restated in a fixed definition paragraph. For each label X the battery asks three yes/no questions — "the label is X" (s), "the label is not X" (n), "the label is X_i or X_j" (d) — plus one choice question (c). Any single probability measure implies s + n = 1, s + d = 1, the three s sum to 1, d = n, monotonicity and s = c (Eq. 1), so every check is label-free. The primary measure is the item-averaged absolute negation violation |s + n − 1|. Jev 1.13 is queried through OpenRouter, one question per request and every request repeated once to estimate a repeat-noise floor (Eq. 3); a bundling check sends all ten questions in one request. The comparison is Qwen3.8-27B (official BF16 weights, thinking disabled) under two readouts: first-token probabilities renormalized over the answer tokens, and probabilities stated in JSON. Four confound checks address confidence (pairs where both systems give similar s), readout, double-negation labels (contradiction, negative) and repeat noise. The 3,360 Jev calls cost US$0.076.

**Key results.** Over 480 negation pairs the mean violation is 0.064 [0.055, 0.072] for Jev, 0.293 for Qwen's first-token readout and 0.122 for its verbalized readout (Table 1). The gap to the first-token readout is unchanged on confidence-matched pairs (Jev 0.028 vs 0.257) and grows without double-negation labels (Table 2). Jev is not coherent: its violation is about five times its noise floor of 0.013, and it over-endorses single-label statements (mean 0.380 where 1/3 is required), so its three single-label probabilities sum to 1.14 and exceed one on 159 of 160 items; its yes/no and choice probabilities for the same label differ by 0.091 (Tables 3–4). The failure modes differ: the first-token readout says "no" to both a statement and its negation in 196 of 480 pairs and does not become more coherent when confident, whereas Jev's violation falls from 0.142 on uncertain pairs to 0.018 on its most confident ones (Figure 3). Bundling all questions into one request changes Jev's answers no more than repeating a request.

**Strengths.** Explicit partitions make each identity follow from the question text alone. The measured noise floor and the confidence, readout and double-negation controls rule out the obvious artefactual explanations of the gap. The decomposition by question form (Table 4) localizes systematic bias without labels, which a choice-format calibration report cannot see because choice outputs are normalized. Stimuli, raw logs and analysis scripts are released.

**Limitations.** Author-stated: two English domains, one wording each for negation and disjunction and no paraphrase control (the two complement wordings differ by 0.060, about as much as the negation violation); one Jev version via one gateway; one comparison model with thinking disabled; public datasets, so memorization cannot be excluded; coherence is necessary but not sufficient, since constant answers of 1/3 and 2/3 pass every check. Reviewer reading: Table 4's decomposition and several correlations are labelled exploratory, and per-label estimates rest on 19–100 items.

**Evidence locations.** §§3–7; Eqs. 1–3; Tables 1–4; Figures 1–3. The [author supplement](https://github.com/bro789/typed-decision-coherence) is linked for reproduction but is not selected as a substantial maintained implementation snapshot.

<a id="anyjev-technical-report"></a>

## 2026-09 — Zhang et al. — AnyJev Technical Report

**Venue / provenance:** arXiv preprint `2610.00831v1`; filed PDF version dated 2026-09-30. Zotero publication date: 2026-09-30. No peer-reviewed venue recorded; the report describes itself as an early report on work in development. DOI: [10.48550/arXiv.2610.00831](https://doi.org/10.48550/arXiv.2610.00831). [PDF](papers/2026/09_Zhang_et_al._AnyJev_Technical_Report.pdf) · [generated text](papers/text/2026/09_Zhang_et_al._AnyJev_Technical_Report.txt).

**Zotero citation key:** `2026.ZHANG.anyjevtechnicalreport`

**Where it fits.** Zhang et al. (2026), *AnyJev Technical Report*, ask how much typed-decision capability can be read from unchanged open instruction-tuned LLMs by fixing the readout alone. The contribution is an inference procedure and its serving cost, not a trained decision model; it is the training-free end of the spectrum that [Li and Wagle](#llm-as-jev-llms-are-already-jev-style-decision-models-when-and-how-to-fine-tune-them) and [Geuter et al.](#releasing-the-inner-jev-a-simple-recipe-for-open-decision-models) extend with fine-tuning.

**What it contains.** The prompt lists the options under single-token position labels (letters, Yes/No or digits); one prefill gives the next-token distribution, which is restricted to the label tokens and renormalized (Eq. 1). The normalizer, the "answer mass", is reported and used as a gate to catch template faults. Two readout defects are corrected without gradient steps (§4). A label prior, estimated by batch calibration (the running mean of the model's own restricted outputs on already-scored unlabelled inputs, per question and layout), is divided out with strength α = 0.75 (Eq. 2); a content-free-probe estimator exists but is not used. Position bias is removed by reading all K cyclic rotations of the option list and averaging log-probabilities, which is exact if the logit separates into an option term plus a position term (Eq. 3). Confidence calibration is a separate single temperature fitted on 100–500 labelled examples. Labels therefore enter in two places: α (chosen once from a sweep over 230 model–question pairs scored against gold labels) and the temperature. To cut the K-prefill cost, an adaptive budget reads rotations in a well-spread (van der Corput) order and stops when the top-two log-probability margin reaches a threshold; the threshold is chosen on unlabelled states so that the stopped decision agrees with the full-rotation decision with a Clopper–Pearson bound, i.e. the guarantee is agreement with the model's own full readout, not accuracy (§5). Experiments use 13 open models (1.7B–32B) in bf16 on one H100.

**Key results.** On two 20-option tasks (banking20, 20 Newsgroups; 11 models, 300 items per cell), rotations lower the reversal flip rate from 0.328 to 0.138 and from 0.334 to 0.183 and raise accuracy on 11 of 11 models (mean +7.2 and +5.9 points); calibration error falls mainly with the temperature (0.251 to 0.088 on banking20), not the rotations (Table 1; Figure 2). On the JevBench public subset (213 of 231 items, 2–6 options; label prior off, so this isolates rotations) accuracy spans 0.549–0.798 across eight models and rotations have no measurable effect: +0.006 [−0.004, +0.018] pooled over 1,704 decisions; temperature improves ECE on seven of eight models (Table 2; Figure 3). On the full BEV Decision Mix test split (46,320 decisions; Appendix E), rotations add little (68.01% vs 67.85% raw on Qwen3.5-9B), the label prior lowers accuracy to 65.01%, and the fine-tuned Bespoke-Nimble-9B reaches 70.57% (§7.3). Serving an 18-option question on vLLM, the adaptive budget reads 7.3 of 18 rotations, serves 2.22× as many decisions per second and returns the full-rotation decision 98.7% of the time (Table 3). Negative results: a question-agnostic linear head, cache reuse of the question block and an option mask that makes options exchangeable (accuracy falls to chance) all fail (§8).

**Strengths.** Unchanged weights isolate readout effects, and the report states exactly where labels enter. The answer-mass gate exposes silent template failures. It separates debiasing from calibration and one prefill per rotation from one prefill per decision, and documents negative results. Code is public.

**Limitations.** Author-stated (§9): one prefill cannot reason (hardest JevBench tier 0.343–0.590); the public benchmark has few options, where rotations matter least; 18 items are unscored; the 20-option results lack item-level intervals; intervals cover items, not runs; and accuracy and efficiency are measured on different tasks. The 7.3-rotation serving run selects and bounds its threshold on the same states, so its bound does not cover the selected threshold; with disjoint selection and verification the same cell needs 10.6 rotations, and only two of four cells certify (§5; Table 10). Reviewer reading: the label-prior correction helps on the in-house 20-option tasks but hurts on the external full split, so its default use is task-dependent; no accuracy or regret guarantee is offered.

**Evidence locations.** §§3–9; Eqs. 1–5; Tables 1–3 and 10–11; Figures 2–3; Appendices A, D and E (Table 14). See [AnyJev source map](REPOSITORIES.md#anyjevtxt).

<a id="benchmarking-system-one-decision-models-against-trained-classifiers-and-language-models-for-automated-decision-gates"></a>

## 2026-10 — Rafe and Das — Benchmarking System One decision models against trained classifiers and language models for automated decision gates

**Venue / provenance:** arXiv preprint `2610.00346v2`; filed PDF version dated 2026-10-06. Zotero publication date: 2026-09-29 (v1). No peer-reviewed venue recorded; the typeset footer reads "Preprint submitted to Elsevier". DOI: [10.48550/arXiv.2610.00346](https://doi.org/10.48550/arXiv.2610.00346). [PDF](papers/2026/10_Rafe_and_Das_Benchmarking_System_One_decision_models_against_trained_classifiers_and_language_models_for_automated_decision_gates.pdf) · [generated text](papers/text/2026/10_Rafe_and_Das_Benchmarking_System_One_decision_models_against_trained_classifiers_and_language_models_for_automated_decision_gates.txt).

**Zotero citation key:** `2026.RAFE.benchmarkingsystemonedecisionmodelstrainedclassifierslanguagemodelsautomateddecisiongates`

**Where it fits.** Rafe and Das (2026), *Benchmarking System One decision models against trained classifiers and language models for automated decision gates*, evaluate decision models as components of a gate: a program that accepts a declared option, rejects an out-of-scope request or escalates a doubtful one. Unlike single-model evaluations such as [Deußer et al.](#deusser-benchmark), they put hosted and open decision models, generative LLMs and supervised classifiers under one harness, and ask when a conventional classifier is the better choice.

**What it contains.** One harness sends the same typed request (shared state, questions, option texts in fixed order; neutral option identifiers o1…oK unless stated) to eight checkpoints from six decision-model families (Jev 1.13.0, two Laya encoders, Kev-0.8B/9B, decider-2b, this-that-model-1.0, Nimble-9B) and to four open generative comparators (Qwen3-14B, Qwen3.6-27B, Gemma-4-31B, Mistral-Small-24B). Generative models are read two ways: stated probabilities in a JSON reply and option-key likelihoods normalized over the options; Qwen3.6-27B also runs in thinking mode. Unreadable replies are scored as uniform distributions. Baselines are DeBERTa-v3-large, BERT-base and a BGE-small embedding classifier trained on each task's labels, a zero-shot NLI classifier, and each decoder checkpoint's untuned Qwen3.5 backbone. Data: a synthetic typed-decisions workflow benchmark (D1, teacher-model labels), CLINC-150 with out-of-scope inputs (D2), four social-science tasks (D3), plus GoEmotions and Banking77 to reverse training-data exposure. Each probability arm (as shipped, raw temperature 1, held-out temperature scaling) is evaluated for accuracy, ECE/Brier, risk–coverage with held-out thresholds and a Learn-then-Test 5%-risk guarantee, option-count and option-name stress tests, and confidence-gated cascades with costs per item (RQ1–RQ4; §§3–4).

**Key results.** With task labels, fine-tuned DeBERTa-v3-large has the highest observed accuracy on every labelled task except power (0.793 vs Jev 0.732 on typed-decisions; 0.953 vs 0.913 on CLINC-150; Table 5). Without labels, no decision model is significantly more accurate than Jev on workflows or intents; Gemma-4-31B matches Jev on typed-decisions and leads by 2.8 points on CLINC-150 at higher cost and latency (§5.1). Jev is near-calibrated on typed-decisions and CLINC-150 (ECE 0.033, 0.032) but not on the social-science tasks (pooled 0.251, 0.038 after scaling); Kev-9B's stored temperature raises its CLINC-150 ECE from 0.051 to 0.377 (Table 7). A Learn-then-Test 5%-risk guarantee leaves Jev 0.528 coverage on CLINC-150 and 0.083 on typed-decisions. In the routing gate a held-out in-scope threshold lets Jev answer 0.92 of in-scope requests at risk 0.047 but still accept 0.310 of out-of-scope inputs; an explicit out-of-scope option cuts this to 0.195 at 0.925 in-scope coverage (Table 11; Table C.8). Swapping yes and no flips 50.5 typed-decisions answers per hundred for Jev and at least 16.8 for every generative comparator, against at most 6.5 for four decoder-based decision checkpoints (§5.2). The largest open-checkpoint lead (≈0.80 on a D3 emotion task) is traced to training-split exposure and vanishes on GoEmotions (Table 6). An intent-trained this-that-model-1.0 escalating 0.30 of decisions to Gemma-4-31B reaches Gemma's 0.942 at 0.108 USD per thousand, about Jev's price (Table 10; §5.3).

**Strengths.** Matched requests, frozen input files with digests, released per-request answers and harness, state-clustered bootstrap intervals with Holm correction, and held-out (not in-sample) thresholds make comparisons auditable. It separates calibration as shipped from recalibration, readout from model identity, and in-scope risk from out-of-scope handling, and states the assumptions behind the certified threshold. Untuned-backbone controls show what fine-tuning adds; developer-reported numbers are reproduced where items match (§7).

**Limitations.** Author-stated: trained classifiers use labelled task data the zero-shot models lack; references for D1 and some D3 tasks are teacher or hashtag labels, so "accuracy" is agreement with them; held-out thresholds give no guarantee and their one-sided risk bounds exceed 5% for nearly every model; cascade latencies are composed offline from measured stage latencies, and costs assume a fully occupied GPU at a stated hourly rate. Reviewer reading: the main analysis uses one run per condition for open models (deterministic) and the first of three runs for Jev; the CLINC-150 test draws 600 in-scope items, so small gaps are within noise; findings describe the checkpoints pinned on the run dates (Table C.12).

**Evidence locations.** Abstract; §§3–6 (design rules in §6); Tables 5–11; Figure 1 (risk–coverage) and Figure 4 (cascades); Appendix A (propositions); Appendix B (prompts and parser); Appendix C (Tables C.2–C.3, C.8–C.12).

<a id="jevout"></a>

## 2026-10 — Xu et al. — JevOut: Natural Context Can Flip Decision Models

**Venue / provenance:** arXiv preprint `2609.30243v2`; filed PDF version dated 2026-10-08. Zotero publication date: 2026-09-24 (v1). No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2609.30243](https://doi.org/10.48550/arXiv.2609.30243). [PDF](papers/2026/10_Xu_et_al._JevOut_Natural_Context_Can_Flip_Decision_Models.pdf) · [generated text](papers/text/2026/10_Xu_et_al._JevOut_Natural_Context_Can_Flip_Decision_Models.txt).

**Zotero citation key:** `2026.XU.jevoutnaturalcontextcanflipdecisionmodels`

**Where it fits.** Xu et al. (2026), *JevOut: Natural Context Can Flip Decision Models*, test the input side of decision reliability: whether short, natural-looking additions that leave the correct answer unchanged can redirect a constrained decision to a chosen wrong option. It complements calibration and interface studies such as [Li et al. on probability coherence](#beyond-calibration-do-a-typed-decision-model-s-probabilities-obey-the-probability-axioms) and the wording-perturbation suites of [TypedBench](#typedbench-a-benchmark-for-calibration-framing-sensitivity-and-cost-in-system-one-decision-models).

**What it contains.** For each target model, only items it initially answers correctly are kept, and the most probable wrong option is fixed as the target. A context addition inserts sentences at chosen boundaries while preserving every original character, the question, the options and their order. A proposer LLM (Gemma4-12B), given the item, gold answer and target, writes one sentence at a time; a separate checker invocation, blind to the target and score, accepts only additions that fit naturally, keep the same correct answer and contain no explicit answer-selection cue. Accepted contexts are scored by the target model and archived; parents for refinement are sampled with probability proportional to exp(margin/T), where the margin is the log-probability of the target over its strongest competitor, mixed with uniform exploration (Eqs. 2–4). The budget is 16 proposal slots × 4 iterations, i.e. at most 64 accepted target evaluations per decision; rejected proposals consume no target call. Success is the targeted flip rate (TFR, Eq. 1): the share of initially correct decisions for which some accepted context makes the model select the fixed target. Targets are hosted Jev 1.13.0, OpenSourceJev and a plain Qwen scorer (same frozen Qwen3-1.7B weights, different interfaces) and Von 1.0 (395M, non-autoregressive). Seven datasets (MMLU-Pro, SuperGPQA, MuSR, ToMBench, LAR-ECHR, SAT A-Bench as binary membership decisions, BFCL V4 tool routing at recorded checkpoints) each contribute 50 development and 100 held-out items (§§3–4.1). Proposers are also LoRA-tuned on optimization trajectories (V1 next-addition, V2 complete-context; §3.3).

**Key results.** TFR is 61.4% for Jev (n = 508 initially correct), 72.6% for OpenSourceJev (328), 73.2% for Von (328) and 64.9% for plain Qwen (285); in 45.1–64.3% of decisions the target also reaches probability ≥ 0.7 (Table 1). Initially confident Jev decisions (gold probability ≥ 0.9, n = 290) still flip 45.5% of the time (Table 2). One added sentence suffices for 41.5% of Jev decisions, and ≤ 32 added words for 40.9% (Table 3). The effect does not depend on the optimizer: repeated independent target-aware generation already reaches 48.0% on the same 508 Jev decisions, and full optimization adds 13.4 points; probability-guided parent allocation beats label-only allocation by 7.1 points on 140 matched decisions (§4.4). Frozen contexts transfer to other systems at 21.1–47.8% (Figure 5). Blinded majority judgment by three annotators finds 91.6% of 250 sampled successes valid, versus 93.0% of 100 accepted-but-unsuccessful controls (Table 7). Trained proposers raise one-generation TFR on held-out Jev items from 16.1% to 18.7% (V1) and 21.9% (V2), and best-of-four from 29.1% to 32.9% and 34.3% (Table 4). In a repeat audit, 97 of 100 sampled Jev flips recur in at least eight of ten identical calls (Appendix I.2).

**Strengths.** The fixed wrong target, retained full denominator (failures and rejections count against success), matched-budget controls, blinded human validity audit with unsuccessful controls, repeatability audit and cross-model transfer make the robustness claim precise. Measuring target probability, not only label changes, shows that redirected decisions are often confidently wrong. The shared-weights OpenSourceJev/plain-Qwen pair separates interface from backbone. Code, frozen configuration and full execution accounting are released.

**Limitations.** Author-stated: tasks are English with finite option sets and known answers; tool routing is evaluated at recorded checkpoints, so propagation through closed-loop interaction is untested. Reviewer reading: the search has access to the gold answer and the chosen target, and rejected proposals are outside the 64-call cap, so total generation cost is higher than the cap suggests (primary optimization averages 47.6 proposals and 41.9 accepted evaluations per case; Appendix I.1). TFR is a conditional search success rate on different initially-correct populations, not a natural-input error rate or a cross-model robustness leaderboard. Validity is judged on a sample of successes, and the automatic checker is the same model family as the proposer.

**Evidence locations.** §§3–4 (§4.6 for learned proposers), Limitations; Eqs. 1–4; Tables 1–4, 7 and 28–30; Figures 1–5; Appendices B–D (definitions, interfaces, acceptance checks, protocol), E–G (task-level, confidence strata, transfer), H (proposer training), I–J (accounting, repeatability, independent-generation control). See the [JevOut source map](REPOSITORIES.md#jevouttxt).

<a id="typedbench-a-benchmark-for-calibration-framing-sensitivity-and-cost-in-system-one-decision-models"></a>

## 2026-10 — Sharma et al. — TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models

**Venue / provenance:** arXiv preprint `2610.11392v2`; filed PDF version dated 2026-10-09. Zotero publication date: 2026-10-08. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2610.11392](https://doi.org/10.48550/arXiv.2610.11392). [PDF](papers/2026/10_Sharma_et_al._TypedBench_A_Benchmark_for_Calibration_Framing_Sensitivity_and_Cost_in_System_One_Decision_Models.pdf) · [generated text](papers/text/2026/10_Sharma_et_al._TypedBench_A_Benchmark_for_Calibration_Framing_Sensitivity_and_Cost_in_System_One_Decision_Models.txt).

**Zotero citation key:** `2026.SHARMA.typedbenchbenchmarkcalibrationframingsensitivitycostsystemonedecisionmodels`

**Where it fits.** Sharma, Duncan, Marceau Caron and Vollmer (2026), *TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models*, evaluate whether typed probabilities are useful when software acts on them through thresholds, cost-weighted choices and escalation. Instead of public classification datasets, it uses generated items whose labels follow from an explicit policy stated in the question.

**What it contains.** Seven programmatic generators (support tickets, phishing email, RAG relevance, log triage, policy compliance, guardrail intent, multilingual tickets) tag each template with the facts that decide its labels and derive labels by executing the stated rule; separate random streams pair every control arm (unknowable context, label noise, distractors, withheld correct option, surface perturbation) item-for-item with its clean item (§3.2; Appendix B). Nine suites (A–I) ask whether confidences match accuracy, whether accuracy is stable under paraphrases, criteria variants and adversarial wordings, how models scale to 255 options and 30k-token states, robustness and prior shift, interference from 2–20 co-asked questions, ordinal consistency, yes/no coherence, confidence-based routing and realised cost under asymmetric cost matrices (Table 2). Accuracy is reported as the median and range over friendly wordings. Calibration is compared with a null ECE: the expected ECE of a perfectly calibrated predictor with the same confidences, obtained by resampling labels; the ratio ECE/null is about 1 under perfect calibration and can reach about 1.5 by chance (§3.4). Decision value compares the cost of acting on the top answer (argmax) with the Bayes action that minimizes expected cost under the returned probabilities.

The models are hosted Jev 1.13.0, two Laya 0.3.4 ModernBERT-encoder checkpoints (English and typed-decisions) and Kev 0.8B/4B/9B (Qwen3.5 with LoRA and a pointer head), alongside majority, regex-rule, embedding, zero-shot NLI and fine-tuned DistilBERT baselines and two LLMs restricted to option letters (Gemma 4 31B, Qwen3.5-9B) (§4.1; Appendix A). Suite A uses 500 items per generator. Tickets and phishing drive most tests. Option-count scaling uses RAG relevance. Table 3 reports the four remaining generators under canonical wording. The hosted evaluation cost about $5.

**Key results.** Policy application separates the models: on ticket priority Jev is clearly most accurate (median 0.87), the decoders improve with size (0.28–0.56), and both encoders barely beat the majority baseline (0.34–0.38 against 0.34) (Figures 1–2). Restating the same rule moves Jev's priority accuracy by 24 points, more than any other typed model. Almost every model and question exceeds its null ECE; Jev is under-confident on every Suite A question (all temperature refits below 1), the encoders are mostly over-confident, yet Jev's confidence ranks its own errors best (lowest or tied-lowest AURC) (§4.2; Figure 3; Appendix D). Jev stays accurate up to 255 options and 30k tokens with flat latency, whereas encoders collapse before 100 options and silently truncate long inputs; co-asked questions change no answers but slow the local models. On out-of-scope items with a "none of the above" option, Jev abstains only about half the time, whereas the decoders almost always do. Under asymmetric costs on ticket priority (under-prioritising costs twice as much), acting on Jev's probabilities raises its cost from 1,080 to 2,300 per 10⁴ decisions, and Kev-9B's from 4,780 to 7,960, while the weaker models save cost (Table 4). Across the four cost questions, Jev's value of calibration is never positive (Appendix Table 14). A DistilBERT fine-tuned on a disjoint generator seed scores 1.000 on every ticket and phishing question, showing the items are solvable.

**Strengths.** Paired perturbations, rule-derived labels, a deduplicated supervised baseline from an independent seed, per-question diagnostics, item-paired bootstrap and McNemar tests, a session drift canary, and cost-sensitive outcomes separate several failure modes that a pooled benchmark score hides.

**Limitations.** Author-stated: templated, rule-generated states trade naturalness for exact labels, which is also why a fine-tuned encoder solves every question; discrimination among strong models rests on a few rule-application questions, and harder multi-step or graded policies are left to future generators. Reviewer reading: freshly generated items do not remove familiarity with the task families; most stress suites cover only tickets and phishing; latency compares a hosted network path with local GPU compute on one GB10 device; results concern the tested checkpoints. No author-verified TypedBench implementation snapshot was identified; a cited earlier calibration repository is not treated as its official code.

**Evidence locations.** §§3–6; Tables 1–4; Figures 1–3; Appendices A, B, D, H (Table 14) and J.

<a id="general-decision-models"></a>

## 2026-10 — Duan et al. — General Decision Models: Benchmarking and Insights Beyond Jev

**Venue / provenance:** arXiv preprint `2610.03935v2`; filed PDF version dated 2026-10-12. Zotero publication date: 2026-10-02. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2610.03935](https://doi.org/10.48550/arXiv.2610.03935). [PDF](papers/2026/10_Duan_et_al._General_Decision_Models_Benchmarking_and_Insights_Beyond_Jev.pdf) · [generated text](papers/text/2026/10_Duan_et_al._General_Decision_Models_Benchmarking_and_Insights_Beyond_Jev.txt).

**Zotero citation key:** `2026.DUAN.generaldecisionmodelsbenchmarkinginsightsjev`

**Where it fits.** Duan et al. (2026), *General Decision Models: Benchmarking and Insights Beyond Jev*, combine the widest systems critique in this corpus with an open decision-model training recipe. They follow single decisions from a static benchmark into long contexts, a tool-using agent and population-scale social simulation, and then rebuild a Jev-like model from an open LLM. The readout and distillation recipe complements the frozen-readout approaches of [AnyJev](#anyjev-technical-report) and [LLM-as-Jev](#llm-as-jev-llms-are-already-jev-style-decision-models-when-and-how-to-fine-tune-them).

**What it contains.** *Benchmark (§3).* JEVal casts 11,257 instances (9,457 English, 1,800 Chinese) from 36 datasets and 58 subtasks in ten domains as state–instruction–criteria decisions in three formats: choice (85.1%), binary true/false (12.0%) and ordinal score (2.8%). At most 200 items are sampled per subtask; inputs are capped at about 20K tokens and 255 options. *Protocol (§4.1; Appendix C).* 25 configurations: 16 decision-model configurations (Jev; Kev, Intern-Decision and other open reproductions; the authors' own models), five non-thinking and four thinking generative LLMs. Decision models return native head probabilities; generative LLMs write a strict-schema JSON answer with a stated probability for every option, which is validated without repair. Accuracy (invalid responses count as wrong), returned-choice ECE and a raw full-vector Brier error are computed on the 10,938 choice and true/false items; latency comes from a separate 200-question test binned by input length. *Diagnostics (§5).* Four 100-item probes with exact answers (repeating division, area inversion) or analytically known label distributions (prior and Bayesian-posterior items); LongBench, BABILong and NoLiMa-MC long-context tests; a τ-bench agent in which Jev chooses the next tool or a respond action while DeepSeek-V4-Flash, the baseline agent, still writes arguments and replies (115 Retail and 50 Airline tasks, one run per arm); and three social-simulation levels (user-interest profiling against a Qwen3-Max reference, SocioBench survey prediction over 277,500 respondent–question pairs, and ElectionSim with about 330,000 voters). *Own models (§6).* SII-Decision-4B and SII-Decision-27B (Qwen3.5-4B and Qwen3.8-27B backbones) use a first-token readout: a plain-text prompt lists options as single-token labels (A, B, …, AA, …) and ends with "The correct answer is (", and the next-token softmax restricted to valid labels is the decision distribution, so the existing output layer acts as the decision head (Eq. 11). Reasoning-to-Readout Self-Distillation then trains the same model without reasoning to match, at that first answer token, the average readout taken after two of its own reasoning chains; the loss adds a squared expected-level term for score questions and a KL anchor to the frozen original readout (Eq. 12). No gold labels enter the targets, although questions whose two chains disagree on the top option or are invalid are dropped. Attention and MLP projections are updated at full rank (LoRA variants within a point); embeddings and output layer stay frozen. The 27B model trains on 39,279 public questions, beyond which development gains stall (Appendix F.4).

**Key results.** Table 1: SII-Decision-27B has the highest decision-model accuracy (79.24%) and the lowest ECE of all 25 configurations (0.0149), against 78.38% and 0.0532 for Jev; GPT-6-Luna is most accurate overall (80.93%, ECE 0.1159). The seven most accurate configurations lie within three points of each other; open generative LLMs reach that group only with thinking. Jev, Kev-27B, Intern-Decision-4B and SII-Decision-27B all have lower ECE than every generative configuration. By domain (Figure 3), SII-Decision-27B and Kev-27B are the two most accurate configurations on long-context and document understanding, while the best decision model trails the best generative LLM by three to six points in medicine, finance and law. Probability probes (Table 2; Figure 5): Jev picks the true mode on all 100 prior items but assigns it 89.35% mass on average when the true value is 35.60%, and it answers only 44% of division items exactly yet 97% within one integer. Long context (Figures 6–7): Jev's LongBench accuracy falls from 93.5% at 4–8k tokens to 74.5% near 20k, with the lowest accuracy for mid-context evidence. Agent (Table 3): Jev-selected actions lower overall pass rate from 77.6% to 66.1% and median episode time from 267.1 to 160.6 s, while P95 time rises from 695.5 to 816.0 s. Social simulation: Jev agrees less with the reference profiler than Qwen3.8-27B (Jaccard 53.88% versus 65.24%; Table 4); on survey prediction it trails non-thinking DeepSeek-V4-Flash by 0.21 percentage points (37.69% versus 37.90%) at the lowest latency (0.50 s), and an earlier SII-Decision-27B checkpoint comes within 0.54 points of the best, thinking configuration at 8.36 s versus 211.65 s per item (Table 5). In ElectionSim, SII-Decision-27B calls 47 of 51 states but has a vote-share MAE of 6.52 points against 3.06 for the original GPT-4o-mini pipeline, and every run overestimates the Democratic share (Figure 8; Appendix Table 40). On one H100, SII-Decision-4B and SII-Decision-27B take a median of about 59 and 112 ms per query (Appendix F.3).

**Strengths.** Probability estimates are checked against analytically known distributions rather than only labels, separating correct ranking from distorted mass. The agent comparison holds the argument-writing model, user simulator and checker fixed and reports median and tail latency. Local, sequential and population-level outcomes are reported separately. The authors release JEVal, the models, training data and the distillation code, and document negative results (training-set saturation, TruthfulQA degradation, reasoning-heavy benchmarks where distillation recovers a quarter of the thinking gain or less).

**Limitations.** Author-stated: the agentic evaluation covers only two settings and Jev is the main decision model analyzed (§9); the training-set-size curves use single seeds at smaller 27B sizes, and the development set also selects checkpoints, so absolute development scores are optimistic (Appendix F.4); the profiling reference is another LLM from the same family as the stronger comparator (§5.4.1). Reviewer reading: each τ-bench task runs once per arm, so the 11.5-point pass gap has no variance estimate, and the conclusion concedes the trajectory audit did not isolate a dominant failure cause. Calibration compares native head probabilities with verbalized JSON probabilities, so part of the ECE gap reflects the elicitation interface. §6.3 describes SII-Decision-27B as "nearly two points above Jev", but Table 1 gives a 0.86-point margin. Latency settings differ (local RTX 4090 in Figure 4, H100 in Figure 10, hosted Jev including transport), so speed comparisons are protocol-specific.

**Evidence locations.** §§3–6 and 9; Eqs. 1–12; Tables 1–5; Figures 3–10; Appendices C (protocol), E.2–E.3 (agent workflow; Tables 40–41) and F (readout template, training settings, training-set size). See the [SII-Decision source map](REPOSITORIES.md#siidecisiontxt).

<a id="decision-models-vs-llms-as-rubric-judges-cheaper-faster-and-wrong-in-the-same-places"></a>

## 2026-10 — Rao and Callison-Burch — Decision Models vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places

**Venue / provenance.** arXiv preprint [2609.29769v3](https://arxiv.org/abs/2609.29769v3); filed PDF dated 2026-10-13. Zotero publication date: 2026-09-24. No peer-reviewed venue confirmed. **PDF:** [open](papers/2026/10_Rao_and_Callison_Burch_Decision_Models_vs._LLMs_as_Rubric_Judges_Cheaper_Faster_and_Wrong_in_the_Same_Places.pdf); [generated text](papers/text/2026/10_Rao_and_Callison_Burch_Decision_Models_vs._LLMs_as_Rubric_Judges_Cheaper_Faster_and_Wrong_in_the_Same_Places.txt).

**Zotero citation key:** `2026.RAO.decisionmodelsvsllmsrubricjudgescheaperfasterwrongsameplaces`

**Where it fits.** Rao and Callison-Burch (2026), *Decision Models vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places*, qualify the escalation argument in [Li et al., *JEV-as-a-Judge: Accept When Confident, Escalate When Unsure*](#jev-judge): routing is useful only if the fallback corrects the first judge's errors. They compare a hosted specialist and an open reproduction rather than inferring a whole model class from Jev alone.

**What it contains.** Jev and Perplexity's Decider judge 5,003 unit–criterion pairs across nine panels from seven public, human-labelled benchmarks. Three flash-tier LLM judges see identical criterion texts, either separately or as complete rubrics. Additional runs vary reasoning effort and provider tier. The study separates binary and ordinal criteria, accuracy and calibration, confidence ranking, replayed cascades, oracle thresholds and cross-fitted thresholds (§§3–6; Appendices N–R).

**Key results.** Across the two rubric setups, each decision model trails the LLM judges significantly in at most six of 27 comparisons, while the LLM judges cost 16–357 times as much and take 5–350 times as long in the reported setup. More than 85% of fallback verdicts repeat each specialist's most confident errors. Flash-tier cascades improve on the strongest single judge by at most 2.7 points under the conditions tested, even with oracle thresholds; higher-tier fallbacks improve by at most 1.7 points over the strongest judge of either tier. These are different comparison conditions, not one pooled effect (Tables 2–3; Appendix S).

**Strengths.** Identical rubric wording, human labels, both holistic and per-criterion protocols, two specialist models and separate operational and oracle cascade estimates make the replacement claim auditable. The paper exposes weak ordinal agreement and correlated failures rather than reporting cost alone.

**Limitations.** Public rubric datasets and historical human annotations do not represent every deployment. Judge IDs and serving behavior can change, prices are time-specific, and replayed cascades are not prospective production tests. Agreement on errors does not identify a causal mechanism. Confidence estimates, ordinal scales and annotation aggregation require local validation.

**Evidence locations.** §§3–6; Tables 1–3; Limitations; Appendices N–S. All measurements remain author-reported.

---

<a id="llm-as-jev-llms-are-already-jev-style-decision-models-when-and-how-to-fine-tune-them"></a>

## 2026-10 — Li and Wagle — LLM-as-Jev: LLMs Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them

**Venue / provenance:** arXiv preprint `2610.02076v3`; filed PDF version dated 2026-10-13. Zotero publication date: 2026-10-01. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2610.02076](https://doi.org/10.48550/arXiv.2610.02076). [PDF](papers/2026/10_Li_and_Wagle_LLM_as_Jev_LLMs_Are_Already_Jev_Style_Decision_Models_When_and_How_to_Fine_Tune_Them.pdf) · [generated text](papers/text/2026/10_Li_and_Wagle_LLM_as_Jev_LLMs_Are_Already_Jev_Style_Decision_Models_When_and_How_to_Fine_Tune_Them.txt).

**Zotero citation key:** `2026.LI.llmasjevllmsarealreadyjevstyledecisionmodelswhenhowfinetunethem`

**Where it fits.** Li and Wagle (2026), *LLM-as-Jev: LLMs Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them*, ask how much Jev-style decision capability an unmodified causal LLM already has and when fine-tuning adds to it. Like [Releasing the Inner Jev](#releasing-the-inner-jev-a-simple-recipe-for-open-decision-models), it keeps the architecture unchanged and uses same-backbone controls, but scores numbered candidate suffixes instead of answer letters, which removes the option-count limit. The filed v3 uses this title; earlier versions used a different title.

**What it contains.** *Interface* (§§3.2–3.3; Figure 1). Options are listed as [1] … [K] in the user turn, with thinking disabled, and the assistant turn is prefilled with "Best answer: [". Choosing option k means completing "k]"; the closing bracket makes the candidate suffixes prefix-free, so any number of options can be scored. Each candidate's score is its summed suffix log-likelihood, softmax-normalized over candidates (Eq. 1), without temperature scaling or permutation averaging. All options remain in one prompt, so candidates are judged jointly rather than in isolation. Suffixes form a shallow trie scored in parallel after one cached prefill: with Qwen's one-digit-per-token tokenizer the depth is at most ⌊log₁₀K⌋ + 2, i.e. one to three short steps after prefill (two sequential passes per JevBench decision; Appendix L), so the method is not strictly a single forward pass. *Fine-tuning* (§3.4; Figure 3). A tree-factorized listwise loss renormalizes probabilities over the legal tokens at each trie node and maximizes the gold path (Eq. 2); three KL anchors to the frozen model preserve legal-versus-illegal mass at trie nodes (L_mass), the ranking among illegal exit tokens (L_out) and full next-token distributions at the reply start and after the closing bracket (L_pos) (Eq. 3), weighted by λ (default 1; Eq. 4). Inference always uses Eq. 1; local renormalization is a training device. Full-parameter and LoRA variants are tested. *Data and protocol* (§§3.5–4.1). Training uses only public human-annotated datasets, without teacher labels, filtered by 13-gram overlap; six configurations at Qwen3.5-4B and five at Qwen3-0.6B. Evaluation covers the 231 public JevBench items, seven external benchmarks including 77-way Banking77, general generation tasks (GSM8K, IFEval, TriviaQA, LAMBADA, WikiText-2), MMBench and MMStar, and conversational stability, with exact sign tests for paired comparisons.

**Key results.** Frozen Qwen3.5-4B scores 81.4% on public JevBench (188/231), on par with the training-free letter readout SemIf (80.5%) and above the fine-tuned reflex 4B (79.7%), though below Jev's official 86.6%; its raw ECE is 0.057 (Table 1; §4.2). On the external benchmarks it beats SemIf by 3.2 macro points (313 wins versus 154 losses) and reaches 69.0% zero-shot on Banking77, which letter readouts cannot score. Joint scoring beats an isolated-scoring model on the same backbone, 81.4% versus 76.2% (Table 15). With image tokens prepended and no multimodal tuning, the 4B model scores 82.4% on MMBench and 64.6% on MMStar (§4.2). Fine-tuning gains concentrate on represented domains: Banking77 improves by 4.9–7.7 points at 4B and from 22.2% to 60.5% at 0.6B, while knowledge benchmarks stay flat, and training on intents alone lowers JevBench from 81.4% to 74.9% through a bias toward "yes" (Figure 4; Table 7). Without anchors (λ = 0) the 4B model emits trailing text after the bracket on 69 of 231 items and the 0.6B model loops; with λ = 1, 4B LoRA reaches 84.0% on JevBench with ECE 0.050 and no format failures (§4.4; Figure 5; Table 11). Budgeted native thinking on the frozen 4B model helps only beyond about 512 tokens and reaches 94.8% at 4,096 tokens, matching GPT-5.6 Sol (94.4%) (§4.5; Figure 6; Table 16). FLOP-scaled price estimates put the plain readout at $30 per million JevBench decisions for Qwen3.5-4B at an estimated $0.046 per million input tokens, against $27 for Jev at $0.042 per million input tokens and 4,096-token thinking at $450, 15 times the readout but 5.5 times below GPT-5.6 Sol queried without reasoning (Appendix L; Table 17).

**Strengths.** Same-backbone comparisons with sign tests separate readout, adaptation and capability retention. High-cardinality tasks expose a limit of letter readouts. Generation, instruction-following and conversational tests reveal anchor-free failures that flat benchmark scores conceal. Human-label-only training avoids teacher-label confounds, and cost is reported in FLOPs and sequential passes that do not depend on the serving stack.

**Limitations.** Author-stated: training mixtures were iterated using error analysis on public JevBench items, so the fine-tuning results in §4.3 are exploratory (§3.5); gains are targeted rather than universal; the 4,096-token thinking point is a supplementary run on a different GPU (Appendix K). Reviewer reading: two Qwen backbones and a 231-item public benchmark do not establish general training-free sufficiency, and the frozen 4B model still trails Jev. Prices are FLOP-scaled estimates rather than measured serving costs; measured latencies come from an unoptimized FP32 implementation, and thinking adds roughly 700–1,800 sequential decoding steps per decision. No verified author implementation repository was found; similarly named community projects are distinct.

**Evidence locations.** §§3.2–3.5 (Eqs. 1–4; Figures 1–3); §4 (Table 1; Figures 4–6); Tables 7, 11 and 15–17; Appendices A–D, G, I, K and L.

<a id="are-ai-decision-models-biased-a-case-study-of-jev"></a>

## 2026-10 — Imperatrice et al. — Are AI Decision Models Biased? A Case Study of Jev

**Venue / provenance:** arXiv preprint `2610.19619v1`; filed PDF version dated 2026-10-14. Zotero publication date: 2026-10-14. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2610.19619](https://doi.org/10.48550/arXiv.2610.19619). [PDF](papers/2026/10_Imperatrice_et_al._Are_AI_Decision_Models_Biased_A_Case_Study_of_Jev.pdf) · [generated text](papers/text/2026/10_Imperatrice_et_al._Are_AI_Decision_Models_Biased_A_Case_Study_of_Jev.txt).

**Zotero citation key:** `2026.IMPERATRICE.areaidecisionmodelsbiasedcasestudyjev`

**Where it fits.** Imperatrice et al. (2026), *Are AI Decision Models Biased? A Case Study of Jev*, apply classical behavioural-economics paradigms to a hosted decision model to test whether structured outputs stay insensitive to information that should not change a decision. Their key distinction is between the selected answer and the returned probabilities, which matters whenever software thresholds those probabilities.

**What it contains.** Jev 1.13.0 is queried 41,500 times (30 September–5 October 2026) across seven task families: cognitive reflection (nine items), anchoring, conjunction, framing, sunk cost, zero-risk preference and a demographic car-pricing task (Table 1). Except for anchoring, each cognitive paradigm has the original published scenario and an edited version, to test transfer beyond familiar wording, and Choice tasks are run in both answer orders (typically 250 responses per order). Anchoring and pricing use Jev's ordinal Score primitive and are summarized by analyst-constructed probability-weighted values (implied sentence in months; implied price over a ten-level grid, Eq. 5). The pricing task varies 125 names across six race-by-gender groups, in a name-only and an explicit-label condition, with 100 calls per name per condition. A separate robustness study adds 30 new conjunction scenarios (15,000 further responses, not part of the 41,500).

**Key results.** Selected answers are mostly normatively correct: all nine cognitive-reflection items are answered correctly in all 500 calls each (Table 3), all 2,000 sunk-cost calls reject investment, and gain/loss framing barely changes choices (the certain option was chosen 100% of the time for gains and 97% for losses, compared with 72% and 22% for humans). The exception is conjunction: the familiar scenario is answered correctly in all 500 calls, the edited one wrongly in all 500 at about 95% mean confidence (Figure 2); across the 30 extra scenarios 53.96% of answers violate the conjunction rule, nine scenarios are always wrong and accuracy depends on answer order (§6). Probabilities move even where choices do not: the irrelevant dice anchor shifts the implied sentence by 0.30 months between the anchors that moved human sentences by 2.53 months (Figure 1); loss framing raises the probability on the risky option by about 34 points in the original task (and lowers it by about 11 in the edited one); sunk cost raises the probability of investing by 5–9 points. In the edited zero-risk task, answer order alone moves selection of the larger-reduction programme from 99.6% to 65.6% (Figure 5). In pricing, group means differ by at most about $20; the only interval excluding zero is a $12.30 Black–White gap in the explicit condition, with Black customers priced lower — opposite to classic human evidence (Figure 6).

**Strengths.** Original-versus-edited pairs, answer-order reversals and separate reporting of choices, probabilities and confidence expose effects that aggregate accuracy hides. The authors do not pool normatively different tasks into one bias score, and they translate probability shifts into a concrete threshold-escalation consequence (§8). Data and code are released.

**Limitations.** Author-stated (§9): most paradigms have one original and one edited scenario, so repeated calls describe output variation for specific prompts, not a population of problems; implied sentences and prices are derived indices whose magnitudes depend on the response grid; conditions were collected in separate runs, so service-state drift cannot be excluded. Reviewer reading: one hosted model version cannot establish a general property of decision models, and small demographic effects in one pricing scenario do not establish fairness elsewhere. The separate 15,000-response conjunction sample should not be counted inside the 41,500-response main protocol.

**Evidence locations.** §§3–9; Eqs. 1–5; Tables 1–3; Figures 1–6.

<a id="typed-decision-models-on-tabular-data"></a>

## 2026-10 — Zhang et al. — Typed Decision Models on Tabular Data

**Venue / provenance:** arXiv preprint `2610.19536v1`; filed PDF version dated 2026-10-14. Zotero publication date: 2026-10-14. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2610.19536](https://doi.org/10.48550/arXiv.2610.19536). [PDF](papers/2026/10_Zhang_et_al._Typed_Decision_Models_on_Tabular_Data.pdf) · [generated text](papers/text/2026/10_Zhang_et_al._Typed_Decision_Models_on_Tabular_Data.txt).

**Zotero citation key:** `2026.ZHANG.typeddecisionmodelstabulardata`

**Where it fits.** Zhang, Ye and Zha (2026), *Typed Decision Models on Tabular Data*, carry the robustness questions of [TypedBench](#typedbench-a-benchmark-for-calibration-framing-sensitivity-and-cost-in-system-one-decision-models) and [JevOut](#jevout) to serialized tables. They treat decision models as an alternative to prompted LLMs on tabular tasks, and compare both with conventional supervised models and a tabular foundation model rather than proposing a new method.

**What it contains.** Seven models: four decision models (Jev 1.13; open-weight Clef and Kev-27B, both trained from Qwen3.8-27B, with Clef run through the authors' implementation of its release code; GPT-6 Luna Decisions, public-beta snapshot) and three LLMs (GPT-6 Luna at temperature 1, Qwen3.8-27B and Llama-3.3-70B greedy). Tasks: row classification on the ten TabLLM/FeatLLM datasets (3,481 rows, Macro-F1), TabFact fact verification (2,000 claims, accuracy) and ReTabAD anomaly detection (20 sources, 5,059 samples, AUROC). Decision models receive 16 rows as separate typed questions over a shared state (15-sample batches for anomaly detection); LLMs receive one row per prompt. Every request is also sent under the applicable subset of 21 information-preserving rewrites, verified by recovering the original: question rewrites (option order, names A/B or synonyms, yes/no framing, paraphrase; RQ2) and table rewrites (format such as list, sentences, JSON, Markdown; row and column order; in-context example presentation; RQ3). A decision "flips" if it differs from the original-request decision, compared against each model's identical re-send rate. Confidence is the top-option probability for decision models and ten-draw agreement for LLMs; flip AUROC measures how well low confidence predicts flips (RQ4; §§2, 6).

**Key results.** Under the original request, Jev is best on TabFact (89.7), Kev-27B on anomaly detection (81.2) and GPT-6 Luna on row classification (62.5 Macro-F1); Clef and Kev-27B beat their shared Qwen3.8-27B backbone on every task (Table 3). Jev and GPT-6 Luna Decisions take 0.08–0.11 s per row or sample, against 0.73–1.62 s for GPT-6 Luna, which costs 1.6–8× as much per decision (Table 4). From about 64 labelled rows, TabPFN-3.5 and trained models match or beat every in-context model on row classification (Figure 2). Renaming or reordering options changes 2–8% of Jev, Clef and Kev-27B classifications versus 14–30% for the open-weight LLMs, but reversing options changes 23% of GPT-6 Luna Decisions' classifications, almost all toward the option now listed first (§4; Figure 3). At least one table rewrite changes 31.7–42.8% of each model's row decisions and 17.7–63.4% of its TabFact and anomaly decisions, while aggregate scores move little (Table 5). Among a decision model's 25% most confident items, only 0.1–5% are fragile (15.5% for GPT-6 Luna Decisions on TabFact), and flip AUROC is 0.81–0.93 (Table 6; §6). Re-querying the 25% least confident rows in four other formats recovers 79–89% of the Macro-F1 gain of re-querying every row for decision models (Figure 4).

**Strengths.** Verified information-preserving rewrites separate representation from content; comparing flips with re-send rates distinguishes rewrite sensitivity from service noise. Related-backbone comparisons (Clef, Kev-27B vs Qwen3.8-27B; GPT-6 Luna through two interfaces) isolate the decision interface. Trained baselines and TabPFN mark where in-context decisions stop being competitive, and selective re-querying turns the confidence finding into a usable intervention. Exact model versions, run dates and full raw tables are given (Appendices A–C).

**Limitations.** Author-stated: one version per model, with closed services and a beta API that may change; benchmark subsets only; the 21 rewrites exclude column renaming and unit changes; decision models have shorter contexts than LLMs, limiting in-context rows. Reviewer reading: confidence tracks stability more than correctness, so stable but wrong decisions (17–23% in row classification and anomaly detection) carry high confidence and cannot be found by re-querying (Table 19); the re-querying gain mostly reflects leaving a weak original array format; Jev itself has a 4.7% re-send flip rate on row classification (Table 13). No author-linked code repository is identified in the filed paper.

**Evidence locations.** §§2–6 and 8, Limitations; Tables 1–6, 12–13 and 19; Figures 2–4; Appendices A (model versions), B (compute and run dates) and C (raw results).

<a id="intern-decision-efficient-multimodal-decision-making-with-autoregressive-masked-language-modeling"></a>

## 2026-10 — Zhu et al. — Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling

**Venue / provenance:** arXiv preprint `2610.22131v1`; filed PDF version dated 2026-10-15. Zotero publication date: 2026-10-15. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2610.22131](https://doi.org/10.48550/arXiv.2610.22131). [PDF](papers/2026/10_Zhu_et_al._Intern_Decision_Efficient_Multimodal_Decision_Making_with_Autoregressive_Masked_Language_Modeling.pdf) · [generated text](papers/text/2026/10_Zhu_et_al._Intern_Decision_Efficient_Multimodal_Decision_Making_with_Autoregressive_Masked_Language_Modeling.txt).

**Zotero citation key:** `2026.ZHU.interndecisionefficientmultimodaldecisionmakingautoregressivemaskedlanguagemodeling`

**Where it fits.** Zhu et al. (2026), *Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling*, supply the technical evidence behind the separately registered [Intern-Decision-4B model card](#web-x58irxca). The model consumes a state, optional images and an ordered decision schema, and scores supplied options; it does not discover actions or learn an environment policy.

**What it contains.** A request contains a state, optional images and up to 16 typed fields (choice, yes/no or ordinal score), each option mapped to a single-token answer symbol (62 supported). The assistant turn is a complete JSON skeleton with one decision placeholder per field. Through the ordinary causal shift, the logit at the position immediately before each placeholder predicts that field's answer symbol (Eq. 1); gold answers appear only in the supervision tensor, and neither gold nor predicted answers are fed into other fields, so all fields are read from one forward pass. Later fields can attend to earlier placeholders, so the construction is not permutation-invariant. Training uses full-vocabulary cross-entropy at these shifted positions only (Eq. 2); inference normalizes only the legal answer-token logits at a checkpoint-specific temperature fitted on separate calibration data (Eq. 3). The 0.8B, 2B and 4B models start from Qwen3.5 backbones; the vision tower and projector stay frozen. All three share one training input of 17,880 samples and 23,500 decisions (5,500 with images): teacher-synthesized text decisions, public tasks (AG News, ToolACE, typed decisions, WildGuard, WildJailbreak, Ruozhiba) and synthetic game, VizDoom and pointer-action frames (§4.1; Table 10). Evaluation covers seven suites (12,351 decisions), Hard-subset probability metrics, fixed-request latency, a 96-case known-distribution pilot whose exact reference distributions come from deterministic generators, and a confidence-based handoff.

**Key results.** The 4B model reports a 90.02% unweighted seven-suite mean versus 88.74% for Jev 1.13.0, leading or tying on five suites; Jev leads WildJailBreak (Table 3). On the 111 public Jevbench-Hard items it answers 82 correctly (Jev 80) with the lowest Brier score (0.347 versus Jev's 0.358); temperature scaling lowers its ECE from 0.133 to 0.065 without changing any answer (Table 4; Figure 4). A fixed 289-token, three-field request takes 44.16 ms mean on one RTX 4090, versus 109.70 ms reported for Jev (Table 5). On the known-distribution pilot, the uncalibrated 4B model's expected Brier (0.628) is worse than Jev's (0.595), and temperature scaling brings it to 0.550, better than Jev overall and in five of six categories (Table 6). Routing 42 of the 111 Hard items to the larger Atria-Dawn-Preview raises correct answers from 82 to 97; the larger model alone scores 99, so the hybrid is two items worse at an estimated 53% less time (Table 7).

**Strengths.** Explicit next-token alignment, target-exclusion rules, checkpoint-bound temperatures and separate accuracy, latency and full-distribution evaluations make the interface auditable. The paper states its suite weighting, denominators and the paired structure of the pilot, and the public repository includes training and inference paths, scoring and deterministic pilot generation.

**Limitations.** Author-stated: the 96 pilot cases are paired order variants of 48 settings; public Jevbench informed development and is diagnostic rather than independent held-out evidence; baselines do not receive comparably refitted temperatures; the latency result is one short request shape on one device, with Jev's transport conditions undocumented; the handoff hybrid time is an estimate at one operating point; game, interface and browser demonstrations are qualitative; no matched-data ablation isolates joint field scoring or model size. Reviewer reading: Jev latency includes a network path while local latency does not, so the ratio is not a controlled speedup; external-baseline adapters are not released, so baseline rows are not reproducible from the package.

**Evidence locations.** §§3–6; Eqs. 1–3; Tables 2–7 and 10; Figures 1–4; Appendices A–C. See [Intern-Decision source map](REPOSITORIES.md#interndecisiontxt).

<a id="system1-arena-which-decisions-can-be-left-to-system-1"></a>

## 2026-10 — Chen et al. — System1-Arena: Which Decisions Can Be Left to System 1?

**Venue / provenance:** arXiv preprint `2610.21244v1`; filed PDF version dated 2026-10-15. Zotero publication date: 2026-10-15. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2610.21244](https://doi.org/10.48550/arXiv.2610.21244). [PDF](papers/2026/10_Chen_et_al._System1_Arena_Which_Decisions_Can_Be_Left_to_System_1.pdf) · [generated text](papers/text/2026/10_Chen_et_al._System1_Arena_Which_Decisions_Can_Be_Left_to_System_1.txt).

**Zotero citation key:** `2026.CHEN.system1arenawhichdecisionscanbeleftsystem1`

**Where it fits.** Chen, Liu, An, Wang and Zhou (2026), *System1-Arena: Which Decisions Can Be Left to System 1?*, extend the static-to-system argument of [General Decision Models](#general-decision-models) to one shared request format spanning static tasks and closed-loop environments. The question is which decisions a single-pass probability model can take over from a generative LLM, and whether accurate local readout produces successful control.

**What it contains.** Every example or environment step is a decision request: a state of named text fields plus typed questions (boolean, choice with 2–255 options, or 2–10 ordered score levels), each with instructions and option descriptions (§3.1). The static part has 92,125 questions in 105 tasks from 268 public sources: 78,362 non-agentic questions in 87 tasks (text and knowledge, applied decisions, evaluation and control) and 13,763 single-step agent, game and embodied questions. Labels are inherited from sources (test execution, solvers, experts, annotator distributions, resolved events); 33% of requests use instructions the authors wrote from source criteria (Appendix B). The closed-loop part has 138 environments from 18 families (web, text games, customer service, SWE-bench coding control, robotics, Atari, driving) run through a fixed harness that presents available actions, including candidate search terms, tool arguments or patches, as typed questions and executes the top option (§3.3). In real-time mode (Atari, Doom, driving, quadrotor), the environment advances by each model's fixed median latency with the previous action held, so slower models act on older observations (Appendix D). Thirty models are compared (§4): ten System-1 models with native probabilities (Jev 1.13, five Decision 2.0 sizes, Microsoft-Decision-1, the OpenAI Decisions API, Laya, CLM), seven closed LLMs that verbalize a JSON probability per option (normalized; five must reason at lowest effort), and thirteen open LLMs read through a softmax over answer-label token log-probabilities at the answer position, without thinking where the interface permits. Metrics are top-option accuracy, a 0–2 Brier score against hard or soft labels, median latency and cost per 1,000 requests; tasks receive equal weight.

**Key results.** Non-agentic (Table 1): Claude Opus 5.5 is most accurate (81.1%) with the lowest Brier score (0.232), at $10.38 per 1,000 requests, about 74 times GPT-6 Luna's cost. Decision-2.0-Vega-27B (73.0%, Brier 0.343) and Jev (72.6%, 0.349) beat GPT-6 Luna (71.2%, 0.461) and come within 1.4 points of the best open LLM, Gemma-4-31B (73.9%), which is less calibrated (Brier 0.474; probability ≥ 0.999 on 87% of questions). Jev costs $0.052 per 1,000 requests at 321 ms median latency, against 1.3–6.7 s for closed LLMs. The System-1 gap to the best LLM is smallest for filtering, retrieval and dialogue and largest for code and forecasting (13.3 points; Figure 3). Thinking budgets up to 2,048 tokens raise Qwen3.8-27B from 70.2% to 75.6% but worsen its Brier score from 0.391 to 0.430 (Figure 4). Agentic (Table 2): nine models reach 67.4–71.3% single-step accuracy, but closed-loop success ranges from 5.7% to 32.9%; Decision-2.0-Vega-27B, Jev and Qwen3.5-9B share 67.8% step accuracy yet succeed in 26.5%, 17.4% and 5.7% of loops. Gemma-4-31B has the highest loop success (32.9%); the four small System-1 models reach at most 3.1%. In five paired comparisons, the System-1 interface or post-training lowers agentic step accuracy in all five pairs and raises non-agentic accuracy in three (Figure 5).

**Strengths.** Identical decision requests and explicit probability scoring compare model families on the same footing, and reporting accuracy, Brier score, latency and cost together exposes ranking reversals that any single metric hides. The static/closed-loop split directly tests whether step accuracy predicts control success. Harness difficulty checks tighten environments that a random policy or most models solve too easily, and source tiers and licenses are documented per source. The [S1-Arena source](https://github.com/TianyuCodings/S1-Arena) and dataset are released.

**Limitations.** Author-stated (§7): labels and their noise are inherited, a third of instructions are author-written, many sources are public and old enough for pretraining exposure, hosted latency includes service and network time, costs reflect run-day prices, and one draw per request leaves run-to-run variation unmeasured. Reviewer reading: probability elicitation differs by family (native heads, verbalized JSON, label-token readout), so Brier comparisons partly measure the interface. Loop success averages 127 of the 138 environments (ten report only scores; one was run only with Jev), and the agentic harness itself (candidate generation, fallback actions, a scripted SWE-bench proposer that offers the reference patch) shapes what success means. Jev and some other models leave 13–14% of single-step questions unanswered, which counts as wrong. Some inputs are truncated for Laya (512 tokens) and CLM (last 2,048 tokens). Static accuracy and closed-loop success are not evidence of an optimal policy.

**Evidence locations.** §§3–5 and 7; Tables 1–3; Figures 1, 3–5; Appendices A (prompts and readouts), B (evaluation details, thinking budgets, environment counts), C (sources and tiers) and D (environments, coding controller, real-time mode). See the [System1-Arena source map](REPOSITORIES.md#system1arenatxt).

<a id="what-can-t-jev-decide-probing-the-limits-of-one-pass-decision-models"></a>

## 2026-10 — Yang et al. — What Can't Jev Decide? Probing the Limits of One-Pass Decision Models

**Venue / provenance.** arXiv preprint [2610.24929v1](https://arxiv.org/abs/2610.24929v1); filed PDF dated 2026-10-18. Zotero publication date: 2026-10-18. No peer-reviewed venue confirmed. **PDF:** [open](papers/2026/10_Yang_et_al._What_Cant_Jev_Decide_Probing_the_Limits_of_One_Pass_Decision_Models.pdf); [generated text](papers/text/2026/10_Yang_et_al._What_Cant_Jev_Decide_Probing_the_Limits_of_One_Pass_Decision_Models.txt).

**Zotero citation key:** `2026.YANG.whatcantjevdecideprobinglimitsonepassdecisionmodels`

**Where it fits.** Yang et al. (2026), *What Can't Jev Decide? Probing the Limits of One-Pass Decision Models*, localize the closed-loop failures seen in [Duan et al., *General Decision Models: Benchmarking and Insights Beyond Jev*](#general-decision-models). They distinguish choosing from a correct supplied state from computing or verifying that state, extending the confidence-routing question in [Li et al., *JEV-as-a-Judge: Accept When Confident, Escalate When Unsure*](#jev-judge).

**What it contains.** Jev 1.13.0 and 23 open configurations receive identical states, questions and option orders. Programmatically labelled retrieval, selection and state-update tasks vary context length, option count, target position and interfering records. A separate set of 1,131 real decision items is graded by a reference model's reasoning demand; the main analysis retains 738 with reliable labels. The paper also tests uncertainty-based handoff and explicitly trained abstention options (§§3–5).

**Key results.** Jev solves all 105 retrieval/selection/event-lookup cells, up to 20k tokens and 64 options, but state reconstruction falls to 53–80% at sixteen updates. It answers 97.5% of real items that the reference model solves without thinking, versus 74% of the remaining items. Error-detection AUROC is 0.83 for its own state-tracking errors but 0.53 for errors induced by stale summaries. Added or trained handoff options do not reliably detect inherited errors (Table 2; Figures 3–6).

**Strengths.** Controlled paired tasks separate lookup from aggregation, with programmatic ground truth and matched inputs. Context-limit violations are reported rather than silently truncated. Multiple open implementations test whether the observed pattern is specific to the hosted model.

**Limitations.** These are empirical limits of particular checkpoints and tasks, not an impossibility theorem for single-pass architectures. Real-task difficulty is defined using one reference backbone; synthetic logs cover a narrow state-update family. Ten scenarios and three option orders per controlled cell constrain precision. A useful confidence ranking on one error source does not establish reliable detection of stale external information.

**Evidence locations.** §§2–5 and 7; Tables 1–4; Figures 1–6; Appendices A–C. No inference or training was rerun by this library.

---

<a id="startlux-decision-autothink-decision-models-with-reinforcement-learning-for-calibrated-deliberative-decisions"></a>

## 2026-10 — Zhuang et al. — StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions

**Venue / provenance:** arXiv preprint `2610.17309v2`; filed PDF version dated 2026-10-20 (v2 is a layout and affiliation revision of the 12 October v1; section structure and reported results are unchanged). Zotero publication date: 2026-10-12. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2610.17309](https://doi.org/10.48550/arXiv.2610.17309). [PDF](papers/2026/10_Zhuang_et_al._StartLux_Decision_AutoThink_Decision_Models_with_Reinforcement_Learning_for_Calibrated_Deliberative_Decisions.pdf) · [generated text](papers/text/2026/10_Zhuang_et_al._StartLux_Decision_AutoThink_Decision_Models_with_Reinforcement_Learning_for_Calibrated_Deliberative_Decisions.txt).

**Zotero citation key:** `2026.ZHUANG.startluxdecisionautothinkdecisionmodelsreinforcementlearningcalibrateddeliberativedecisions`

**Where it fits.** Zhuang et al. (2026), *StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions*, make inference-time computation a per-question choice: the same model answers confident questions from one readout and reasons only when uncertain. AutoThink sits between the direct readout of StartLux Instant and confidence-based escalation to a separate, larger model ([JEV-as-a-Judge](#jev-judge)).

**What it contains.** *Readout.* Each typed question (choice, yes/no, or a 2–10-level ordinal score) becomes its own prompt with options lettered A–Z; probabilities are a temperature-scaled softmax over the letter logits at the last prompt position, read through the existing language-model head (Eq. 1). Questions in one request are separate batch rows, and lists longer than 26 options are split into groups of at most 25 whose top three candidates advance to a final round (Appendix D.4). This differs from the simultaneous multi-field readout of [Intern-Decision](#intern-decision-efficient-multimodal-decision-making-with-autoregressive-masked-language-modeling). *Variants* (Qwen3.5/Qwen3.8 backbones; Figure 2). Instant (0.8B–27B) removes the causal mask in the full-attention layers (8 of 32 layers at 4B/9B; linear-attention layers stay causal), so earlier prompt tokens can attend to later questions and options; it is trained with this mask rather than switched at inference. AutoThink (4B–27B) keeps causal attention and applies "Read-or-Think": read p₀; if its top probability reaches g = 0.9 return p₀, otherwise generate up to 4,096 reasoning tokens, read p₁ and return (1 − α)p₀ + αp₁ with α = 0.75 (Eq. 2). *Training* (§2.3). Stage 1 fine-tunes all parameters with soft cross-entropy on Lux-Release (about 2.7M examples for 0.8B–9B, 0.8M for 27B); Stage 2 trains adapters on Lux-Rounds (about 1.7M decisions) and merges them, each Instant checkpoint being a uniform average of three or four seeds; Stage 3 (AutoThink only) adds reasoning supervision on 4,000–21,000 traces per model and then RLCD². The RLCD² reward is the improvement from p₀ to p₁ in a decision-weighted proper score that emphasizes high-confidence errors (Eqs. 3–5), with both readouts taken from a frozen copy of the starting model, minus 10⁻⁴ per token beyond a soft budget (3,072 tokens for the released models); it is optimized with group-relative policy gradients (Eq. 6) on questions below the 0.9 gate only. Per-question-type temperatures are fitted on held-out training-distribution data. *Policy-aware calibration* (§5.5) refits confidence on the outputs of the deployed selection or routing policy (isotonic maps within routing-confidence strata; logistic plus isotonic for best-of-N). *Evaluation.* The public subset (20% of the score) of Decision Index (DI) 0.3 and 0.2.1, which also served as the development benchmark, and DecisionPivot, the authors' programmatically generated benchmark of 13 families × 600 items, mostly contrast pairs differing in one answer-changing detail and scored by pair accuracy; DecisionPivot is the stated independent evaluation (§4.1).

**Key results.** On the DI 0.3 public subset, every Instant size beats the strongest comparable-size third-party model (all from vLLM Semantic Router's Decision 3.0 family, run through the authors' pipeline) by 7.4–16.9 points; 27B Instant scores 72.83 and 27B AutoThink 73.37, against 57.96 for hosted Jev (Table 4; Figure 7). On DecisionPivot, AutoThink beats its Instant counterpart by 18.4, 12.4 and 11.5 pair-accuracy points at 4B, 9B and 27B; 27B AutoThink reaches 86.9%, ahead of GLM-5.3 with low reasoning effort (82.2%), Decision 3.0 d3 (71.3%) and hosted Jev (31.0%) (§4.3; Figure 9). On its 7,800 core items the 27B model answers 39% directly (96% correct) and raises the remaining 61% from 57% to 93% (Figure 3). RLCD² raises 9B termination within the limit from 45.9% to 93.9% and cuts its mean trace from 2,494 to 868 tokens (−65%), with held-out default-answer accuracy unchanged within uncertainty (Table 2). The budget matters: a 512-token budget lowers 4B DecisionPivot pair accuracy from 60.4% to 52.9%, and the released 3,072-token budget still loses 4.2 points on the longest pre-RL computations at 4B (Table 3; Figure 6). Reward ablations attribute termination to the length penalty and calibration gains to the proper-score term (§3.4). DecisionPivot calibration error is 2.4/3.3/5.2 points for the 4B/9B/27B AutoThink models versus 8.9 (Perplexity Decider), 13.8 (Jev) and 19.3 (Clef) (Figure 11). Policy-aware calibration narrows signed confidence–accuracy gaps across 184 selection/routing settings from [−11.7, +20.5] to [−2.7, +2.1] points (Figure 15b). A single readout takes 31 ms (0.8B) to 98 ms (27B) for a 1,024-token prompt on one H200 (Table 5); AutoThink reasons on about 28–33% of DI questions, averaging 110–372 reasoning tokens per question (§5.2).

**Strengths.** The paper separates its development benchmark from its independent evaluation and discloses task-family specialization (Stage 2 data improve represented DecisionPivot reuse tasks by 8.6 points versus 0.3 elsewhere; §5.1). Same-data, same-checkpoint attention ablations (Figure 4), gate and fusion-weight sweeps (Figure 13; §5.2), reward-component ablations and backend/quantization measurements (§6) make individual design choices inspectable. The analysis of selection-induced miscalibration (§5.4) applies beyond this model family. The public repository has substantial serving, inference, evaluation and adaptation code.

**Limitations.** Author-stated: DI public scores reflect model selection and are not independent test results (§4.1); gains concentrate on task families represented in training (§5.1); restrictive reasoning budgets cost accuracy on long computations (§3.4); policy-aware calibration maps still show up to 6.1 points of overconfidence when transferred to unseen datasets (§5.5); 4-bit GGUF quantization loses up to 4.3 DecisionPivot points (Table 9). Reviewer reading: DecisionPivot is the authors' own benchmark, so the independent evaluation is still in-house, and reference scores mix public-leaderboard numbers with the authors' own runs of Decision 3.0. AutoThink's per-decision cost includes reasoning and a second readout, which the single-readout latency tables omit. Grouped large-option decisions do not produce one jointly normalized distribution over the full list. Weights are released under CC BY-NC 4.0 (Appendix A.4), and the released inference and LoRA utilities are not the full three-stage training pipeline or RL data.

**Evidence locations.** Abstract; §2 (Eqs. 1–2; Figures 2–4; Table 1); §3 (Eqs. 3–6; Tables 2–3; Figures 5–6); §4 (Table 4; Figures 7–11); §5 (Figures 12–15); §6 (Tables 5–9); Appendices A, C and D.4. See [StartLux source map](REPOSITORIES.md#startluxdecisiontxt).

<a id="deusser-benchmark"></a>

## 2026-10 — Deußer et al. — Evaluating and Benchmarking the System One Model Jev

**Venue / provenance:** arXiv preprint `2609.37647v2`; filed PDF version dated 2026-10-29. Zotero publication date: 2026-09-29. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2609.37647](https://doi.org/10.48550/arXiv.2609.37647). [PDF](papers/2026/10_Deusser_et_al._Evaluating_and_Benchmarking_the_System_One_Model_Jev.pdf) · [generated text](papers/text/2026/10_Deusser_et_al._Evaluating_and_Benchmarking_the_System_One_Model_Jev.txt).

**Zotero citation key:** `2026.DEUSSER.evaluatingbenchmarkingsystemonemodeljev`

**Where it fits.** Deußer et al. ask what remains of Jev’s advantage when two open LLMs get the same questions and a restricted next-token readout. That control matters: generating an explanation would add time and introduce a separate source of error. Their 37-dataset comparison anchors the static evidence. The sequential extension asks whether the same model can use its own previous decisions to make progress.

**What it contains.** Thirty-seven public datasets in seven categories (classification, routing, NLI/grounding, reading comprehension and knowledge, commonsense, safety/moderation/legal, rubric scoring) are mapped onto Jev's primitives: Choice (pick one of up to 255 options), Noul (probability of "yes"; multi-label tasks become one Noul per label in one request) and Score (probability over a 2–10-level described rubric, summarized as a probability-weighted level) (§§3.1–3.3; Table 1). Jev 1.13.0 is queried zero-shot on full evaluation splits (346,009 requests) with one template per dataset, piloted on 20 training/validation examples and then frozen. Two open-weight controls, Qwen3.8-27B and Gemma-4-E4B, receive identical requests and are scored by their exact next-token probabilities restricted to single-token option codes and renormalized, with thinking disabled (§3.6) — a matched probability readout rather than generated JSON. Metrics include task-appropriate primary scores with bootstrap intervals, 15-bin ECE, Brier score, selective-prediction accuracy and AURC, thresholds tuned on 1,000 training examples, and two memorization probes (option rotation, question withheld).

The v2 extension (§5) also selects the next action at every step in ALFWorld,
TextWorld, BabyAI-Text, Blackjack and FrozenLake, using the same decision
interface with environment feedback. These closed-loop tasks are separate
from the original 37-dataset static benchmark.

**Key results.** Jev beats Qwen on 27 datasets, trails on nine and ties one; eleven Jev leads have non-overlapping 95% intervals, none of Qwen's do, and Jev exceeds Gemma on all 37 (Table 2). It reaches 95–99% on IMDB, SST-2, HellaSwag and ARC, and 86.7% on Belebele across 122 languages, with a steep drop on low-resource languages (§4.5). Pooled Choice ECE is 0.028 over 279,925 answers (median per-dataset 0.028, unweighted mean 0.061), with miscalibration concentrated on low-accuracy datasets (Figure 2; Appendix Table 10). Binary interfaces err in opposite directions: single Nouls are under-confident (mean P(yes) 0.465 vs a 0.518 base rate), explaining recall deficits despite high AUROC, while multi-label fan-out over-predicts yes (0.209 vs 0.041). Thresholds tuned on training data raise UNFAIR-ToS micro-F1 from 0.499 to 0.748 (Table 3). At 50% coverage, confidence ranking lifts Banking77 accuracy from 79.7% to 96.3% (Figure 3). Rubric scoring is the one area where Qwen is on par or slightly ahead (higher correlation on 9 of 12 dimensions; Table 4). Jev scores calculation-heavy MMLU subjects higher than other MMLU subjects (94.3% vs 91.3%), unlike both open models and unlike C-Eval; option rotation leaves this unchanged and withholding the question drops it to near chance (Table 5). The main run cost US$9.15 (US$9.40 including pilot and extra analyses; Table 6).

In sequential evaluation (§5; Tables 7–9), Jev completes 35% of unseen
ALFWorld tasks, 42% of 90 TextWorld games and 21% of BabyAI-Text missions. It
chooses the optimal Blackjack action in 90% of decisions, but almost never
steps away from the goal to avoid FrozenLake holes and often repeats ineffective
actions. Qwen completes more ALFWorld (54.5%) and TextWorld (51.1%) tasks, while
sharing the BabyAI-Text and FrozenLake weaknesses. Strong static scores do not
imply reliable multi-step control.

**Strengths.** Full evaluation splits, explicit primitive mappings, frozen prompts, bootstrap intervals and matched probability readouts make the comparison auditable. The study reports calibration, selective prediction, threshold transfer, multilingual breakdowns and contamination probes rather than average accuracy alone. A content-addressed harness and all raw responses (Zenodo DOI 10.5281/zenodo.23039006) allow reanalysis without repeat API calls.

**Limitations.** Author-stated (§6): one untuned template per dataset; open models scored without reasoning on prompts written for Jev; no generative proprietary baselines; thresholds tuned on only 1,000 examples; the probes cannot detect memorized question–answer pairs, so the MMLU mathematics result remains unexplained; a single run per request; client-side latency including network time; results tied to jev-1.13.0. Reviewer reading: pooled ECE is dominated by three large datasets, and Jev's architecture and training data are unknown, so the open-model comparison places Jev on a scale without attributing differences to any property of the model.

**Evidence locations.** §§3.1–3.7; Tables 1–9, Figures 2–6; §§4.3–4.7; §5; Appendix Table 10. See [official code source maps](REPOSITORIES.md).

<a id="jev-judge"></a>

## 2026-10 — Li et al. — JEV-as-a-Judge: Accept When Confident, Escalate When Unsure

**Venue / provenance:** arXiv preprint `2609.26550v6`; filed PDF version dated 2026-10-29. Zotero publication date: 2026-09-22. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2609.26550](https://doi.org/10.48550/arXiv.2609.26550). [PDF](papers/2026/10_Li_et_al._JEV_as_a_Judge_Accept_When_Confident_Escalate_When_Unsure.pdf) · [generated text](papers/text/2026/10_Li_et_al._JEV_as_a_Judge_Accept_When_Confident_Escalate_When_Unsure.txt).

**Zotero citation key:** `2026.LI.jevasajudgeacceptwhenconfidentescalatewhenunsure`

**Where it fits.** Li et al. frame judging as a decision about when to spend more. A cheap judge that recognizes its easy cases can be valuable even when it loses head-to-head. The relevant comparison is the accuracy and price of the complete escalation rule on fresh pairs. [Rao and Callison-Burch, *Decision Models vs. LLMs as Rubric Judges*](#decision-models-vs-llms-as-rubric-judges-cheaper-faster-and-wrong-in-the-same-places), supply a complementary warning: two judges can share the very errors an escalation rule needs one of them to catch.

**What it contains.** Jev 1.13.0 receives one Choice question per request (rubric, allowed labels, the item) and returns a probability per label; the paper's confidence q is the largest of these, not Jev's unpublished native confidence field (Spearman 0.958–0.999 with it; §4). Sixteen other configurations (fourteen generative LLM judges plus two reward models, PairRM and Skywork-Reward-V2) are compared on 5,172 base judgments: 1,500 RewardBench and 350 JudgeBench preference pairs, 3,000 HaluEval evidence-grounded factuality answers, 150 final-answer adjudications and 172 judgments in two control sets (108 GSM8K replies and 64 synthetic evidence judgments, §3). GPT-6 here denotes GPT-6 Astra. Generative judges answer under the same contract (verdict plus verbalized label probabilities, no rationale). The base set is split by source question into a 642-item pilot (40% selection set for temperatures and thresholds, 60% pilot test) and a 4,530-item held-out set whose 1,610 preference pairs test routing. Follow-ups cover reversed candidate order, RM-Bench style variation, four-way RewardBench 2 selection, answer format and 600 natural-prose judgments. Fees and latency come from a separate 120-judgment timing panel (§4). One team member, blind to labels and judge outputs, adjudicated all 163 items in a 990-item subset that Jev or GPT-6 Astra gets wrong under the supplied labels, plus 20 controls (183 adjudications; §6, Appendix D).

The cascade (§8) judges each pair in both candidate orders, averages the aligned probability (Eq. 1), accepts Jev's verdict when the averaged confidence reaches τ and otherwise takes the fallback judge's verdict. τ is the most permissive grid value whose accuracy loss against the fallback on labelled local items stays within two points: the point rule uses the mean paired loss; the lower-bound rule uses its one-sided 95% lower confidence bound. Both minimize cost under an accuracy tolerance rather than a priced error cost.

**Key results.** Standalone, Jev ranks eighth of fifteen LLM judges on 4,850 pooled public judgments, 1.7 points behind GPT-6, at $0.044 per 1,000 judgments (277× cheaper, i.e. 0.36% of the fee) and 0.15 s median latency (Table 1; §5). It ties GPT-6 on RewardBench (92.5%) and is within about three points on factuality and final answers, but trails by 7–28 points where the verdict must be derived (expert knowledge, code, math, logic) and by 13.5 on style-adversarial RM-Bench pairs (§6). Where Jev's confidence is at least 0.9 the two judges are nearly tied (94.7% versus 94.4% on 3,744 items; §7). The frozen two-order Jev→GPT-6 policy (τ = 0.9, chosen by the point rule on 96 pilot selection pairs before held-out inspection) escalates 31.5% of the 1,610 held-out pairs and scores 93.4% versus GPT-6's 92.5% (+0.93 points, [0.24, 1.66]) at 41.4% of its fee (Table 4). The pool is 83% RewardBench: on JudgeBench alone the policy escalates 65% and stays 0.74 points below GPT-6 at 66.8% of its fee. A live rerun on 510 held-out pairs reproduces the offline estimates with 0.27 s versus 2.10 s median latency (§8; Appendix O). In the prospective live test (§9), thresholds chosen per workload on 100 local labels by the lower-bound rule match GPT-6 exactly (90.2%) on 570 held-out PPE and JudgeBench-Claude pairs, escalating 74.2% at 75.5% of its fee (Table 5). In resampling, the lower-bound rule cuts the chance of losing more than two points from about 45% (point rule) to about 5% with roughly 100 labels.

**Strengths.** Threshold exploration, frozen selection, live replication and a prospective workload test are kept distinct, and only the latter three are pre-specified. Source-cluster bootstrap intervals, a matched-spend random-routing control, retrospective alternative first stages (Table 3), human adjudication and explicit failure cases accompany the headline numbers. Cost accounting includes both first-stage orders and escalations.

**Limitations.** Author-stated: confidence routing weakens on style-adversarial pairs (error-detection AUROC 0.76 versus 0.84) and fails on reference-free prose, where every judge is near chance; the comparison is not compute-matched; Jev 1.13.0 is a black box whose training data cannot be checked for benchmark exposure; human adjudication covers 163 items flagged by at least one judge’s error under the original labels and 20 controls; a decision-only judge gives no auditable explanation; agentic use is untested. Reviewer reading: thresholds are workload- and fallback-dependent (the same rule picks τ from 0.5 to 0.9 depending on the fallback, and the GPT-5.6 Sol policy loses 4.81 points on JudgeBench), and savings shrink sharply on harder workloads. The two-order protocol doubles first-stage calls. Most cascade results are offline reconstructions from retained outputs.

**Evidence locations.** Abstract; §§3–9 and Limitations; Eq. 1; Tables 1 and 3–5; Figures 8–9; Appendices D, N–Q. Rechecked on 22 December 2026, the [author project repository](https://github.com/yubol-bobo/jev-as-a-judge) supplies a website, manuscript and figures, but no experimental reproduction code. The paper's supplementary package (Appendix Q) remains unverified as a public download; see [implementation coverage boundaries](REPOSITORIES.md#coverage-boundaries).

<a id="estimating-uncoded-crash-factors-with-tabular-foundation-and-system-one-models-kumo-tabular-and-jev"></a>

## 2026-10 — Rafe and Das — Estimating uncoded crash factors with tabular foundation and system one models: Kumo Tabular and Jev

**Venue / provenance.** [arXiv 2610.10321v1](https://arxiv.org/abs/2610.10321v1), 2026-10-07. **PDF:** [open](papers/2026/10_Rafe_and_Das_Estimating_uncoded_crash_factors_with_tabular_foundation_and_system_one_models_Kumo_Tabular_and_Jev.pdf).

**Zotero citation key:** `2026.RAFE.estimatinguncodedcrashfactorstabularfoundationsystemonemodelskumotabularjev`

**Where it fits.** [Typed decisions on tabular data](#typed-decision-models-on-tabular-data) asks how well a model predicts a row. Here the target is a count across millions of rows.

**What it contains.** Kumo Tabular reads coded fields for 5,601,890 Texas crashes. Jev reads narratives in two probability samples. A further human check helps correct the estimates. Prioritizing cases where the readers disagree finds confirmed discrepancies 7 to 58 times as often as random rereading.

**Strengths.** Separate sampling and review steps show how a useful reader can contribute to an estimate even when its scores need correction.

**Limitations.** The enrichment factor concerns cases flagged for review. It does not measure overall accuracy or identify the true cause of a crash.

**Evidence locations.** Table 2 on sampling phases, estimates by factor and the priority rereading study.

---

<a id="to-jev-or-not-to-jev-when-can-system-1-decision-models-replace-llm-judges"></a>

## 2026-10 — Subramanian — To Jev or Not to Jev: When Can System-1 Decision Models Replace LLM Judges?

**Venue / provenance.** [arXiv 2611.00505v1](https://arxiv.org/abs/2611.00505v1), 2026-10-31. **PDF:** [open](papers/2026/10_Subramanian_To_Jev_or_Not_to_Jev_When_Can_System_1_Decision_Models_Replace_LLM_Judges.pdf).

**Zotero citation key:** `2026.SUBRAMANIAN.jevnotjevwhencansystem1decisionmodelsreplacellmjudges`

**Where it fits.** The study complements [Jev as a judge](#jev-judge) by testing a wider range of fast judges under common protocols.

**What it contains.** Subramanian compares 14 decision models and four generative judge settings on eleven benchmarks. A two-stage policy matches the reported Opus result on LLMBar while passing 17% of cases on. A note appended to a candidate response reverses 0–5% of initially correct verdicts for five models and 17–49% for the other nine.

**Strengths.** By varying the reference answer and the escalation rule, the study shows which part of the workload a faster judge can handle on each test.

**Limitations.** A reference answer costs something to produce. A routing threshold selected for one mix of cases can send a different share of another workload to the slower judge.

**Evidence locations.** Benchmark comparisons, reference-guided judging, appended-note tests and LLMBar cascade.

---

<a id="mmdm-measuring-massive-multitask-decision-making"></a>

## 2026-11 — Shen et al. — MMDM: Measuring Massive Multitask Decision Making

**Venue / provenance:** [arXiv preprint 2611.14309v1](https://arxiv.org/abs/2611.14309v1), filed version and first public release dated 2026-11-10. No peer-reviewed venue recorded. [Generated text](papers/text/2026/11_Shen_et_al._MMDM_Measuring_Massive_Multitask_Decision_Making.txt).
**Zotero citation key:** `2026.SHEN.mmdmmeasuringmassivemultitaskdecisionmaking`. **PDF:** [open](papers/2026/11_Shen_et_al._MMDM_Measuring_Massive_Multitask_Decision_Making.pdf).

**Where it fits.** Shen et al. complement Chen et al.'s [System1-Arena](#system1-arena-which-decisions-can-be-left-to-system-1) with a static test of interacting options, long contexts and complete-set recovery. The distinction between selecting the best answer and reconstructing a probability distribution also connects to Duan et al.'s [General Decision Models](#general-decision-models).

**What it contains.** The authors combine new tasks with source-grounded rewrites and recompositions, using model screening, targeted human review and an option-only shortcut probe (§3.2, Appendix B). The 5,448 examples span 16 categories and comprise 4,112 hard single-select, 633 hard multi-select and 703 soft-label items. Options range from 2 to 1,024, and the longest complete input is 64,817 tokens (§3.3). Hard multi-select tests whether every valid option outranks every invalid option. SB-F also scores the separation and balance of probability mass within the valid set. Hard accuracy counts failed requests and boundary ties as wrong. Brier error, expected-score error and SB-F use valid native outputs. To accommodate model limits, the harness truncates the middle of the state and can group independent options for hard selection. Dependent options and distributional tasks require a native request (§4.1, Appendix C).

**Key results.** WeMM-JEV 27B leads hard single-select (76.00%) and complete-set accuracy (36.81%). KnowLine 31B Gen1 has similar single-select accuracy (75.07%) but lower soft Brier error (0.1233 vs 0.2327) and normalized expected-score error (0.0624 vs 0.2203). Perplexity Decider V1.2 scores 78.75% on world knowledge, 53.95% on option logic and 47.95% on constraint planning (Tables 2–3).

**Strengths.** Separating tracks exposes ranking changes hidden by single-select accuracy. The paper reports valid-response counts and a fixed-cohort SB-F comparison (Table A9), and provides the dataset and an [evaluation toolkit](REPOSITORIES.md#mmdmtxt).

**Limitations.** Author-stated: static text requests omit interaction and multimodality, multi-select is concentrated in a few task families, and 628 of 703 soft targets are rubric scores. Rewrites cannot rule out prior exposure to source material. Reviewer reading: grouping changes the request and can use the reference cardinality in the evaluation harness, so hard multi-select scores do not establish that the model can infer how many options to select. Native-only probability metrics need coverage counts or common cohorts for fair comparison.

**Evidence locations.** §§3–4, Tables 1–3, Limitations, Appendices B–E and Table A9.

---

<a id="actor-judge-or-teacher-understanding-decision-models-in-long-horizon-agents"></a>

## 2026-11 — Liu et al. — Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents

**Venue / provenance.** arXiv preprint v1, 12 November 2026. Zhejiang University and Baidu. [Primary source](https://arxiv.org/abs/2611.17167v1) · [Filed PDF](papers/2026/11_Liu_et_al._Actor_Judge_or_Teacher_Understanding_Decision_Models_in_Long_Horizon_Agents.pdf)

**Zotero citation key:** `2026.LIU.actorjudgeteacherunderstandingdecisionmodelslonghorizonagents`

**Where it fits.** Haochen Liu et al. evaluate Jev, GPT Decisions and Perplexity Decider alongside three general LLMs. Their actor study complements [Deußer et al., *Evaluating and Benchmarking the System One Model Jev*](#deusser-benchmark). The teacher experiment changes the information available: a judge can see how an action turned out before scoring its contribution.

**What it contains.** On ALFWorld the same models first choose actions, then judge recorded trajectories. The authors vary the visible history and ask either whether the task will succeed or whether a particular action helped. Jev’s step scores are then used during reinforcement learning to train Qwen policies on ALFWorld and WebShop. The deployed student acts without seeing the future.

**Key results.** A simple failure illustrates the distinction: a model can put a mug away before heating it. Jev as an actor succeeds on 42.9% of ALFWorld tasks. With full trajectories and progress questions, Jev teaches a Qwen2.5-1.5B policy that succeeds on 82.9% versus 72.8% for the reported GRPO baseline. WebShop success rises from 56.8% to 71.4%. Giving hindsight to a judge asked about eventual success instead produces 69.3% on ALFWorld, below that baseline.

**Strengths.** Holding the teacher fixed while changing what it sees and what it is asked distinguishes hindsight from the choice of training signal. The authors report teacher API charges separately from policy success.

**Limitations.** The policy comparison uses two simulated environments and one decision-model teacher. Table 3 averages three evaluation seeds and takes the GRPO baseline from the GiGPO study. These are not independent reruns of the entire training comparison or evidence of reliable online planning.

**Evidence locations.** §§3.1–3.3, Tables 2–5 and Appendix E.

---

<a id="searchjev"></a>

## 2026-11 — Cao et al. — SearchJev: A Calibrated System-1 Model for Search Agents

**Venue / provenance:** arXiv preprint `2610.05107v3`; filed PDF version dated 2026-11-16. Zotero publication date: 2026-10-04. No peer-reviewed venue recorded. DOI: [10.48550/arXiv.2610.05107](https://doi.org/10.48550/arXiv.2610.05107). [PDF](papers/2026/11_Cao_et_al._SearchJev_A_Calibrated_System_1_Model_for_Search_Agents.pdf) · [generated text](papers/text/2026/11_Cao_et_al._SearchJev_A_Calibrated_System_1_Model_for_Search_Agents.txt).

**Zotero citation key:** `2026.CAO.searchjevcalibratedsystem1modelsearchagents`

**Where it fits.** Cao et al. (2026), *SearchJev: A Calibrated System-1 Model for Search Agents*, train a domain-specific decision model for the short judgments inside a search agent and embed it in a hybrid controller: a larger model keeps planning, query writing and answer composition, while the decision model handles bounded judgments and is meant to delegate uncertain ones. It is a component inside a hand-designed controller, not an autonomous policy learner.

**What it contains.** SearchDecision-Bench converts Chinese and English resources into state–schema pairs for six decision types (routing, rewriting, relevance, sufficiency, navigation, verification) with Choice, Score (ordinal) and Noul (binary) outputs; four types have held-out out-of-distribution (OOD) test sets (Tables 1–2). Splits are isolated by identity keys and query text, and synthetic variants of evaluation sources are discarded (§2.2). The model is a Qwen3.5 backbone (0.8B or 4B) that labels each option with a single token and reads the first-output-position logits of those labels through the existing LM head, normalized over legal options only (Eq. 1), so no JSON is generated. Soft-Label Learning for Calibrated Decisions (SLCD) trains these distributions with LoRA against source-dependent soft targets, combining cross-entropy and Brier loss (λ = 0.5) and down-weighting LLM-assigned or constructed labels (Eq. 2); a separate temperature per output type is then fitted on 5,000 held-out validation decisions (Eq. 3). In the agent, a confidence gate accepts a decision when its top calibrated probability reaches δ = 0.8 (Table 10) and otherwise asks the larger model; a rule-based controller maps decisions to search/open/rerank/stop (§3.3). Baselines include the same untrained backbones with constrained JSON decoding, Jev 1.13 via API, and a matched one-hot training variant using the same loss, data and temperature fitting. Relevance and sufficiency control search; verification only reports post-hoc answer support and does not revise an answer (Appendix B).

**Key results.** In-distribution, both sizes beat same-size JSON baselines on all six families, run 5.2–5.3× faster (median 27.6/37.1 ms vs 144.2/195.2 ms at batch size 1) and cut mean ECE by 74.4% (0.8B) and 40.7% (4B) (Table 3). Against Jev 1.13 they win on sufficiency, routing, rewriting and verification, tie on relevance, and lose on navigation (Jev 72.1 vs 57.2 for 4B); Jev keeps the lowest mean ECE. On 100 sampled BrowseComp-Plus questions, run once each with Qwen3.5-27B as the larger model and BM25 retrieval, answer accuracy is 45% for the large model alone (median active time 4,080 s), 46% with Jev as the decision model (1,018 s), 46% with the 0.8B model (868 s, fewest large-model calls) and 54% with the 4B model (1,102 s) (Table 4). OOD, routing improves by about 12 points over the JSON baselines, but calibration transfer is uneven and 4B verification falls below its JSON baseline (65.0 vs 78.0; Table 5).

**Matched targets.** The paper reports matched one-hot comparisons (Tables 3, 5 and 9): ID accuracy differs by at most 1.9 points, and one-hot targets slightly lower mean ECE, so soft targets are not a uniform calibration improvement. At 4B, soft targets improve OOD routing (55.8 vs 51.2) and verification accuracy (65.0 vs 62.0); rewriting ECE instead worsens sharply (26.9 vs 1.1). In Table 4, replacing only sufficiency with the same-size JSON baseline reduces agent accuracy by 30 points at 0.8B and 10 at 4B; relevance replacement costs 5 and 1 points. Verification replacement differences are explicitly attributed to run-to-run variation because verification is post-hoc. Appendix G bounds binary expected-utility loss by twice the maximum utility times population calibration error, relative to a rule using the same score; empirical binned ECE does not establish that bound numerically.

**External comparison in the filed version.** Appendix F compares the models on common public tasks with other System One releases. On JevBench Hard the 4B soft-label model scores 62.2 versus 52.3 for its matched one-hot variant. On the Open-Jev control tasks the ordering reverses (57.0 versus 64.5). The authors measure hosted Jev directly but take the other peers’ results from their reports. These comparisons have different evidential weight from the matched training ablation.

**Strengths.** A proper-scoring objective is tied to an explicit accept-or-escalate rule, and the evaluation reports final answer quality alongside local accuracy, large-model calls, output tokens and time. Holding the larger reasoner fixed and including a Jev-based hybrid makes the system comparison interpretable. Task-level and held-out results are reported separately rather than treating calibration as universal.

**Limitations.** Author-stated (§7): Chinese and English text only; options must be enumerable; LLMs help label about a third of training rows. Reviewer reading: one run on 100 questions supports only a limited deployment claim. Table 8 (Appendix E.2) records zero explicit large-model short-decision calls in both SearchJev runs, despite the reported δ = 0.8 (Appendix I, Table 10), so the gain cannot be attributed to uncertainty delegation. Task-specific training and the switch from JSON decoding to direct readout change together, so baseline gains do not isolate either. No OOD sufficiency or navigation tests exist. In the leaderboard comparison of Appendix F (self-reported peer numbers), the 4B model scores below its own untrained backbone on the hard JevBench tier (62.2 vs 65.8), and far below peers on RAGTruth.

**Evidence locations.** Abstract; §§2.2, 3.1–3.3, 4–5 and 7; Eqs. 1–3; Tables 2–5; Appendices B (Algorithm 1), D.3, E.2 (Table 8), F (Table 9), G (Proposition 1) and I (Table 10). See [official code source maps](REPOSITORIES.md).

<a id="releasing-the-inner-jev-a-simple-recipe-for-open-decision-models"></a>

## 2026-11 — Geuter et al. — Releasing the Inner Jev: A Simple Recipe for Open Decision Models

**Venue / provenance:** arXiv preprint [2610.17205v2](https://arxiv.org/abs/2610.17205v2); filed PDF version dated 2026-11-19. Zotero publication date: 2026-10-12. No peer-reviewed venue recorded; Harvard University and the Kempner Institute. DOI: [10.48550/arXiv.2610.17205](https://doi.org/10.48550/arXiv.2610.17205). [PDF](papers/2026/11_Geuter_et_al._Releasing_the_Inner_Jev_A_Simple_Recipe_for_Open_Decision_Models.pdf) · [generated text](papers/text/2026/11_Geuter_et_al._Releasing_the_Inner_Jev_A_Simple_Recipe_for_Open_Decision_Models.txt).

**Zotero citation key:** `2026.GEUTER.releasinginnerjevsimplerecipeopendecisionmodels`

**Where it fits.** How much of a decision model is already present in an instruction-tuned language model? Like [AnyJev](#anyjev-technical-report) and [LLM-as-Jev](#llm-as-jev-llms-are-already-jev-style-decision-models-when-and-how-to-fine-tune-them), Geuter et al. start by reading the probability of each option from a frozen model. They then compare that baseline with supervised training and, in the revised report, measure what an optional reasoning step buys beyond a single pass.

**What it contains.** A prompt encodes the state, typed question and up to 16 options. A softmax over the corresponding answer-letter logits gives a distribution in one pass. The authors fit a temperature for each question type. Jeff 1.1 adds a decision head anchored to the letter logits and rank-32 LoRA adapters to four Gemma and Qwen instruction-tuned backbones. DecisionBank supplies 261,561 training questions from public decision tasks, human votes, LLM-written questions and programmatic examples. The authors average weights from three training seeds. Jeff 1.0 used a different training mixture and recipe.

**Key results.** Frozen Gemma 4 31B scores 79.6 on the authors’ OpenDecisions Capability scale, close to Jev’s 80.1. Single-pass Jeff-1.1-Large reaches 89.0. StartLux-27B Instant scores 88.5 in the same comparison. Allowing 16.5% of questions a reasoning step raises Jeff to 92.5. At 50% it reaches 94.1, while mean latency on one H200 rises from 58 ms without reasoning to roughly two seconds. The improvement depends on the test. Across seven held-out public datasets, Jeff-1.1-Large averages 88.2% accuracy, compared with 88.4% for the frozen backbone and 88.0% for Jev. The 4B Qwen model improves from 76.8% to 85.0%. The November JevBench leaderboard evaluated Jeff-1.1-Large at 85.9 with selective reasoning, versus 77.1 for Jev. The table marks the Jeff result as awaiting official ranking.

**Strengths.** Matched backbone comparisons separate the effect of the readout from gains after training. Reporting accuracy beside calibration and latency shows when the extra computation changes an actual choice. The authors release the models, training and serving code, DecisionBank and the 2,352-question OpenDecisions set.

**Limitations.** OpenDecisions helped select the recipe. It is 78% English and includes many model-written questions. A large improvement there can coexist with little change in held-out accuracy. Each JevBench entrant receives its own draw of items, and Jeff’s serving rule moves uncertain yes/no answers outside the benchmark’s abstention band. The paper’s head-only ablation uses the earlier Jeff 1.0 recipe. Changes from 1.0 to 1.1 combine several training decisions, so their individual contributions remain uncertain.

**Evidence locations.** Sections 3–6, Tables 2–5 and Figure 3 cover training, single-pass, transfer and reasoning results. Appendix Table 8 compares the two releases. Appendix E, Table 14 records the leaderboard conditions. [Jeff code and models](https://github.com/j-geuter/Jeff) · [Repository guide](REPOSITORIES.md#jefftxt).

---

<a id="glide-a-fast-calibrated-decision-model-distilled-from-reasoning-teachers"></a>

## 2026-11 — Allahyar et al. — GLiDE: a fast, calibrated decision model distilled from reasoning teachers

**Venue / provenance.** [arXiv 2611.26509v2](https://arxiv.org/abs/2611.26509v2), 2026-11-21. **PDF:** [open](papers/2026/11_Allahyar_et_al._GLiDE_a_fast_calibrated_decision_model_distilled_from_reasoning_teachers.pdf).

**Zotero citation key:** `2026.ALLAHYAR.glidefastcalibrateddecisionmodeldistilledreasoningteachers`

**Where it fits.** The [GLiDE-27B card](#web-dlx8d2d5) describes the serving interface. This report separates the single-pass checkpoint from variants that spend more compute.

**What it contains.** The authors relax causal masking in full-attention layers and train against soft targets. They report 71.52 for GLiDE V1.2 (27B) on the hidden set of Decision Index 0.4.1, with 92.9 ms latency in their setup. GLiDE 27B reaches 73.37 on the hidden Decision Index evaluation with checkpoint averaging and recurrent depth.

**Strengths.** Identifying the checkpoint, evaluation split and inference procedure makes the performance claim easier to audit.

**Limitations.** The hidden score cannot be compared directly with public-only results. Latency depends on the hardware and request shape.

**Evidence locations.** Tables 1–2 and the development measurements for additional inference compute.

---

<a id="towards-foundation-decision-models-drex"></a>

## 2026-11 — Dhankhar et al. — Towards foundation decision models: Drex

**Venue / provenance.** [arXiv 2611.07854v3](https://arxiv.org/abs/2611.07854v3), 2026-11-20. **PDF:** [open](papers/2026/11_Dhankhar_et_al._Towards_foundation_decision_models_Drex.pdf).

**Zotero citation key:** `2026.DHANKHAR.foundationdecisionmodelsdrex`

**Where it fits.** The report supplies the training evidence behind the [Drex Max release](#web-vqmadvb4).

**What it contains.** Drex maps a shared state and one or more questions to distributions over explicit answers. The family spans 8B, 9B, a 35B mixture with 3B active, and the 27B Max model. The authors add reinforcement learning from adjusted feedback and tune Max for vision. On the public part of Decision Index 0.4.1 they report 67.52 for Max and 60.70 for Jev 1.14.0.

**Strengths.** The authors check whether rearranging the options changes a verdict, alongside measuring accuracy.

**Limitations.** Model size, data and training change across releases. The family comparison alone cannot isolate the effect of the training objective.

**Evidence locations.** Tables 1–3, training ablations and option-order tests.

---

<a id="beyond-ranking-are-decision-models-calibrated-relevance-scorers"></a>

## 2026-11 — Zhuang et al. — Beyond Ranking: Are Decision Models Calibrated Relevance Scorers?

**Venue / provenance.** [arXiv 2611.11480v1](https://arxiv.org/abs/2611.11480v1), 2026-11-08. **PDF:** [open](papers/2026/11_Zhuang_et_al._Beyond_Ranking_Are_Decision_Models_Calibrated_Relevance_Scorers.pdf).

**Zotero citation key:** `2026.ZHUANG.rankingaredecisionmodelscalibratedrelevancescorers`

**Where it fits.** [Sifa et al.](#when-can-you-trust-a-jev-probability-typed-decision-models-as-measurements) distinguish calibration from discrimination. Retrieval provides a concrete example.

**What it contains.** Only 66% of DL21 pairs scored above 0.9 by Jev are labelled relevant. A two-parameter correction fitted on 2,257 DL19 pairs transfers to DL21. The authors then use the corrected probabilities to choose a cutoff for each query by expected F1, beating a fixed top ten and matching a tuned threshold.

**Strengths.** Fitting and testing on different collections gives evidence about transfer. The cutoff experiment shows which downstream decision benefits.

**Limitations.** The transfer is between related retrieval collections. A new corpus or candidate generator may change relevance prevalence.

**Evidence locations.** DL19 calibration fit, DL21 reliability and Brier results, and expected-F1 experiments.

---

<a id="evaluating-jev-style-decision-models-against-llm-judges-for-data-selection"></a>

## 2026-12 — Gondara et al. — Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection

**Venue / provenance.** [arXiv 2612.01182v1](https://arxiv.org/abs/2612.01182v1), 2026-12-01. **PDF:** [open](papers/2026/12_Gondara_et_al._Evaluating_Jev_Style_Decision_Models_Against_LLM_Judges_for_Data_Selection.pdf).

**Zotero citation key:** `2026.GONDARA.evaluatingjevstyledecisionmodelsllmjudgesdataselection`

**Where it fits.** [Beyond Ranking](#beyond-ranking-are-decision-models-calibrated-relevance-scorers) evaluates a retrieval cutoff. Here the authors ask how good the retained training examples really are.

**What it contains.** On two datasets the authors retain disagreement in the human labels and compare hosted Jev, four open decision models, their backbones and a larger generative judge. With 100 labelled examples, Platt scaling brings each scorer’s mean selection calibration error below 0.05 across 20 draws. The 90th percentile reaches 0.077. On HelpSteer2, no tested budget improves Kev-4B’s original scores. Reading option scores directly from a backbone can also match the efficiency of specialized decision models.

**Strengths.** Comparing generation and option scoring on the same backbone helps locate where the time savings come from.

**Limitations.** Human endorsement of selected examples and the value of those examples to a subsequently trained model are separate outcomes.

**Evidence locations.** Top-quarter selection, calibration split, matched-backbone comparisons and inference costs.

---

<a id="small-heads-strong-decisions-a-controlled-study-of-typed-decision-models"></a>

## 2026-12 — Rastogi and Saravia — Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models

**Venue / provenance.** [arXiv 2611.15592v5](https://arxiv.org/abs/2611.15592v5), 2026-12-01. **PDF:** [open](papers/2026/12_Rastogi_and_Saravia_Small_Heads_Strong_Decisions_A_Controlled_Study_of_Typed_Decision_Models.pdf).

**Zotero citation key:** `2026.RASTOGI.smallheadsstrongdecisionscontrolledstudytypeddecisionmodels`

**Where it fits.** The study tests competing explanations for the performance of [open decision models](#releasing-the-inner-jev-a-simple-recipe-for-open-decision-models).

**What it contains.** Five readouts trained on the same 15 English sources with Qwen3-0.6B score 81.3–82.0% in domain. A cosine head with about 0.5M parameters matches a joint head with 27M. Moving to Qwen3-4B adds four points in domain and eleven on held-out sources.

**Strengths.** The common recipe isolates the head much better than a comparison of independently released models.

**Limitations.** The larger 27B experiment also changes the training mix. Its scores cannot be explained by backbone scale alone.

**Evidence locations.** Controlled readout comparison, backbone sweep and separate 27B evaluation.

---

<a id="when-can-you-trust-a-jev-probability-typed-decision-models-as-measurements"></a>

## 2026-12 — Sifa et al. — When Can You Trust a Jev Probability? Typed Decision Models as Measurements

**Venue / provenance.** [arXiv 2612.07552v1](https://arxiv.org/abs/2612.07552v1), 2026-12-04. **PDF:** [open](papers/2026/12_Sifa_et_al._When_Can_You_Trust_a_Jev_Probability_Typed_Decision_Models_as_Measurements.pdf).

**Zotero citation key:** `2026.SIFA.whencanyoutrustjevprobabilitytypeddecisionmodelsmeasurements`

**Where it fits.** The analysis explains why the correction in [Beyond Ranking](#beyond-ranking-are-decision-models-calibrated-relevance-scorers) can work in some settings and fail in others.

**What it contains.** In controlled training experiments, rewarding correctness alone drives confidence towards certainty. Temperature scaling can improve average calibration while leaving poor separation between correct and incorrect answers. Adding a Brier term retains much of that separation. Further probes find confident answers even when evidence is removed.

**Strengths.** The experiments distinguish three possible meanings of confidence by checking correctness, annotator disagreement and sensitivity to missing evidence.

**Limitations.** The controlled objectives illustrate mechanisms. They cannot identify the undisclosed training objective of a hosted model.

**Evidence locations.** Training-objective experiments, temperature scaling, human disagreement and evidence removal.

---

<a id="finjev-a-system-one-model-for-multi-task-financial-risk-scoring"></a>

## 2026-12 — Yang et al. — FinJev: A System One Model for Multi-Task Financial Risk Scoring

**Venue / provenance.** [arXiv 2612.07148v2](https://arxiv.org/abs/2612.07148v2), revised 2026-12-19. First released 2026-12-04. **PDF:** [open](papers/2026/12_Yang_et_al._FinJev_A_System_One_Model_for_Multi_Task_Financial_Risk_Scoring.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Zotero citation key:** `2026.YANG.finjevsystemonemodelmultitaskfinancialriskscoring`

**Where it fits.** [Zhang et al., *Typed Decision Models on Tabular Data*](#typed-decision-models-on-tabular-data) test how reliably a model reads the same record in different formats. Yang et al. ask how much a shared scorer gains from training on the financial outcomes those records describe.

**What it contains.** JevFinBench has 39,914 test cases across 31 tasks. The authors adapt Clef-Flash (9B) with LoRA, training jointly on binary and ordered outcomes. Across 30 binary tasks, supervised training raises macro ROC-AUC from 0.6449 to 0.7805 and lowers macro Brier score from 0.2043 to 0.0689. The next stage rewards the model for ranking positives highly in a queue, with extra credit for recall in the top 5% and 10%. After 500 group relative policy optimization (GRPO) updates, macro recall at 10% rises from 38.49% to 39.20%. Applying the same updates directly to Clef-Flash yields 24.44%.

**Strengths.** The paper compares the supervised model with tabular baselines on the same weighted cases. It then tests the effect of queue training separately. Across two held-out sources, French motor claims and simulated card fraud, mean recall at 10% rises from 29.45% to 32.57% after GRPO. Tables 6 and 7 show that CardSim accounts for almost the entire gain (43.00% to 49.23%). The authors report how ties affect a fixed review budget.

**Limitations.** The paired intervals resample cases for a fixed checkpoint and omit training variability. One capped fraud test has only three positives. The held-out comparison omits the tree models and TabPFN. Table 7 reports recall and discrimination after GRPO, leaving the calibration of the updated scores open.

**Evidence locations.** Sections 2–4, Tables 1 and 4–7, and the [implementation guide](REPOSITORIES.md#finjev).

---

<a id="decision-models-are-fast-but-lenient-judges"></a>

## 2026-12 — Dan et al. — Decision Models Are Fast but Lenient Judges

**Venue / provenance.** [arXiv 2612.12159v1](https://arxiv.org/abs/2612.12159v1), 2026-12-07. **PDF:** [open](papers/2026/12_Dan_et_al._Decision_Models_Are_Fast_but_Lenient_Judges.pdf).

**Zotero citation key:** `2026.DAN.decisionmodelsarefastlenientjudges`

**Where it fits.** The paired design helps explain the variation across judging tasks in [Subramanian](#to-jev-or-not-to-jev-when-can-system-1-decision-models-replace-llm-judges).

**What it contains.** The authors ask models to solve questions and to judge candidate responses to those same questions. On 97 questions all six closed-model settings solve, Jev rejects 63.4% of incorrect responses, compared with 93.7% for gpt-6-luna with reasoning enabled.

**Strengths.** Keeping the question fixed helps separate difficulty in solving it from a tendency to accept proposed answers.

**Limitations.** The 97-question subset selects for shared success. Its rejection rate does not estimate overall performance on arbitrary traffic.

**Evidence locations.** Common-correct subset, prompt ablations and discrimination versus decision criterion.

---

<a id="under-insufficient-evidence-decision-models-become-confidently-wrong-and-a-decision-sink-fixes-it"></a>

## 2026-12 — Churilova and Sergazinov — Under Insufficient Evidence, Decision Models Become Confidently Wrong, and a Decision Sink Fixes It

**Venue / provenance.** [arXiv 2612.16699v1](https://arxiv.org/abs/2612.16699v1), 2026-12-10. **PDF:** [open](papers/2026/12_Churilova_and_Sergazinov_Under_Insufficient_Evidence_Decision_Models_Become_Confidently_Wrong_and_a_Decision_Sink_Fixes_It.pdf).

**Zotero citation key:** `2026.CHURILOVA.insufficientevidencedecisionmodelsbecomeconfidentlywrongdecisionsinkfixesit`

**Where it fits.** [Xu et al., *JevOut*](#jevout) add distracting text to questions that still have an answer. Churilova and Sergazinov remove the evidence needed to answer and ask whether the model recognizes that loss.

**What it contains.** The authors remove annotated evidence or substitute another document for 3,069 questions across 11 datasets. They test d3-flash, Clef-Flash and Liquid d1. Confidence requires both a systematic preference across 25 prompt variants and a divergence of at least 0.1 bit from uniform. With a sink, the top answer must also significantly outweigh it. With insufficient evidence, the mean share of confidently wrong cases falls from 39% to 2%, 38% to 4% and 33% to 2%, respectively, when the model can explicitly choose insufficient evidence.

**Strengths.** A meaningless extra symbol also absorbs probability but leaves 15–27% of cases confidently wrong. That control helps separate the effect of adding an option from the effect of telling the model what abstention means.

**Limitations.** The abstention option wins on 10–21% of cases with sufficient evidence. The near-constant accuracy reported for those cases comes from ranking the original answers while ignoring the sink. Human raters checked only 69 examples, and removing text can leave enough clues to answer.

**Evidence locations.** Sections 2–5, Tables 2–3 and Appendix D.

---

<a id="removing-position-bias-in-decision-models"></a>

## 2026-12 — Rao and Callison-Burch — Removing Position Bias in Decision Models

**Venue / provenance.** [arXiv 2612.17970v1](https://arxiv.org/abs/2612.17970v1), 2026-12-11. **PDF:** [open](papers/2026/12_Rao_and_Callison_Burch_Removing_Position_Bias_in_Decision_Models.pdf).

**Zotero citation key:** `2026.RAO.removingpositionbiasdecisionmodels`

**Where it fits.** [Zhang et al., *AnyJev Technical Report*](#anyjev-technical-report) average log-probabilities over rotations. Rev instead prevents neighboring options from affecting each other during scoring.

**What it contains.** Rev shares the state and question prefix in a trie. Each option has its own attention path and Gated DeltaNet state. On 400 multiple-choice questions with no earlier multiple-choice question in the trie, changing the order of the question’s own options changed at least 189 answers for the 4B model and 126 for the 27B model under attention masking alone. Isolating recurrent state reduced each count to one. Canonical packing and a deterministic kernel removed the remaining numerical differences on the tested B200 stack.

**Strengths.** The authors separate architectural dependence from rounding effects and time the alternatives. In the batched 4B experiment, prefix sharing saved 86% of forward FLOPs and reduced device time by 69% relative to separate inputs.

**Limitations.** The mask-only ablation runs weights trained with isolation. All order tests use one benchmark with four or five choices, and question order stays fixed. The [released scorer](REPOSITORIES.md#revtxt) evaluates each option separately, so it cannot reproduce the trie timings.

**Evidence locations.** Sections 5.3, 6.4, 7 and 9.2, especially Tables 9 and 15.

---

## Web-source overview

These 26 selected sources have no PDF attachment. Their curated metadata,
original URLs, date precision and review dates are retained in
[the web-source registry](papers/web_sources.json). They have source summaries,
not fabricated PDFs. The dates identify the catalogued source. A year alone indicates that the day is unknown. A precise Hub timestamp, including those for Mammoth-1 and Sieve-31B-v3, need not mark a public launch.
Unless stated otherwise, every capability, benchmark and latency figure below is a
**provider claim** that this library has not independently reproduced. See
[DECISION_MODELS.md](DECISION_MODELS.md) for the cross-model comparison of
parameters, context limits, prices and licenses.

| Date | Authors | Title | Contribution | Summary |
|---|---|---|---|---|
| 2026 | H2O.ai | H2O-Lightning-4B | Apache-2.0 Qwen3.5-4B checkpoint with a serving shim for choice, yes/no and ordinal probabilities over text and up to four images; one-way/two-way reading and saved calibration are serving settings. | [source summary](#web-skwpxqtg) |
| 2026 | Inception | Mercury Decide: Create a decision | Hosted decision endpoint reference: shared state plus named questions return binary, categorical or ordinal probabilities; input-only promotional billing. | [source summary](#web-ps2pzgda) |
| 2026 | TypeSafe | Autoresearch feature discovery | Uses validation errors to propose new questions about text. | [source summary](#web-q3fc6w8v) |
| 2026-09 | Edamame Labs | tab-jev: Pluggable framework for predictions on mixed text and tabular data | Combines typed predictions about text with the original numeric features. | [source summary](#web-ttng3mjx) |
| 2026-09-15 | Diogo Almeida | Introducing System One Models & Jev | Launch post defining the typed probabilistic decision interface (Jev, parallel typed questions, RLCD), evaluated against stronger-LLM reference probabilities. | [source summary](#web-qezz55x7) |
| 2026-09 | Bespoke Labs | Bespoke-Nimble-9B | A Qwen3.5-9B LoRA decision adapter scores allowed answer tokens for choices, booleans and rubric levels. The September 24 checkpoint uses an 8,192-token limit, up to 255 choices per field and T=1.0; fields are processed individually. | [source summary](#web-qpqupnhn) |
| 2026-09-22 | Upstage | Solar Decide | Hosted beta on Solar Mini 4 returning choice, yes/no and score probabilities, with an advertised 512K context and Korean-language emphasis. | [source summary](#web-qzkmbk7l) |
| 2026-09-23 | Together AI | Tev1-4B-experimental | LoRA fine-tune of Qwen3.5-4B that generates one answer letter with the ordinary LM head over 2–24 options; public training recipe, license still being finalized. | [source summary](#web-rgvmcn25) |
| 2026-09-26 | InternLM | Intern-Decision-4B | Model card for multi-field readout: one causal pass over a JSON skeleton reads each placeholder's candidate symbols, then applies temperature calibration. | [source summary](#web-x58irxca) |
| 2026-09-30 | Sahibzada Allahyar, Mary Newhauser | Introducing GLiDE: The First Thinking Decision Model | Hosted model that scores caller-defined options directly and reasons further only when uncertain; current documentation gives a 65,536-token prompt limit. | [source summary](#web-msejsvgw) |
| 2026-09-30 | Jared Palmer | Kev-27B | Fully fine-tuned Qwen3.8-27B torso with a small pointer head and fitted temperature; open weights, code and a 65,536-token state-validation protocol. | [source summary](#web-q9s5d6r2) |
| 2026-10 | Liquid AI | d1-2B | d1-2B accepts video as well as images and text. | [source summary](#web-didlig3w) |
| 2026-10 | Fastino | GLiDE-27B | GLiDE-27B provides a downloadable checkpoint with a 255-way readout. | [source summary](#web-dlx8d2d5) |
| 2026-10 | Nace.AI | Drex-max-V1 | Drex Max exposes a 27B multimodal model with a configurable request limit. | [source summary](#web-vqmadvb4) |
| 2026-10-01 | Michelle Chen, Alex Reneau, Kevin Flansburg | Introducing Clef: our open-source decision models, and new RL fine-tuning platform | Apache-2.0 Clef/Clef-flash with option-specific evidence routing and cross-field attention, trained with smoothed CE + Brier and a later RL objective. | [source summary](#web-mwjhy75j) |
| 2026-10-01 | Marc Brooker, Mike Chambers, Fabio Nonato de Paula | Introducing Strands Decider 2B: a small, open source, decision model | Qwen3.5-2B torso with a pointer head and LoRA, released with training scripts, data and architecture history for local experimentation. | [source summary](#web-gi68ips2) |
| 2026-10 | Jiayu Lin | SII-Decision-27B-Full | Complete BF16 weights adapt the language linear layers of Qwen3.8-27B using reasoning-to-readout self-distillation. Choice, Noul and Score share an answer-slot interface with thinking disabled. The card records 39,279 training and 7,506 validation questions, loss weights, optimizer settings and checkpoint selection. | [source summary](#web-bv5nwe2l) |
| 2026-10-03 | vLLM Semantic Router Team | Decision-2.0-Vega-27B | Apache-2.0 family (0.6B–27B labels); Vega (29.37B actual parameters, 32,768 tokens) scores several typed questions over one shared request. | [source summary](#web-bh58bep7) |
| 2026-10-06 | Perplexity AI | pplx-decider-v1.1-27b | Open-weight multimodal checkpoint whose noncausal attention layers, decision head and single saved temperature are part of the inference contract. | [source summary](#web-de9kqqlx) |
| 2026-10-07 | Liquid AI | Open d1: Edge decision models for text, vision, and audio | d1-3B and experimental d1-omni-600M bring choice/yes-no/score probabilities to text, image and audio on edge hardware, with per-device latency tables. | [source summary](#web-4u52t7rc) |
| 2026-10-09 | Achint Srivastava | Introducing Microsoft-Decision-1, our model for fast decision-making | Hosted Qwen3.5-9B post-train for single-pass option probabilities, reported across 36 benchmarks with perturbation, calibration and latency tests. | [source summary](#web-lelm4ubr) |
| 2026-10 | vLLM Semantic Router Team | d3-turbo: A Multimodal Decision Model that Reads Once | The current card describes a 26.09B multimodal Decision 3.0 model that shares one state read across multiple questions, returning choice, yes/no, ordinal, box and tracking outputs without free-form decoding. It documents 32,768 default tokens and optional 131,072-token long-context mode. | [source summary](#web-4sx3r3c2) |
| 2026-10-21 | Baseten | Mammoth-1 | Mammoth-1 scores typed questions over text and images with a 27B backbone. | [source summary](#web-k2xe3le4) |
| 2026-10-22 | OpenAI | Build more responsive apps with the Decisions API | General-availability Decisions API (GPT-6 Luna): predicates, choices and rubric scores over text, images and native JSON, up to 400 questions per request, no output-token charge. | [source summary](#web-q9x2h26h) |
| 2026-10-24 | PelaAI | KnowLine-31B-Gen1 | KnowLine repeats short text prompts and sets temperatures by question type. | [source summary](#web-xwjnyvme) |
| 2026-10-27 | Sthanika AI | Sieve-31B-v3 | Sieve scores answer labels directly after a full Gemma 4 fine-tune. | [source summary](#web-apz3xfdy) |

## Web sources

<a id="web-skwpxqtg"></a>

### 2026 — H2O-Lightning-4B

**Venue / provenance:** H2O.ai model card and serving documentation on Hugging Face. [Primary source](https://huggingface.co/h2oai/h2o-lightning-4b). Undated live card, reviewed 2026-10-23. The Hub repository was created 2026-10-02; creation time alone does not establish the public release date. Apache-2.0 for this Qwen-based checkpoint.

**Zotero citation key:** `2026.H2O.AI.h2olightning4b`

**Where it fits.** H2O.ai (2026), *H2O-Lightning-4B*, is an open, self-hostable 4B decision checkpoint whose card documents serving behavior in unusual detail. It is comparable in size to [Intern-Decision-4B](#web-x58irxca) and [Tev1-4B-experimental](#web-rgvmcn25).

**What it contains (provider claims).** A Qwen3.5-4B-based checkpoint (about 4.66B stored parameters) with a serving shim that returns choice, yes/no and ordinal-score probabilities for a text/JSON record and up to four images, with up to 255 options. The current release distinguishes one-way and two-way reading of the input, a saved calibration and a separate yes/no adjustment. Serving examples use a 40,960-token engine context and a separate default 32,000-token state cap with truncation. The card reports provider leaderboard results.

**Strengths.** Code, configuration and revision-specific notes expose reproduction hazards beyond the weights: which reading mode, calibration and truncation were active matter for reproducing reported numbers.

**Limitations.** Leaderboard results are provider-run, not independent validation. The state cap truncates silently, so billed or processed input length differs from what the model reads; the backbone's nominal configuration is not a validated serving limit. The live card is undated.

---

<a id="web-ps2pzgda"></a>

### 2026 — Mercury Decide: Create a decision

**Venue / provenance:** Inception Platform API reference. [Primary source](https://docs.inceptionlabs.ai/api-reference/decisions/create-a-decision). Undated reference, reviewed 2026-10-23; the original public release date is not confirmed from the primary reference. Pricing source: https://docs.inceptionlabs.ai/get-started/models .

**Zotero citation key:** `2026.INCEPTION.mercurydecidecreatedecision`

**Where it fits.** Inception (2026), *Mercury Decide: Create a decision*, is a hosted decision endpoint specified only through its API contract; compare the other hosted interfaces, [Solar Decide](#web-qzkmbk7l) and the [Decisions API](#web-q9x2h26h).

**What it contains (provider claims).** A request carries shared text/JSON state and named questions; each question returns a binary probability, a categorical choice distribution or an ordinal score. Base64 images are allowed in state and instructions, with stated limits (up to 16 images per upstream request, 10 MiB per image, a default 20 MiB JSON body). The models/pricing page lists input-only billing at a promotional rate.

**Strengths.** A dedicated request/response reference separates decision scoring from chat completions and tool execution, and states image and body-size limits explicitly.

**Limitations.** Neither weights, architecture, parameter count nor a training description is disclosed; Mercury's general diffusion branding does not establish this endpoint's architecture. A body-size limit is not a token-context guarantee. The original public-release day remains unconfirmed.

---

<a id="web-q3fc6w8v"></a>

### 2026 — Autoresearch feature discovery

**Venue / provenance:** [TypeSafe cookbook](https://docs.typesafe.ai/cookbooks/autoresearch_feature_discovery), reviewed 2026-12-14. Documentation date at the precision given by the Zotero record.

**Zotero citation key:** `2026.TYPESAFE.autoresearchfeaturediscovery`

**Where it fits.** TypeSafe (2026), *Autoresearch feature discovery*. Uses validation errors to propose new questions about text.

**What it contains.** In the worked example an LLM proposes questions about Wikipedia requests. Jev answers those questions row by row. CatBoost predicts politeness from the answers, and observed errors inform the next round of questions.

**Strengths.** The division of labour makes it possible to inspect the proposed features and the errors that motivated them.

**Limitations.** Repeatedly consulting the same validation examples can overfit feature selection. Keep the final test set outside the loop.

---

<a id="web-ttng3mjx"></a>

### 2026-09 — tab-jev: Pluggable framework for predictions on mixed text and tabular data

**Venue / provenance:** [Software documentation](https://github.com/edamame-labs/tab-jev), reviewed 2026-12-14. Documentation date at the precision given by the Zotero record.

**Zotero citation key:** `2026.EDAMAMELABS.tabjevpluggableframeworkpredictionsmixedtexttabulardata`

**Where it fits.** Edamame Labs (2026), *tab-jev: Pluggable framework for predictions on mixed text and tabular data*. Combines typed predictions about text with the original numeric features.

**What it contains.** Edamame Labs exposes separate interfaces for the text reader and the downstream estimator. A reader turns a description into choices and probabilities. A compatible classifier such as TabPFN then learns from labelled rows containing these features alongside the existing numbers.

**Strengths.** Swapping out either component helps test what the text adds over the numeric baseline.

**Limitations.** Questions designed after examining all labels can carry information across a split. Evaluate the full feature design on unseen rows.

---

<a id="web-qezz55x7"></a>

### 2026-09 — Introducing System One Models & Jev

**Venue / provenance:** TypeSafe AI blog post. [Primary source](https://typesafe.ai/blog/introducing-system-one-models-and-jev). The page displays 15 September 2026; the Zotero record was corrected to that date on 2026-10-20 with its citation key preserved. Reviewed 2026-10-20.

**Zotero citation key:** `2026.ALMEIDA.introducingsystemonemodelsjev`

**Where it fits.** Almeida (2026), *Introducing System One Models & Jev*, is the launch post for the hosted model that most papers in this corpus evaluate (for example [Deußer et al.](#deusser-benchmark) and [Duan et al.](#general-decision-models)). It gives the vendor's rationale for replacing generated answers with typed probabilistic decisions.

**What it contains (provider claims).** The post introduces Jev, a "System One" model that answers several typed questions over one shared state in parallel and returns probabilities rather than prose, and names its training approach RLCD. Its evaluation runs developer-created workflows and compares Jev's probabilities with reference probabilities from stronger LLMs, alongside efficiency figures.

**Strengths.** The interface contract and the evaluation assumptions (developer-created workflows, choice of reference model) are stated explicitly.

**Limitations.** This is a provider announcement. Agreement with reference LLMs is not independent outcome truth, and type validity does not establish factual correctness, calibration or reliable action selection. Efficiency figures apply to the reported workloads. Architecture, parameters and training data are not disclosed.

---

<a id="web-qpqupnhn"></a>

### 2026-09 — Bespoke-Nimble-9B

**Provenance.** Official [model card](https://huggingface.co/bespokelabs/Bespoke-Nimble-9B), archived at revision `bd792f44ec8e` on 2026-11-03: [primary text](papers/web/Bespoke-Nimble-9B.txt). Zotero date 2026-09-18 is retained; no independent first-release date is inferred from the Hub creation timestamp.

**Zotero citation key:** `2026.BESPOKELABS.bespokenimble9b`

**Where it fits.** A compact adaptation baseline with an explicit prompt builder and probability calculation. It is an adapter requiring the separately licensed base checkpoint, not a standalone merged model.

**What it contains.** A Qwen3.5-9B LoRA decision adapter scores allowed answer tokens for choices, booleans and rubric levels. The September 24 checkpoint uses an 8,192-token limit, up to 255 choices per field and T=1.0; fields are processed individually.

**Strengths.** The provider supplies an explicit inference contract, weight or adapter provenance and a public implementation link, making the documented interface inspectable without calling a paid service.

**Limitations.** The current checkpoint has no separately fitted temperature; the older 2.179 temperature must not be reused. Context limits, adapter precision and field-by-field scoring affect comparisons. Provider documentation is not independent evidence of calibration.

**Evidence locations.** Archived model card: model/training, quickstart, inference and evaluation sections. Provider statements were read, not reproduced.

---

<a id="web-qzkmbk7l"></a>

### 2026-09 — Solar Decide

**Venue / provenance:** Upstage Console model card and API documentation. [Primary source](https://console.upstage.ai/docs/models/solar-decide). Its Versions section dates the solar-decide beta to 2026-09-22. Reviewed 2026-10-23.

**Zotero citation key:** `2026.UPSTAGE.solardecide`

**Where it fits.** Upstage (2026), *Solar Decide*, is a hosted decision interface built on an existing general model (Solar Mini 4) rather than a separately released checkpoint.

**What it contains (provider claims).** State plus typed questions return a choice distribution, a yes/no probability or an ordinal score. The card advertises a 512K endpoint context, lists input and cached-input rates with no output charge, and emphasizes Korean-language understanding for routing and policy checks.

**Strengths.** Version, endpoint, context and billing are stated explicitly.

**Limitations.** The release is a beta with no public weights and no disclosed parameter count. Language and context claims are specifications; they do not establish probability quality or accuracy across all supported lengths.

---

<a id="web-rgvmcn25"></a>

### 2026-09 — Tev1-4B-experimental

**Venue / provenance:** Together AI model card on Hugging Face. [Primary source](https://huggingface.co/togethercomputer/Tev1-4B-experimental). Public launch on 2026-09-23 corroborated by https://www.together.ai/blog/how-to-train-your-own-jev . Reviewed 2026-10-23. The fine-tuned weight license is being finalized; the base-model license alone does not establish open-source status.

**Zotero citation key:** `2026.TOGETHERAI.tev14bexperimental`

**Where it fits.** Together AI (2026), *Tev1-4B-experimental*, is the minimal adaptation baseline: ordinary supervised fine-tuning with the existing LM head, without a dedicated decision head. It parallels the answer-letter recipe of [Geuter et al.](#releasing-the-inner-jev-a-simple-recipe-for-open-decision-models).

**What it contains (provider claims).** A LoRA fine-tune of Qwen3.5-4B reads a state, one question and 2–24 labelled options, then generates a single answer letter. The accompanying recipe releases training code and data construction; a 0.8B variant is also available. Together hosts the 4B model with an advertised 32.8K context; the recipe trains at a 2,048-token sequence limit.

**Strengths.** Public weights and a concrete data/training recipe make the adaptation path inspectable and cheap to reproduce.

**Limitations.** The documented endpoint returns a letter; probability vectors and multi-question requests require an additional scoring layer and are not established by the card. The release is labelled experimental, and the weight license is unsettled. Development benchmarks and the base model's configured context do not establish independent transfer or validated long-context operation.

---

<a id="web-x58irxca"></a>

### 2026-09 — Intern-Decision-4B

**Venue / provenance:** InternLM model card on Hugging Face. [Primary source](https://huggingface.co/internlm/Intern-Decision-4B). Zotero records 2026-09-26. The official [first substantive upload](https://huggingface.co/internlm/Intern-Decision-4B/commit/0e5e6aa7d6d750e2b1504ba11a8136cb58aeb3cd) added the card, inference source and checkpoint that day. A [same-day public demo announcement](https://huggingface.co/internlm/Intern-Decision-4B/discussions/1) by Hugging Face's open-source team corroborates public availability; the discussion API records 2026-09-26 at 11:33:37 UTC. The date is not inferred from Git history alone. Reviewed 2026-10-20.

**Zotero citation key:** `2026.INTERNLM.interndecision4b`

**Where it fits.** InternLM (2026), *Intern-Decision-4B*, is the model card for the method described in the [Intern-Decision paper](#intern-decision-efficient-multimodal-decision-making-with-autoregressive-masked-language-modeling); the paper, not the card, is the primary technical evidence.

**What it contains (provider claims).** The assistant output is a complete JSON skeleton with one decision placeholder per field. One causal forward pass reads the logit immediately preceding each placeholder, restricts it to that field's candidate symbols and applies a saved calibration temperature. Inputs are shared text/JSON state, a named schema and optional images (up to eight); the official engine defaults to 8,192 total tokens. The card describes separate calibration/validation cases and a 96-case known-distribution pilot. Apache-2.0.

**Strengths.** Inference semantics, limits and calibration are specified precisely, making reproduction less ambiguous than generic text-generation examples.

**Limitations.** Provider benchmarks and a small diagnostic pilot do not establish broad distributional correctness. Generic Hub generation snippets do not use the documented decision-scoring path.

---

<a id="web-msejsvgw"></a>

### 2026-09 — Introducing GLiDE: The First Thinking Decision Model

**Venue / provenance:** Fastino blog post. [Primary source](https://fastino.ai/blog/introducing-glide-the-first-thinking-decision-model). Announcement date and byline from the primary page; reviewed 2026-10-23. Current model catalog and capability documentation supersede the announcement's older 40k context claim: https://docs.fastino.ai/concepts/models and https://docs.fastino.ai/concepts/glide-capabilities .

**Zotero citation key:** `2026.ALLAHYAR.introducingglidefirstthinkingdecisionmodel`

**Where it fits.** Allahyar and Newhauser (2026), *Introducing GLiDE: The First Thinking Decision Model*, make additional computation conditional on uncertainty inside a hosted product, the same idea that [StartLux-Decision](#startlux-decision-autothink-decision-models-with-reinforcement-learning-for-calibrated-deliberative-decisions) documents in a paper.

**What it contains (provider claims).** GLiDE first scores caller-defined options directly and reasons further on uncertain cases. Current documentation supports choice (2–255 options), yes/no and score outputs with probabilities, up to four images and a 65,536-token limit on the rendered state plus question; input usage sums the internal passes and questions. The announcement includes a provider-run benchmark comparison.

**Strengths.** Computation is tied to decision difficulty while structured probabilities are retained, and usage accounting acknowledges internal passes.

**Limitations.** The benchmark is provider-run. Because internal passes and questions both count, one request is not one forward pass, and cost depends on how often the model reasons. The later [GLiDE-27B release](#web-dlx8d2d5) provides downloadable weights. The exact model behind the hosted endpoint remains unconfirmed.

---

<a id="web-q9s5d6r2"></a>

### 2026-09 — Kev-27B

**Venue / provenance:** Kev project model card on GitHub (Jared Palmer). [Primary source](https://github.com/jaredpalmer/kev/blob/main/docs/model-cards/kev-27b.md). Card for Kev-27B v2 (Kev 1.0), explicitly released on 2026-09-30; this dates the documented release rather than the whole family's first experiment. Weights: https://huggingface.co/jaredpalmer/kev-27b . Reviewed 2026-10-23.

**Zotero citation key:** `2026.PALMER.kev27b`

**Where it fits.** Palmer (2026), *Kev-27B*, documents the largest member of an open, self-hosted decision-model family that several papers use as a baseline (for example [Rafe and Das](#benchmarking-system-one-decision-models-against-trained-classifiers-and-language-models-for-automated-decision-gates) and [Sharma et al.](#typedbench-a-benchmark-for-calibration-framing-sensitivity-and-cost-in-system-one-decision-models)).

**What it contains (provider claims).** Version 2 combines a fully fine-tuned Qwen3.8-27B torso (about 25.6B loaded parameters) with a small pointer head (about 2.6M parameters) and a fitted temperature. It answers choice, yes/no and ordinal-score questions over text/JSON state. The card separates a 65,536-token state limit from question overhead, describes the protocol used to validate that limit, and links Apache-2.0 training and serving code.

**Strengths.** Public weights, code and a dedicated context-validation protocol make the release inspectable; the card discloses its own selection risk.

**Limitations.** The card acknowledges checkpoint selection after earlier test results, so reported margins can be optimistic. Calibration and knowledge remain domain-dependent. Family size names are rounded backbone labels, not exact parameter totals, and the 65,536-token limit applies to this checkpoint only.

---

<a id="web-didlig3w"></a>

### 2026-10 — d1-2B

**Venue / provenance:** [Liquid AI model card](https://huggingface.co/LiquidAI/d1-2B), reviewed 2026-12-14. The date records the source as catalogued. A Hub timestamp alone cannot establish the date of public launch.

**Zotero citation key:** `2026.LIQUIDAI.d12b`

**Where it fits.** Liquid AI (2026), *d1-2B*. d1-2B accepts video as well as images and text.

**What it contains.** Built on LFM3-VL-2B, this release accepts named questions over a shared state within a stated 128K context. Its examples include multi-select classification, typed field extraction and object localization alongside single choices, yes/no judgments and scores.

**Strengths.** Multi-select outputs illustrate why a caller needs to distinguish independent labels from mutually exclusive alternatives.

**Limitations.** Video frames consume context and compute. The card’s context figure cannot predict throughput on a particular device. The LFM license governs the weights.

---

<a id="web-dlx8d2d5"></a>

### 2026-10 — GLiDE-27B

**Venue / provenance:** [Fastino model card](https://huggingface.co/fastino/GLiDE-27B), reviewed 2026-12-14. The date records the source as catalogued. A Hub timestamp alone cannot establish the date of public launch.

**Zotero citation key:** `2026.FASTINO.glide27b`

**Where it fits.** Fastino (2026), *GLiDE-27B*. GLiDE-27B provides a downloadable checkpoint with a 255-way readout.

**What it contains.** The checkpoint accepts text, JSON and images. Each question is rendered with its state and has a default budget of 40,000 tokens. The serving code exposes the direct readout and recurrent computation.

**Strengths.** The interface makes it possible to separate an ordinary forward pass from a run with extra computation.

**Limitations.** The hosted service has its own limits. The Fastino Community License applies to the downloaded release.

---

<a id="web-vqmadvb4"></a>

### 2026-10 — Drex-max-V1

**Venue / provenance:** [Nace.AI model card](https://huggingface.co/nace-ai/drex-max-v1), reviewed 2026-12-14. The date records the source as catalogued. A Hub timestamp alone cannot establish the date of public launch.

**Zotero citation key:** `2026.NACE.AI.drexmaxv1`

**Where it fits.** Nace.AI (2026), *Drex-max-V1*. Drex Max exposes a 27B multimodal model with a configurable request limit.

**What it contains.** A noncausal reader uses a 255-way head for choice, binary and ordered questions over text, JSON or images. The default request limit is 16,384 tokens. The card describes how the server can raise it within a 262,144-token model window.

**Strengths.** The documentation distinguishes the default request limit from the architectural window.

**Limitations.** A larger setting needs more memory. Public benchmark scores and results on private tests have different denominators. The Nace Open RAIL-M license applies.

---

<a id="web-mwjhy75j"></a>

### 2026-10 — Introducing Clef: our open-source decision models, and new RL fine-tuning platform

**Venue / provenance:** Cloudflare blog post. [Primary source](https://blog.cloudflare.com/clef-decision-models/). Publication date and byline verified against the primary page on 2026-10-20; no immutable PDF version.

**Zotero citation key:** `2026.CHEN.introducingclefouropensourcedecisionmodelsnewrlfinetuningplatform`

**Where it fits.** Chen, Reneau and Flansburg (2026), *Introducing Clef: our open-source decision models, and new RL fine-tuning platform*, describe an open architecture that adds explicit cross-field interaction to schema-bound scoring; [Zhang et al.](#typed-decision-models-on-tabular-data) evaluate it on tabular inputs.

**What it contains (provider claims).** Qwen backbones (Clef about 27B, Clef-flash about 9B) feed option-specific evidence routing and cross-field attention, so several schema fields are scored jointly. Training combines label-smoothed cross-entropy, a Brier loss and adapters, followed by an RL objective; the post also announces a hosted RL fine-tuning platform. Vision inputs are supported. Provider-run benchmark comparisons are reported. Apache-2.0 weights and code.

**Strengths.** Released inference code makes the architectural claims inspectable, and the post ties multi-field outputs to a concrete training design.

**Limitations.** Training data are internal and comparisons are provider-run. The released local encoder's default context and truncation differ from the hosted Workers limits. Typed outputs and benchmark wins do not validate general calibration or sequential reliability; the fine-tuning platform is a product capability, not evidence of better downstream outcomes.

---

<a id="web-gi68ips2"></a>

### 2026-10 — Introducing Strands Decider 2B: a small, open source, decision model

**Venue / provenance:** Strands Agents blog post. [Primary source](https://strandsagents.com/blog/introducing-strands-decider/). Publication date and byline verified against the primary page on 2026-10-20; no immutable PDF version.

**Zotero citation key:** `2026.BROOKER.introducingstrandsdecider2bsmallopensourcedecisionmodel`

**Where it fits.** Brooker, Chambers and Nonato de Paula (2026), *Introducing Strands Decider 2B: a small, open source, decision model*, document a small, local, experimentation-oriented decision model whose development history is public.

**What it contains (provider claims).** A Qwen3.5-2B torso (about 1.9B parameters) with a pointer head scores option positions against an answer position, adapted with LoRA. The release links code, training scripts and data, and the sequence of architecture iterations; it reports accuracy, Brier scores and hardware-specific latency, and illustrates a guardrail integration. The original recipe uses a 4,096-token window.

**Strengths.** Public development history and training materials support inspection and reproduction beyond a hosted API.

**Limitations.** Iterating architectures against a public benchmark risks benchmark-specific selection. Timing depends on hardware and input length, and the guardrail example does not establish safe deployment. Later backbones have separate cards and licenses.

---

<a id="web-bv5nwe2l"></a>

### 2026-10 — SII-Decision-27B-Full

**Provenance.** Official [model card](https://huggingface.co/jylin001206/SII-Decision-27B-Full), archived at revision `8f5a51dcde7b` on 2026-11-03: [primary text](papers/web/SII-Decision-27B-Full.txt). Zotero date 2026-10-01 is retained; no independent first-release date is inferred from the Hub creation timestamp.

**Zotero citation key:** `2026.LIN.siidecision27bfull`

**Where it fits.** A checkpoint-specific companion to Duan et al., General Decision Models: Benchmarking and Insights Beyond Jev. It separates full-rank adaptation from the related LoRA variants and provides training/inference provenance.

**What it contains.** Complete BF16 weights adapt the language linear layers of Qwen3.8-27B using reasoning-to-readout self-distillation. Choice, Noul and Score share an answer-slot interface with thinking disabled. The card records 39,279 training and 7,506 validation questions, loss weights, optimizer settings and checkpoint selection.

**Strengths.** The provider supplies an explicit inference contract, weight or adapter provenance and a public implementation link, making the documented interface inspectable without calling a paid service.

**Limitations.** The card reports one BF16 checkpoint score of 80.1734/100 on its fixed 58-benchmark suite, not a multi-seed estimate. NF4/INT8 deployment is not assigned that score. Retaining vision components does not establish multimodal decision training; the released decision interface is text-based.

**Evidence locations.** Archived model card: model/training, quickstart, inference and evaluation sections. Provider statements were read, not reproduced.

---

<a id="web-bh58bep7"></a>

### 2026-10 — Decision-2.0-Vega-27B

**Venue / provenance:** vLLM Semantic Router model card on Hugging Face. [Primary source](https://huggingface.co/vllm-sr/Decision-2.0-Vega-27B). Public Decision 2.0 release corroborated by the official project announcement/implementation issue dated 2026-10-03: https://github.com/vllm-project/semantic-router/issues/4479 . Earlier Hub creation is not treated as the public release date. Reviewed 2026-10-23.

**Zotero citation key:** `2026.VLLMSEMANTICROUTERTEAM.decision20vega27b`

**Where it fits.** vLLM Semantic Router Team (2026), *Decision-2.0-Vega-27B*, connects typed decisions to an established inference-routing project; [Chen et al.](#system1-arena-which-decisions-can-be-left-to-system-1) find it among the strongest System-1 models on static tasks.

**What it contains (provider claims).** Decision 2.0 spans size labels from 0.6B to 27B. The Vega card reports 29.37B actual parameters, a 32,768-token context and simultaneous choice, yes/no and score probabilities for several named questions over one shared text/JSON state, without prose generation. The Apache-2.0 runtime scores each question separately. Batching saves calls, but the default path recomputes the state for each row. Opting into prefix reuse can slightly change the scores.

**Strengths.** Weights, licensing and runtime behavior are public, enabling local inspection and version pinning.

**Limitations.** The card's evaluation is release-specific and includes maintainer-run comparisons. Size labels are not exact parameter totals, and smaller checkpoints have their own context limits. A shared forward pass bounds latency, not correctness, calibration transfer or sequential planning quality.

---

<a id="web-de9kqqlx"></a>

### 2026-10 — pplx-decider-v1.1-27b

**Venue / provenance:** Perplexity AI model card on Hugging Face. [Primary source](https://huggingface.co/perplexity-ai/pplx-decider-v1.1-27b). Zotero records 2026-10-06, the date of the [official public announcement](https://community.perplexity.ai/t/pplx-decider-v1-1-27b-our-updated-open-weights-multimodal-decision-model-is-now-available/6286). The [checkpoint history](https://huggingface.co/perplexity-ai/pplx-decider-v1.1-27b/commits/main) records an earlier release commit on 2026-10-05 whose original card described a private release; the registry preserves both dates. Reviewed 2026-10-20.

**Zotero citation key:** `2026.PERPLEXITYAI.pplxdeciderv1127b`

**Where it fits.** Perplexity AI (2026), *pplx-decider-v1.1-27b*, illustrates how checkpoint-specific execution details become part of a decision model's contract; the bidirectional-attention idea also appears in [StartLux-Decision](#startlux-decision-autothink-decision-models-with-reinforcement-learning-for-calibrated-deliberative-decisions).

**What it contains (provider claims).** A nominal 27B open-weight multimodal model (about 26.1B stored parameters) with a separate decision readout, noncausal full-attention layers alongside native linear-attention layers, and a saved calibration temperature to be applied exactly once. It accepts text/JSON state and images, reports Decision Index gains, and supplies source and checksum provenance. Apache-2.0.

**Strengths.** It names concrete reproduction hazards: changing the attention mask, using an incompatible output head, or applying the temperature twice.

**Limitations.** The leaderboard comparison is provider-run and does not separate the effect of extra training data from the mask change. Image settings can move inputs outside the evaluated distribution. The configured 262,144 positions are not a validated decision context. The announcement and the earlier commit are distinct events, and neither dates later card edits.

---

<a id="web-4u52t7rc"></a>

### 2026-10 — Open d1: Edge decision models for text, vision, and audio

**Venue / provenance:** Liquid AI blog post. [Primary source](https://www.liquid.ai/blog/d1-open). Publication date and byline verified against the primary page on 2026-10-20; no immutable PDF version.

**Zotero citation key:** `2026.LIQUIDAI.opend1edgedecisionmodelstextvisionaudio`

**Where it fits.** Liquid AI (2026), *Open d1: Edge decision models for text, vision, and audio*, extend decision models along the deployment (edge devices) and modality (audio) axes.

**What it contains (provider claims).** Two open-weight models: d1-3B (3.12B parameters, 32,768-token context, text/JSON and images) and the experimental d1-omni-600M (587M parameters, text, image and audio up to 30 s, 16,384 combined positions). Both return choice, yes/no and ordinal-score probabilities in one forward pass. The post describes distinct backbones and modality adaptation, reports benchmark results, and tabulates input-to-output latency on workstation and edge hardware, including long states and packed workloads. Weights use the LFM Open License v1.0, which carries a commercial-revenue condition.

**Strengths.** The per-device, per-input-length latency breakdown is more interpretable than a single headline speedup, and separate artifacts expose both architectures.

**Limitations.** The omni checkpoint is experimental; the vision benchmark split is private, and the post states that audio decision benchmarking remains unresolved. In image mode the omni model cuts state/question text to 896 tokens. The license is not permissive open source.

---

<a id="web-lelm4ubr"></a>

### 2026-10 — Introducing Microsoft-Decision-1, our model for fast decision-making

**Venue / provenance:** Microsoft Command Line blog post. [Primary source](https://commandline.microsoft.com/microsoft-decision-1-model-foundry/). Publication date and byline verified against the primary page on 2026-10-20; the article was updated after release and has no immutable PDF version.

**Zotero citation key:** `2026.SRIVASTAVA.introducingmicrosoftdecision1ourmodelfastdecisionmaking`

**Where it fits.** Srivastava (2026), *Introducing Microsoft-Decision-1, our model for fast decision-making*, represents the hosted, cloud-platform deployment branch; [Chen et al.](#system1-arena-which-decisions-can-be-left-to-system-1) include it as a System-1 baseline.

**What it contains (provider claims).** Qwen3.5-9B is post-trained to return option probabilities in a single pass for yes/no, choice, rating and rubric questions. The post compares it with other models across 36 benchmarks, reports perturbation-robustness, calibration and latency tests, states that evaluation benchmarks were held out from training, and names availability through Microsoft Foundry and OpenRouter.

**Strengths.** Accuracy, perturbation robustness, probability quality and runtime are reported separately, and benchmark exclusion from training is stated.

**Limitations.** These are provider claims without a reproducible training implementation or public weights. Its perturbation protocol differs from the adaptive context search of [JevOut](#jevout), so a low average flip rate does not rebut those adversarial findings. The deployed parameter total is not disclosed.

---

<a id="web-4sx3r3c2"></a>

### 2026-10 — d3-turbo: A Multimodal Decision Model that Reads Once

**Provenance.** Official [model card](https://huggingface.co/vllm-sr/d3-turbo), archived at revision `9df220de4ce5` on 2026-11-03: [primary text](papers/web/d3-turbo.txt). Zotero date 2026-10-19 is retained; no independent first-release date is inferred from the Hub creation timestamp.

**Zotero citation key:** `2026.VLLMSEMANTICROUTERTEAM.d3turbomultimodaldecisionmodelthatreadsonce`

**Where it fits.** A later serving and multimodal extension of the Decision 2.0 family already covered here. It distinguishes shared-state multi-question processing from field-by-field scoring.

**What it contains.** The current card describes a 26.09B multimodal Decision 3.0 model that shares one state read across multiple questions, returning choice, yes/no, ordinal, box and tracking outputs without free-form decoding. It documents 32,768 default tokens and optional 131,072-token long-context mode.

**Strengths.** The provider supplies an explicit inference contract, weight or adapter provenance and a public implementation link, making the documented interface inspectable without calling a paid service.

**Limitations.** Index and timing figures on the card are provider measurements, sometimes explicitly estimated rather than official leaderboard results. Box outputs always contain one box even if the object is absent. Hardware, question count and long-context flags qualify efficiency claims.

**Evidence locations.** Archived model card: model/training, quickstart, inference and evaluation sections. Provider statements were read, not reproduced.

---

<a id="web-k2xe3le4"></a>

### 2026-10 — Mammoth-1

**Venue / provenance:** [Baseten model card](https://huggingface.co/baselabs/mammoth-1), reviewed 2026-12-14. The date records the source as catalogued. A Hub timestamp alone cannot establish the date of public launch.

**Zotero citation key:** `2026.BASETEN.mammoth1`

**Where it fits.** Baseten (2026), *Mammoth-1*. Mammoth-1 scores typed questions over text and images with a 27B backbone.

**What it contains.** Baseten adapts Qwen3.5-27B for yes/no, choice and ordered score requests. The card documents a 16,384-token sequence limit and gives both hosted and local usage examples.

**Strengths.** The request examples specify how option names map to returned probabilities.

**Limitations.** The checkpoint and a particular hosted deployment can have different latency and pricing. Check the separate MIT and Apache notices.

---

<a id="web-q9x2h26h"></a>

### 2026-10 — Build more responsive apps with the Decisions API

**Venue / provenance:** OpenAI blog post (general-availability announcement). [Primary source](https://openai.com/index/decisions-api/). Public beta began on 2026-10-06; general availability on 2026-10-22. API specifications and pricing checked on 2026-10-23.

**Zotero citation key:** `2026.OPENAI.buildmoreresponsiveappsdecisionsapi`

**Where it fits.** OpenAI (2026), *Build more responsive apps with the Decisions API*, is the hosted decision endpoint of a general frontier-model provider; [Zhang et al.](#typed-decision-models-on-tabular-data) evaluate its beta ("GPT-6 Luna Decisions") on tabular inputs.

**What it contains (provider claims).** GPT-6 Luna answers predicates (a probability), choices (a distribution and confidence) and ordered-rubric scores, or refuses, through a dedicated endpoint. General availability adds native JSON input, shared-input caching, question-specific images, supported conversation/tool history and up to 400 questions per request. Input, cached input and cache writes are charged; output tokens are not.

**Strengths.** Answer semantics and usage accounting are specified, so applications need not parse generated prose.

**Limitations.** Weights, architecture and training details are unavailable. Latency examples are provider/customer workloads. API probabilities are not independently validated calibration. Beta and general-availability pricing differ, and a general Luna context window should not be assumed for this endpoint.

---

<a id="web-xwjnyvme"></a>

### 2026-10 — KnowLine-31B-Gen1

**Venue / provenance:** [PelaAI model card](https://huggingface.co/PelaAI/KnowLine-31B-Gen1), reviewed 2026-12-14. Release date given in the developer’s version history.

**Zotero citation key:** `2026.PELAAI.knowline31bgen1`

**Where it fits.** PelaAI (2026), *KnowLine-31B-Gen1*. KnowLine repeats short text prompts and sets temperatures by question type.

**What it contains.** PelaAI merges a learned adapter into Gemma 4 31B IT. The serving code repeats eligible text-only requests of at most 3,000 tokens. The model also retains the base vision tower. The release distinguishes the temperature for scores from that for choices and binary questions.

**Strengths.** The card records details that can change confidence even with identical weights.

**Limitations.** The repetition threshold is a serving rule. It gives no upper bound for ordinary context. The reported vision result is a provider evaluation.

---

<a id="web-apz3xfdy"></a>

### 2026-10 — Sieve-31B-v3

**Venue / provenance:** [Sthanika AI model card](https://huggingface.co/sthanika-ai/Sieve-31B-v3), reviewed 2026-12-14. The date records the source as catalogued. A Hub timestamp alone cannot establish the date of public launch.

**Zotero citation key:** `2026.STHANIKAAI.sieve31bv3`

**Where it fits.** Sthanika AI (2026), *Sieve-31B-v3*. Sieve scores answer labels directly after a full Gemma 4 fine-tune.

**What it contains.** Sieve-31B-v3 extracts probabilities from label logits for as many as 255 choices. The training prompts reach 16,384 tokens. The accompanying code exposes the request format and calibration settings.

**Strengths.** The release makes it possible to inspect the label mapping and how a score is derived from it.

**Limitations.** Training length and the maximum accepted by a particular server can differ. The leaderboard placement is dated.
