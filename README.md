# Arshya

I build and design **AI applications that multiply employee productivity inside companies** — then share the reusable tools behind them.

My public work focuses on what makes high-agency AI useful in practice: agent orchestration, session telemetry, model routing, reliability, and deployment.

Based in Zurich. I share the engineering details on [X](https://x.com/arshya_7).

## Start here

### [Runnel](https://github.com/ArshyaAI/runnel)

A local-first macOS workflow radar for developers running many AI coding agents.
It keeps recovery locked unless exact, versioned evidence proves that one childless
worker is safe to stop.

- Built after a completed Codex worker kept rereading an unchanged 4.5 GB session file
- Read-only by default; no raw-PID command, `SIGKILL`, daemon, telemetry, or API key
- Native Apple Silicon and Intel release with checksums, SBOMs, and provenance
- Install: `brew install ArshyaAI/tap/runnel`

### [Canary Matrix](https://github.com/ArshyaAI/canary-matrix)

An open-source conformance harness for detecting when an AI coding CLI upgrade changes
a real workflow. It turns issue reports into versioned, reproducible contracts instead
of another subjective model benchmark.

### [Codex Session Inventory](https://github.com/ArshyaAI/codex-session-inventory)

A local, read-only view of Codex parent sessions, subagent lineage, models, reasoning levels, and raw-token concentration.

- Built after one recorded tree reached 1,080 linked descendants
- No JSONL conversation-body scans
- Server-side Share-safe view for screen sharing
- 37 automated tests plus a deterministic 10,000-record performance gate
- [Explore the synthetic Sample workspace](https://codex-session-inventory.vercel.app)

Other experiments include [Claude from Codex](https://github.com/ArshyaAI/claude-from-codex),
[OpenLimits Audit](https://github.com/ArshyaAI/openlimits-audit), and
[Claude Code X-Ray](https://github.com/ArshyaAI/claude-code-xray).

## What I care about

- Agent systems that remain understandable at real scale
- Truthful completion, recovery, privacy, and resource boundaries
- Small developer tools with sharp evidence instead of inflated claims
- AI systems that improve real commerce, data, and infrastructure workflows

## Work with me

I work with companies where AI can remove a real operating constraint across research,
analytics, content, commerce, deployment, or internal knowledge work. The goal is
measurable output per employee, not demo theater.

For AI labs and technical teams, I am especially interested in agent reliability,
developer infrastructure, and high-agency systems that remain observable under real load.

For bounded implementation or rescue work, see [scope and format](./RESCUE-SPRINT.md).

For public technical questions, open a discussion on the relevant repository. Never include secrets, credentials, or private client data in an issue.
