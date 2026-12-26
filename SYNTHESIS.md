# Decision models: cross-source synthesis

Consider a search agent deciding whether it has enough evidence to stop. The expensive part may be writing a defensible answer. The immediate question, however, has only two outcomes. A decision model lets an application describe the current state, supply the allowed responses and read a score for each. The application can use those scores to stop, keep searching or call a more capable model. Whether that choice saves time depends on what happens to the final answer.

The collection contains 33 research papers and 26 online sources. The [source summaries](SUMMARIES.md) locate the evidence, the [model comparison](DECISION_MODELS.md) records release contracts, and the [implementation guide](REPOSITORIES.md) identifies the code available for inspection. Results below are attributed to the studies that measured them. A provider’s specification answers a different question from an independent evaluation of the system using it.

## TL;DR

**The interface is the common idea.** An application can supply two possible routes, a longer candidate list or an ordered rubric. Almeida’s *Introducing System One Models & Jev* made that style of interaction prominent. Xunzhuo Liu et al.’s *Decision 1.0* demonstrates how little it tells us about the machinery beneath: a bidirectional encoder and a causal decoder can return the same three kinds of answer. Even a frozen LLM can score supplied labels. Any speed or accuracy claim needs a baseline with a comparably restricted output. [Jev release](SUMMARIES.md#web-qezz55x7) · [Decision 1.0](SUMMARIES.md#decision-1-0-towards-open-decision-foundation-models) · [LLM-as-Jev](SUMMARIES.md#llm-as-jev-llms-are-already-jev-style-decision-models-when-and-how-to-fine-tune-them)

**Confidence can buy a cheaper decision, under a measured rule.** Deußer et al., *Evaluating and Benchmarking the System One Model Jev*, compare Jev with restricted-token LLM baselines on 37 datasets. On Banking77, accuracy rises from 79.7% over all examples to 96.3% on the most confident half. Someone still has to handle the other half. Li et al., *JEV-as-a-Judge*, price that step: their frozen two-order cascade sends 31.5% of 1,610 held-out pairs to GPT-6 and scores 93.4% at 41.4% of its fee. RewardBench accounts for 83% of the pool. On JudgeBench alone, escalation reaches 65% and the cascade trails GPT-6. [Broad evaluation](SUMMARIES.md#deusser-benchmark) · [Judge cascade](SUMMARIES.md#jev-judge)

**The right unit of evaluation depends on what the software does next.** Shen et al., *MMDM*, report 76.00% hard single-select accuracy for their leading model and 36.81% exact-set accuracy on the multi-select evaluation. One plausible option is easier to recover than every applicable option. In a sequential setting, an early, plausible action can also prevent a later success. Haochen Liu et al., *Actor, Judge, or Teacher?*, find that Jev often puts an object away before satisfying a prerequisite. Yet after seeing the whole episode, it gives step-level feedback that trains a more successful policy. The actor and the teacher see different evidence and optimize different outcomes. [MMDM](SUMMARIES.md#mmdm-measuring-massive-multitask-decision-making) · [Actor, Judge, or Teacher?](SUMMARIES.md#actor-judge-or-teacher-understanding-decision-models-in-long-horizon-agents)

**End-to-end gains need an end-to-end explanation.** Cao et al., *SearchJev*, hold the large reasoner fixed and replace selected judgments inside a search system. Swapping out the small model’s sufficiency decision changes final accuracy much more than swapping out relevance. The reported runs make zero explicit fallback calls for short decisions, so they measure the value of assigning work to the smaller model, while the added benefit of the fallback threshold remains open. [SearchJev](SUMMARIES.md#searchjev)

## What a decision model is

The interface named by Almeida 2026 ([*Introducing System One Models & Jev*](SUMMARIES.md#web-qezz55x7))
and adopted by many releases takes a **state** (text, JSON and, for some
releases, images or audio), one or more **questions** with a primitive type and
an explicit option set, and returns a probability per option. Choice selects
from an unordered set; yes/no returns one binary probability; score assigns mass
to ordered levels and may report their expected index. Expected rubric scores
are not economic utilities, and the model cannot choose an action that was not
offered.

The corpus documents five design levers that distinguish these systems from a
chat LLM. They are independent, so improvements from one should not be credited
to another (*interpretation*):

1. **Restricted readout.** Probabilities come from a constrained scoring step
   rather than generated text: legal option-letter logits from the unchanged LM
   head (Cao et al. 2026, *SearchJev: A Calibrated System-1 Model for
   Search Agents*; Duan et al. 2026, *General Decision Models: Benchmarking and
   Insights Beyond Jev*; Geuter et al. 2026, *Releasing the Inner Jev: A Simple
   Recipe for Open Decision Models*), a learned pointer or option-marker head
   (Kev, Strands Decider and Laya, as described by their releases and by Rafe and
   Das 2026, *Benchmarking System One decision models against trained
   classifiers and language models for automated decision gates*), masked answer
   placeholders (Intern-Decision, below) or joint likelihood of prefix-free
   candidate suffixes (Li and Wagle 2026, *LLM-as-Jev: LLMs Are Already Jev-Style
   Decision Models -- When and How to Fine-Tune Them*). Tev1 is an exception
   that still generates an answer letter.
2. **Attention changes.** Zhuang et al. 2026 (*StartLux-Decision: AutoThink
   Decision Models with Reinforcement Learning for Calibrated Deliberative
   Decisions*) remove the causal mask in full-attention layers of their Instant
   models and report gains of up to 2.4 Decision Index points at four of five
   scales in matched runs; they note that this prevents reusing a
   question-independent document encoding. The pplx-decider card describes
   noncausal full-attention layers as part of its inference contract.
3. **Sharing work across questions.** Zhu et al. 2026 (*Intern-Decision: Efficient
   Multimodal Decision Making with Autoregressive Masked Language Modeling*)
   read every schema field from one causal pass without feeding answers between
   fields. A multi-question request need not work that way. StartLux and
   Decision 2.0 Vega score one row per question. Vega can batch those rows or
   optionally reuse their common prefix. A shared input alone tells us little
   about the computational cost of adding a field.
4. **Calibration training.** Proper-scoring losses (SearchJev's soft-target
   cross-entropy plus Brier; Clef's smoothed cross-entropy plus Brier, per its
   release post), RL against proper scores (RLCD² in StartLux; RLCD as described
   by Laya's developers and by the Jev launch post), self-distilled teacher
   distributions (SII-Decision) and post-hoc temperature scaling. StartLux
   refits temperatures after averaging weights. Vega returns raw probabilities
   at temperature one. Check the released configuration before assuming that
   the scores have been recalibrated.
5. **Selective computation.** Direct readout can be followed by gated reasoning
   (StartLux AutoThink; GLiDE), option-rotation averaging (Zhang et al. 2026,
   *AnyJev Technical Report*) or escalation to a larger model (SearchJev; Li et
   al. 2026, *JEV-as-a-Judge: Accept When Confident, Escalate When Unsure*).
   These change cost and accuracy together and must be accounted per decision,
   not per call.

## Model and architecture comparison

Facts below come only from sources in this library; "n.d." means not disclosed
or not established by those sources. Release dates, licenses, prices and
context limits are maintained in [DECISION_MODELS.md](DECISION_MODELS.md) and
are not repeated. Evidence keys name the sources:
**[DB]** Deußer et al. 2026, [*Evaluating and Benchmarking the System One Model Jev*](SUMMARIES.md#deusser-benchmark);
**[BC]** Li, He and Li 2026, [*Beyond Calibration: Do a Typed-Decision Model's Probabilities Obey the Probability Axioms?*](SUMMARIES.md#beyond-calibration-do-a-typed-decision-model-s-probabilities-obey-the-probability-axioms);
**[AJ]** Zhang et al. 2026, [*AnyJev Technical Report*](SUMMARIES.md#anyjev-technical-report);
**[SJ]** Cao et al. 2026, [*SearchJev: A Calibrated System-1 Model for Search Agents*](SUMMARIES.md#searchjev);
**[RD]** Rafe and Das 2026, [*Benchmarking System One decision models against trained classifiers and language models for automated decision gates*](SUMMARIES.md#benchmarking-system-one-decision-models-against-trained-classifiers-and-language-models-for-automated-decision-gates);
**[TB]** Sharma et al. 2026, [*TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models*](SUMMARIES.md#typedbench-a-benchmark-for-calibration-framing-sensitivity-and-cost-in-system-one-decision-models);
**[GDM]** Duan et al. 2026, [*General Decision Models: Benchmarking and Insights Beyond Jev*](SUMMARIES.md#general-decision-models);
**[SL]** Zhuang et al. 2026, [*StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions*](SUMMARIES.md#startlux-decision-autothink-decision-models-with-reinforcement-learning-for-calibrated-deliberative-decisions);
**[IJ]** Geuter et al. 2026, [*Releasing the Inner Jev: A Simple Recipe for Open Decision Models*](SUMMARIES.md#releasing-the-inner-jev-a-simple-recipe-for-open-decision-models);
**[LJ]** Li and Wagle 2026, [*LLM-as-Jev: LLMs Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them*](SUMMARIES.md#llm-as-jev-llms-are-already-jev-style-decision-models-when-and-how-to-fine-tune-them);
**[ID]** Zhu et al. 2026, [*Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling*](SUMMARIES.md#intern-decision-efficient-multimodal-decision-making-with-autoregressive-masked-language-modeling);
**[S1A]** Chen et al. 2026, [*System1-Arena: Which Decisions Can Be Left to System 1?*](SUMMARIES.md#system1-arena-which-decisions-can-be-left-to-system-1).
Provider records are linked by title in the first column; "card" denotes that record.

| Model (provider) | Backbone / size | Readout | Attention | How are multiple fields scored? | Weights | Calibration method | Evidence type |
|---|---|---|---|---|---|---|---|
| Jev 1.13 (TypeSafe; [*Introducing System One Models & Jev*](SUMMARIES.md#web-qezz55x7)) | n.d. [RD] | n.d.; probabilities on a two-decimal grid [BC, RD] | n.d. | Launch post describes parallel outputs; bundling ten questions moved answers no more than repeating a request [BC] | Hosted only | Launch post describes RLCD; under-confident on TypedBench [TB] | Provider claim; independent black-box evaluations |
| Decision 1.0 ([X. Liu et al., *Decision 1.0*](SUMMARIES.md#decision-1-0-towards-open-decision-foundation-models)) | Kai/Lex 0.57B each, four Qwen3.5-derived models 0.75–7.94B deployed | Type-specific encoder paths or shared causal candidate readout | Bidirectional or causal by variant | Per packed question | Open weights | Model-specific temperature fitting and workflow training | Developer report, Tables 1–3 |
| Laya (Convai Innovations; no primary record in library) | ModernBERT-large 421M encoder; mmBERT-base 322M multilingual [RD, TB] | Option-marker scorer [RD] | Encoder | n.d. | Apache-2.0 [TB] | RLCD per its developers; per-question-type temperatures [RD, TB] | Third-party evaluations only |
| Rev-gen1 mini and midi (Rao and Callison-Burch, [*Removing Position Bias in Decision Models*](SUMMARIES.md#removing-position-bias-in-decision-models)) | Qwen3.5-4B and 27B | Yes minus No logit per option | Isolated attention and recurrent paths | Shared request trie in the paper, separate inputs in the reference code | Open | Typed decisions with per-type temperatures set to one in the released configs | Paper and [reference scorer](REPOSITORIES.md#revtxt) |
| Kev family (Palmer; [*Kev-27B*](SUMMARIES.md#web-q9s5d6r2)) | Qwen3.5 0.8B/4B/9B + LoRA rank 16 [RD, TB]; 27B v2 fully fine-tuned Qwen3.8-27B torso (card) | Pointer head | Causal backbone; Qwen3.5 interleaves linear- and full-attention layers [TB] | n.d. | Open (card) | Stored temperatures 2.1–2.4 [RD, TB] | Model card; third-party evaluations |
| Tev1-4B-experimental (Together AI; [*Tev1-4B-experimental*](SUMMARIES.md#web-rgvmcn25)) | Qwen3.5-4B LoRA; 0.8B variant | Generates an answer letter through the ordinary LM head | Causal | No: one question, 2–24 options | Downloadable; weight license pending | n.d. | Model card |
| Intern-Decision 0.8B/2B/4B (InternLM; [*Intern-Decision-4B*](SUMMARIES.md#web-x58irxca)) | Qwen3.5; vision tower frozen [ID] | Native LM-head logit before each masked placeholder, restricted to legal symbols [ID] | Causal | **Yes**, no answers fed between fields [ID] | Open | Post-hoc temperature scaling [ID] | Paper + card |
| SearchJev 0.8B/4B (research) | Qwen3.5 + LoRA [SJ] | Single-token option labels via existing LM head [SJ] | Causal | n.d. | Code snapshot; weight release not established | Soft-target cross-entropy + Brier; held-out temperature per output type [SJ] | Paper |
| SII-Decision 4B/27B (research) | Qwen3.5-4B / Qwen3.8-27B [GDM] | Backbone's single-token label readout [GDM] | Causal | n.d. | Open [GDM] | Reasoning-to-readout self-distillation with KL anchor; no gold labels [GDM] | Paper (authors' own benchmark) |
| StartLux-Decision Instant 0.8B/2B/4B/9B/27B and AutoThink 4B/9B/27B (research) | Qwen3.5 / Qwen3.8 [SL] | Option letter at final prompt position; ≤26 options, grouping beyond [SL] | Instant: bidirectional in full-attention layers; AutoThink: causal, gated reasoning [SL] | No: questions scored independently [SL] | CC BY-NC 4.0 weights [SL] | RLCD² decision-weighted proper-score reward; policy-aware calibration [SL] | Paper |
| Jeff 1.1 (research) | Gemma 4 12B/31B, Qwen3.5-4B, Qwen3.6-27B [IJ] | Answer-letter head + LoRA, optional confidence-triggered reasoning [IJ] | Causal for 31B, bidirectional decision pass for the other three [IJ] | One question per forward pass (Appendix A) | Non-commercial weights | Per-type temperature scaling [IJ] | Paper and released code |
| AnyJev (readout recipe) | Any frozen open LLM [AJ] | Restricted label logits, label-prior division, cyclic option rotations [AJ] | Unchanged | No: one prefill per rotation [AJ] | Code only; no new weights | Separately fitted temperature [AJ] | Paper |
| LLM-as-Jev (readout + fine-tuning recipe) | Qwen3.5-4B, Qwen3-0.6B [LJ] | Joint likelihood of prefix-free numeric suffixes [LJ] | Unchanged | No | No verified code | KL-anchored listwise LoRA [LJ] | Paper |
| FinJev (Yang et al., [*FinJev: A System One Model for Multi-Task Financial Risk Scoring*](SUMMARIES.md#finjev-a-system-one-model-for-multi-task-financial-risk-scoring)) | Clef-Flash 9B with LoRA | Clef decision head | Inherited from Clef-Flash | Yes. All questions for one financial case share a forward pass (§3.1) | Downloadable adapter | Supervised probability losses, then queue rewards in the paper’s second stage | Paper and [release code](REPOSITORIES.md#finjev) |
| Clef / Clef-flash (Cloudflare; [*Introducing Clef: our open-source decision models, and new RL fine-tuning platform*](SUMMARIES.md#web-mwjhy75j)) | Qwen backbones, nominal 27B / 9B | Joint-schema head with option-specific evidence routing | Cross-field attention in head | Yes (provider) | Open | Smoothed cross-entropy + Brier; later RL objective | Provider claim + inference code |
| Strands Decider 2B ([*Introducing Strands Decider 2B: a small, open source, decision model*](SUMMARIES.md#web-gi68ips2)) | Qwen3.5-2B torso | Pointer head (an earlier slot-head alternative was removed upstream in October) | Causal | n.d. | Open | Temperature fitted per question kind (code) | Provider claim + training code |
| Decision 2.0 family (vLLM Semantic Router; [*Decision-2.0-Vega-27B*](SUMMARIES.md#web-bh58bep7)) | Size labels 0.6B–27B; Vega 29.37B actual | Candidate readout | n.d. | Vega batches separate rows, with optional prefix reuse | Open | Vega uses temperature 1 | Model card + code |
| d3-turbo (vLLM Semantic Router; [model card](SUMMARIES.md#web-4sx3r3c2)) | Nominal 27B, 26.09B stored tensors | Shared-state typed heads; choice, yes/no, ordinal score, box and track | Single state read (provider); exact mask checkpoint-specific | Yes | Apache-2.0 | Provider reports calibration; transfer unverified | Pinned model card |
| Bespoke-Nimble-9B ([model card](SUMMARIES.md#web-qpqupnhn)) | Qwen3.5-9B + LoRA adapter | Field-by-field option scoring | Backbone-dependent | No shared multi-field pass | Apache-2.0 adapter; base required | Current card uses temperature 1.0, no fitted temperature | Pinned model card; evaluated in [AJ] |
| SII-Decision-27B-Full ([model card](SUMMARIES.md#web-bv5nwe2l)) | Qwen3.8-27B; full-rank adaptation | Reasoning-distilled first-token option scores | Causal | Independent question scoring | Apache-2.0 | n.d. | Pinned model card, single checkpoint across 58 benchmarks. Related research [GDM] |
| pplx-decider-v1.1-27b (Perplexity; [*pplx-decider-v1.1-27b*](SUMMARIES.md#web-de9kqqlx)) | Nominal 27B | Separate decision readout | Noncausal full-attention layers (card; also noted in [SL]) | n.d. | Open | One saved temperature | Model card + code |
| H2O-Lightning-4B ([*H2O-Lightning-4B*](SUMMARIES.md#web-skwpxqtg)) | Qwen3.5-4B | Serving shim over choice, yes/no and score | One-way or two-way reading mode | n.d. | Open | Saved calibration plus yes/no adjustment | Model card + code |
| d1-3B / d1-omni-600M (Liquid AI; [*Open d1: Edge decision models for text, vision, and audio*](SUMMARIES.md#web-4u52t7rc)) | Distinct backbones; omni is a 587M encoder | Decision head | Omni: encoder | n.d. | Downloadable, commercial-use condition | n.d. | Provider claim + inference code |
| Microsoft-Decision-1 ([*Introducing Microsoft-Decision-1, our model for fast decision-making*](SUMMARIES.md#web-lelm4ubr)) | Qwen3.5-9B post-trained | Single-pass option probabilities | n.d. | n.d. | Hosted only | n.d. (provider reports calibration) | Provider claim; evaluated in [S1A] |
| GLiDE ([hosted](SUMMARIES.md#web-msejsvgw) and [checkpoint](SUMMARIES.md#web-dlx8d2d5)) | 27B checkpoint, hosted size unconfirmed | Option scoring with optional extra computation | Bidirectional in full-attention layers of the reported model | Several questions, separate rendered prompts | Community license for 27B | Soft teacher targets | [Technical report](SUMMARIES.md#glide-a-fast-calibrated-decision-model-distilled-from-reasoning-teachers) and card |
| Drex Max ([Nace.AI](SUMMARIES.md#web-vqmadvb4)) | 27B dense | 255-way decision head | Noncausal | Multiple questions per state | Open RAIL-M | Adjusted feedback during training | [Drex report](SUMMARIES.md#towards-foundation-decision-models-drex) and card |
| [Sieve-31B-v3](SUMMARIES.md#web-apz3xfdy) and [KnowLine-31B-Gen1](SUMMARIES.md#web-xwjnyvme) | Gemma 4 31B IT | Sieve uses label logits, KnowLine repeats short text prompts | See serving code | Several questions supported | Apache-2.0 | KnowLine uses question-specific temperatures | Developer cards |
| [Mammoth-1](SUMMARIES.md#web-k2xe3le4) | Qwen3.5-27B | Typed option scores | n.d. | Several questions per request | MIT and Apache-2.0 | n.d. | Baseten card |
| [d1-2B](SUMMARIES.md#web-didlig3w) | LFM3-VL-2B | Named typed answers, including extraction | Hybrid attention | Several questions per state | LFM 1.0 | See serving code | Liquid AI card |
| Solar Decide (Upstage; [*Solar Decide*](SUMMARIES.md#web-qzkmbk7l)) | Built on Solar Mini 4 | n.d. | n.d. | n.d. | Hosted beta | n.d. | Provider claim |
| Mercury Decide (Inception; [*Mercury Decide: Create a decision*](SUMMARIES.md#web-ps2pzgda)) | n.d. | n.d. | n.d. | Shared state, named questions | Hosted only | n.d. | Provider API reference |
| Decisions API, GPT-6 Luna (OpenAI; [*Build more responsive apps with the Decisions API*](SUMMARIES.md#web-q9x2h26h)) | n.d. | n.d. | n.d. | Up to 400 questions per request; pass structure n.d. | Hosted only | n.d. | Provider claim; evaluated in [S1A] |

*Interpretation:* many open releases combine a Qwen-family decoder with a
restricted readout. Head design, attention mask, calibration, reuse of shared
inputs and exposure to similar tasks all vary.
Microsoft names the Qwen3.5-9B backbone of its hosted model. The hosted
services disclose too little about the other design choices and training data
to isolate the source of a performance difference.

## Timeline & lineage

Dates follow the **filed PDF version**, not initial publication. Same-month
entries follow the confirmed version day. Connections below are conceptual and
are not claims about training-data inheritance or priority.

| Date | Paper | What it added | Builds on |
|---|---|---|---|
| 2026-09 | Liu et al. (2026), [Decision 1.0: Towards Open Decision Foundation Models](SUMMARIES.md#decision-1-0-towards-open-decision-foundation-models) | Six released models implement one runtime schema with two backbone families | Jev interface, mmBERT and Qwen3.5 |
| 2026-09 | Li et al. (2026), [Beyond Calibration: Do a Typed-Decision Model's Probabilities Obey the Probability Axioms?](SUMMARIES.md#beyond-calibration-do-a-typed-decision-model-s-probabilities-obey-the-probability-axioms) | Label-free logical checks expose inconsistency between negation, disjunction, yes/no and categorical probabilities. | Probability coherence beyond marginal calibration |
| 2026-09 | Zhang et al. (2026), [AnyJev Technical Report](SUMMARIES.md#anyjev-technical-report) | Frozen-LLM readouts separate label-prior correction, option-order averaging, calibration and adaptive rotation cost. | Restricted next-token probabilities and permutation averaging |
| 2026-10 | Rafe and Das (2026), [Benchmarking System One decision models against trained classifiers and language models for automated decision gates](SUMMARIES.md#benchmarking-system-one-decision-models-against-trained-classifiers-and-language-models-for-automated-decision-gates) | Matched decision gates compare specialist models, trained classifiers and LLM readouts under calibration, rejection and cascade costs. | Supervised baselines, selective risk and application-level routing |
| 2026-10 | Xu et al. (2026), [JevOut: Natural Context Can Flip Decision Models](SUMMARIES.md#jevout) | Answer-preserving context search exposes confident errors; filed 8 October | Input invariance and robustness |
| 2026-10 | Sharma et al. (2026), [TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models](SUMMARIES.md#typedbench-a-benchmark-for-calibration-framing-sensitivity-and-cost-in-system-one-decision-models) | Policy-generated tasks evaluate wording robustness, calibration noise floors and decisions under asymmetric costs. | Typed interfaces, programmatic ground truth and selective prediction |
| 2026-10 | Duan et al. (2026), [General Decision Models: Benchmarking and Insights Beyond Jev](SUMMARIES.md#general-decision-models) | Analytic uncertainty, system failures and reasoning distillation; filed 12 October | Typed decisions and agent evaluation |
| 2026-10 | Rao and Callison-Burch (2026), [Decision Models vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places](SUMMARIES.md#decision-models-vs-llms-as-rubric-judges-cheaper-faster-and-wrong-in-the-same-places) | Jev and Decider are inexpensive rubric judges, but correlated errors limit confidence cascades even with stronger fallback models. | Human-labelled rubric evaluation, correlated errors and cascade cost |
| 2026-10 | Li and Wagle (2026), [LLM-as-Jev: LLMs Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them](SUMMARIES.md#llm-as-jev-llms-are-already-jev-style-decision-models-when-and-how-to-fine-tune-them) | Prefix-free candidate scoring tests when frozen LLMs suffice and when anchored fine-tuning or bounded reasoning helps. | Joint candidate likelihood, constrained readout and KL-regularized adaptation |
| 2026-10 | Imperatrice et al. (2026), [Are AI Decision Models Biased? A Case Study of Jev](SUMMARIES.md#are-ai-decision-models-biased-a-case-study-of-jev) | Behavioral tasks distinguish selected answers from probability shifts under irrelevant context, framing and option order. | Cognitive-bias paradigms and controlled input variation |
| 2026-10 | Zhang et al. 2026 — [Typed Decision Models on Tabular Data](SUMMARIES.md#typed-decision-models-on-tabular-data) | Four decision models and three LLMs separate option-format robustness from table-serialization robustness. | Semantic-preserving rewrites of tabular decisions and selective re-querying |
| 2026-10 | Zhu et al. (2026), [Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling](SUMMARIES.md#intern-decision-efficient-multimodal-decision-making-with-autoregressive-masked-language-modeling) | Multimodal masked decision training scores multiple fields in one causal pass, with separate calibration and handoff evaluations. | Native LM-head scoring, multimodal inputs and post-hoc calibration |
| 2026-10 | Chen et al. 2026 — [System1-Arena: Which Decisions Can Be Left to System 1?](SUMMARIES.md#system1-arena-which-decisions-can-be-left-to-system-1) | Shared probability-scoring requests separate strong static decisions from weak closed-loop control across 30 models. | Typed decisions, broad benchmarks and latency-aware closed-loop evaluation |
| 2026-10 | Yang et al. (2026), [What Can't Jev Decide? Probing the Limits of One-Pass Decision Models](SUMMARIES.md#what-can-t-jev-decide-probing-the-limits-of-one-pass-decision-models) | Controlled state-tracking and real-task probes distinguish accurate lookup from multi-step state reconstruction; confidence misses errors inherited from stale summaries. | One-pass computation limits and confidence-based handoff |
| 2026-10 | Zhuang et al. (2026), [StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions](SUMMARIES.md#startlux-decision-autothink-decision-models-with-reinforcement-learning-for-calibrated-deliberative-decisions) | Instant and AutoThink models combine bidirectional readout, selective reasoning and decision-weighted probability rewards. | Direct option scoring, reasoning supervision and proper scoring rules |
| 2026-10 | Deußer et al. (2026), [Evaluating and Benchmarking the System One Model Jev](SUMMARIES.md#deusser-benchmark) | v2 combines the 37-dataset static benchmark with sequential environments: static confidence and near-optimal one-step actions do not ensure effective multi-step control | Typed choice, binary and ordinal interfaces |
| 2026-10 | Li et al. (2026), [JEV-as-a-Judge: Accept When Confident, Escalate When Unsure](SUMMARIES.md#jev-judge) | Frozen and prospective escalation tests; filed 29 October | Selective prediction and cascaded judging |
| 2026-10 | Rafe and Das (2026), [Estimating uncoded crash factors with tabular foundation and system one models: Kumo Tabular and Jev](SUMMARIES.md#estimating-uncoded-crash-factors-with-tabular-foundation-and-system-one-models-kumo-tabular-and-jev) | Sampled narratives help correct population totals estimated from structured records. | Survey sampling and human validation |
| 2026-10 | Subramanian (2026), [To Jev or Not to Jev: When Can System-1 Decision Models Replace LLM Judges?](SUMMARIES.md#to-jev-or-not-to-jev-when-can-system-1-decision-models-replace-llm-judges) | Judge quality depends on the task, access to a reference answer and the option to escalate. | Pairwise judging and selective escalation |
| 2026-11 | Shen et al. (2026), [MMDM: Measuring Massive Multitask Decision Making](SUMMARIES.md#mmdm-measuring-massive-multitask-decision-making) | Static benchmark separates complete valid-set recovery and soft-label fidelity from single-select accuracy on long inputs and large option sets. | Typed probability outputs, constrained selection and source-grounded task construction |
| 2026-11 | Liu et al. (2026), [Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents](SUMMARIES.md#actor-judge-or-teacher-understanding-decision-models-in-long-horizon-agents) | Retrospective progress judgments improve policy training on two environments | Jev, GPT Decisions, Decider and GRPO |
| 2026-11 | Cao et al. (2026), [SearchJev: A Calibrated System-1 Model for Search Agents](SUMMARIES.md#searchjev) | Six search decisions, matched one-hot supervision and peer comparisons in v3 | Direct readout and hybrid search control |
| 2026-11 | Geuter et al. 2026 — [Releasing the Inner Jev: A Simple Recipe for Open Decision Models](SUMMARIES.md#releasing-the-inner-jev-a-simple-recipe-for-open-decision-models) | Jeff 1.1 measures the gains from supervised adaptation and the cost of reasoning on low-confidence questions. | Frozen instruction-tuned LMs, temperature calibration and supervised LoRA |
| 2026-11 | Allahyar et al. (2026), [GLiDE: a fast, calibrated decision model distilled from reasoning teachers](SUMMARIES.md#glide-a-fast-calibrated-decision-model-distilled-from-reasoning-teachers) | GLiDE distils a reasoning teacher’s option probabilities into a single-pass model. | Teacher distillation |
| 2026-11 | Dhankhar et al. (2026), [Towards foundation decision models: Drex](SUMMARIES.md#towards-foundation-decision-models-drex) | Drex compares supervised training and reinforcement learning across a family of typed predictors. | Adjusted feedback and consistency |
| 2026-11 | Zhuang et al. (2026), [Beyond Ranking: Are Decision Models Calibrated Relevance Scorers?](SUMMARIES.md#beyond-ranking-are-decision-models-calibrated-relevance-scorers) | Relevance ranking survives a scale error large enough to mislead a cutoff rule. | Retrieval and calibration |
| 2026-12 | Gondara et al. (2026), [Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection](SUMMARIES.md#evaluating-jev-style-decision-models-against-llm-judges-for-data-selection) | Every scorer overestimates human approval in the selected top quarter. | Human labels and matched backbones |
| 2026-12 | Rastogi and Saravia (2026), [Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models](SUMMARIES.md#small-heads-strong-decisions-a-controlled-study-of-typed-decision-models) | With training held fixed, backbone size matters more than readout complexity. | Controlled readout ablations |
| 2026-12 | Sifa et al. (2026), [When Can You Trust a Jev Probability? Typed Decision Models as Measurements](SUMMARIES.md#when-can-you-trust-a-jev-probability-typed-decision-models-as-measurements) | A calibrated average can hide the loss of information about which answers are wrong. | Proper scoring rules |
| 2026-12 | Yang et al. (2026), [FinJev: A System One Model for Multi-Task Financial Risk Scoring](SUMMARIES.md#finjev-a-system-one-model-for-multi-task-financial-risk-scoring) | Training on review queues improves recall at 10% with little change in overall ranking. | Clef-Flash and supervised risk scoring |
| 2026-12 | Dan et al. (2026), [Decision Models Are Fast but Lenient Judges](SUMMARIES.md#decision-models-are-fast-but-lenient-judges) | Answering a question correctly gives little assurance that the judge will reject a wrong answer. | Matched solving and verification |
| 2026-12 | Churilova and Sergazinov (2026), [Under Insufficient Evidence, Decision Models Become Confidently Wrong, and a Decision Sink Fixes It](SUMMARIES.md#under-insufficient-evidence-decision-models-become-confidently-wrong-and-a-decision-sink-fixes-it) | An explicit abstention option cuts confident errors when supporting text is missing. | Context sufficiency and selective prediction |
| 2026-12 | Rao and Callison-Burch (2026), [Removing Position Bias in Decision Models](SUMMARIES.md#removing-position-bias-in-decision-models) | Rev isolates both attention and recurrent state to score options independently. | Shared prefixes and hybrid transformers |

## Web-source timeline

These 26 selected records have no PDFs. Verified announcement dates and
year-only undated cards are distinguished in the [web registry](papers/web_sources.json).
A checkpoint upload is not automatically a public release. Source dates and
current model specifications are separate; see [DECISION_MODELS.md](DECISION_MODELS.md).

| Date | Source | Role |
|---|---|---|
| 2026 | H2O.ai 2026 — [H2O-Lightning-4B](SUMMARIES.md#web-skwpxqtg) | Open-weight probability readout with a concrete serving contract |
| 2026 | Inception 2026 — [Mercury Decide: Create a decision](SUMMARIES.md#web-ps2pzgda) | Hosted decision contract and modality/request-size boundaries |
| 2026 | TypeSafe 2026 — [Autoresearch feature discovery](SUMMARIES.md#web-q3fc6w8v) | Uses validation errors to propose new questions about text. |
| 2026-09 | Edamame Labs 2026 — [tab-jev: Pluggable framework for predictions on mixed text and tabular data](SUMMARIES.md#web-ttng3mjx) | Combines typed predictions about text with the original numeric features. |
| 2026-09-15 | Almeida 2026 — [Introducing System One Models & Jev](SUMMARIES.md#web-qezz55x7) | Provider interface and motivation |
| 2026-09-18 | Bespoke-Nimble-9B — [model card](SUMMARIES.md#web-qpqupnhn) | A compact adaptation baseline with an explicit prompt builder and probability calculation. It is an adapter requiring the separately licensed base checkpoint, not a standalone merged model. |
| 2026-09-22 | Upstage 2026 — [Solar Decide](SUMMARIES.md#web-qzkmbk7l) | Hosted long-context typed scoring and Korean-language deployment |
| 2026-09-23 | Together AI 2026 — [Tev1-4B-experimental](SUMMARIES.md#web-rgvmcn25) | Native answer-token readout and reproducible adaptation recipe |
| 2026-09-26 | InternLM 2026 — [Intern-Decision-4B](SUMMARIES.md#web-x58irxca) | Multi-field readout and calibration; 26 September upload and public demo |
| 2026-09-30 | Sahibzada Allahyar, Mary Newhauser 2026 — [Introducing GLiDE: The First Thinking Decision Model](SUMMARIES.md#web-msejsvgw) | Variable inference effort behind a typed decision interface |
| 2026-09-30 | Jared Palmer 2026 — [Kev-27B](SUMMARIES.md#web-q9s5d6r2) | Open-source candidate readout, adaptation and context validation |
| 2026-10 | Liquid AI 2026 — [d1-2B](SUMMARIES.md#web-didlig3w) | d1-2B accepts video as well as images and text. |
| 2026-10 | Fastino 2026 — [GLiDE-27B](SUMMARIES.md#web-dlx8d2d5) | GLiDE-27B provides a downloadable checkpoint with a 255-way readout. |
| 2026-10 | Nace.AI 2026 — [Drex-max-V1](SUMMARIES.md#web-vqmadvb4) | Drex Max exposes a 27B multimodal model with a configurable request limit. |
| 2026-10-01 | Chen et al. 2026 — [Introducing Clef: our open-source decision models, and new RL fine-tuning platform](SUMMARIES.md#web-mwjhy75j) | Open architecture and adaptation |
| 2026-10-01 | Brooker et al. 2026 — [Introducing Strands Decider 2B: a small, open source, decision model](SUMMARIES.md#web-gi68ips2) | Local model and public development materials |
| 2026-10-01 | SII-Decision-27B-Full — [model card](SUMMARIES.md#web-bv5nwe2l) | A checkpoint-specific companion to Duan et al., General Decision Models: Benchmarking and Insights Beyond Jev. It separates full-rank adaptation from the related LoRA variants and provides training/inference provenance. |
| 2026-10-03 | vLLM Semantic Router Team 2026 — [Decision-2.0-Vega-27B](SUMMARIES.md#web-bh58bep7) | Serving-integrated open decision models across several model sizes |
| 2026-10-06 | Perplexity AI 2026 — [pplx-decider-v1.1-27b](SUMMARIES.md#web-de9kqqlx) | Checkpoint-specific inference contract; public announcement |
| 2026-10-07 | Liquid AI 2026 — [Open d1: Edge decision models for text, vision, and audio](SUMMARIES.md#web-4u52t7rc) | Edge and modality expansion |
| 2026-10-09 | Srivastava 2026 — [Introducing Microsoft-Decision-1, our model for fast decision-making](SUMMARIES.md#web-lelm4ubr) | Hosted release and provider evaluation |
| 2026-10-19 | d3-turbo: A Multimodal Decision Model that Reads Once — [model card](SUMMARIES.md#web-4sx3r3c2) | A later serving and multimodal extension of the Decision 2.0 family already covered here. It distinguishes shared-state multi-question processing from field-by-field scoring. |
| 2026-10-21 | Baseten 2026 — [Mammoth-1](SUMMARIES.md#web-k2xe3le4) | Mammoth-1 scores typed questions over text and images with a 27B backbone. |
| 2026-10-22 | OpenAI 2026 — [Build more responsive apps with the Decisions API](SUMMARIES.md#web-q9x2h26h) | Hosted typed decisions, shared-input caching and explicit endpoint billing |
| 2026-10-24 | PelaAI 2026 — [KnowLine-31B-Gen1](SUMMARIES.md#web-xwjnyvme) | KnowLine repeats short text prompts and sets temperatures by question type. |
| 2026-10-27 | Sthanika AI 2026 — [Sieve-31B-v3](SUMMARIES.md#web-apz3xfdy) | Sieve scores answer labels directly after a full Gemma 4 fine-tune. |

## Decisions and available information

Deußer et al. 2026 (*Evaluating and Benchmarking the System One Model Jev*) and
Duan et al. 2026 (*General Decision Models: Benchmarking and Insights Beyond Jev*)
evaluate mappings from state, instruction and finite options to probabilities.
The application supplies the candidates; the model neither discovers a feasible
set nor shows that all useful actions were offered.

Cao et al. 2026 (*SearchJev: A Calibrated System-1 Model for Search
Agents*) make the controller explicit: bounded relevance and sufficiency
judgments guide search while a larger model generates queries and answers;
verification is a post-hoc support score that does not control the loop. Li et al. 2026 (*JEV-as-a-Judge: Accept When Confident, Escalate When
Unsure*) decide whether to accept a cheap verdict or pay for a fallback; their
threshold rules minimize expense under an empirical accuracy tolerance, not an
optimum under arbitrary error costs. Xu et al. 2026 (*JevOut: Natural Context Can
Flip Decision Models*) show that answer-preserving context can redirect selection:
a schema constrains output form, not interpretation of the evidence.

| Axis | Supported by the corpus | Not established by the corpus |
|---|---|---|
| Objective | Accuracy, probability quality, selective risk, fees, latency | A shared utility function across studies |
| Decision variables | Labels, rubric levels, tool choices, escalation | General continuous or combinatorial optimization |
| Constraints | Schemas, input limits, controller rules, empirical tolerances | Guaranteed real-world constraint satisfaction |
| Uncertainty | Top-label confidence, binary and full distributions, analytic probes | Universal calibration under shift |
| Information | Text, evidence, history and some multimodal inputs | Sufficient state for an underlying environment |
| Sequential behavior | Search and tool-agent experiments, closed-loop environments | Optimal-policy or cumulative-regret guarantees |
| Causal assumptions | Controlled component comparisons within harnesses | Identification of counterfactual policy value |
| Cost | Measured fees and runtime under stated protocols | Hardware-independent efficiency rankings |

The v2 extension of Deußer et al. 2026 (*Evaluating and Benchmarking the System
One Model Jev*) makes this distinction concrete: Jev solves 35% of unseen
ALFWorld tasks, 42% of TextWorld games and 21% of BabyAI-Text missions, while
choosing optimal Blackjack actions 90% of the time. Repeated ineffective actions
and FrozenLake detour failures show that one-step selection and accumulated
environment control are different tests. These are task-specific observations,
not a universal claim that direct decision models cannot act sequentially.

Haochen Liu et al. (2026, [*Actor, Judge, or Teacher?*](SUMMARIES.md#actor-judge-or-teacher-understanding-decision-models-in-long-horizon-agents)) test what changes when the outcome becomes visible. On ALFWorld, Jev succeeds as an actor on 42.9% of tasks. The smaller Qwen policy trained with its hindsight progress scores succeeds on 82.9%, against 72.8% for the reported GRPO baseline. Simply asking the hindsight judge about eventual success yields 69.3%. Hindsight helps when the question distinguishes the contribution of a single step. Only the teacher gets the completed trajectory during training.

A practical example shows why the unit of analysis matters. In [Estimating uncoded crash factors with tabular foundation and system one models: Kumo Tabular and Jev](SUMMARIES.md#estimating-uncoded-crash-factors-with-tabular-foundation-and-system-one-models-kumo-tabular-and-jev), Rafe and Das (2026) give the structured fields of every crash to Kumo Tabular and selected narratives to Jev. Reading the cases where the two disagree finds discrepancies much more often than reading at random. Estimating prevalence calls for a different sample. The authors use known sampling probabilities and human judgments to correct the population totals. Counting positive verdicts on the priority list would exaggerate disagreement.

The same distinction applies when a model creates features. [Edamame Labs’ tab-jev](SUMMARIES.md#web-ttng3mjx) combines typed probabilities with numeric fields. [TypeSafe’s feature discovery example](SUMMARIES.md#web-q3fc6w8v) goes further and lets a language model propose new questions after seeing errors. A test set for this procedure has to remain unseen during question design as well as classifier fitting.

## Readout, adaptation and selective computation

**Readout alone recovers much capability.** Zhang et al. 2026 (*AnyJev Technical
Report*) average option rotations and divide out a label prior estimated without
gold labels; adaptive stopping reads 7.3 of 18 rotations and serves 2.22× as many
decisions per second on vLLM, but the disjoint selection/verification analysis
that supports a reliable bound reads 10.6. Li and Wagle 2026 (*LLM-as-Jev: LLMs
Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them*) score
prefix-free numeric suffixes jointly: frozen Qwen3.5-4B reaches 81.4% on the 231
public JevBench items (Jev 1.13.0: 86.6% in the same table), beats isolated
scoring on the same backbone (81.4% versus 76.2%) and reaches 94.8% with
budgeted native thinking, matching GPT-5.6 Sol. Geuter et al. 2026 (*Releasing
the Inner Jev: A Simple Recipe for Open Decision Models*) report zero-shot Gemma 4
31B at 79.6 Capability on their OpenDecisions set against Jev's 80.1. Computation
differs across these procedures: one prefill per rotation, extra suffix steps or
a reasoning trace are not one forward pass, and none creates new knowledge.

**Adaptation helps where the task family is represented.** Geuter et al. report a sizable gain on the set they used to develop Jeff 1.1. Gemma 4 31B rises from 79.6 to 89.0 OpenDecisions Capability in a single pass. Across seven held-out datasets its average accuracy moves from 88.4% to 88.2%, while the 4B Qwen model gains 8.2 percentage points. The development-set gain alone therefore gives little guidance about which backbone benefits on a new task. Li and
Wagle's gains concentrate in represented domains (the 0.6B model's Banking77
accuracy rises from 22.2% to 60.5%), and training only on intents without
anchors lowers JevBench accuracy from 81.4% to 74.9%. Zhuang et al. 2026
(*StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for
Calibrated Deliberative Decisions*) report that added training families improve
the corresponding tasks of DecisionPivot's reused-task track by 8.6 points,
against 0.3 points on tasks outside those families.
Duan et al. 2026 (*General Decision Models: Benchmarking and Insights Beyond
Jev*) self-distil reasoning into a readout: SII-Decision-27B slightly exceeds
Jev on JEVal (79.24 versus 78.38) with the lowest ECE there (0.0149).

**Architecture and inference effort are separate levers.** Zhu et al. 2026
(*Intern-Decision: Efficient Multimodal Decision Making with Autoregressive
Masked Language Modeling*) read several schema fields in one causal pass.
StartLux's Instant models change the attention mask, while AutoThink reasons up
to 4,096 tokens only when top probability is below 0.9; on DecisionPivot it gains
11.5–18.4 pair-accuracy points over Instant (86.9% at 27B), and RLCD² cuts mean
reasoning length by up to 65%. Restrictive reasoning budgets lower accuracy on
the longest computations. *Interpretation:* supervision, temperature scaling,
attention changes, reasoning budgets and backbone choice should each be
reported separately; none of these papers isolates "the typed interface" as the
cause of a gain.

What does a specialized head buy? In [Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models](SUMMARIES.md#small-heads-strong-decisions-a-controlled-study-of-typed-decision-models), Rastogi and Saravia (2026) hold the backbone and training data fixed. All five readouts land within 0.7 percentage points in domain. Moving from Qwen3-0.6B to Qwen3-4B buys eleven points on held-out sources. Reading several questions together also saves time, though under causal attention a later question can use an earlier one. This suggests two inexpensive controls for a new model. Score the same options directly with the backbone and reverse the order of the questions.

Two larger systems show why release scores cannot isolate the head. In [GLiDE: a fast, calibrated decision model distilled from reasoning teachers](SUMMARIES.md#glide-a-fast-calibrated-decision-model-distilled-from-reasoning-teachers), Allahyar et al. (2026) train on soft targets from reasoning teachers and relax causal masking in full-attention layers. In [Towards foundation decision models: Drex](SUMMARIES.md#towards-foundation-decision-models-drex), Dhankhar et al. (2026) add reinforcement learning from adjusted feedback and test consistency under option reordering. Both report Decision Index 0.4.1 results. GLiDE’s 71.52 refers to the hidden set and Drex Max’s 67.52 to the public suite. Subtracting the two would give a misleading estimate of the performance gap.

## Calibration has several meanings

**Marginal calibration can look good while the distribution is wrong.**
Deußer et al. 2026 (*Evaluating and Benchmarking the System One Model Jev*) find
pooled Choice ECE of 0.028 but a mean per-dataset ECE of 0.061, under-confident
yes/no probabilities and over-predicting multi-label fan-out; thresholds fitted
on separate data raise UNFAIR-ToS micro-F1 from 0.499 to 0.748. Duan et al. 2026
(*General Decision Models: Benchmarking and Insights Beyond Jev*) show Jev
selecting the prior mode on every analytic item while assigning it 89.35% on
average when the true value is 35.60%. Confidence that a selected label is
correct across a task distribution differs from recovering each problem's
distribution.

**Calibration under shift and after selection.** Cao et al. 2026 (*SearchJev: A Calibrated System-1 Model for Search Agents*) train against soft targets
with proper-scoring losses; held-out families keep accuracy while calibration
worsens (Table 5). In v3, the one-hot variant has lower mean in-distribution ECE (Table 3). Soft targets improve some out-of-distribution accuracies but worsen rewriting ECE. Proper-scoring
training alone therefore does not establish uniformly better calibration. Zhuang et al. 2026 (*StartLux-Decision: AutoThink Decision
Models with Reinforcement Learning for Calibrated Deliberative Decisions*) show
that selection and routing shift confidence–accuracy gaps, and policy-aware
calibration narrows them from [−11.7, +20.5] to [−2.7, +2.1] points while still
leaving up to 6.1 points of overconfidence on unseen datasets. Li et al. 2026
(*JEV-as-a-Judge: Accept When Confident, Escalate When Unsure*) therefore
validate the acceptance rule per workload rather than treating one ECE as a
deployment certificate.

**Calibration is not decision value or coherence.** Sharma et al. 2026
(*TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System
One Decision Models*) compare ECE with a finite-sample null and find almost every
model and question above it; Jev is systematically under-confident yet ranks its
own errors best. For 500 priority tickets, assigning too low a priority costs
two units per level and assigning too high a priority costs one. Minimising
expected loss under Jev's probabilities incurs 2,300 units per 10,000 decisions.
Choosing its top answer costs 1,080. Li, He and Li 2026 (*Beyond
Calibration: Do a Typed-Decision Model's Probabilities Obey the Probability
Axioms?*) find mean negation violation of 0.064 for Jev (about five times its
repeat-noise floor), 0.293 for first-token Qwen3.8-27B and 0.122 for its
verbalized probabilities; Jev's three single-label yes/no probabilities sum to
about 1.14. Rafe and Das 2026 (*Benchmarking System One decision models against
trained classifiers and language models for automated decision gates*) show that
Learn-then-Test at 90% confidence and a 5% risk limit covers 52.8% of Jev’s
CLINC-150 decisions and 8.3% of its typed decisions. A separate gate calibrated
on in-scope requests still accepts 31% of out-of-scope requests.

*Interpretation:* record the probability object, task mixture, aggregation,
label prevalence and calibration split. Evaluate frozen thresholds on disjoint
data with coverage and error. For expected-value uses, test the full distribution
and its coherence across question forms; argmax accuracy cannot validate
probability-weighted scores or population estimates.

Consider two systems that each report 90% confidence. One may be systematically too optimistic, yet still rank the safest decisions first. The other may report almost the same confidence for every case. The first system can direct reviewers to likely errors. The second gives them little guidance about which cases to read first.

In [Beyond Ranking: Are Decision Models Calibrated Relevance Scorers?](SUMMARIES.md#beyond-ranking-are-decision-models-calibrated-relevance-scorers), Zhuang et al. (2026) find a clear example of the first pattern. Of the DL21 pairs that Jev scores above 0.9, just 66% are labelled relevant. A two-parameter correction fitted on DL19 improves the scale enough to support query-specific cutoffs. In [When Can You Trust a Jev Probability? Typed Decision Models as Measurements](SUMMARIES.md#when-can-you-trust-a-jev-probability-typed-decision-models-as-measurements), Sifa et al. (2026) show why that remedy has limits. In their controlled training runs a correctness-only reward can drive confidence towards certainty. Temperature scaling can improve average calibration without restoring the missing separation between right and wrong answers. Adding a Brier term helps preserve it.

A third test asks which cases the user actually keeps. In [Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection](SUMMARIES.md#evaluating-jev-style-decision-models-against-llm-judges-for-data-selection), Gondara et al. (2026) compare predicted quality with human approval in the top quarter selected by each scorer. Every scorer is too optimistic there. With 100 labels, mean selection calibration error falls below 0.05 for every scorer across 20 draws, but the 90th percentile reaches 0.077. No tested label budget improves Kev-4B on HelpSteer2. Evaluate recalibration against the released scores on held-out decisions. A useful audit therefore reports reliability over all cases, how well confidence ranks errors, and the error rate among decisions that pass the deployed threshold.

### When the evidence is missing

What happens when the evidence needed to choose an answer disappears but the options stay the same? Churilova and Sergazinov (2026), [*Under Insufficient Evidence, Decision Models Become Confidently Wrong, and a Decision Sink Fixes It*](SUMMARIES.md#under-insufficient-evidence-decision-models-become-confidently-wrong-and-a-decision-sink-fixes-it), give the model an explicit way to decline. Relative preferences among the original answers can remain strong even after the supporting passage disappears. The new option lets the model signal that loss without making all the original answers equally likely.

This changes how to evaluate a confidence gate. On intact documents the original answers retain nearly the same accuracy when the sink is ignored, yet a system that honors the winning option would defer 10–21% of these cases. Report how many answerable requests proceed, how many unsupported answers slip through and what review costs. A lower confident-error rate alone cannot settle the choice of threshold.

## Robustness and input sensitivity

The corpus separates four kinds of perturbation whose denominators differ and
which must not be pooled into one failure rate:

- **Adaptive context search.** Xu et al. 2026 (*JevOut: Natural Context Can Flip
  Decision Models*) flip 61.4% of Jev's 508 initially correct decisions under a
  64-call budget, and 45.5% of those held at gold probability ≥ 0.9; independent
  target-aware generation alone reaches 48.0%. These are conditional search
  successes, not natural error rates; 91.6% of 250 sampled successes passed a
  blinded validity audit.
- **Controlled behavioral probes.** Imperatrice et al. 2026 (*Are AI Decision
  Models Biased? A Case Study of Jev*) find choices largely free of classic human
  biases, but probabilities that move under irrelevant anchors, loss framing and
  option order; an edited conjunction item is answered wrongly in all 500
  responses at about 95% confidence.
- **Rewording and option naming.** Sharma et al. 2026 (*TypedBench: A Benchmark
  for Calibration, Framing Sensitivity, and Cost in System One Decision Models*)
  report that restating the same ticket-priority policy moves Jev accuracy by 24
  points. Rafe and Das 2026 (*Benchmarking System One decision models against
  trained classifiers and language models for automated decision gates*) find
  that swapping yes and no flips 50.5 answers per hundred for Jev and at least
  16.8 for every generative model, against at most 6.5 for four fine-tuned
  decision checkpoints.
- **Representation of structured inputs.** Zhang et al. 2026 (*Typed Decision
  Models on Tabular Data*) find three decision models relatively stable to option
  rewrites, while all seven evaluated systems remain sensitive to table format or
  ordering; every model changes at least a third of row decisions under some
  rewrite despite stable aggregate accuracy. Low-confidence rows are the most
  likely to change, so selective re-querying recovers much of full re-querying,
  but stable confident errors remain.

Rao and Callison-Burch (2026), [*Removing Position Bias in Decision Models*](SUMMARIES.md#removing-position-bias-in-decision-models), isolate the effect of moving the same options. An attention mask can hide a neighboring answer while the recurrent layers still carry information from it. Rev isolates both paths. That distinction matters for cost. Averaging Kev over all permutations required 120 passes for five choices. Rev shares prefix computation, although its [public reference implementation](REPOSITORIES.md#revtxt) repeats that work for each answer.

An order-invariant scorer can still pick the same wrong answer under every permutation. Test position sensitivity by holding the evidence fixed, then remove the supporting text and measure abstention separately. The two tests ask whether the model ignores irrelevant changes and responds to relevant ones.

The provider record *Introducing Microsoft-Decision-1, our model for fast
decision-making* reports perturbation tests with a different protocol; a low
average flip rate there does not rebut adaptive-search results.

Rao and Callison-Burch (2026), [*Decision Models vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places*](SUMMARIES.md#decision-models-vs-llms-as-rubric-judges-cheaper-faster-and-wrong-in-the-same-places), show why an accurate first-stage confidence ranking is insufficient: the fallback can repeat the same mistakes. Their modest cascade gains qualify, rather than refute, Li et al. (2026), *JEV-as-a-Judge: Accept When Confident, Escalate When Unsure*, because the studies use different fallbacks, tasks and threshold protocols. Evaluate complementarity and held-out total cost, not confidence alone.

Yang et al. (2026), [*What Can't Jev Decide? Probing the Limits of One-Pass Decision Models*](SUMMARIES.md#what-can-t-jev-decide-probing-the-limits-of-one-pass-decision-models), identify a separate failure: a high-confidence answer can faithfully follow a stale state. Confidence catches the model's own state-tracking errors much better than errors inherited from incorrect summaries. A pipeline needs state validation or reasoning as well as an answer-confidence gate; these results do not prove that every future one-pass architecture shares the same limitation.

## Where the evidence conflicts

**Local speed versus system reliability.** Cao et al. 2026 (*SearchJev: A Calibrated System-1 Model for Search Agents*) report that on 100
BrowseComp-Plus questions, hybrids with SearchJev-4B reach 54% versus 45% for
System 2 alone and 46% for a Jev 1.13 hybrid, at far lower active time. The
SearchJev runs record no explicit short-decision fallback calls, so the gain does
not isolate the confidence gate, whose threshold is specified as 0.8
(Table 10). In v3, the component comparisons in Table 4 show the largest accuracy
drops to replacing sufficiency (30 and 10 points at 0.8B/4B); differences from
replacing post-hoc verification reflect stochastic reruns, not a causal verification
effect. Duan et al. 2026 (*General Decision Models:
Benchmarking and Insights Beyond Jev*) replace τ-bench action selection with Jev:
success falls from 77.6% to 66.1% and P95 time rises, although median time falls.
Chen et al. 2026 (*System1-Arena: Which Decisions Can Be Left to System 1?*) find
nine models within 67.4–71.3% single-step accuracy whose closed-loop success
ranges from 5.7% to 32.9%. *Interpretation:* these are not matched replications
(task-trained component in a search controller versus general model in a tool
agent), but together they require whole-controller success, recovery and tail
latency rather than extrapolation from call speed.

**Useful confidence versus confident failure.** Li et al. 2026 (*JEV-as-a-Judge:
Accept When Confident, Escalate When Unsure*) find Jev within three points of
GPT-6 wherever the verdict can be read off the text, at 0.36% of its fee, and a
frozen cascade that beats GPT-6 by 0.9 points at 41.4% of its fee. Xu et al. 2026
(*JevOut: Natural Context Can Flip Decision Models*) obtain confident wrong
answers by adaptive search. Useful ranking on ordinary traffic does not imply
robustness to optimized inputs, and JEV-as-a-Judge itself reports weaker routing
on style-adversarial pairs and reference-free prose.

**Benchmark strength versus fresh computation.** Deußer et al. 2026 (*Evaluating
and Benchmarking the System One Model Jev*) report unusually strong MMLU
mathematics and leave contamination unresolved; Duan et al. construct numerical
tasks where Jev gets near but misses exact computation. Neither refutes the
other: recognition, computation and training exposure differ.

**Who leads overall.** Duan et al. place their SII-Decision-27B above Jev on
JEVal; Geuter et al. 2026 (*Releasing the Inner Jev: A Simple Recipe for Open
Decision Models*) place Jeff above Jev on OpenDecisions and the JevBench
leaderboard. Their leaderboard submission uses selective reasoning. On OpenDecisions, letting half of the questions reason raises Jeff-1.1-Large from 89.0 to 94.1 but increases mean latency from 58 ms to about two seconds on one H200. Zhuang et al. 2026 (*StartLux-Decision: AutoThink Decision Models
with Reinforcement Learning for Calibrated Deliberative Decisions*) place
StartLux 27B Instant at 75.4% DecisionPivot pair accuracy against 31.0% for
hosted Jev; Chen et al. find Decision-2.0-Vega-27B
and Jev with the best System-1 Brier scores. *Interpretation:* each ranking is on
a benchmark built or selected by the winning team, or with different protocols,
so no overall ordering follows. See [which evidence to trust](#which-evidence-to-trust).

**A good answerer can be a lenient judge.** In [To Jev or Not to Jev: When Can System-1 Decision Models Replace LLM Judges?](SUMMARIES.md#to-jev-or-not-to-jev-when-can-system-1-decision-models-replace-llm-judges), Subramanian (2026) compares 14 fast judges with four generative settings on eleven benchmarks. On LLMBar a cascade matches the reported Opus result while escalating 17% of cases. In [Decision Models Are Fast but Lenient Judges](SUMMARIES.md#decision-models-are-fast-but-lenient-judges), Dan et al. (2026) hold the underlying question fixed and change the task from solving it to checking someone else’s answer. Even on 97 questions solved by all six closed-model settings, Jev rejects only 63.4% of wrong responses. Those results can coexist. Picking the better of two candidates, accepting a single candidate and deciding when to escalate each impose a different cost for a false positive. Measure that cost at the intended threshold and include the work of generating any reference answer.

## Which evidence to trust

Evidence types, from strongest to weakest for a general claim
(*interpretation*): (1) pre-registered or frozen protocols evaluated
prospectively on new data; (2) third-party evaluations with released requests
and responses; (3) authors' benchmarks that are not used for development;
(4) public leaderboards used during development; (5) provider posts and cards.
The table lists the benchmarks and indices in the corpus with their
denominators and the conflicts that limit them.

| Benchmark or index | Scope and denominator | Conflict or limitation |
|---|---|---|
| Decision 1.0 common benchmark | 3,766 decisions, 54 slices, five general family members | Developer comparison with post-hoc panel weights. The workflow specialist has a separate test. |
| Actor, Judge, or Teacher? | Six actors and judges on ALFWorld, one teacher tested on ALFWorld and WebShop | Acting, hindsight judgment and policy success use different information. The reported GRPO baseline comes from GiGPO. |
| JevBench public subset | 231 items, 2–6 options (mean 3.6), per Zhang et al. 2026 (*AnyJev Technical Report*) | One system's Capability has a bootstrap SD of about 3 points (Geuter et al. 2026, *Releasing the Inner Jev: A Simple Recipe for Open Decision Models*); widely used for development and checkpoint selection |
| JevBench leaderboard | Hidden items, each system measured on its own draw (Geuter et al., Table 14) | Scores yes/no answers with 0.2 < P(yes) < 0.8 as wrong abstentions; Jeff's submission moved such answers out of the band. Papers attribute maintenance inconsistently |
| Decision Index | Community leaderboard: 70 open models plus Jev, 120,340 frozen requests from 38 benchmarks, native prompts (Rafe and Das 2026, *Benchmarking System One decision models against trained classifiers and language models for automated decision gates*) | Public part guided StartLux development (Zhuang et al. 2026, *StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions*) and is cited in provider cards; no per-item answers released |
| DecisionPivot | 13 generated families × 600 items, mostly contrast pairs; 34,104-item reused-task track (Zhuang et al.) | Introduced by the StartLux authors; independent of their development choices, not of their team |
| OpenDecisions | 2,352 questions, eleven families, 23 languages, built to mirror JevBench composition (Geuter et al.) | Authors' own validation set; includes synthetic and model-labelled items; Capability is a composite |
| JEVal | 11,257 bilingual instances from 36 datasets (Duan et al. 2026, *General Decision Models: Benchmarking and Insights Beyond Jev*) | On the 10,938 choice and binary questions, SII-Decision-27B leads decision models (79.24%) and has the lowest ECE (0.0149). GPT-6-Luna leads overall accuracy (80.93%). |
| SearchDecision-Bench | Search routing, relevance, sufficiency, navigation and verification (Cao et al. 2026, *SearchJev: A Calibrated System-1 Model for Search Agents*) | Authors' own, task-specific; end-to-end test is one run on 100 questions |
| TypedBench | Seven rule-based generators, nine suites; null-ECE reference and cost matrices (Sharma et al. 2026, *TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models*) | Evaluates others' models; templated inputs trade naturalness for derivable labels |
| System1-Arena | 92,125 questions, 105 tasks, 268 sources; 138 environments, 127 in the headline loop table; 30 models (Chen et al. 2026, *System1-Arena: Which Decisions Can Be Left to System 1?*) | Evaluates others' models; one draw per request, inherited label noise, changing hosted APIs |
| MMDM | 5,448 questions and 28 models. Best hard multi-select accuracy is 36.81% versus 76.00% on hard single-select (Shen et al. 2026, [*MMDM: Measuring Massive Multitask Decision Making*](SUMMARIES.md#mmdm-measuring-massive-multitask-decision-making)) | Static text tasks and different question mixes across tracks. Hard accuracy includes failures, while probability metrics use valid native outputs. |
| Deußer harness | 37 datasets, 346,009 Jev requests, frozen templates, released raw responses (Deußer et al. 2026, *Evaluating and Benchmarking the System One Model Jev*) | Single hosted version; open baselines without reasoning; no run-to-run variance |
| JevOut flips | Initially correct items per model, 64 accepted calls per decision (Xu et al. 2026, *JevOut: Natural Context Can Flip Decision Models*) | Different populations per model, so not a leaderboard |
| Provider benchmarks | Release posts and cards (for example *Kev-27B*, *Introducing Strands Decider 2B: a small, open source, decision model*, *pplx-decider-v1.1-27b*) | Provider-run; the Kev card acknowledges checkpoint selection after test results; Strands tuned iteratively against a public benchmark |

MMDM and System1-Arena test complementary failure modes. MMDM tests whether
all valid options outrank all invalid options given a fixed state. System1-Arena
tests how decisions change the subsequent state and whether an agent recovers.
For a workload with multiple valid actions, report complete-set recovery and
native-response coverage alongside top-choice accuracy. For closed-loop use,
also measure final task success and recovery under the deployed controller.

**Protocol checklist.** Compare systems on identical requests with pinned model,
checkpoint and runtime revisions, the full option wording and order, and stated
temperature and yes/no adjustments. Prefer exact option-logit probabilities for
open baselines (as Deußer et al. do) over verbalized JSON confidences. Report
per-task results beside pooled scores, uncertainty intervals, the denominator of
any robustness rate, and whether thresholds were chosen on the test data. Li et
al. 2026 (*JEV-as-a-Judge: Accept When Confident, Escalate When Unsure*) are the
corpus model for this: post hoc sweeps, frozen held-out policies, live
replication and prospective workload testing are reported separately, and their
favorable savings shrink to 75.5% of fallback cost prospectively. For cost,
count internal passes, reasoning, rotations, cache operations, retries and
escalation, and record hardware, batch size and transport; measure P95 and final
success as well as median latency.

## When to use a decision model, an LLM or a trained classifier

This guidance is *interpretation* grounded in the cited results; each row names
the evidence and its limits.

| Situation | Better default | Evidence |
|---|---|---|
| Stable taxonomy with labelled training data | Fine-tuned classifier | Rafe and Das 2026 (*Benchmarking System One decision models against trained classifiers and language models for automated decision gates*): DeBERTa-v3-large most accurate on every labelled task but one. Sharma et al. 2026 (*TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models*): per-question DistilBERT reaches 1.000 on a rule-derived priority task. Not a supervision-matched architecture test |
| No labels, evidence in the input, bounded options, high volume or tight latency | Decision model | Duan et al. 2026 (*General Decision Models: Benchmarking and Insights Beyond Jev*): decision models lead on long-context and document tasks. Chen et al. 2026 (*System1-Arena: Which Decisions Can Be Left to System 1?*): best System-1 models match fast closed LLMs on static accuracy with better Brier scores at about one-quarter of the latency. Zhang et al. 2026 (*Typed Decision Models on Tabular Data*): comparable accuracy at lower cost |
| Answer must be derived: computation, code, expert knowledge, forecasting | Reasoning LLM, or a decision model with gated reasoning | Li et al. 2026 (*JEV-as-a-Judge: Accept When Confident, Escalate When Unsure*): Jev trails GPT-6 by 7–28 points on derived verdicts. Duan et al.: 3–6 points behind in medicine, finance and law. Chen et al.: reasoning LLM most accurate at about 70× a fast LLM's cost. Zhuang et al. 2026 (*StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions*) and Li and Wagle 2026 (*LLM-as-Jev: LLMs Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them*): reasoning lifts decision accuracy substantially |
| Mixed easy and hard traffic | Confidence cascade with a threshold frozen on separate data | Li et al. beat GPT-6 on the pooled frozen test but trailed on JudgeBench alone. With thresholds set per workload, the prospective test matched GPT-6 at lower cost. Rafe and Das: an intent-trained first stage escalating to Gemma-4-31B matches Gemma at about Jev's price. Zhu et al. 2026 (*Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling*): one handoff point is two items worse than the large model but faster. Sharma et al.: uncertain answers can be spread across nearly all requests, so per-answer savings may not become per-request savings |
| Multi-step or closed-loop control | Planner LLM; decision model only for bounded sub-judgments | Duan et al.: τ-bench success falls from 77.6% to 66.1% with Jev choosing actions. Chen et al.: small System-1 models rarely succeed in closed loops (at most 3.1%). Cao et al. 2026 (*SearchJev: A Calibrated System-1 Model for Search Agents*): gains come from a hybrid that keeps a larger planner |
| An open LLM is already deployed, or weights must be controlled | Frozen restricted readout first, then anchored LoRA on represented families | Li and Wagle; Geuter et al. 2026 (*Releasing the Inner Jev: A Simple Recipe for Open Decision Models*); Zhang et al. 2026 (*AnyJev Technical Report*). Check transfer outside trained families and general-behavior drift |
| Probabilities feed expected values, costs or combined beliefs | Validate the full distribution before use, whatever the model | Duan et al.: distorted analytic distributions. Li, He and Li 2026 (*Beyond Calibration: Do a Typed-Decision Model's Probabilities Obey the Probability Axioms?*): incoherence across question forms. Sharma et al.: acting on probabilities can double cost |
| Out-of-scope inputs are likely | Explicit out-of-scope option plus separately validated rejection | Rafe and Das: an explicit option cuts accepted out-of-scope inputs from 0.310 to 0.195. Sharma et al.: Jev abstains on only about half of out-of-scope items |
| Inputs are user-controlled or adversarial | Treat confidence as attackable; add input controls and audits | Xu et al. 2026 (*JevOut: Natural Context Can Flip Decision Models*) |

### Financial risk scoring under a review budget

A team that can review only a small fraction of cases needs to know how many events fall inside that fraction. Yang et al. (2026), [*FinJev: A System One Model for Multi-Task Financial Risk Scoring*](SUMMARIES.md#finjev-a-system-one-model-for-multi-task-financial-risk-scoring), show why the cutoff matters. The supervised FinJev checkpoint leads TabPFN v2 on macro ROC-AUC (0.7805 versus 0.7601). At a 10% review budget it also captures more positives (38.49% versus 36.34%). At 5% the point estimates narrowly favor TabPFN v2 (26.57% versus 26.33%). A team choosing between them should compare recall and its uncertainty at its own capacity.

Version 2 tests whether training against the review cutoff changes the answer. After training on queues, macro ROC-AUC changes from 0.7805 to 0.7807, while recall at 10% rises by 0.71 percentage points to 39.20%. At 5%, the gain is only 0.18 points, to 26.51%, still just below TabPFN v2’s point estimate. Moving a few positives across the review threshold can matter even when the average ordering of positive and negative pairs barely changes. The small gap at 5% warrants a paired comparison before choosing a system.

The held-out mean hides a different pattern. At a 10% review budget, recall rises from 29.45% to 32.57% across two sources. Simulated CardSim alone gains 6.23 points (43.00% to 49.23%). Subtracting CardSim from twice each reported mean puts French motor claims near 15.9% in both cases, within rounding. The aggregate gain gives little evidence of better transfer to those claims.

FinJev shares supervision across risk tasks, the trees fit each task separately and TabPFN v2 receives up to 10,000 labelled rows per task as context. The experiment measures those complete strategies. Its two transfer tests compare FinJev with other language models, leaving open how a locally trained tabular model would fare once labels became available.

## Released model contracts and deployment cost

The 26 online records widen deployment choices without making interfaces
equivalent. Together AI 2026 (*Tev1-4B-experimental*) generates an answer letter
through an ordinary LM head; OpenAI 2026 (*Build more responsive apps with the
Decisions API*), Upstage 2026 (*Solar Decide*) and Inception 2026 (*Mercury
Decide: Create a decision*) specify hosted typed endpoints whose architecture is
undisclosed. Their common routing use does not establish identical probability
semantics, multi-question execution or billing.

H2O.ai 2026 (*H2O-Lightning-4B*), Palmer 2026 (*Kev-27B*), Perplexity AI 2026
(*pplx-decider-v1.1-27b*) and vLLM Semantic Router Team 2026
(*Decision-2.0-Vega-27B*) expose readout and serving artifacts. Attention masks,
truncation, temperature and yes/no adjustments belong to the evaluated model
contract; the pplx-decider card names changing the mask, swapping the head and
applying temperature twice as reproduction hazards. Size labels, configured
position limits, validated state lengths and deployed request limits measure
different things.

Allahyar and Newhauser 2026 (*Introducing GLiDE: The First Thinking Decision
Model*) make extra reasoning conditional on uncertainty, and current
documentation supersedes the announcement's older context limit. A fair cost
comparison counts internal passes, repeated state, schema overhead, cache
operations and any fallback. Public weights, permissive code and an unrestricted
weight license are separate properties: Tev1's pending weight license, the
commercial-use condition in Liquid AI 2026 (*Open d1: Edge decision models for
text, vision, and audio*) and the non-commercial Jeff weights from Geuter et al.
2026 (*Releasing the Inner Jev: A Simple Recipe for Open Decision Models*) cannot be inferred
from base-model or serving-code licenses. [DECISION_MODELS.md](DECISION_MODELS.md)
records the specifics.

## Open questions

- **Transfer.** How far do calibration, thresholds and routing transfer across
  changed tasks, contexts and fallback models? Cao et al. 2026 (*SearchJev: A Calibrated System-1 Model for Search Agents*), Li et al. 2026
  (*JEV-as-a-Judge: Accept When Confident, Escalate When Unsure*) and Zhuang et
  al. 2026 (*StartLux-Decision: AutoThink Decision Models with Reinforcement
  Learning for Calibrated Deliberative Decisions*) all show degradation under
  shift.
- **Coherence.** Can one model return probabilities that remain consistent across
  yes/no, choice and negated forms (Li, He and Li 2026, *Beyond Calibration: Do a
  Typed-Decision Model's Probabilities Obey the Probability Axioms?*)?
- **Robustness.** Which training or inference procedures reduce adaptive context
  flips (Xu et al. 2026, *JevOut: Natural Context Can Flip Decision Models*) and
  representation sensitivity (Zhang et al. 2026, *Typed Decision Models on
  Tabular Data*) rather than only average wording effects?
- **Distillation limits.** How much exact computation can be distilled into one
  pass without inheriting teacher weaknesses (Duan et al. 2026, *General Decision
  Models: Benchmarking and Insights Beyond Jev*)?
- **Closed loops.** What makes strong step-level decisions produce closed-loop
  success, and which errors can a hindsight teacher correct during training (Haochen Liu et al. 2026, [*Actor, Judge, or Teacher?*](SUMMARIES.md#actor-judge-or-teacher-understanding-decision-models-in-long-horizon-agents), and Chen et al. 2026, *System1-Arena: Which Decisions Can Be Left to
  System 1?*)?
- **Fair comparison.** Matched supervision and compute between decision models,
  prompted LLMs and trained classifiers; independent benchmarks not used for
  development; and end-to-end costs including reasoning, rejection and fallback.

No included source establishes general causal policy value, optimal action
selection under an external utility or regret guarantees. Those topics would
require additional owner-selected literature.
