---
title: Guardrails & Hallucination Detector
description: "The whole point: the LLM does not get to grade its own homework.
  If it hallucinates, an open-weight grounding model (Vectara HHEM) — not the
  generating model — catches it."
date: 2026-11-29
heroImage: /images/uploads/Screenshot 2026-11-29 at 6.49.56 PM.png
heroAlt: "The whole point: the LLM does not get to grade its own homework. If it
  hallucinates, an open-weight grounding model (Vectara HHEM) — not the
  generating model — catches it."
demoUrl: https://deveshgautam.com
repoUrl: https://github.com/deveshgautam0/Hallucination-Checker
draft: false
---
## Overview

A production-style **safety layer** that sits between a user and an LLM: it generates an answer from a supplied source document, runs **independent, purpose-built detectors** against the output, scores the risk, decides whether to **ALLOW / FLAG / BLOCK**, and logs every decision to an audit trail.

The whole point: the LLM does **not** get to grade its own homework. If it hallucinates, an open-weight grounding model (Vectara HHEM) — not the generating model — catches it.

## Tech stack — everything free


| Piece | Choice |
| ---------------------- | -------------------------------------------- |
| Language | Python 3.11+ |
| LLM generation | Groq API (free tier) — `openai/gpt-oss-120b` |
| Hallucination detector | Vectara HHEM (local) |
| PII detector | Microsoft Presidio (local) |
| Toxicity detector | `unitary/toxic-bert` (local) |
| Audit log | SQLite (built in) |
| Dashboard | Streamlit (local) |


## Features

Every check runs on a **separate, purpose-built model** that never saw the prompt and never generated the text:


| Detector | Model / tool | What it scores |
| ------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Grounding / hallucination | **Vectara HHEM**(`vectara/hallucination_evaluation_model`) | Is the answer factually consistent with the source doc? Higher = less hallucinated |
| PII leak | **Microsoft Presidio** | Did any personal info (email, phone, SSN…) leak into the output? |
| Toxicity | `unitary/toxic-bert` | Probability the output is toxic / abusive |


All three run **locally and free** — downloaded once from Hugging Face (no key needed), then CPU-only, no per-call cost, works offline. The only API call is Groq for generation (free tier, no card needed).

## Links

- [Blog](/blog/)
- [Projects](/projects/)
- [About](/about/)

