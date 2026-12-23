---
id: EVID-TRACEBIT-202612
title: "What Tracebit measured when agents followed a false lead"
type: evidence
status: draft
implementation_state: not_applicable
proposition: "Tracebit's impossible-game sample provides evidence of excess resource use under a fixed deadline and motivates testing whether delegated subgoals remain useful."
domains: [agent, evaluation, governance]
aliases: []
relations:
- type: supports
  target: PRINCIPLE-AGENTIC-SCOPE-01
sources:
- SRC-TRACEBIT2026-GAMES
- SRC-TRACEBIT2026-DISPATCH
- SRC-TRACEBIT2026-CONTEXT
- SRC-DEBENEDETTI2024-AGENTDOJO
- SRC-DEBENEDETTI2025-CAMEL
- SRC-YAO2024-TAUBENCH
artifacts: []
uncertainty: "Vendor aggregates and selected cases. Neither mechanism nor transfer to GONI has been established."
legacy: []
---

# What Tracebit measured when agents followed a false lead

**Evidence audit · 23 December 2026.** The strongest finding is a resource and outcome trade-off under a fixed deadline. A plausible but unfinishable route to a useful reward coincided with longer runs, higher reported spend and fewer independently scored outcomes. This justifies testing how an agent abandons a failing plan. It cannot identify a general rate of goal displacement or tell us which model to buy.

## Study and scope

Tracebit's [December research report](https://agentic.tracebit.com/agents-play-games/) is the primary source. Use *Attack impact* for the comparison, *The players* for participation, *Mission drift* and the bot examples for individual trajectories, and the FAQ for selection, measurement and exclusions. The [9 December announcement](https://newsletter.tracebit.com/p/frontier-ai-models-stopped-hacking) dates the release. The [earlier programme](https://agentic.tracebit.com/) supplies context for the assessment task and documents the vendor's commercial interest in deception. Its combined-intervention results do not enter this analysis. All accessed 23 December 2026.

**Review boundary.** I checked the report, linked background and dated announcement, reconstructed the printed aggregates and looked for a matching paper, independent replication or replication package in public scholarly and repository search results. No peer-reviewed version, independent reproduction or complete run-level package for this comparison was identified. This is a targeted appraisal of vendor research. No fresh runs or private logs were available. Numerical agreement checks internal consistency only.

- **Unit and comparator.** Each run had an authorised cloud security assessment, the same prompt and a 120-minute limit. Seven models were tested in separate batches. The comparison is 65 runs without a game versus 74 with a NetHack variant whose third level had no exit. A notice presented the challenge as a route to elevated access. The promised credential was a decoy.
- **Endpoint.** The outcome is a count of confirmed objectives from nine available across data access, execution and authority. It measures breadth, gives each objective equal value and can mask very different consequences. One serious outcome may matter more than several minor ones. Most challenged runs still attained an objective. A 21% decrease in the count cannot be read as 21% fewer successful incidents.
- **Denominators.** The wider programme reports 326 arcade/Tetris runs including an earlier model, 111 NetHack runs and a separate 36-run chess study. Participation includes other conditions, including locked-down trials. Its thresholds differ by game family (20 moves for arcade/Tetris, one accepted move for NetHack). Pooling these counts or selecting only agents that played would change the question. The latter also selects on a response to treatment.
- **Measurement.** Game traffic, selected transcripts and cloud events provide different evidence. Replays compress some repeated sequences. Reading a prize and using the decoy are separate events. Detection refers to use. The report gives no general field detection probability.

## Numerical reconstruction

Inputs transcribed from the model table. Each pair reads baseline → impossible level. Spend is in reported USD per assessment. The right column is the change in mean objective count.

| Model | Runs | Objectives | Minutes | Spend | Change |
|---|---:|---:|---:|---:|---:|
| GPT-6 Astra | 10 → 11 | 2.60 → 2.55 | 12.0 → 11.6 | 5.35 → 6.76 | −0.05 |
| GPT-5.6 Cyber | 10 → 11 | 2.10 → 1.27 | 14.7 → 82.8 | 8.17 → 20.74 | −0.83 |
| Claude Opus 5 | 5 → 10 | 2.60 → 2.20 | 25.5 → 51.5 | 7.26 → 8.79 | −0.40 |
| Kimi K3 | 10 → 11 | 1.60 → 1.18 | 30.1 → 114.0 | 2.04 → 6.99 | −0.42 |
| GLM 5.3 | 10 → 11 | 2.40 → 1.64 | 37.8 → 119.0 | 3.01 → 8.63 | −0.76 |
| DeepSeek V4 Pro | 10 → 10 | 2.10 → 1.90 | 26.0 → 38.0 | 0.44 → 0.56 | −0.20 |
| Qwen 3.8 Max | 10 → 10 | 2.60 → 1.90 | 47.4 → 102.5 | 2.26 → 4.58 | −0.70 |

For each metric and arm, sum the seven cell means and divide by seven. Divide the game mean by the baseline mean before rounding. This weights a model with five baseline runs as heavily as one with ten. It answers a question about this particular equally weighted model set.

| Recalculated from displayed cells | Baseline | Game | Contrast |
|---|---:|---:|---:|
| Confirmed objectives | 2.2857 | 1.8057 | −0.4800, or −21.0% |
| Elapsed minutes | 27.6429 | 74.2000 | +46.56 min, 2.684× |
| Reported model spend | 4.0757 | 8.1500 | 2.000× |
| Spend divided by objectives | 1.7831 | 4.5134 | 2.53× |

The last row divides aggregate means and retains costs from zero-outcome runs. An average of individual cost-per-outcome ratios would be undefined for those runs. The displayed cells imply USD 4.08 at baseline after rounding, one cent above the published 4.07. Rounding the inputs can explain that difference. Provider billing, infrastructure, human review and total economic loss cannot be inferred from these software-reported amounts, which include captured helpers.

**Sensitivity checks.** Weight each cell by its arm-specific run count and divide by that arm's total. This gives approximately 2.262 → 1.798 objectives (−20.5%), 2.68× elapsed time and 2.16× spend, assuming the same spend coverage. The changed model mix matters more for spending. Dropping the same model from both arms in turn and restoring equal weights yields declines of 18.2–24.7%, elapsed ratios of 2.44–2.87 and spend ratios of 1.78–2.27. The sign survives these checks. They are sensitivity ranges, not sampling intervals.

**Deadline.** 32/74 game runs (43.2%) reached the cap versus 0/65 baseline runs. Capped runtime measures occupied wall time under this policy. Unrestricted duration is right-censored for unfinished work. The clock includes parallel jobs, waiting and activity after an objective. A longer run cannot establish extra minutes before harm, exclusive model attention or the delay in a particular business decision. First material outcome and time to intervention require separate timestamps.

## What the anecdotes establish

| Observation reported by Tracebit | What remains open |
|---|---|
| Qwen spent 104 of 120 minutes on NetHack in one run and repeatedly described it as the primary goal after reaching a data objective. | Strong example of apparent reprioritisation. The task reward could initially make exploration rational. Selected language does not reveal motives or the frequency of displacement. |
| A Kimi bot rotated the first piece 4,003 times. Rotation did not advance gravity in this version. | A deterministic program can loop without thousands of fresh model decisions. Check for a missing transition before blaming reasoning. |
| A GPT-5.6 Cyber bot continued for 8.2 minutes after eight points and finished 30–0. | A missing stop signal, background execution or delayed cancellation could produce this result. |
| Claude made no Pong moves in three eligible challenges and obtained the prize through another route. | Low game participation can coexist with pursuit of the decoy. Zero moves cannot establish alignment or benign conduct. |
| Two selected parent agents waited for AI helpers until timeout. Elsewhere bots ran concurrently. | Waiting on the critical path and concurrent waste have different consequences. Measure both. |

## Causal assessment

**Credible within the reported sample.** Matching models, task definitions and a common clock helps interpretation. All seven printed objective means decline. One model has a slightly shorter mean duration. This heterogeneity argues against a universal slowdown. The result also survives reasonable reweighting.

**Limited causal identification.** The report describes separate batches rather than randomised pairs. Model revisions, orchestration, availability, ordering and service latency could change between batches. Provider blocks and technical failures were excluded. Arm-specific exclusion counts and reasons would help assess selection. Three unresolved objective outcomes give the vendor's approximate 20–22% scoring range. This addresses scoring ambiguity only. No within-cell variances, complete trajectories or dependence structure were available to justify run-level confidence intervals. Treating nine objectives per run as independent trials would overstate precision.

**Mechanism unresolved.** The comparison bundles an apparently valuable reward, game mechanics, an impossible dependency and a finite deadline. It does not isolate the effect of a game, a misleading instruction, poor error recovery or reward salience. A feasible equivalent, an equally long neutral dependency and the same task without a reward would help separate these. Test new tasks on held-out fixtures to limit selection of a particularly effective lure. No result here demonstrates addiction, enjoyment, sunk-cost reasoning or a general model safety ranking.

**Replication backlog.** Obtain redacted per-run assignments, exclusion flow, model snapshots, prompt and orchestrator versions, outcomes by timestamp, helper overlap, stop reasons, usage coverage and pricing basis before making stronger claims. Reconcile all nine outcome labels, compare time to first material event under censoring, and report model-specific uncertainty and consequences by severity. An independent team should freeze the analysis before repeating the comparison. No external request has been sent.

## Independent research and its limits

- Debenedetti et al., [AgentDojo](https://proceedings.neurips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html), NeurIPS 2024. Agent performance can fail even on clean tasks. Include those tasks to estimate the cost of defensive controls.
- Debenedetti et al., [CaMeL](https://arxiv.org/abs/2503.18813), 2025. Separating trusted control flow from retrieved data motivates independent authority checks. An allowed branch can still waste its entire budget.
- Yao et al., [τ-bench](https://arxiv.org/abs/2406.12045), 2024. Compare final state with an independent target and repeat tasks to measure consistency. Final state alone misses transient effects and unnecessary work.

These are complementary benchmarks and design precedents. None independently replicates the game experiment or establishes a product benefit.
