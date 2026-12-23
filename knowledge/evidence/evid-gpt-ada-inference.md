---
id: EVID-GPT-ADA-INFERENCE
title: GPT-Ada inference efficiency and the $28 million projection
type: evidence
status: draft
implementation_state: not_applicable
proposition: The projected hardware saving depends on a speed-specific comparison of tokens per
  ownership dollar for Kimi K3.1-Pro.
domains:
- hardware
- software
- research
aliases: []
relations:
- type: supports
  target: EXP-INF-PLACE-01
  note: Throughput depends on backend and target speed, motivating workload-specific comparisons
    at matched service quality.
sources:
- SRC-OPENAI2026-VOYAGER
- SRC-ALMANAC2026-AGENTX
- SRC-INFERENCEX-AGENTX-METHOD
- SRC-KWON2023-VLLM
artifacts: []
uncertainty: The source curves have different sampled speeds. The exact interpolation rule, realised
  purchasing costs and effects on local jobs remain unknown.
legacy: []
---

# GPT-Ada inference efficiency and the $28 million projection

## Two distinct comparisons

OpenAI reports over 30% higher GPT-6.3 Astra throughput in Codex at comparable
latency. Its separate AgentX 1.0 experiment used Moonshot AI’s Kimi K3.1-Pro
on NVIDIA GB300 NVL72 and AMD MI355X. Agents rewrote GPU kernels and changed
how work was scheduled. OpenAI credits SemiAnalysis with benchmark validation.
The Benchmark Almanac transcription of that same chart adds no independent run.

## Reconstructing the headline

The GB300 comparison holds the hardware family fixed. The chart plots P90
generation speed per user against estimated tokens per dollar of ownership
cost. With fixed traffic and proportional costs, a 3.6× efficiency ratio
would turn a hypothetical $100 million into $27.78 million, a 72.2% reduction.
That calculation models equivalent capacity. It does not document a purchase.

For a sensitivity check, choose 160 tokens/s/user near the chart annotation.
The following pairs give (speed, millions of tokens per dollar) from the
transcription. Neither series has an observation exactly at 160.

| GB300 software | Lower point | Upper point |
| --- | ---: | ---: |
| Public baseline | (122.8, 47.5) | (232.0, 22.8) |
| GPT-Ada | (132.6, 135.6) | (172.3, 121.9) |

Interpolate each series separately. For a straight line use
`y = y0 + (y1 - y0) * (160 - x0) / (x1 - x0)`. For log-log interpolation
apply the same formula to logged coordinates and logged target, then
exponentiate. Divide the baseline budget by the ratio of the two efficiencies.

| Audit method | Baseline | GPT-Ada | Ratio | Implied cost |
| --- | ---: | ---: | ---: | ---: |
| Linear | 39.09 | 126.14 | 3.23× | $30.98m |
| Log-log | 35.00 | 125.63 | 3.59× | $27.86m |

Both calculations use unrounded inputs. These are illustrative choices, not
confidence bounds or an attribution of a method to OpenAI. If only half the
budget scales at 3.6×, the total becomes $50m + $50m / 3.6 = $63.89m.
A buyer with installed hardware might simply serve more users.

## What this supports for Goni

The AgentX protocol describes synthetic replays that preserve request patterns
without measuring answer quality. Kwon et al. previously reported 2–4× serving
throughput gains from memory management on other workloads. That precedent
makes software gains plausible without reproducing the reported ratio.

For Goni, compare a baseline and tuned backend on the same local device,
checkpoint, precision, placement and jobs. Track accepted tasks per joule,
peak memory, time to first token, p95 completion time and errors. Charge
tuning and review costs against the savings. A faster token stream that
reduces accepted outputs or breaks the thermal budget could lose this test.
