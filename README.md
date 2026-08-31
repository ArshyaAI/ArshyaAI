# Arshya Shahheydari

**Founder and builder of operational AI systems.**

I turn messy workflows into small, evidence-driven systems that help people make
clearer decisions. My public work focuses on AI developer infrastructure; company
work stays private unless it can be shared responsibly.

Based in Zurich. I share engineering notes on [X](https://x.com/arshya_7).

## Start here

### [Runnel](https://github.com/ArshyaAI/runnel)

A local-first macOS workflow radar for developers running many AI coding agents.
Read-only inspection is the default; recovery remains locked unless a versioned,
fail-closed evidence contract proves one exact worker safe to stop.

- Native Apple Silicon and Intel release
- Checksums, SBOMs, and GitHub build provenance
- No daemon, account, API key, telemetry, raw-PID command, or `SIGKILL`
- Install: `brew install ArshyaAI/tap/runnel`

[Release](https://github.com/ArshyaAI/runnel/releases/tag/v0.1.1) ·
[23-second public-safe demo](https://github.com/ArshyaAI/runnel/blob/main/assets/launch/runnel-demo-v011-social.mp4) ·
[Origin story](https://github.com/ArshyaAI/runnel/blob/main/docs/ORIGIN_STORY.md)

### [Canary Matrix](https://github.com/ArshyaAI/canary-matrix)

An open-source conformance harness for detecting when an AI coding CLI upgrade
changes a defined workflow. It converts issue-derived behavior into versioned,
reviewable baseline-versus-candidate contracts with explicit evidence boundaries.

### [Codex Session Inventory](https://github.com/ArshyaAI/codex-session-inventory)

A local, read-only view of Codex parent sessions, subagent lineage, models,
reasoning levels, and raw-token concentration. The hosted
[sample workspace](https://codex-session-inventory.vercel.app) uses synthetic data
and cannot access a visitor's machine or Codex history.

Other public experiments include
[Claude from Codex](https://github.com/ArshyaAI/claude-from-codex),
[OpenLimits Audit](https://github.com/ArshyaAI/openlimits-audit), and
[Claude Code X-Ray](https://github.com/ArshyaAI/claude-code-xray).

## Current focus

- Operational AI that removes a real constraint in a company workflow
- Agent systems that remain understandable under real load
- Local-first tooling for observability, reliability, privacy, and recovery
- Turning repeated operator pain into small, reusable developer tools

## How I build

1. **Map the decision.** Define the user, owner, input, action, and failure boundary
   before choosing a model or interface.
2. **Establish the truth.** Separate measured facts, assumptions, and unknowns.
3. **Build the smallest proof.** Prefer a narrow end-to-end loop over a broad demo.
4. **Fail closed.** Read-only first; least privilege; contradictions stay visible.
5. **Transfer ownership.** A useful system must be understandable without permanent
   dependence on its builder.

## Founder background

Before focusing on operational AI, I co-founded the Swiss sustainability startup
Togeco. That experience shaped how I work now: the product matters, but distribution,
adoption, operational detail, and clear ownership decide whether it creates value.

[Forbes 30 Under 30 Europe 2024 profile](https://www.forbes.com/profile/arshya-shahheydari/) ·
[Founder interview](https://founded.ch/interview_mit_gruender_von_togeco/)

## Work with me

I am interested in bounded company pilots and technical collaborations where the
workflow, baseline, owner, and evidence of success can be made explicit. The goal is
measurable operating improvement—not demo theater.

For public technical questions, use the relevant repository's discussions or issues.
For a time-boxed implementation or rescue engagement, see the
[scope and format](./RESCUE-SPRINT.md). Never post credentials, secrets, or private
client data in a public issue.
