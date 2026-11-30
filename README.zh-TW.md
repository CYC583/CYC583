<div align="left">

# Iris Chen (CYC)

**AI Systems & Agent Infrastructure 工程師** · 從台灣出發，專注打造可驗證的端雲混合 AI、MCP 工具鏈與以人為本的軟體系統。

[English](./README.md) · **繁體中文** &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/iris-chen-34a506438/) · [X (@xiixixietuo)](https://x.com/xiixixietuo) · [Email](mailto:ychen086@gmail.com)

</div>

---

我設計並實作**端雲混合 AI（Hybrid AI）系統**、**多代理開發基礎設施（Multi-Agent Infrastructure）**與**確定性驗證運算核心（Deterministic Verification Kernels）**，重視嚴格的隱私邊界、可重現的基準測試（Benchmarks），以及讓人真正敢信任的產品體驗。

```mermaid
flowchart LR
  subgraph Edge["端側與邊緣運算"]
    Nano["Gemini Nano / Apple Foundation Models"]
    Worker["確定性 Web Worker 運算核心"]
    Mobile["iOS (Swift) · Android (Flutter / Kotlin)"]
  end
  subgraph Agents["AI Agent 基礎設施"]
    MCP["MCP Servers 與 Agent Hooks"]
    Ctx["Context Engineering 與遙測觀測"]
    Multi["多代理協作與編排工作流"]
  end
  subgraph Verify["驗證引擎與雲端"]
    Bench["隱私外洩與幾何數學基準測試"]
    Cloud["Firebase AI Logic 與雲端 LLM"]
    CI["嚴格型別檢查 · Vitest · CI"]
  end
  Edge <--> Agents
  Agents <--> Verify
  Edge <--> Verify
```

---

### 精選開源系統

| 專案 | 核心問題與工程實證 | 技術棧 |
| :--- | :--- | :--- |
| **[VeilBench](https://github.com/CYC583/veilbench)**<br><sub>[線上 Demo](https://veilbench-hybrid-ai.web.app/) · [示範影片](https://www.youtube.com/watch?v=gqxMf504iVQ)</sub> | **可驗證零外洩的端雲混合 AI 合約審查引擎。** 實作 *Split-Knowledge Reasoning*：機敏個資、金額與日期由裝置端 Gemini Nano 與確定性規則完全遮罩（20 份公開合約外洩測試達 **50/50**、零雲端外洩），雲端 Gemini 僅針對粗粒度代幣關係推理；內建 Pre-Flight 斷路器、SHA-256 驗證與 iOS 端（**Apple Foundation Models**）版本。 | `TypeScript` `Firebase AI Logic` `Gemini Nano` `Swift / iOS` `Vitest` |
| **[AgentStrip](https://github.com/CYC583/AgentStrip)**<br><sub>macOS 14+ · 43 項單元測試</sub> | **專為多 AI 程式代理工作流打造的 macOS 原生控制條與無阻塞 Hook 層**（Claude Code、Codex、Gemini、Copilot、Grok）。包含極速 Foundation-only `AgentStripHook` 執行檔、增量斷行安全日誌追蹤器、多螢幕邊緣吸附與跨代理協定轉換器——100% 本機計算、失敗自動退回。 | `Swift 5.10` `macOS` `Unix Sockets` `XCTest` `GitHub Actions` |
| **[BoxSuite AirZero](https://github.com/CYC583/boxsuite-airzero)**<br><sub>Arbiter Hacks V1</sub> | **純瀏覽器 3D 裝箱最佳化與歐盟 PPWR 第 24 條合規引擎。** 零後端純函式 Web Worker 核心，涵蓋 3D Extreme-Point 裝箱演算法、獨立幾何數學驗證器（0 重疊 / 0 越界）、模擬退火（Simulated Annealing）Pareto 箱型最佳化、1:1 AutoCAD R12 `.DXF` 刀模輸出、Three.js 雙視窗 3D X-Ray，以及可重現的 Olist 10k 真實訂單基準測試。 | `TypeScript` `Three.js` `Web Workers` `Simulated Annealing` `DXF` |
| **[agent-dev-kit](https://github.com/CYC583/agent-dev-kit)**<br><sub>CI 自動化驗證</sub> | **可重現的 AI Agent DevSecOps 與 MCP 環境一鍵建置套件**（支援 Claude Code 與 OpenAI Codex）。冪等安裝腳本（支援 `--dry-run` 與時間戳自動備份），整合 Semgrep、Gitleaks、Trivy、OSV-Scanner、精選 MCP Servers、全域 `AGENTS.md` 守則與大型專案多代理啟動模板。 | `Bash` `Python` `MCP` `TOML` `DevSecOps` |
| **[FamilyHelper](https://github.com/CYC583/FamilyHelper)**<br><sub>[專案中文說明](https://github.com/CYC583/FamilyHelper/blob/main/README.zh-TW.md)</sub> | **以「長輩明確同意」為核心的 Android 家庭遠端協助 App。** 雙大按鈕介面、訊息語音自動朗讀、一鍵拍照分享與 WebRTC 遠端螢幕協助——每次連線皆須長輩於本機親自同意並可隨時中止，各家庭擁有獨立 Firebase 後端。 | `Flutter` `Dart` `Kotlin` `WebRTC` `Firebase` |
| **[Chrome Web Speed Inspector](https://github.com/CYC583/chrome-web-speed-inspector)**<br><sub>MV3 · 11 項 Vitest 測試</sub> | **本地優先的 Chrome MV3 網頁效能診斷擴充功能。** 即時量測 LCP / CLS / INP、產出帶證據鏈與信心分數的效能瓶頸建議、隱私安全 INP 互動測試、前後版本快照對比與選配 PageSpeed Insights 對照。 | `TypeScript` `Chrome MV3` `Vite` `web-vitals` `Vitest` |

---

### 工程工作流與其他實戰產品

- **Multi-Agent Context Engineering 與自動驗證管線** — 整合自訂 **MCP Servers**（`agentstrip`、`codebase-memory-mcp`、`context-mode`、`context7`）、嚴格 Context 預算控制、規格驅動開發與自動化驗證迴圈。
- **其他實戰產品** *(已上線／持續開發)*：
  - **[KNOWME · 攻略我](https://knm-7q2m.web.app/)** — 已上線的四語互動挑戰 Web App（`React` · `TypeScript` · `Firebase Functions` · `Firestore`）。
  - **HerHelp** — 校園月經用品互助平台，含緊急領取、商家庫存與管理後台（`TypeScript` · `React` · `Firebase` · `Capacitor`）。
  - **Calipr** — 原生 iOS 應用程式（`Swift` · `SwiftUI`）。
  - **AI Pods Generator** — 本地優先人機協作 AI Podcast 工作流，含腳本審批、分段改寫與免費 Edge TTS 音訊匯出（`React` · `TypeScript` · `Express`）。

---

### 核心技術矩陣

| 領域 | 技術工具 |
| :--- | :--- |
| **AI 與 Agent 系統** | Hybrid AI（`Gemini Nano`、`Cloud Gemini`、`Apple Foundation Models`）、`MCP (Model Context Protocol)`、多代理編排、Context Engineering、隱私外洩基準測試與斷路器設計 |
| **程式語言與 Web** | `TypeScript`、`Swift`、`Dart`、`Python`、`React`、`Vite`、`Next.js`、`Three.js`、`Web Workers`、`Tailwind CSS` |
| **行動端與即時通訊** | `Flutter`、`Kotlin`、`Swift / iOS`、`Expo / React Native`、`Capacitor`、`WebRTC`、`Chrome MV3` |
| **後端與工程驗證** | `Firebase`（AI Logic / App Check / Firestore / Functions）、`Node.js`、`Fastify`、`PostgreSQL`、`Drizzle ORM`、`SQLite`、`Vitest`、`Playwright`、`GitHub Actions` |

---

### 聯絡與合作

歡迎交流與合作：**AI Agent 基礎設施**、**隱私優先的端雲混合 AI**，以及**跨語言／高齡友善與國際化軟體產品**。

- **LinkedIn：** [linkedin.com/in/iris-chen-34a506438](https://www.linkedin.com/in/iris-chen-34a506438/)
- **X (Twitter)：** [@xiixixietuo](https://x.com/xiixixietuo)
- **Email：** [ychen086@gmail.com](mailto:ychen086@gmail.com)
