# Changelog

## 2026-12-28

- Exclude local credential files from Git while keeping example configurations visible.

## 2026-12-26

- Separate shared inputs from shared computation in Vega and distinguish raw scores from fitted temperatures.
- Correct the JEVal comparison, decision gates and asymmetric ticket costs. Show why average gains in recalibration and financial screening can hide variation across samples and tasks.
- Refresh Kev and StartLux-Decision, document serving changes and clarify the available StartLux model sizes.

## 2026-12-23

- Use the checkout registration for setup and offline Git checks so each library uses its own locked environment.

## 2026-12-22

- Corrected model access and licensing, five implementation links, SearchJev version references and the scope of reported routing and throughput gains.

- Filed FinJev v2 and separated the effect of supervised training from budget-aware post-training in the summary, synthesis and model inventory.
- Updated the H2O Lightning, Intern-Decision, JevOut, Kev, StartLux and Strands Decider snapshots and traced the revised JevOut evaluation code.

- Locked the maintenance dependencies for Python 3.14 and added support for a checkout-specific external environment in the offline hook.

## 2026-12-21

- Added FinJev and compared recall at two review budgets against TabPFN v2. Registered the authors’ training and evaluation code for local extraction and ordered the December papers by filed date.
- Added the decision sink and Rev papers from Zotero. Compared abstention costs on answerable questions with robustness to option order.
- Registered the Rev reference scorer and documented how its separate inputs differ from the shared trie used for the paper’s timing results.

## 2026-12-14

- Added nine papers and eight online sources. The collection now covers 30 papers and 26 web records.
- Compared matched readouts, reference-assisted judging, false acceptance, retrieval calibration and human approval after selection. Updated the release guide with six checkpoints.
- Registered seven official implementations and refreshed existing snapshots. Updated the H2O reading guide for its current calibration and truncation code.
- Reconciled paper metadata and attachment provenance with Zotero. The audit now recognizes software authorship and explicitly catalogued documentation.

## 2026-11-20

- Filed Geuter et al. v2 and updated the Jeff comparison for version 1.1, including DecisionBank, held-out accuracy and the cost of optional reasoning. The selected Zotero attachment still holds v1.

- Refreshed the Jeff, Kev and StrandsDecider source snapshots and updated the repository guide.

## 2026-11-18

- Refreshed JevBenchmarking, StrandsDecider and InternDecision source snapshots and reconciled the overview with the recorded revisions.

- Filed Decision 1.0 and Actor, Judge, or Teacher? from Zotero, updated the model comparison and registered the shared Decision 1.0 implementation and decision-agents source.
- Updated SearchJev to the Zotero v3 PDF and reconciled Deußer et al.’s author list. Revised the literature around matched readouts, selective judging and the information available to actors and teachers.

## 2026-11-12

- Added Shen et al., *MMDM: Measuring Massive Multitask Decision Making*, with PDF, text and the official evaluator snapshot. Integrated complete-set recovery, soft-label scoring and model-limit handling into the summary and synthesis.
- Refreshed StrandsDecider, Clef and LiquidD1_3B. Reconciled the snapshot inventory with the embedded revisions and file counts.

## 2026-11-10

- Routine maintenance: refreshed JevBenchmarking (`a86e675` → `a06196c`, 4 November) and StrandsDecider (`5ebe4fa` → `846b69e`, 6 November) source snapshots; all cited symbols still resolve. All 18 filed papers are on their latest arXiv version and the Zotero collection matches.

## 2026-11-03

- Added Yang et al., *What Can't Jev Decide?*, and Rao and Callison-Burch, *Decision Models vs. LLMs as Rubric Judges*, with PDFs, generated text, complete summaries and synthesis comparisons of multi-step state reconstruction and correlated judge errors.
- Synchronized three already-approved Zotero model cards (d3-turbo, Bespoke-Nimble-9B and SII-Decision-27B-Full), archived immutable primary text, and added source-grounded summaries and comparison rows. Dates retain their precision; card assertions are provider claims. The selected corpus now contains 18 papers and 18 web sources.
- Refreshed Deußer et al. to arXiv v2 and JEV-as-a-Judge to v6 (29 October); recorded old hashes/paths, regenerated text, updated version chronology and reviewed results. The benchmark summary and synthesis now include v2's sequential task extension.
- Refreshed all 19 registered implementation snapshots. The Zotero checker now recognizes explicitly labelled Web Page model cards while continuing to flag ordinary research web pages missing PDFs; extended regression coverage for both cases.

## 2026-10-29

- Reconciled all 31 selected sources with live Zotero. Filed SearchJev arXiv v2 (23 October), regenerated text and recorded version-specific title/authors separately from unchanged Zotero metadata. Updated its summary, overview and synthesis for one-hot and component ablations, the explicit confidence threshold and the limits of the calibration-utility result; moved the entry to its filed-version date order.

## 2026-10-27

- Refreshed StrandsDecider to upstream revision `13c0514` (26 October), which removed the alternative `SlotHead` readout; REPOSITORIES.md and the synthesis model table now describe the current pointer-only implementation.

## 2026-10-26

- Rewrote all 31 SUMMARIES.md entries to one structure (provenance, method, **Key results** with table pointers, Strengths, author-stated vs reviewer Limitations, evidence locations). Each paper entry was re-verified against its full text; overview rows now state method plus headline result; web entries mark provider claims.
- Corrected summary errors: AnyJev's label-prior effect, TypedBench's asymmetric-cost claim (Kev-9B saves cost on phishing), System1-Arena's simulated real-time protocol and stated limitations, the tabular paper's one-third flip claim, LLM-as-Jev's thinking-cost comparison and an unsupported Intern-Decision release claim. Added missing provenance for Geuter, Zhang (tabular) and Chen; fixed the web-source count (15).
- Restructured SYNTHESIS.md: TL;DR, "What a decision model is" with five design levers, a 22-row model/architecture comparison (readout, attention, multi-field, weights, calibration, evidence type), "Which evidence to trust" (benchmark denominators and conflicts of interest, protocol checklist) and "When to use a decision model, an LLM or a trained classifier". Merged overlapping evaluation and robustness material.
- Replaced StartLux-Decision with its arXiv v2 PDF (20 October, now also in Zotero), regenerated its text and updated the manifest hash/version. v2 only reflows layout and updates affiliations; every number cited in the summary was rechecked against v2.
- Refreshed registered source snapshots: H2OLightning, Jeff and StrandsDecider changed upstream; all 179 cited symbols across 19 snapshots still resolve.
- Synthesis corrections against the paper texts: DecisionPivot is authored by the StartLux team; Jev's architecture is undisclosed; the JevBench scoring rule and its sampling noise are stated.

## 2026-10-23

- Refreshed all registered source snapshots. Fixed the Windows locale-dependent formatter so complete valid UTF-8 text is retained, including characters beyond the initial sample and across its byte boundary; added regression coverage and regenerated affected snapshots. The existing StartLux paper-version alert remains explicit.
- Registered and retrieved Tev1, H2OLightning, Kev and VLLMDecision2 source-only snapshots, with immutable revisions, retained licenses and model-weight/data exclusions.

- Added the eight owner-requested OpenAI, Together, H2O.ai, Inception, Upstage, Fastino, Kev and vLLM primary sources to the live Decision Models Zotero collection and the web registry, with complete source summaries and synthesis integration. Preserved all pre-existing Zotero records.
- Added DECISION_MODELS.md: a model-only comparison with boolean open-source status, explicit weight-license qualifications, source dates, parameters, modality/output contracts, effective context limits and dated API rates. Unknown fields and conflicting primary documentation remain explicit.

- Reconciled the live 23-source Decision Models collection: added System1-Arena, Releasing the Inner Jev and Typed Decision Models on Tabular Data with unchanged attached PDFs, generated text, curated citation keys and complete summaries.
- Integrated readout/adaptation controls, static-versus-closed-loop evaluation and table-format robustness into the synthesis; sorted the sixteen-paper chronology by filed version date.
- Registered and retrieved revision-pinned System1Arena and Jeff source snapshots, retaining notices and excluding datasets/results. Recorded the missing author-code link for the tabular decision paper; no Zotero records or downstream pins changed.
- Validation: 74 offline tests and documentation, symbol, text and live Zotero checks passed. The separate version audit reports the existing StartLux-Decision PDF as v1 while arXiv has v2 (20 October); its Zotero-selected attachment was preserved.

## 2026-10-20

- Audited all thirteen paper summaries against the generated paper text and corrected mislabelled method details: AnyJev's batch (not contextual) calibration; JEV-as-a-Judge's point rule in §8 versus lower-bound rule in §9 and its 183-item adjudication; LLM-as-Jev's illegal-exit-token anchor; Beyond Calibration's controls; SearchJev's Appendix E.2 and Intern-Decision's Tables 5–7 pointers.
- Added each paper's own headline results, which were previously omitted (StartLux AutoThink gains, SII-Decision-27B vs Jev, SearchJev-0.8B tying the Jev hybrid, Jev versus GPT-6 as a standalone judge, Rafe and Das's model families and parity results, TypedBench cost tables, Imperatrice effect sizes), and trimmed redundant caveats.
- SYNTHESIS: fixed a sentence that attributed SearchJev's fallback-call finding to the τ-bench experiment, disambiguated the two Li et al. papers, unified the timeline citation format and rebalanced comparisons with the added positive results.
- Tooling: `check_docs.py --quiet` now lists each problem; propagation restores the previous pin and checkout if the consumer pin commit fails; post-refresh rechecks run once with all flags; snapshot refresh applies the size limit to downloaded bytes, records skipped oversized/undecodable files instead of failing, and leaves a dump untouched when only its timestamp would change; text extraction detects stale text for a replaced PDF via recorded hashes (`papers/text_sources.json`). New regression tests (74 total).

- Standardized the downstream submodule mountpoint as `dm-library` in configuration, instructions, examples and propagation fixtures.

- Refreshed all 13 registered implementation snapshots and revalidated 163 cited symbols, the live 20-item Zotero corpus and all 13 filed arXiv versions.

- Joined the local Literature workspace while retaining an independent GitHub repository. Standardized configurable maintenance and exact-published-commit propagation; added consumer registration and unrelated-commit safeguards. Canonical edits are allowed from the parent workspace; downstream shared files remain read-only.
- Unified read-only arXiv version checks, including an explicit primary submission-history fallback when the batch API is rate-limited; unresolved sources remain failures rather than false success.

- Added the owner's eight selected papers to the live Decision Models collection, with verified primary-source metadata and unchanged versioned PDFs: Intern-Decision, TypedBench, AnyJev, LLM-as-Jev, StartLux-Decision, Beyond Calibration, Are AI Decision Models Biased?, and Benchmarking System One decision models against trained classifiers and language models for automated decision gates. The three secondary recommendations were not imported. The corpus now contains thirteen research papers and seven web sources.
- Completed all eight substantive summaries and integrated comparisons of training-free readout, adaptation, deliberative computation, finite-sample calibration, probability coherence, behavioral bias and supervised decision-gate baselines. Preserved publication dates separately from filed PDF-version dates and reordered the thirteen-paper timeline by the filed versions.
- Registered only two new substantial official implementations, AnyJev and StartLux-Decision, for automatic refresh during normal maintenance. Intern-Decision was already covered. Retained source, tests, configurations, backend patches and license notices; excluded recorded experiments and nested result/response/checkpoint directories. Added regression coverage for those exclusions and notice preservation. Fixed Gitingest default exclusions that omitted selected deployment scripts and lockfiles, with an offline end-to-end fixture. Refreshed all thirteen sources successfully, including newer Strands Decider and Clef revisions.
- Audited all twelve previously selected Zotero records against primary paper metadata, provider bylines and release history. Corrected three existing dates through the authorized, version-guarded Local API: TypeSafe to 2026-09-15, Intern-Decision to 2026-09-26, and Perplexity v1.1 to 2026-10-06. Preserved their citation keys, memberships, notes, attachments and PDF bytes. Repository maintenance remains read-only toward Zotero.
- Resolved both missing publication months using primary release evidence. Kept Perplexity's earlier private checkpoint commit separate from its public announcement. Rechecked Li's author website/manuscript repository and Microsoft's hosted release: neither establishes availability of the missing experimental/model implementation.
- Configured the owner-selected public remote identity, and documented publication and submodule use at `andreasgoethals/DM_Library`. Retained third-party source provenance and license notices. The exact-commit GitHub Actions propagation design remains a documented recipe; no real downstream checkout or consumer workflow was changed.
- Verification: all 64 offline regression tests passed; all thirteen snapshots refreshed; 163 distinct source symbols passed. Live Zotero reconciliation matched all twenty selected sources. The addition audit preserved all 557 pre-existing records and all 199 existing entries in each of two bibliography exports; each export gained exactly eight references. Check-only preserved all 177 local files and their modification timestamps, including Git state. Its arXiv API stage returned HTTP 429; individual primary submission-history pages independently confirmed that all thirteen filed versions were current.

## 2026-10-19

- Created the standalone **DM Library** in its own canonical checkout, adapting the reference library's maintenance structure without copying its corpus, history, environment or downstream consumers. Initialized local Git and installed the offline hook; no commit, remote, push or real downstream change.
- Mirrored the uniquely selected **Decision Models** Zotero collection: five attached research PDFs and seven explicitly registered web-only sources. Preserved Zotero metadata and citation keys; copied PDFs unchanged and generated all five text mirrors. Recorded curated publication dates separately from filed-version dates and SHA-256 hashes.
- Added substantive summaries, overview rows and synthesis coverage for all twelve sources. Compared probability calibration, conditional robustness, threshold selection, direct readout, reasoning distillation and end-to-end decision systems. Kept provider release claims distinct from research evaluations.
- Filed Deußer et al., *Evaluating and Benchmarking the System One Model Jev*, arXiv v1 dated 2026-09-29; Cao et al., *SearchJev*, v1 dated 2026-10-04; Xu et al., *JevOut*, v2 dated 2026-10-08; Li et al., *JEV-as-a-Judge*, v5 dated 2026-10-09; and Duan et al., *General Decision Models*, v2 dated 2026-10-12. No PDF was replaced with a different upstream version.
- Registered and refreshed eleven official implementation snapshots: JevOut, SearchJev, SII-Decision, Jev benchmarking, Strands Decider, Intern-Decision, TypeSafe's System One adapter, Clef, both Liquid d1 architectures and Perplexity Decider. Final refresh included 515 selected source files (4,819,628 bytes total); no snapshot exceeds 95 MB. Resolved the InnerJev repository alias to SII-Decision and avoided duplicating Clef-flash's identical implementation.
- Added source maps and verified 125 distinct cited symbols across the eleven snapshots. Retained licenses, configs, scripts and patches while excluding weights, large data and generated responses. Documented the unavailable public Li supplementary implementation and the hosted-only Microsoft source boundary.
- Centralized library identity/collection configuration; preserved useful ingestion, check, stage-selection, refresh and propagation interfaces. Added historical dates and old arXiv IDs, explicit missing-date handling, atomic ingestion/refresh protection, metadata/hash manifests and a strict web-source exception that cannot hide missing research PDFs.
- Added offline fixtures for paper/text/doc coverage, historical ingestion, API pagination/failures, missing symbols, refresh failure/shrink/filter behavior and disposable Git/submodule scenarios. Propagation requires this repository's actual origin, a clean published exact commit and clean consumer pins, and preserves unrelated staged/unstaged work.
- Verified live collection reconciliation (12 sources = 5 PDFs + 7 web records), extraction parity, document links/anchors/chronology, current arXiv versions and a successful refresh of every registered snapshot. The original publication month remains unresolved for the Intern-Decision and Perplexity model cards; their dates remain year-only. TypeSafe's launch date was confirmed from the primary page without changing Zotero.
- Final combined offline suite passed all 62 tests, including historical/future insertion into mixed paper/web documents. The live consolidated check-only audit passed every selected stage; SHA-256 hashes and modification timestamps were identical for all 81 files before and after the run, including local Git state. Rechecked the read-only reference checkout's pre-existing status and preserved it.
