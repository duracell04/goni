---
id: EVID-GPT-ADA-RUNTIME
title: GPT-Ada and the jillclimb JavaScript runtime
type: evidence
status: draft
implementation_state: not_applicable
proposition: OpenAI reports that parallel agents built a safe Rust JavaScript engine against an
  engineer-selected test suite in two days.
domains:
- research
- software
- agent
aliases: []
relations:
- type: supports
  target: GONI-THESIS-7BFB74017D50
  note: The engineer set the design constraints and acceptance tests. Agent work remained a separate
    activity.
sources:
- SRC-OPENAI2026-VOYAGER
artifacts: []
uncertainty: No matched team comparison, full cost accounting or independent security assessment
  accompanies the two-day result.
legacy: []
---

# GPT-Ada and the jillclimb JavaScript runtime

## Reported result

An OpenAI engineer wanted a runtime that could pause and restore a JavaScript
program at arbitrary points. The engineer defined the initial design, selected
tests and required safe Rust without the standard library or external
dependencies. GPT-Ada agents split the work and ran tests. OpenAI reports
over 98% conformance in two days and charts 99,162 selected tests. Its
timeline labels early scores as estimates and credits several models for the
eventual 100% result.

About 70 agents worked concurrently, using over 3,000 agent-hours and
12,000 vCPU-hours. OpenAI reports over 375,000 non-empty lines including
tests. Elapsed time, compute consumed and human effort measure different
things. These figures cannot establish a labour substitution rate.

## What this supports for Goni

This is a case for separating implementation from acceptance. An agent could
propose a runtime patch while a reviewer controls the test suite and release
decision. Conformance alone leaves open whether a restored job respects a
permission revoked during its pause. That question requires a separate test
before relying on the runtime for delegated actions.
