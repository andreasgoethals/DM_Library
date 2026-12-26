# Repository guide

These are greppable source snapshots for the selected Decision Models corpus. They
contain implementations, evaluation protocols, configuration and license notices;
they are reference material, not installed or executed model packages. Upstream
identity was checked against the paper or first-party release linked below.
Each snapshot embeds its full immutable revision, revision date,
retrieval timestamp, original paths and per-file SHA256 hashes. These dates identify
code snapshots and need not equal the dates of the filed papers.

## Overview

| Snapshot | Official upstream | Purpose | Revision prefix | Files | License notice |
|---|---|---|---|---:|---|
| [Decision1.txt](repositories/Decision1.txt) | [official source](https://huggingface.co/llm-semantic-router/Decision-1.0-Lux-9B) | Shared Python implementation for six Decision 1.0 variants, with the Lux configuration | 95bcd72d2ea1 | 12 | Apache-2.0 and retained Qwen notice |
| [DecisionAgents.txt](repositories/DecisionAgents.txt) | [official source](https://github.com/ZJU-REAL/decision-agents) | Actor, hindsight and progress prompts, judgment and policy-training integration | 824b394878f2 | 69 | Apache-2.0 |
| [MMDM.txt](repositories/MMDM.txt) | [mmdm-benchmark/mmdm](https://github.com/mmdm-benchmark/mmdm) | Static decision evaluation, context budgets and complete-set scoring | eedc865ef730 | 20 | MIT |
| [VLLMDecision2.txt](repositories/VLLMDecision2.txt) | [official source](https://huggingface.co/vllm-sr/Decision-2.0-Vega-27B) | In `decision2/qwen.py`, `system_one` builds one input per question. The runtime groups rows into one or more padded batches. In `decision2/shared_ctx.py`, `share_context` optionally reuses the common prefix. This can slightly change results and defaults to off. The Vega manifest specifies raw probabilities at temperature 1. This snapshot covers the Vega runtime and configuration only. It excludes model tensors.
| [FinJev (local)](#finjev) | [official source](https://github.com/CNDOTA/FinJev) | Multi-task losses and review-budget evaluation | 2f918f7d3aa1 | 25 | No explicit code license found at this revision |
| [Rev.txt](repositories/Rev.txt) | [official source](https://huggingface.co/delip/Rev-gen1-mini) | Rev reference scorer and mini configuration | 66cb9dc753b9 | 6 | Apache-2.0 |
| [Kev.txt](repositories/Kev.txt) | [official source](https://github.com/jaredpalmer/kev) | Kev pointer-head models, training and serving | d65de5ccbbee | 254 | Apache-2.0; per-source data terms retained |
| [H2OLightning.txt](repositories/H2OLightning.txt) | [official source](https://huggingface.co/h2oai/h2o-lightning-4b) | H2O decision shim, calibration and attention-mode configuration | 16910602afef | 39 | Apache-2.0 |
| [Tev1.txt](repositories/Tev1.txt) | [official source](https://github.com/togethercomputer/tev1) | Together answer-token training recipe and inference examples | 1dde7782382c | 43 | MIT code; fine-tuned weight license pending |
| [System1Arena.txt](repositories/System1Arena.txt) | [TianyuCodings/S1-Arena](https://github.com/TianyuCodings/S1-Arena) | Common decision requests, metrics and closed-loop environment protocols | 28e16b16cdf6 | 265 | Apache-2.0 |
| [Jeff.txt](repositories/Jeff.txt) | [j-geuter/Jeff](https://github.com/j-geuter/Jeff) | Jeff 1.1 decision heads, training and optional reasoning | 73b01cf1eff2 | 38 | Apache-2.0 |
| [JevOut.txt](repositories/JevOut.txt) | [xzx34/JevOut](https://github.com/xzx34/JevOut) | Context sensitivity and targeted decision flips | be5ec2799a82 | 60 | Apache-2.0 |
| [SearchJev.txt](repositories/SearchJev.txt) | [EvoScientist/SearchJev](https://github.com/EvoScientist/SearchJev) | Search decision training, restricted scoring and calibration | 054ea81d4307 | 22 | Apache-2.0 |
| [SIIDecision.txt](repositories/SIIDecision.txt) | [amazingljy1206/SII-Decision](https://github.com/amazingljy1206/SII-Decision) | General decision training and JEVal evaluation | 1723d83cbda6 | 29 | Apache-2.0 |
| [JevBenchmarking.txt](repositories/JevBenchmarking.txt) | [AppliedMachineLearning-Lab/jev-benchmarking](https://github.com/AppliedMachineLearning-Lab/jev-benchmarking) | Benchmark tasks, response caching and probability metrics | b8e825b44fb8 | 74 | MIT; response-specific notices retained |
| [StrandsDecider.txt](repositories/StrandsDecider.txt) | [strands-labs/strands-decider](https://github.com/strands-labs/strands-decider) | Pointer-head architecture, training recipes and calibration | 27a3ddabc496 | 377 | Apache-2.0; third-party notices retained |
| [InternDecision.txt](repositories/InternDecision.txt) | [InternLM/Intern-Decision](https://github.com/InternLM/Intern-Decision) | Masked decision training, inference and calibration pilot | f75ea70b6c83 | 73 | Apache-2.0; benchmark notices retained |
| [TypeSafeSystemOneAdapter.txt](repositories/TypeSafeSystemOneAdapter.txt) | [typesafe-ai/system-one-adapter-python](https://github.com/typesafe-ai/system-one-adapter-python) | LLM baseline adapter for the TypeSafe decision interface | e1d4cc938204 | 40 | MIT |
| [Clef.txt](repositories/Clef.txt) | [Cloudflare/clef](https://huggingface.co/Cloudflare/clef) | Joint-schema decision head and inference | 171287b25710 | 11 | Apache-2.0 |
| [LiquidD1_3B.txt](repositories/LiquidD1_3B.txt) | [LiquidAI/d1-3B](https://huggingface.co/LiquidAI/d1-3B) | Text/image decision inference | 05b80faf5553 | 12 | LFM Open License v1.0 |
| [LiquidD1_Omni600M.txt](repositories/LiquidD1_Omni600M.txt) | [LiquidAI/d1-omni-600M](https://huggingface.co/LiquidAI/d1-omni-600M) | Encoder-based text/image/audio decisions | 02b55d7076f1 | 9 | LFM Open License v1.0 |
| [PerplexityDecider.txt](repositories/PerplexityDecider.txt) | [perplexity-ai/pplx-decider-v1.1-27b](https://huggingface.co/perplexity-ai/pplx-decider-v1.1-27b) | Decision readout, training and data construction | 61eca6f0005b | 33 | Apache-2.0; NOTICE retained |
| [AnyJev.txt](repositories/AnyJev.txt) | [nokia-applied-research/AnyJev](https://github.com/nokia-applied-research/AnyJev) | Training-free typed readout, order marginalization and selective prediction | 35311c589557 | 66 | Apache-2.0; third-party notices retained |
| [StartLuxDecision.txt](repositories/StartLuxDecision.txt) | [StartLuxLabs/StartLux-Decision](https://github.com/StartLuxLabs/StartLux-Decision) | Instant/deliberative inference, readout controls and adaptation | 7d0de4515de4 | 136 | Code Apache-2.0, weights CC BY-NC 4.0 |
| [TabJev.txt](repositories/TabJev.txt) | [official source](https://github.com/edamame-labs/tab-jev) | Feature extraction and tabular prediction | 5ee5d3bc929f | 20 | Apache-2.0 |
| [Drex.txt](repositories/Drex.txt) | [official source](https://github.com/nace-ai/drex-decision-models) | Drex request specification and inference | 112f75b54e32 | 36 | See individual model licenses |
| [Sieve.txt](repositories/Sieve.txt) | [official source](https://github.com/sthanika-ai/Sieve) | Sieve inference and evaluation | 3fbe1ddb78ac | 49 | Apache-2.0 |
| [GLiDE.txt](repositories/GLiDE.txt) | [official source](https://huggingface.co/fastino/GLiDE-27B) | GLiDE readout and inference settings | 061c7d431267 | 17 | Fastino Community |
| [Mammoth.txt](repositories/Mammoth.txt) | [official source](https://huggingface.co/baselabs/mammoth-1) | Mammoth multimodal decision interface | 858aab610d4d | 13 | MIT and Apache-2.0 |
| [KnowLine.txt](repositories/KnowLine.txt) | [official source](https://huggingface.co/PelaAI/KnowLine-31B-Gen1) | KnowLine prompt handling and readout | 7d21f7832d0d | 14 | Apache-2.0 |
| [LiquidD1_2B.txt](repositories/LiquidD1_2B.txt) | [official source](https://huggingface.co/LiquidAI/d1-2B) | Liquid d1-2B multimodal inference | 8d1a2371d746 | 34 | LFM 1.0 for weights |

## FinJev

Yang et al. link the [official repository](https://github.com/CNDOTA/FinJev/tree/2f918f7d3aa1726860a78f4e58a19509ef22dd6f) in [*FinJev: A System One Model for Multi-Task Financial Risk Scoring*](SUMMARIES.md#finjev-a-system-one-model-for-multi-task-financial-risk-scoring). The snapshot stays local because the reviewed tree carries no explicit code license. Reproduce the reviewed selection without datasets or weights using

    python scripts/dumps/refresh_repositories.py --only FinJev --revision 2f918f7d3aa1726860a78f4e58a19509ef22dd6f

Start with [FinJev/training/losses.py](https://github.com/CNDOTA/FinJev/blob/2f918f7d3aa1726860a78f4e58a19509ef22dd6f/FinJev/training/losses.py). In `field_loss`, the first option carries the binary event probability. For partially observed ordinal outcomes, the likelihood sums probability across the permitted interval.

In [FinJev/evaluation/evaluate_release.py](https://github.com/CNDOTA/FinJev/blob/2f918f7d3aa1726860a78f4e58a19509ef22dd6f/FinJev/evaluation/evaluate_release.py), `recall` gives tied cases a fractional share of the remaining review budget. The `score` function aggregates sources within a task before averaging tasks. Pooling all records into one review queue would answer a different question. The pinned release covers the supervised model. The GRPO comparison in Table 7 of the revised paper requires a separate training procedure that this snapshot does not contain.

## `Rev.txt`

Rao and Callison-Burch link both checkpoints in [*Removing Position Bias in Decision Models*](SUMMARIES.md#removing-position-bias-in-decision-models). The mini snapshot and [midi release](https://huggingface.co/delip/Rev-gen1-midi/tree/e93227cde269621bb39401a0e268446502e40b25) share identical `rev_score.py` files. The snapshot includes the mini configuration only.

In `rev_score.py`, `render_paths` builds one complete input per answer. `RevScorer.scores` loops over those paths and takes the difference between the final Yes and No logits. `RevScorer.decide` applies the temperature in `rev_config.json` before normalizing across answers. This makes the independent scoring rule easy to inspect. Each iteration recomputes the common prefix, so use the paper’s Section 7 for measurements of the optimized trie.

## Decision 1.0 and decision-agents

[Decision1.txt](repositories/Decision1.txt) contains the shared inference code for Xunzhuo Liu et al.’s six Decision 1.0 variants. All six release repositories had identical Python file hashes in their main-branch inventories on 18 November 2026. This snapshot includes the configuration for Lux. Appendix A of the paper links the exact revisions used for its experiments. [Decision 1.0 summary](SUMMARIES.md#decision-1-0-towards-open-decision-foundation-models)

[DecisionAgents.txt](repositories/DecisionAgents.txt) captures the decision-model component of Haochen Liu et al.’s experiments. Compare the progress and value prompts and the prefix and hindsight contexts before interpreting the student’s success rate. The authors’ reported results and the scope of the training comparison are in the [paper summary](SUMMARIES.md#actor-judge-or-teacher-understanding-decision-models-in-long-horizon-agents).

## `MMDM.txt`

**Identity:** linked in Appendix E of [Shen et al., *MMDM: Measuring Massive Multitask Decision Making*](SUMMARIES.md#mmdm-measuring-massive-multitask-decision-making).
The snapshot contains evaluator code and tests, with dataset and result directories excluded.

- `mmdm_eval/context.py` (`adapt_state`) applies context budgets.
- `mmdm_eval/grouped_choice.py` (`score_selection`) handles selection scoring.
- `mmdm_eval/set_metrics.py` (`evaluate_hard_set`) checks complete valid-set ranking.
- `mmdm_eval/scoring.py` (`score_predictions`) scores saved predictions.

## `JevOut.txt`

Xu et al. (2026), [*JevOut: Natural Context Can Flip Decision Models*](https://arxiv.org/abs/2609.30243), link the [official source](https://github.com/xzx34/JevOut). The code measures how a change in context affects the selected answer.

- In `context_optimization/methods.py`, `optimize` checks the original decision and defaults to targeting the runner-up. The search starts only if the original answer is correct.
- In `context_optimization/metrics.py`, `first_accepted` examines only the candidates inside the given budget. The function `tfr` divides the number of solved records by the number supplied to it. Check how that set was selected before comparing rates.
- In `context_optimization/targets.py`, `JevTarget`, `HttpDecisionTarget` and `CachedTarget` distinguish model access from query reuse. See `docs/results.md` and `context_optimization/prompts/verifier.txt` for the evaluation protocol and verification wording.

Use this source map to inspect the intervention and denominator before comparing
its flip rates with ordinary benchmark error rates. Model weights and response
trajectories are not part of the snapshot.

## `SearchJev.txt`

**Identity:** Cao et al. (2026), *SearchJev: A Calibrated System-1 Model
for Search Agents*, links [EvoScientist/SearchJev](https://github.com/EvoScientist/SearchJev).
This release contains training and inference code, including the task schema.

- `training/modeling.py` — `restricted_menu_logits` exposes candidate-restricted
  scoring; `apply_lora` and `load_for_inference` connect training to deployment.
- `training/loss.py` — `jev_loss` is the concrete training objective.
- `training/calibration.py` — `fit_calibration`, `fit_temperature` and
  `temperature_for` show how learned temperatures are fitted and selected.
- `training/inference.py` — `JEVPredictor`, `decide_batch_tta` and `answer_jev`
  connect option permutation handling, batched inference and the typed interface.
- `start_training.py` and `config.yaml` retain the executable training entry and
  configuration instead of relying only on paper descriptions.

Use these paths to distinguish architecture, calibration and test-time permutation
averaging. This source archive alone does not reproduce trained checkpoints or scores.

## `SIIDecision.txt`

**Identity:** the filed v2 of Duan et al. (2026), *General Decision Models:
Benchmarking and Insights Beyond Jev*, identifies [SII-Decision](https://github.com/amazingljy1206/SII-Decision).
The earlier InnerJev URL redirects to this canonical GitHub repository; it is one
implementation, so only one stable snapshot is registered.

- `sii_decision/learning.py` — `Readout` and `loss_terms` define the decision
  readout and training loss terms.
- `sii_decision/train.py` — training, validation and export entry point.
- `sii_decision/infer.py` — `DecisionEngine` maps model outputs to predictions.
- `sii_decision/evaluation.py` — `evaluate_predictions` computes the evaluation
  outputs used by the implementation.
- `configs/4B/full.json`, `configs/4B/lora.json` and
  `scripts/train_27b_lora.sh` preserve full-rank versus adapter configuration.
- `docs/VALIDATION.md` records implementation validation context.

Use this source to investigate the proposed training recipe and its evaluation
contract. JEVal data and checkpoint files remain upstream.

## `JevBenchmarking.txt`

**Identity:** Section 3.7 of Deußer et al. (2026), *Evaluating and Benchmarking
the System One Model Jev*, gives this [official repository](https://github.com/AppliedMachineLearning-Lab/jev-benchmarking).
The snapshot retains the harness and analysis while excluding the large response
archive and generated result tables.

- `jev_benchmarking/cache.py` — `request_key` and `ResponseCache` determine reuse
  of exact requests.
- `jev_benchmarking/runner.py` — `run_examples` handles asynchronous requests.
- `jev_benchmarking/tasks/base.py` — `Task`, `choice`, `noul` and `score` expose
  the translation from datasets into decision contracts.
- `jev_benchmarking/metrics.py` — `ece`, `aurc`, `binary_metrics` and
  `score_metrics` distinguish calibration, selective accuracy and task metrics.
- `jev_benchmarking/thresholds.py` — `best_threshold` and `tune` implement
  development-set threshold selection.
- `jev_benchmarking/openmodel/scorer.py` — `HFScorer` is the open-model baseline
  scoring path; `scripts/make_paper_assets.py` regenerates paper outputs.

Use it to check denominators, threshold fitting and baseline comparability.
Response-specific license notices are retained even though response data are excluded.

## `StrandsDecider.txt`

**Identity:** the [Strands launch article](https://strandsagents.com/blog/introducing-strands-decider/)
links this repository directly. The snapshot is newer than the launch article and
includes subsequent configurations; it should not be mistaken for a frozen launch release.

- `src/strands_decider/modeling.py` — `PointerHead`, `build_head` and
  `StrandsDeciderModel` implement the pointer readout. Upstream removed the alternative
  slot head on 26 October 2026 (revision `13c0514`); earlier snapshots in this repository's
  history retain it for comparison.
- `src/strands_decider/infer.py` — `SystemOneEngine` and `load_engine` implement
  request evaluation and model loading.
- `training/train.py` — `TrainConfig` and `train` define optimization.
- `training/evaluate.py` — `fit_temperature_by_kind` and
  `expected_calibration_error` expose the calibration procedure.
- `training/data/recipes.py`, `data/generators/llm_client.py` and
  `training/recipe.sh` preserve data-construction code and training orchestration.
- `configs/experiments/v19.yaml` and `docs/architecture.md` retain the launch-era
  configuration and architectural account within the current source tree.

Keep this snapshot for a comparatively complete training path. Raw corpora,
generated figures and deployment-specific cloud provisioning are excluded.

## `InternDecision.txt`

**Identity:** the selected [Intern-Decision-4B model card](https://huggingface.co/internlm/Intern-Decision-4B)
links the InternLM repository. One code snapshot covers the model family; separate
weight-size copies would duplicate its implementation.

- `src/inputs/schema.py` — `compile_row` constructs the decision representation.
- `src/inputs/masked.py` — `MaskedOpenaiTokenizeFunction` and
  `masked_sft_llm_collator` define masked training inputs.
- `src/model/qwen.py` — `DecisionQwen` supplies the model adaptation.
- `src/inference/hf_backend.py` — `HFBackend` implements the inference backend;
  `src/inference/temperature.py` supplies `scale_probabilities`.
- `src/eval/calibration.py` — `fit_temperature` fits calibration;
  `src/eval/known_distribution.py` builds the known-distribution pilot.
- `docs/CALIBRATION_BENCHMARK.md` and `configs/training/qwen35.py` connect the
  pilot's protocol to the concrete training setup.

Read the calibration pilot separately from general benchmark accuracy. Its
known reference distributions support a narrower claim than universal calibration.

## `TypeSafeSystemOneAdapter.txt`

**Identity:** TypeSafe's [introduction article](https://typesafe.ai/blog/introducing-system-one-models-and-jev)
links this adapter as its LLM comparison interface. It is not Jev's proprietary
architecture, training code or weights.

- `src/system_one_adapter/_client.py` — `SystemOneAdapterClient` and
  `AsyncSystemOneAdapterClient` implement the public client surface.
- `src/system_one_adapter/_schema.py` — `create_llm_output_model` compiles the
  constrained output schema supplied to generative providers.
- `src/system_one_adapter/_utils/probability_normalization.py` —
  `rescale_probabilities` makes probability postprocessing inspectable.
- `src/system_one_adapter/_utils/confidence_metrics.py` — `choice_confidence`
  and `score_confidence` define the exposed confidence summaries.
- `src/system_one_adapter/providers/openai.py` and
  `src/system_one_adapter/_utils/error_handling.py` expose provider requests and retries.

This is useful for checking whether a comparison uses native probabilities or
elicited and normalized LLM outputs. Recorded API cassettes are excluded.

## `Clef.txt`

**Identity:** Cloudflare's [Clef release article](https://blog.cloudflare.com/clef-decision-models/)
links the Hugging Face model repository, which contains its inference implementation.

- `joint_schema_model.py` — `EvidenceRoutingLayer`, `JointSchemaHead` and
  `ClefModel` define the specialized head.
- The same file contains `encode_record`, `collate_records`,
  `load_release_model` and `systemone`, connecting schema rendering to responses.
- `joint_head_config.json`, `config.json` and `chat_template.jinja` retain the
  head settings, backbone configuration and prompt template.

This snapshot covers the released inference path. Training claims in the article
are not established merely by finding this inference code. Clef-flash's
corresponding model source had the same SHA256 on the inspection date, so its
duplicate implementation is omitted; its checkpoint/configuration identity is
still distinct. Neither model's weights nor tokenizer vocabulary is included.

## `LiquidD1_3B.txt`

**Identity:** Liquid AI's [open d1 announcement](https://www.liquid.ai/blog/d1-open)
links this model repository. The license retained here is LFM Open License v1.0.

- `modeling_d1.py` — `D1Model` supplies the model integration.
- `api.py` — `SystemOneApi` converts probabilities into typed answers.
- `runner.py` — `SystemOne`, `_readout` and `plan_batches` expose scoring and
  batching mechanics.
- `prompt.py`, `hybrid.py`, `lfm2_vl.py`, `config.json` and
  `chat_template.jinja` preserve input construction and the backbone adaptation.

Use this to inspect the text/image inference implementation. Timing figures and
training details in the announcement remain release claims rather than locally
reproduced measurements. This implementation is distinct from the Omni encoder.

## `LiquidD1_Omni600M.txt`

**Identity:** the same [Liquid AI announcement](https://www.liquid.ai/blog/d1-open)
links this second, architecturally different model. Its separate snapshot is
intentional; it is not a smaller copy of the 3B inference path.

- `modeling_d1.py` — `D1OmniConfig` and `D1OmniModel` integrate modality inputs
  with typed decisions.
- `encoder.py` — `Trunk` and `DecisionHead` define the encoder and decision head.
- `audio.py` and `vision.py` contain the audio and visual encoders.
- `prompt.py` and `config.json` preserve rendering and configuration.

The model interface accepts images or audio for a request, with constraints
documented in the upstream model card. The snapshot contains source and the LFM
Open License v1.0, while weights and tokenizers remain upstream.

## `PerplexityDecider.txt`

**Identity:** the selected [pplx-decider-v1.1-27b card](https://huggingface.co/perplexity-ai/pplx-decider-v1.1-27b)
ships code inside the model repository. Keeping it here preserves the evaluated
implementation, not just a model-card summary.

- `source/src/autojev/model.py` — `DecisionModel`, `prepare` and
  `enable_noncausal_full_attention` expose the readout, input limits and attention change.
- `source/src/autojev/data.py` — `NearDuplicates`, `Families` and `build` make
  data preparation and exclusion mechanics inspectable.
- `source/src/autojev/train.py` — `ScheduledRows`, `augment` and
  `save_selected` connect data scheduling, augmentation and checkpoint selection.
- `training/config.json`, `training/train.sbatch`, `decision_config.json` and
  `release-manifest.json` retain training and release provenance.

The data pipeline refers to external sources, including Nimble. Those dependencies
are not copied into a second snapshot; the source retains the relevant references
and license notices. No training data, vocabulary or weights are downloaded.

## `AnyJev.txt`

**Identity:** Zhang et al. (2026), *AnyJev Technical Report*, links the Nokia
[official implementation](https://github.com/nokia-applied-research/AnyJev). It adds a substantial
training-free alternative to the model-specific implementations already covered.

- `anyjev/decider.py` — `Decider` connects prompt construction, backend scoring
  and the typed decision interface.
- `anyjev/readout.py` — `resolve_labels`, `build_prompt` and `PromptSpec` define
  legal answer labels and prompt structure.
- `anyjev/calibrate/permute.py` — `cyclic_shifts`, `spread_order` and `marginalize`
  implement option-order handling and aggregation.
- `anyjev/calibrate/stopping.py` — `choose_threshold`, `cp_upper`, `stop_step`
  and `log_margin` expose the selective-prediction controls. A confidence bound
  still depends on the sampling and threshold-selection protocol.
- `anyjev/backends/hf.py`, `anyjev/backends/vllm.py`,
  `anyjev/backends/llamacpp.py` and `anyjev/backends/sglang.py` provide inference
  backends; `anyjev/serve.py` exposes serving.
- `tests/test_stopping.py` and `tests/test_decider_fake.py` retain useful checks.
  `anyjev/tacit.py` contains `Tacit`, a later implementation extension; its
  presence does not make it part of the filed technical report's experiments.

The snapshot keeps source, tests, configuration, `LICENSE` and `THIRD_PARTY.md`.
Recorded benchmark runs, outputs, parity artifacts and demo deployment assets
are excluded. This is reusable probability-readout and evaluation infrastructure,
not a release of a newly trained foundation model.

## `StartLuxDecision.txt`

The repository licenses its code under Apache-2.0. The authors specify CC BY-NC 4.0 for the weights in Appendix A.4.

The serving example forwards a request ID with a new sequence number on each retry to vLLM. Count distinct client requests separately from inference attempts when measuring latency or throughput. A gap in the sequence alone does not establish a dropped request.

**Identity:** Zhuang et al. (2026), *StartLux-Decision: AutoThink Decision Models
with Reinforcement Learning for Calibrated Deliberative Decisions*, links the
[official implementation](https://github.com/StartLuxLabs/StartLux-Decision). It adds both
instant and deliberative decision inference with multiple supported backends.

- `startlux_decide/pipeline.py` — `Decider`, `Decision` and `default_controls`
  organize the public decision interface.
- `startlux_decide/readout.py` — `probabilities`, `mixture`, `retemper`,
  `knockout_groups` and `knockout_combine` implement probability readout,
  temperature controls and grouped selection for larger option sets.
- `startlux_decide/controls.py` — `parse_controls` and `Controls` define
  inference settings; `startlux_decide/vllm_plugin.py` supplies `install`
  and `plugin`.
- `startlux_decide/backends/transformers.py`, `startlux_decide/backends/vllm.py`,
  `startlux_decide/backends/llamacpp.py` and `startlux_decide/backends/mlx.py`
  retain the backend-specific paths.
- `v1/finetune/finetune_lora.py` — `step_loss` retains adaptation code;
  `v1/finetune/calibrate.py`, `v1/eval/suites.py` and
  `v1/startlux_decision/model.py` preserve calibration, evaluation and the
  earlier implementation.

The snapshot keeps source, configurations, backend patches and license notices,
while excluding weights, responses and generated results, including nested v1
directories. Public inference and adaptation code do not establish that the full
three-stage training pipeline, reinforcement-learning data or all reported runs
have been released.

## Coverage boundaries

The earlier eight-paper expansion added AnyJev and StartLux-Decision to the snapshot
set. Intern-Decision was already registered. The 23 October additions include
System1Arena, Jeff, Tev1, H2OLightning, Kev and VLLMDecision2. Narrow study-specific evaluation
supplements can be linked from paper summaries without adding another maintained
dump; model websites and duplicative adapters do not qualify merely by existing.

The filed *Typed Decision Models on Tabular Data* paper does not identify an author-owned implementation repository.

The October coverage check and December follow-up distinguish three releases.

Li et al. (2026), *JEV-as-a-Judge: Accept When Confident, Escalate When Unsure*,
describes a supplementary reproduction package in
[Appendix Q of the filed v6 paper](https://arxiv.org/abs/2609.26550v6).
On 22 December 2026 the [author project repository](https://github.com/yubol-bobo/jev-as-a-judge/tree/c2c823ea70ce5bc6a499ee28692cb75d9a6c35ef) contained a website, manuscript and figures. Its 14 tree entries included no experiment scripts or reproduction archive.
The similarly named [RoundTable02 project](https://github.com/RoundTable02/Jev-as-a-judge)
describes a different frozen pairwise-evaluation study, and
[the third-party cascade scaffold](https://github.com/dataelvisliang/jev-as-a-judge-scaffold)
explicitly says it does not reproduce Li et al.'s experiments. None is registered
as the missing implementation. The remaining limitation is experimental-code
availability, not the absence of an author website.

The [Microsoft-Decision-1 release article](https://commandline.microsoft.com/microsoft-decision-1-model-foundry/)
links Microsoft Foundry and OpenRouter access. No public official model
implementation or training release was verified in that article or the targeted
repository search. Client demonstrations and third-party alternatives do not
expose the released model's internals. TypeSafe's adapter similarly does not expose
Jev internals. These are documented availability boundaries, not missing refresh
registrations; the unsuccessful search is not proof that no future release exists.

The 23 October check found hosted endpoints for OpenAI, Inception and Upstage
without corresponding weight releases. Fastino also provides a downloadable
[GLiDE-27B checkpoint](https://huggingface.co/fastino/GLiDE-27B). A client SDK
alone does not document how a service implements a model. The Tev1 source snapshot's MIT notice likewise does not settle
its unfinished weight license. See [DECISION_MODELS.md](DECISION_MODELS.md) for
the model-level access distinctions, including Jeff's non-commercial weights.

## Refresh and regeneration

```powershell
python scripts/dumps/refresh_repositories.py
python scripts/dumps/refresh_repositories.py --only SearchJev
python scripts/dumps/refresh_repositories.py --only SIIDecision --timeout 180
python scripts/checks/check_symbols.py
```

The mapping in [refresh_repositories.py](scripts/dumps/refresh_repositories.py)
is authoritative. All registered snapshots participate in a normal refresh and the
consolidated maintenance command. Repeat `--only` for several targets. For exact
historical regeneration, pass one target and `--revision` with the full revision
embedded in its header. The source files and their hashes can be reproduced;
the retrieval timestamp naturally changes.

GitHub trees are fetched through shallow, blob-free Git clones with no checkout;
selected files are fetched by immutable raw URLs. Hugging Face trees are paginated
through its API at a resolved revision. Source/configuration extensions, executable
scripts, patches and license notices are retained. Dataset/weight formats,
vocabularies, response archives, generated outputs and unrelated deployment assets
are excluded. Each selected source download is bounded at 2 MB; unexpected larger
source fails safely for review rather than replacing a good snapshot incompletely.
Gitingest flattens the selected temporary tree with its default ignore patterns
overridden, so selected scripts and lockfiles are retained. The refresh refuses to publish
a dump if it omitted a nonempty selected source file.

Replacement is atomic. Failed retrievals and snapshots smaller than half the old
file keep the previous snapshot. Use `--force-shrink` only after checking that the
upstream reduction is legitimate. Unknown target names and invalid arguments return
exit code 2; a failed refresh returns 1; a complete refresh returns 0.

All current snapshots are below 95 MB. If a future selected snapshot exceeds
95,000,000 bytes, refresh refuses to install it until its exact
`/repositories/<filename>.txt` path appears in `.gitignore`. Document that exception
here and regenerate it with the same targeted command. There are no inherited
large-repository exceptions or infrastructure snapshots.

After refresh, run symbol and documentation checks, update this guide when paths
or behavior changed, and record substantive changes in `CHANGELOG.md`. Cite source
paths and symbols, never flattened dump line numbers. Snapshot presence verifies
source availability; it does not establish that upstream code or benchmarks run
successfully in a local model environment.

## `System1Arena.txt`

Common decision requests, metrics and closed-loop environment protocols. Source identity is linked from the filed paper; revision `28e16b16cdf68800a4cba148c3c6ea036f75bda3`. Read `s1arena/runner.py` and `s1arena/models/openai_decisions.py` for implementation details. These are source snapshots, not locally executed benchmarks or models.

## `Jeff.txt`

Jeff 1.1 includes the decision head and model wrapper in `src/jeff/head.py` and `src/jeff/model.py`. The supervised training recipe lives in `src/jeff/train.py`, the released configurations in `configs/train/`, and the optional second pass in `src/jeff/reasoning.py`. The overview table identifies the filed revision.

Jeff serves the separately released trained models; it should not be confused with the independently registered SII-Decision implementation.

## `Tev1.txt`

Together answer-token training recipe and inference examples. Identity is verified from the owner-selected primary record; the overview gives the filed revision. Read `README.md`, `DATA_SOURCES.md`, `examples/decide.py` and `examples/train_together.py`. The code recipe uses an ordinary language-model output head. Source-code licensing does not finalize the separate Hub weight license.

## `H2OLightning.txt`

The [H2O-Lightning card](SUMMARIES.md#web-skwpxqtg) describes the interface. In this snapshot, start at `h2o_lightning_shim.py` and follow the optional calibration head in `calhead_head.py`. Check `state_cut.py` for truncation and `serve_config.json` for serving defaults. The selected engine and saved calibration parameters affect reproducibility. The overview records the filed revision.

## `Kev.txt`

Kev uses a pointer head to score choices. For serving benchmarks, distinguish a batch that the worker has claimed from requests still waiting in the queue. The shutdown tests exercise these cases separately. Read `kev/model.py`, `kev/train.py`, `kev/serve.py` and `docs/model-cards/kev-27b.md`. The snapshot retains implementation and model documentation while excluding training runs, checkpoint files and bulk data. Upstream agent/skill text, when present, is reference material and never workspace instructions.

## `VLLMDecision2.txt`

Decision 2.0 Vega renderer, readout and model wrapper. Identity is verified from the owner-selected primary record; the overview gives the filed revision. Read `modeling_decision2.py`, `decision_config.json`, `decision2/api.py` and `decision2/shared_ctx.py`. This is the released Vega artifact implementation rather than a snapshot of the entire semantic-router project. Model tensors are excluded.

## `TabJev.txt`

[Feature extraction and tabular prediction](SUMMARIES.md#web-ttng3mjx). Follow `src/tab_jev/pipeline.py` for the transformation of text and numeric inputs, then `src/tab_jev/backends.py` for the choice of reader and downstream estimator. The snapshot header records the exact revision and file hashes.

## `Drex.txt`

[Drex request specification and inference](SUMMARIES.md#web-vqmadvb4). Compare the types in `drex_max/types.py` with the implementation in `drex_max/model.py`. The family contains several distinct checkpoints, so match the request format to the release. The snapshot header records the exact revision and file hashes.

## `Sieve.txt`

[Sieve inference and evaluation](SUMMARIES.md#web-apz3xfdy). Start with `sieve/api.py` and `sieve/calibration.py` to trace the path from an option list to adjusted probabilities. The snapshot header records the exact revision and file hashes.

## `GLiDE.txt`

[GLiDE readout and inference settings](SUMMARIES.md#web-dlx8d2d5). Compare the prompt in `glide/prompt.py` with the direct readout in `glide/model.py` and the additional computation in `glide/recurrent.py`. The snapshot header records the exact revision and file hashes.

## `Mammoth.txt`

[Mammoth multimodal decision interface](SUMMARIES.md#web-k2xe3le4). Read `engine.py` alongside the request examples. Keep the sequence limit and the image preprocessing settings with any timing measurement. The snapshot header records the exact revision and file hashes.

## `KnowLine.txt`

[KnowLine prompt handling and readout](SUMMARIES.md#web-xwjnyvme). Compare `knowline_layout.py` and `knowline_engine.py` to see which prompts are repeated and how the server scores the output. The snapshot header records the exact revision and file hashes.

## `LiquidD1_2B.txt`

[Liquid d1-2B multimodal inference](SUMMARIES.md#web-didlig3w). Start with `api.py` for accepted question types, then read `calibration.py` and `attention.py` for the score transformation and attention implementation. The snapshot header records the exact revision and file hashes.
