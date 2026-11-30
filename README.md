<div align="left">

# Iris Chen (CYC)

**AI Systems & Agent Infrastructure Engineer** · Building verifiable Hybrid AI, MCP tooling, and human-centered software from Taiwan.

**English** · [繁體中文](./README.zh-TW.md) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/iris-chen-34a506438/) · [X (@xiixixietuo)](https://x.com/xiixixietuo) · [Email](mailto:ychen086@gmail.com)

</div>

---

I design and ship **hybrid on-device/cloud AI systems**, **multi-agent developer infrastructure**, and **deterministic verification engines** — focusing on strict privacy boundaries, reproducible benchmarks, and interfaces people can actually trust.

> 專注於 **AI Agent 基礎設施**、**端雲混合 AI（Hybrid AI）隱私架構**與**可驗證工程系統**，從台灣出發，打造面向國際的實用軟體與多代理開發工具鏈。

```mermaid
flowchart LR
  subgraph Edge["On-Device & Edge"]
    Nano["Gemini Nano / Apple Foundation Models"]
    Worker["Deterministic Web Worker Kernels"]
    Mobile["iOS (Swift) · Android (Flutter / Kotlin)"]
  end
  subgraph Agents["AI Agent Infrastructure"]
    MCP["MCP Servers & Agent Hooks"]
    Ctx["Context Engineering & Telemetry"]
    Multi["Multi-Agent Orchestration"]
  end
  subgraph Verify["Verification & Cloud"]
    Bench["Leak & Geometry Benchmarks"]
    Cloud["Firebase AI Logic & Cloud LLMs"]
    CI["Strict Typecheck · Vitest · CI"]
  end
  Edge <--> Agents
  Agents <--> Verify
  Edge <--> Verify
```

---

### Selected Open-Source Systems

| Project | What It Solves & Engineering Proof | Stack |
| :--- | :--- | :--- |
| **[VeilBench](https://github.com/CYC583/veilbench)**<br><sub>[Live Demo](https://veilbench-hybrid-ai.web.app/) · [Demo Video](https://www.youtube.com/watch?v=gqxMf504iVQ)</sub> | **Leak-checked Hybrid AI contract auditor.** Implements *Split-Knowledge Reasoning*: PII, amounts, and dates are masked on-device via Gemini Nano + deterministic rules (**50/50** on a 20-doc leak benchmark, 0 cloud leaks), while cloud Gemini reasons solely on coarse token relationships. Includes a Pre-Flight Circuit Breaker, SHA-256 verification, and an iOS companion (**Apple Foundation Models**). | `TypeScript` `Firebase AI Logic` `Gemini Nano` `Swift / iOS` `Vitest` |
| **[AgentStrip](https://github.com/CYC583/AgentStrip)**<br><sub>macOS 14+ · 43 XCTests</sub> | **Native macOS control strip & non-blocking hook layer for multi-agent coding workflows** (Claude Code, Codex, Gemini, Copilot, Grok). Built with a sub-millisecond Foundation-only `AgentStripHook` binary, incremental partial-line-safe log tailer, multi-display edge snapping, and cross-agent protocol translators — 100% local-first and fail-safe. | `Swift 5.10` `macOS` `Unix Sockets` `XCTest` `GitHub Actions` |
| **[BoxSuite AirZero](https://github.com/CYC583/boxsuite-airzero)**<br><sub>Arbiter Hacks V1</sub> | **Browser-native 3D packaging & EU PPWR Art. 24 compliance engine.** Pure-functional Web Worker kernel featuring 3D Extreme-Point Bin Packing, an independent mathematical geometry verifier (0 overlaps / 0 out-of-bounds), Simulated Annealing Pareto suite optimization, 1:1 AutoCAD R12 `.DXF` dieline export, Three.js dual-viewport X-Ray, and reproducible Olist 10k open-data benchmarks. | `TypeScript` `Three.js` `Web Workers` `Simulated Annealing` `DXF` |
| **[agent-dev-kit](https://github.com/CYC583/agent-dev-kit)**<br><sub>CI-Verified Bootstrap</sub> | **Reproducible AI Agent DevSecOps & MCP bootstrap kit** for Claude Code and OpenAI Codex. Idempotent installer (`--dry-run` + automatic backups) wiring Semgrep, Gitleaks, Trivy, OSV-Scanner, curated MCP servers, global `AGENTS.md` guardrails, and multi-agent large-project playbooks. | `Bash` `Python` `MCP` `TOML` `DevSecOps` |
| **[FamilyHelper](https://github.com/CYC583/FamilyHelper)**<br><sub>[繁體中文](https://github.com/CYC583/FamilyHelper/blob/main/README.zh-TW.md)</sub> | **Consent-first remote assistance for elderly family members on Android.** Two-button elder UI, spoken family messages, one-tap photo sharing, and WebRTC remote screen assistance — enforced by explicit per-session approval on the elder's device with isolated per-family Firebase backends. | `Flutter` `Dart` `Kotlin` `WebRTC` `Firebase` |
| **[Chrome Web Speed Inspector](https://github.com/CYC583/chrome-web-speed-inspector)**<br><sub>MV3 · 11 Vitest Tests</sub> | **Local-first Chrome MV3 extension for live Core Web Vitals diagnosis.** Captures LCP/CLS/INP attribution with confidence & evidence chains, privacy-safe INP interaction profiling, Before/After host snapshots, and optional PSI lab/CrUX comparison. | `TypeScript` `Chrome MV3` `Vite` `web-vitals` `Vitest` |

---

### Engineering Workflows & Product Builds

- **Multi-Agent Context Engineering & Verification Harnesses** — Designing spec-driven agent pipelines combining custom **MCP servers** (`agentstrip`, `codebase-memory-mcp`, `context-mode`, `context7`), strict context-window budgeting, and automated test/geometry/leak verification loops.
- **Selected Product Builds** *(Live & In Development)*:
  - **[KNOWME · 攻略我](https://knm-7q2m.web.app/)** — Live 4-language interactive challenge web app (`React` · `TypeScript` · `Firebase Functions` · `Firestore`).
  - **HerHelp** — Campus menstrual-product mutual-aid platform with emergency access, merchant inventory, and admin workflows (`TypeScript` · `React` · `Firebase` · `Capacitor`).
  - **Calipr** — Native iOS application (`Swift` · `SwiftUI`).
  - **AI Pods Generator** — Local-first human-in-the-loop AI podcast workflow with editable script approval, segment revision, and Edge TTS export (`React` · `TypeScript` · `Express`).

---

### Core Stack

| Domain | Technologies |
| :--- | :--- |
| **AI & Agent Systems** | Hybrid AI (`Gemini Nano`, `Cloud Gemini`, `Apple Foundation Models`), `MCP (Model Context Protocol)`, Multi-Agent Orchestration, Context Engineering, Privacy/Leak Eval & Circuit Breakers |
| **Languages & Web** | `TypeScript`, `Swift`, `Dart`, `Python`, `React`, `Vite`, `Next.js`, `Three.js`, `Web Workers`, `Tailwind CSS` |
| **Mobile & Real-Time** | `Flutter`, `Kotlin`, `Swift / iOS`, `Expo / React Native`, `Capacitor`, `WebRTC`, `Chrome MV3` |
| **Backend & Verification** | `Firebase` (AI Logic, App Check, Firestore, Functions), `Node.js`, `Fastify`, `PostgreSQL`, `Drizzle ORM`, `SQLite`, `Vitest`, `Playwright`, `GitHub Actions` |

---

### Connect

Open to collaborating on **AI Agent infrastructure**, **privacy-preserving hybrid AI**, and **international accessibility / cross-cultural software**.

- **LinkedIn:** [linkedin.com/in/iris-chen-34a506438](https://www.linkedin.com/in/iris-chen-34a506438/)
- **X (Twitter):** [@xiixixietuo](https://x.com/xiixixietuo)
- **Email:** [ychen086@gmail.com](mailto:ychen086@gmail.com)
