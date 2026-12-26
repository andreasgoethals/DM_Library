# Decision models

The FinJev entry reflects the paper revision of 19 December 2026. On **14 December 2026** the six additional checkpoint cards below were reviewed
and the listed base rates for Jev, Solar Decide, GLiDE and OpenAI Decisions were
rechecked. Other prices reflect the October and November reviews. The table covers
systems that score supplied outcomes for classification, routing, ranking or
rubric-based judgments. It covers the major vendor, developer and research
families selected for this library, grouping minor revisions. General LLMs used
only as backbones, benchmarks and inference recipes such as AnyJev are outside
the table. A typed answer is a model prediction; the application decides what
action to execute.

**Open source** is a boolean with a practical, explicit meaning here:
`true` requires public inference code and downloadable decision weights under
a permissive license. It does not assert that all training data or the complete
training pipeline are released. `false` includes hosted-only models,
non-commercial/source-available weights and an unfinished release license.
The license/access column explains which case applies. B/M denote billion/million
parameters; nominal product sizes are distinguished from exact loaded counts.

Dates identify the named release or announcement, not the latest edit to a live
page. An unconfirmed public-release day stays unknown. Context values refer to
the documented serving path where possible; a backbone's position configuration
is labelled as such. **API prices are USD per one million tokens**, input/output,
checked on the verification date. Local weights have no universal token tariff:
hardware and hosting still cost money.

## Comparison

| Name | Open source (boolean) | Release date / evidence | Developer | Parameters | Source | Inputs | Outputs | Context limits | API token costs (USD / 1M input / output) | License / access |
|---|---|---|---|---|---|---|---|---|---|---|
| Jev family | false | 2026-09-15 launch; 1.14 available 2026-10-14 | TypeSafe | Not disclosed | [Release](https://typesafe.ai/blog/introducing-system-one-models-and-jev); [current models](https://docs.typesafe.ai/models) | Text or JSON state plus typed questions; image support requires clarification below | Choice probabilities, yes/no probability, ordinal score; confidence | Default 64k/request and 32k/question; explicit long-context mode raises both to 262k | $0.042 / $0; current 1.13/1.14 rate | Hosted weights; public SDKs do not make Jev itself open source |
| Decision 1.0 (Kai, Lex, Eos, Sol, Nox, Lux) | true | 2026-09-22 report | vLLM Semantic Router project | 0.57B each for Kai/Lex, then 0.75B, 1.88B, 4.21B and 7.94B including readout | [Release paper, Table 1](https://arxiv.org/abs/2611.18629) · [Model collection](https://huggingface.co/collections/llm-semantic-router/decision-10-6ab12177bd0002394d8409f9) | Text state, question and candidates | Choice, Noul and Score distributions | 1K tokens for Kai/Lex, 16K for the four causal models, per packed question | Self-hosted | Apache-2.0 weights and inference implementation |
| Solar Decide | false | 2026-09-22 beta | Upstage | Not disclosed; built on Solar Mini 4 | [Model card and pricing](https://console.upstage.ai/docs/models/solar-decide) | Text/JSON state and typed questions | Choice, yes/no and score probabilities | 512K advertised endpoint context | $0.10 / $0; cached input $0.10 | Hosted beta |
| Tev1 experimental family | false | 2026-09-23 public 4B launch | Together AI | Nominal 4B and 0.8B; full Hub tensors about 4.660B and 0.873B | [4B card](https://huggingface.co/togethercomputer/Tev1-4B-experimental); [launch/recipe](https://www.together.ai/blog/how-to-train-your-own-jev); [hosted specifications](https://www.together.ai/models/tev1-4b-experimental) | Text state, one question and 2–24 labelled options | One generated answer letter; probability readout requires an additional scoring interface | Hosted 4B: 32.8K advertised; configured positions 262,144; recipe sequence limit 2,048 | Together hosted 4B: $0.04 / $0; self-hosting also possible | Downloadable weights; fine-tuned weight license explicitly being finalized |
| Intern-Decision family | true | 2026-09-26 public 4B release | InternLM | Nominal 0.8B, 2B and 4B | [4B card](https://huggingface.co/internlm/Intern-Decision-4B); [paper](https://arxiv.org/abs/2610.22131); [code](https://github.com/InternLM/Intern-Decision) | Shared text/JSON state, named schema and optional images | Field-specific choice, yes/no and score probabilities | Official inference engine defaults to 8,192 total tokens; image tokens count; up to 8 images | Self-hosted; no universal token price | Apache-2.0, with upstream notices retained |
| FinJev | false | Paper released 2026-12-04, revised 2026-12-19 | Yaodong Yang et al. | Clef-Flash 9B with LoRA | [Adapter](https://huggingface.co/dongal/FinJev-9B), [source guide](REPOSITORIES.md#finjev) | Financial case and risk question | Event probability or distribution over ordered outcomes | Training configuration uses 4,096 tokens, serving limit unconfirmed | Self-hosted | Base model under Apache-2.0, separate code and adapter terms unconfirmed |
| Rev-gen1 mini and midi | true | Mini snapshot dated 2026-12-09, paper submitted 2026-12-11 | Delip Rao and Chris Callison-Burch | 4.21B and 25.62B text parameters | [Mini](https://huggingface.co/delip/Rev-gen1-mini), [midi](https://huggingface.co/delip/Rev-gen1-midi), [scorer](REPOSITORIES.md#revtxt) | State, question and criterion descriptions | Choice probabilities, binary probability or expected ordinal score | Serving limit unconfirmed | Self-hosted | Apache-2.0 |
| Kev family (27B v2 reference) | true | 2026-09-30 for the documented 27B v2 / Kev 1.0 release | Jared Palmer | Family labels 0.8B/4B/9B/27B; referenced 27B loads 25.6B torso + 2.6M head | [Model card](https://github.com/jaredpalmer/kev/blob/main/docs/model-cards/kev-27b.md); [weights](https://huggingface.co/jaredpalmer/kev-27b) | Text/JSON state and named typed questions | Choice distribution, P(yes), score distribution/expected level and confidence | Referenced 27B serves states up to 65,536 tokens plus question overhead; do not transfer that limit to every family member | Self-hosted; no universal token price | Apache-2.0 weights and code for this release |
| GLiDE | false | 2026-09-30 announcement | Fastino | Hosted model size unconfirmed | [Release](https://fastino.ai/blog/introducing-glide-the-first-thinking-decision-model); [current limits](https://docs.fastino.ai/concepts/glide-capabilities); [pricing](https://docs.fastino.ai/pricing) | Text/JSON state; current API also permits images | Choice, yes/no and ordinal scores with probabilities/confidence; selective extra reasoning | 65,536 rendered tokens per state + question; 2–255 choice options; up to 4 images | $0.04 / $0; input usage sums internal passes/questions | Hosted endpoint. See the separate GLiDE-27B checkpoint below |
| Clef / Clef-flash | true | 2026-10-01 public announcement | Cloudflare | Nominal 27B / 9B; Hub totals about 27.357B / 9.410B | [Release](https://blog.cloudflare.com/clef-decision-models/); [Clef card/code](https://huggingface.co/Cloudflare/clef); [Workers Clef](https://developers.cloudflare.com/workers-ai/models/clef/); [Workers flash](https://developers.cloudflare.com/workers-ai/models/clef-flash/) | Text/JSON state, schema and images; Workers description also lists video | Multiple schema-bound choice, yes/no and score probabilities | Workers Clef 65,536 / flash 24,576; released local encoder defaults to 16,384 and truncates state to fit | Workers Clef $0.24 / $0; flash $0.038 / $0; images billed as input tokens | Apache-2.0; self-hosting also possible |
| Strands Decider (Qwen release) | true | 2026-10-01 public announcement | Strands Labs / Strands Agents | Original release about 1.9B plus pointer head; later backbones have separate cards | [Release](https://strandsagents.com/blog/introducing-strands-decider/); [code](https://github.com/strands-labs/strands-decider); [Qwen checkpoint](https://huggingface.co/StrandsAgents/strands-decider-2B-hobson-v21) | Text state and options; optional vision path depends on code/checkpoint version | Choice, yes/no and rubric-score probabilities | Original Qwen recipe 4,096-token window; some historical evaluations used 3,072; pin checkpoint and serving configuration | Self-hosted; no universal token price | Apache-2.0 for the referenced Qwen release; check later model cards individually |
| Decision 2.0 family | true | 2026-10-03 public release | vLLM Semantic Router Team | Family labels 0.6B–27B; Vega card reports 29.37B actual parameters | [Vega card](https://huggingface.co/vllm-sr/Decision-2.0-Vega-27B); [official runtime](https://github.com/vllm-project/semantic-router/blob/main/src/model-runtime/docs/design.md) | Text or JSON state and several named questions | Choice, yes/no and score probabilities in one request. Vega batches one row per question | Vega: 32,768 tokens; smaller checkpoints have their own limits | Self-hosted; no universal token price | Apache-2.0 |
| pplx-decider family (v1.1 reference) | true | 2026-10-06 public v1.1 announcement; checkpoint committed 2026-10-05 privately | Perplexity AI | Nominal 27B; full stored tensors about 26.085B | [Card/code](https://huggingface.co/perplexity-ai/pplx-decider-v1.1-27b); [public announcement](https://community.perplexity.ai/t/pplx-decider-v1-1-27b-our-updated-open-weights-multimodal-decision-model-is-now-available/6286) | Text/JSON state and images | Typed choice/yes-no/score probabilities using the released readout | Configured positions 262,144; a validated end-to-end decision context at that length is not established by the card | Self-hosted; no universal token price | Apache-2.0; exact mask/head/temperature behavior is checkpoint-specific |
| d1-3B and d1-omni-600M | false | 2026-10-07 open-weight release | Liquid AI | d1-3B: 3.12B; experimental omni: 587M | [Release](https://www.liquid.ai/blog/d1-open); [3B card](https://huggingface.co/LiquidAI/d1-3B); [omni card](https://huggingface.co/LiquidAI/d1-omni-600M) | Text/JSON and images; omni additionally supports text + audio | Choice, yes/no and ordinal-score probabilities in a forward pass | 3B: 32,768; omni: 16,384 combined positions, image mode cuts state/question text to 896 tokens; audio up to 30 s | Self-hosted weights; hosted d1 tariff not verified here | LFM Open License v1.0, including a commercial-revenue condition; not permissive open source under this table's definition |
| Microsoft-Decision-1 | false | 2026-10-09 announcement | Microsoft | Qwen3.5-9B-derived; exact deployed total not disclosed | [Official announcement](https://commandline.microsoft.com/microsoft-decision-1-model-foundry/); [OpenRouter offering](https://openrouter.ai/microsoft/microsoft-decision-1) | State/context and fixed options/rubrics | Yes/no, choice, rating and rubric-based probability scores | OpenRouter offering: 32,768 tokens; verify separate Foundry deployment terms | OpenRouter: $0.042 / $0; this is the reseller's published offering, not a verified universal Foundry rate | Hosted through Foundry/OpenRouter; no public decision weights verified |
| StartLux-Decision | false | Paper dated 2026-10-12 | StartLux Labs, Zhuang et al. | 0.8B to 27B | [Paper](https://arxiv.org/abs/2610.17309) · [Code](https://github.com/StartLuxLabs/StartLux-Decision) | Text and a question with candidate options | Option probabilities, with optional deliberation | Up to 26 option letters per group. Context varies by checkpoint | Self-hosted | Code Apache-2.0, weights CC BY-NC 4.0 (Appendix A.4) |
| Jeff 1.0 and 1.1 | false | 1.0 report 2026-10-12, 1.1 report revision 2026-11-19 | Jonathan Geuter, Andrew Cheng and David Alvarez-Melis | Gemma 4 12B and 31B, Qwen3.5-4B and Qwen3.6-27B with decision heads | [Paper](https://arxiv.org/abs/2610.17205v2) · [Training and serving code](https://github.com/j-geuter/Jeff) · [1.1 model card](https://huggingface.co/jgeuter/Jeff-1.1-Large) | Text state, typed question and supplied options | Choice, yes/no or ordered-score probabilities. Version 1.1 can reason before returning them | 8,192 served tokens, up to 16 options | Self-hosted | Weights CC BY-NC 4.0, code Apache-2.0 |
| Decisions API / GPT-6 Luna | false | 2026-10-06 public beta; 2026-10-22 general availability | OpenAI | Not disclosed | [GA release](https://openai.com/index/decisions-api/); [current guide](https://developers.openai.com/api/docs/guides/decisions); [pricing](https://developers.openai.com/api/docs/pricing) | Text, images, native JSON and supported conversation/tool history | Predicate probability, choice distribution/confidence, rubric score/distribution, or refusal | Up to 400 questions/request; numeric Decisions-specific token context not verified here | $0.10 / $0; cached input $0.01; cache writes charged at current Luna rates; regional/long-context multipliers may apply | Hosted dedicated `/v1/decisions` endpoint |
| H2O-Lightning-4B | true | Public launch day unconfirmed; Hub repository created 2026-10-02 | H2O.ai | Nominal 4B; complete Hub tensors about 4.660B | [Model card/code](https://huggingface.co/h2oai/h2o-lightning-4b); [serving configuration](https://huggingface.co/h2oai/h2o-lightning-4b/blob/main/serve_config.json) | Text/JSON record and up to 4 images | Choice, P(yes), ordinal scores and probabilities | Documented engine 40,960 tokens; separate default state cap 32,000, with truncation; up to 255 options | Self-hosted; benchmark cost estimates are not a provider tariff | Apache-2.0 for this Qwen checkpoint |
| Mercury Decide | false | Exact public launch date unconfirmed from the selected primary documentation | Inception | Not disclosed | [API reference](https://docs.inceptionlabs.ai/api-reference/decisions/create-a-decision); [models/pricing](https://docs.inceptionlabs.ai/get-started/models) | Text/JSON shared state; base64 images in state/instructions | Binary probability, categorical choice and ordinal score | Numeric token limit not stated in selected reference; up to 16 images/upstream request, 10 MiB/image and default 20 MiB JSON-body limit | Promotional $0.02 / $0 (regular input $0.04); cached input $0 in current table | Hosted `/v1/decisions`; no public weights verified |
| d3-turbo | true | Zotero date 2026-10-19 retained; first public day not independently verified | vLLM Semantic Router Team | Nominal 27B; about 26.09B including 0.46B vision | [Pinned card summary](SUMMARIES.md#web-4sx3r3c2); [official card](https://huggingface.co/vllm-sr/d3-turbo) | Text/JSON state, images and video | Choice, yes/no, ordinal score, box and track; several questions share the state read | Default 32,768; explicit long-context mode 131,072 | Self-hosted; no universal token tariff | Apache-2.0 |
| Bespoke-Nimble-9B | true | Zotero date 2026-09-18 retained; current card includes 24 September update | Bespoke Labs | Qwen3.5-9B base plus roughly 165 MiB LoRA adapter | [Pinned card summary](SUMMARIES.md#web-qpqupnhn); [official card](https://huggingface.co/bespokelabs/Bespoke-Nimble-9B) | Text/JSON state and individual questions | Field-by-field probabilities, up to 255 choices; current temperature 1.0 | 8,192 tokens in current card | Self-hosted; base weights also required | Apache-2.0 adapter and inference code |
| SII-Decision-27B-Full | true | Zotero date 2026-10-01 retained; first public day not independently verified | Jiayu Lin / SII research team | Qwen3.8-27B; 22.817B language parameters updated full-rank | [Pinned card summary](SUMMARIES.md#web-bv5nwe2l); [official card](https://huggingface.co/jylin001206/SII-Decision-27B-Full) | Text decision inputs; retained vision components do not establish vision decision support | Restricted first-token decision probabilities | A validated maximum decision context is not established by the selected card | Self-hosted; no universal token tariff | Apache-2.0; BF16 reference, quantized variants not assigned its score |
| Mammoth-1 | true | 2026-10-21 record, launch day unconfirmed | Baseten | 27B, Qwen3.5 | [Card and engine](https://huggingface.co/baselabs/mammoth-1) | Text with optional images and questions | Choice, yes/no and score probabilities | 16,384 tokens | Self-hosted or served by Baseten, hosted rate unverified | MIT and Apache-2.0 notices |
| KnowLine-31B-Gen1 | true | 2026-10-24 version history | PelaAI | 31B, Gemma 4 IT | [Card and engine](https://huggingface.co/PelaAI/KnowLine-31B-Gen1) | Text, optional images, up to 64 questions | Choice, yes/no and score probabilities | Repeats text-only requests up to 3,000 tokens. Maximum unconfirmed | Self-hosted | Apache-2.0 |
| Sieve-31B-v3 | true | 2026-10-27 record, launch day unconfirmed | Sthanika AI | 31B, Gemma 4 IT | [Card](https://huggingface.co/sthanika-ai/Sieve-31B-v3) and [code](https://github.com/sthanika-ai/Sieve) | Text and typed questions | Choice up to 255 options, yes/no and score probabilities | Trained to 16,384 tokens. Verify serving cap | Self-hosted | Apache-2.0 |
| d1-2B | false | 2026-10 record | Liquid AI | 2B, LFM3-VL | [Card and code](https://huggingface.co/LiquidAI/d1-2B) | Text, JSON, images or video | Single or multiple choices, yes/no, score, typed extraction and localization | 128K tokens | Self-hosted | LFM Open License 1.0 |
| GLiDE-27B | false | 2026-10 record | Fastino | 27B | [Card and code](https://huggingface.co/fastino/GLiDE-27B) | Text, JSON, optional images | Choice up to 255 options, yes/no and score probabilities | Default 40,000 tokens per rendered question | Self-hosted | Fastino Community License |
| Drex Max v1 | false | 2026-10 record | Nace.AI | 27B dense | [Card](https://huggingface.co/nace-ai/drex-max-v1) and [code](https://github.com/nace-ai/drex-decision-models) | Text, JSON and images | Choice, yes/no and score probabilities via a 255-way head | 16,384 tokens by default, configurable up to 262,144 | Self-hosted | Nace Open RAIL-M |


## What the models have in common

The common operation is to score caller-supplied outcomes against a state and
instructions. Choice selects from an unordered set; a yes/no primitive estimates
a binary probability; score assigns mass to ordered levels and may return their
expected index. A score is not automatically a business utility, and a model
cannot choose a useful action omitted from the options. Multiple named
questions usually describe several decisions about one state, not an autonomous
plan with environment feedback.

**Tev1 is an interface exception.** Its documented inference example generates an
answer letter through the ordinary language-model head. Converting that into
probability vectors or a multi-question System One endpoint requires an explicit
scoring/serving contract. Do not silently treat its output as interchangeable
with a model that directly returns every option's probability.

**Inference effort also differs.** Direct candidate heads, masked answer-token
readout and ordinary answer-token generation have different costs. GLiDE adds
reasoning selectively; its documented usage can include multiple internal passes.
A fixed JSON output shape does not imply a single pass, fixed latency or
calibration under a changed policy.

## Openness and licensing

The boolean describes the released decision artifact, not its base model.
Tev1's Qwen base is Apache-2.0 while the fine-tuned weight license is pending.
Jeff and StartLux distinguish their Apache-2.0 implementation code from
non-commercial weights. See the [Jeff 1.1 model card](https://huggingface.co/jgeuter/Jeff-1.1-Large)
and [StartLux release](https://github.com/StartLuxLabs/StartLux-Decision).
Liquid's weights are downloadable under the
[LFM Open License](https://huggingface.co/LiquidAI/d1-3B/blob/main/LICENSE),
which includes a commercial-revenue limitation. A local download alone does not qualify a model for a `true` rating.

A `true` row still needs the exact checkpoint's notices and data provenance.
It does not promise a fully reproducible training corpus, an independent
evaluation or unrestricted rights to every upstream training source. The Jeff 1.1 release includes training and serving code together with the DecisionBank training data. [Release repository](https://github.com/j-geuter/Jeff)

## Context and input boundaries

Use a deployed limit instead of copying a tokenizer's maximum into an
application. Clef's default encoder truncates the state to fit its 16,384-token
budget. Intern-Decision's engine rejects over-limit requests. H2O separates
engine context, a truncatable state cap, billed input and processed input.
Liquid's omni checkpoint has a much tighter text allowance when images are
present. Schema, question and image positions consume context too.

TypeSafe’s [models page](https://docs.typesafe.ai/models) lists text for Jev 1.13
and 1.14. Its [images guide](https://docs.typesafe.ai/images) describes requests
with images. Check the exact deployed version before relying on image support.

Fastino documents two limits for two different deployments. The
[hosted endpoint](https://docs.fastino.ai/concepts/glide-capabilities) accepts
65,536 tokens per rendered question. The [downloadable GLiDE-27B](https://huggingface.co/fastino/GLiDE-27B)
defaults to 40,000. The public checkpoint establishes its own size. The hosted
version may change independently.

Dates are similarly specific. The table uses verified public announcements
where available. H2O's repository-creation date is only an artifact timestamp.
Jeff's report date is not proof of its first checkpoint launch. The Kev row dates
the named large-model release. The primary-source dates of the H2O and Mercury
records remain year-only in Zotero.

## Comparing API costs

Only the explicitly named endpoint's rates apply. GPT-6 Luna's general
text-generation output price does not apply to Decisions, which does not charge
output tokens. OpenAI's general-availability caching policy also supersedes the
older beta wording that no cache operations were charged. Mercury's $0.02 input
rate is promotional; its stated regular rate is $0.04. A price not verified here
means unknown, never free.

For any model, count rendered state and schema, repeated questions/internal
passes, images, cache reads/writes, transport, retries and escalation. Equal
dollars per million tokens can therefore produce different dollars per completed
decision. For self-hosted models, report hardware, precision, throughput, batching
and serving overhead instead of assigning a universal API token price.

## Model quality and version identity

A probability field's presence establishes the interface, not its calibration
on a new domain. Entropy, top-two margin, P(yes), temperature-scaled probability
and a provider's confidence field have different semantics. Jeff's default
server additionally moves some uncertain yes/no probabilities outside
JevBench's abstention band; H2O has a saved yes/no adjustment too. Preserve those
settings when reproducing a release, and assess raw probabilities separately
when measuring calibration.

Pin checkpoint and runtime revisions, preserve the complete option wording/order
and record the returned hosted model version. Jev aliases and hosted releases can
move independently of application code. Compare accuracy, probability quality,
robustness, latency and total decision cost on the same representative requests;
provider leaderboard positions are not a universal ordering of these models.

The Decision Models Zotero collection includes papers and release material.
[SUMMARIES.md](SUMMARIES.md) gives the citation key for each source and
distinguishes evaluations from developer claims. The broader collection also contains
evaluation papers and inference methods; those are intentionally not model rows.
