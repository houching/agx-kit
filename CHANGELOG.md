# Changelog

All notable changes to AGX Kit will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/).
This project uses calendar versioning in `YYYY.M.D` format.

## [Unreleased]

### Changed
- **Antigravity-First `/orchestrate` Workflow:** Replaced the rigid 3-agent minimum with bounded specialist selection (`2–5` specialists), added pre-flight Memory/Branch, Mode/Socratic, Spec (`spec-gate.md`), and Design (`design-rules.md`) gates, enforced isolated or sequential write ownership, expanded the agent roster to all 25 agents (including `worker`), added the Delegation Contract & Trust Boundary block, and aligned verification (`checklist.py` + `/spec-verify`) and report format with `orchestrator.md`.
- **Model-Agnostic `worker` & Docs:** Switched `.agents/agent/worker.md` and `.agents/agents/worker.md` from `model: flash` to `model: inherit`, updated orchestration rules, `ARCHITECTURE.md`, `manifest.json`/`manifest.lock.json`, `DEPENDENCY_GRAPH.md`, `README.md`/`README-KM.md` agent counts (`25`), and bilingual Astro documentation (`web/`).

## [2026.11.28] - 2026-11-28

### Added
- **AGX Kit Antigravity-Native Baseline:** Complete `.agents/` workspace contract with **24 Specialist Agents**, **56 Skills**, **16 Workflows**, **7 Rules**, persistent memory index, MCP sync helper, native `PreToolUse` safety hook, Antigravity Doctor, and deterministic plugin bundle builder.
- **Bun Runtime & Tooling:** Standardized repository package management, scripts, hooks, CI workflows, Dependabot, and `bun:test` suites on Bun (`bun.lock` across root, `cli/`, and `web/`).
- **Astro Starlight Documentation Site (`web/`):** Vantage Graphite design system, Pagefind search indexing, bilingual English + Khmer (`/km/`) localization with Kantumruy Pro typography, TypeScript 7.1 + `@astrojs/ts-content-mapper` type-checking, and Cloudflare Pages deployment.
- **Safe CLI Lifecycle (`cli/`):** `@houching/agx-kit` with merge-aware `init`, `update`, `rollback`, and `status` commands, Node.js 18+ and Bun runtime compatibility, and npm OIDC Trusted Publishing.
