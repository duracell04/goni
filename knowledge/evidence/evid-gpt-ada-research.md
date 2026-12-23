---
id: EVID-GPT-ADA-RESEARCH
title: GPT-Ada research execution and the limits of self-improvement
type: evidence
status: draft
implementation_state: not_applicable
proposition: GPT-Ada improved on several bounded research tasks, while autonomous production of
  successive stronger frontier models remains unobserved in these tests.
domains:
- agent
- research
- software
aliases: []
relations:
- type: supports
  target: GONI-SPEC-914D01705CED
  note: The scope of a benchmark result ends at the evaluated task and budget.
sources:
- SRC-VALS2026-RSI
- SRC-OPENAI2026-ADA-CARD
- SRC-CHAN2026-AIRDA
artifacts: []
uncertainty: The developer extrapolated autonomous pretraining from smaller experiments. The external
  index mixes different reference types and cannot predict a singularity date.
legacy: []
---

# GPT-Ada research execution and the limits of self-improvement

## External task evidence

Vals AI tested four research activities under time and compute limits. The
system card reports 38.31 points for GPT-Ada versus 29.01 for GPT-6.2 Astra
on the 100-point Vals RSI Index. This is a 9.30-point change. The index
averages normalised scores. Its midpoint corresponds to selected published,
human or model references. The system card repeats the Vals evaluation.

| Vals task | GPT-Ada | Reference | Better direction |
| --- | ---: | ---: | --- |
| Compression, bits per byte | 1.1687 | 1.2435 | Lower |
| Small language model training, held-out bits per byte | 0.7915 | 0.8500 | Lower |
| Evaluation harness, agreement | 77.07% | 93.60% | Higher |
| Post-training, accuracy | 37.55% | 59.42% | Higher |

Both OpenAI models had restricted web access for post-training. An index
score gives neither the probability of autonomous research nor the share
of a researcher's job that a system can perform.

## Developer assessment

At equal reasoning budgets OpenAI reports research execution scores of 0.58
and 0.48 for GPT-Ada and GPT-6.2 Astra respectively. GPT-Ada completed two
implementations separately in one example but failed to deliver them in
sequence. OpenAI assessed self-improvement as High and below Critical.
It projected from smaller training runs that GPT-Ada could not independently
pretrain a frontier model. That assessment carries extrapolation uncertainty.

## What this supports for Goni

A better tool for one step can reduce the cost of later experiments. To
establish recursive improvement, a stronger successor would have to repeat
that process. To establish acceleration, successive cycles would also need
comparable budgets and measured time to independently accepted advances.
Following Chan et al., track human decisions, compute, failed attempts and
review time across the whole process. These results leave the timing and
probability of a technological singularity unresolved.
