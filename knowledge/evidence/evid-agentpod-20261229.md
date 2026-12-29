---
id: EVID-AGENTPOD-20261229
title: AgentPod as a direct competitor to Goni’s home AI appliance
type: evidence
status: draft
implementation_state: not_applicable
proposition: "AgentPod competes directly with Goni’s proposed home appliance by promising persistent personal delegation, local memory and model choice. Delivery and control guarantees remain open."
domains:
- market
- product
- hardware
aliases:
- AGENTPOD
relations:
- type: supports
  target: GONI-PROPOSAL-DCC266F76894
  note: "The advertised product fits the direct personal assistant category, including delegated actions and persistent routines."
- type: refines
  target: MARKET-LANDSCAPE-01
  note: "Adds a dated comparison with an integrated appliance on Goni's proposed processor and memory class."
sources:
- SRC-AGENTPOD-HOME
- SRC-AGENTPOD-POD
- SRC-AGENTPOD-TERMS
- SRC-AGENTPOD-LEGAL
- SRC-AGENTPOD-PRIVACY
- SRC-AGENTPOD-REGISTRY
- SRC-AGENTPOD-FILINGS
- SRC-AGENTPOD-GTC2026
- SRC-APPIER2025-ADCREATIVE
- SRC-AMD-MAX-395
- SRC-MATNUM2026-MAX395
artifacts: []
uncertainty: "Public-source review on 2026-12-29. No AgentPod unit, application, customer deployment or independent audit was examined. The external benchmark used a different machine."
legacy: []
---

# AgentPod due diligence

**29 December 2026 · Direct competitor · Pre-launch**

AgentPod’s pitch is simple. Close the laptop tonight and find a client brief
and draft reply waiting in the morning. [Its app demonstration](https://agentpod.com/)
puts routines, memory and decisions in one place. The planned desktop app
lets people try the workflow on their own computer while it is awake. The
reason to buy the pod is continuity when that computer sleeps. This closely
matches [Goni’s hardware thesis](../theses/goni-thesis-6eedbbfb7874-11-hardware-as-a-trust-anchor.md).

**Recommendation for Goni.** Treat the appliance, local memory, model choice
and approval screen as features another team already advertises. Demonstrate
what the owner can check after a job runs unattended. Which records did it
use? What left the device? Did anything get sent? Can the owner withdraw
permission before the next run?

## Who is behind it and what is available?

- **Identity.** The [site](https://agentpod.com/) links to
  [@buildingagentpod](https://www.instagram.com/buildingagentpod/).
  [France’s company register](https://annuaire-entreprises.data.gouv.fr/entreprise/agentpod-994689305)
  lists AGENTPOD as an active Paris SAS created on 20 November 2025,
  SIREN 994 689 305, with EUR 600,000 in registered capital.
  The [legal notice](https://agentpod.com/legal) and
  [terms](https://agentpod.com/terms) use UNICORNARY under the same number.
  [Corporate notices reproduced by Pappers](https://www.pappers.fr/entreprise/agentpod-994689305)
  trace the change of name to a 2 September 2026 decision, published in
  BODACC on 16 September. The matching identifier resolves the apparent
  discrepancy. Registered capital says little about cash available for production.
- **Experience.** The legal notice names Alexandre Leciel as publication
  director. [Appier’s acquisition announcement](https://www.appier.com/en/press-media/appier-acquires-adcreative.ai-in-strategic-move)
  names him as CEO of AdCreative.ai in February 2025. This supports prior
  software leadership. Hardware production and long-term support remain open.
- **Availability.** The [hardware FAQ](https://agentpod.com/pod) targets 4 January
  2027 for the apps. The [27 December terms](https://agentpod.com/terms) target
  Kickstarter in January and first shipments in February 2027. A refundable
  reservation gives priority. Buying a device requires a subsequent pledge.
  Earlier Air reservations are preserved. New reservations cover the three
  models below. The announced first run of 1,000 units is a production plan.
  The sources reviewed establish neither paid demand nor deliveries.

## How close is the hardware?

| Advertised model | AMD processor | Memory / SSD | Advertised local model size |
| --- | --- | --- | --- |
| Core | Ryzen AI 9 HX 370 | 32 GB / 1 TB | 35B |
| Max | Ryzen AI 9 HX 470 | 64 GB / 2 TB | 120B |
| Ultra | Ryzen AI Max+ 395 | 128 GB / 4 TB | 120B+ |

The [current specification](https://agentpod.com/pod) puts Ultra in the exact processor
and memory class of [Goni’s proposed v1](../implementation-maps/goni-imap-2b44f008186a-v1-apu-node-quiet-appliance-mvp-baseline.md).
[AMD lists support for 128 GB of LPDDR5X-8000](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html).
The [October GTC Berlin pitch](https://www.nvidia.com/en-us/on-demand/session/gtcberlin26-exb61165/?playlistId=gtcberlin26-nvidia-for-startups)
described NVIDIA Jetson, TensorRT, CUDA and JetPack at 07:54–08:03.
The relationship between that configuration and the AMD designs is unclear.
Keep evidence tied to a specific board, firmware and software build.

**Performance check.** AgentPod advertises up to 139 tokens/s for GPT-OSS
120B on Ultra. It separately lists 5 W idle and up to 60 W during generation.
The page does not establish simultaneous performance and power at a named
workload. On a different 128 GB Max+ 395, [Nummenpää’s benchmark](https://github.com/matnum/local-llm-benchmarks/blob/b470039117be64ba12ec4794af1d05eb9245ff8d/README.md)
reports the following [22 October results](https://github.com/matnum/local-llm-benchmarks/blob/b470039117be64ba12ec4794af1d05eb9245ff8d/results/consolidated.csv)
for native MXFP4 GPT-OSS 120B, three repeats per metric.

| llama.cpp backend | 2,048-token prompt processing | 512-token generation |
| --- | ---: | ---: |
| Vulkan | 735.34 tokens/s | 55.30 tokens/s |
| ROCm | 882.60 tokens/s | 50.91 tokens/s |

ROCm processed the prompt faster. Vulkan generated the answer faster. To
interpret 139 tokens/s, ask which phase was timed, with what model build,
compression, input length, batch size, generation method and wall-power
trace. The external results provide a
reference for [Goni’s inference experiment](../experiments/exp-inf-place-01-runtime-placement-benchmark.md).
They cannot establish a speed advantage or a ceiling for AgentPod.

## What does the owner control?

| Boundary | What AgentPod describes | What remains open |
| --- | --- | --- |
| Network | Local models can work on stored files offline. Fresh mail, remote access and online models need connectivity. A chosen provider receives prompt context. | Can the owner see and restrict each outgoing request, including retries after reconnection? |
| Memory | Context persists across model changes. The agent reviews selected conversations in the background. | Can the owner inspect sources, correct or remove derived memories and export them to another runtime? |
| Accounts | The [Google data policy](https://agentpod.com/privacy) says tokens stay on the device, requests go directly to Google and quoted history can survive disconnection. | How are previously derived facts excluded from later jobs? Which other connectors follow the same rules? |
| Authority | The FAQ promises approval for messages, payments and deletions. | What binds approval to the final recipient and content? Can a skill or scheduled retry reuse it after a change? |
| Recovery | The [hardware page](https://agentpod.com/pod) describes encrypted app messaging, chip-protected keys, removable storage and board replacement. | How does the owner recover encrypted data after board failure? What update, rollback and support arrangements survive vendor exit? |

These are vendor statements and open diligence questions. A missing public
answer leaves the control unknown. Website tracking disclosures alone say
nothing about appliance traffic.

## Implication for the blueprint

The clearest demonstration is a morning brief that identifies its sources,
shows when the inbox was last refreshed and leaves an external reply pending.
The [proposed offline brief comparison](../experiments/exp-appliance-01-offline-daily-brief.md)
asks whether a change of permission survives indexing, disconnection and
retry. Goni’s draft [network gate](../specifications/net-01-net-01-network-gate-and-anonymity.md)
and [receipts](../specifications/rec-01-receipts-rec-01.md) give that test a
concrete target. Neither product receives credit here for unobserved controls.

Reassess when a downloadable build, campaign terms, a delivered production
unit or an independent test becomes available. Prioritise a repeatable task
on the actual shipping board and a documented recovery path before depending
on the device or adopting its performance targets.
