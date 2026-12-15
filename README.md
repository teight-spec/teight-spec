# Hi, I'm gypsyduck（鸭先知）

**AI Systems & Agent Engineering** — local-first runtimes, verifiable release gates, multi-agent workflows.

[![License: MIT](https://img.shields.io/badge/License-MIT-2f6f4f?style=flat-square)](LICENSE)

![作品地图：四个旗舰项目 + 两个实战项目 + 验证口径](assets/profile-map.svg)

*示意图：用来选择先读哪个仓库，不是界面截图。*

## 30 秒导览

- **想马上跑起来** → [随阅 reading-randomizer](https://github.com/teight-spec/reading-randomizer)（Electron 本地阅读器）、[switchproof](https://github.com/teight-spec/switchproof)（离线 zipapp，有 Release）
- **想看 AI 系统工程** → [Iris](https://github.com/teight-spec/Iris)（桌面 Agent 审批与账本）、[LocalMind-SLM](https://github.com/teight-spec/LocalMind-SLM)（MLX 端侧小模型 + 混合检索）
- **想看多人共用平台的雏形** → [ai-platform](https://github.com/teight-spec/ai-platform)（共享 AI 平台雏形）、[papergrade-camera](https://github.com/teight-spec/papergrade-camera)（双端黑白暗房相机源码）
- **许可证口径**：各仓库原创代码统一为 [MIT](LICENSE)；第三方组件、数据与素材保留各自许可（见各仓库 README 的许可段，以及 NOTICE / RIGHTS / THIRD_PARTY_NOTICES 等文件）。界面实拍与真机样张尚未补齐，随阅已附界面截图；示意图均明确标注为示意。

---

> **跨学科背景 · 一线业务与多用户 AI 平台 · 本地小模型与多智能体工程**
> Transitioned from Humanities/Linguistics (Nanjing Normal Univ.) and high-SKU retail / supply-chain operations into full-stack AI engineering—bridging messy frontline workflows with deterministic software boundaries, statistical evaluation, and agent-based modeling.

---

### Core Engineering & Research Focus

| Project | Domain | Key Architecture & Verification Signals |
| :--- | :--- | :--- |
| **[LocalMind-SLM](https://github.com/teight-spec/LocalMind-SLM)** | On-Device SLM & Hybrid RAG | Apple Silicon **MLX** (`Qwen2.5-1.5B` 4-bit LoRA) + Obsidian-native Markdown vault; strict zero-postprocessing JSON schema compliance `0% → 100%` (`91.7%` 6-domain accuracy at `~84 tok/s`), BM25 + Bigram TF-IDF + RRF retrieval, citation faithfulness grading, and automated **DPO** preference-pair mining. |
| **[switchproof](https://github.com/teight-spec/switchproof)** | Statistical Release Governance | Zero-dependency offline release-decision engine (`.pyz`) for selective classifiers: precommitted SHA-256 calibration locks, simultaneous paired cost-difference intervals on grouped holdouts, protected-slice gates, and shift-capacity routing audits. |
| **[Iris](https://github.com/teight-spec/Iris)** | Multi-Role Agent Desktop | Local-first Electron/TypeScript assistant with table-driven human approval gates, scoped role delegation, verifiable memory receipts, per-task Markdown cost ledgers, and interruption recovery verified against native macOS accessibility trees. |
| **[ai-platform](https://github.com/teight-spec/ai-platform)** | Shared AI Platform (Prototype) | Multi-user, group-isolated AI platform prototype: `Open WebUI` front end + air-gapped, non-root per-group `Open Terminal` sandboxes + custom FastAPI **`cost-gate`** budget circuit-breaker, per-group usage accounting, and auditable CSV export. |

### Selected Craft & Open-Source Exploration

- **Agent-Based Modeling ([Project Mesa](https://github.com/mesa/mesa))** — Contributing to Python ABM ecosystems（已合并 [mesa-examples#528](https://github.com/mesa/mesa-examples/pull/528)，另有 2 个 PR 待审）; focusing on discrete-event scheduling (`EventList` / lifecycle actions), spatial topologies, and interactive Solara visualization.
- **[papergrade-camera](https://github.com/teight-spec/papergrade-camera)** (*纸阶*) — Offline native monochrome darkroom camera for iOS (Swift) and Android (Java), verified against a shared Python/Swift/Java pixel oracle and automated package privacy audits.
- **[reading-randomizer](https://github.com/teight-spec/reading-randomizer)** (*随阅*) — macOS local-first reading pipeline with sandboxed IPC, HTML sanitization, provider-chained translation under explicit privacy gates, and SQLite knowledge indexing.

---

### Engineering Principles

- **Precommitted Evaluation over Demo Metrics** — Lock calibration thresholds and cost policies before scoring holdouts; report uncertainty intervals and failure modes alongside wins.
- **Explicit Authority & Cost Boundaries** — Never silently replay unresolved external actions, overwrite user notes on fallback repairs, or run unbounded model calls without quota circuit-breakers.
- **Local-First Durability** — Favor plain Markdown, SQLite ledgers, and reproducible stdlib/offline artifacts over opaque cloud state.

---

### 联系

想聊岗位、合作或技术问题，欢迎在本仓库开一个 [Issue](https://github.com/teight-spec/teight-spec/issues/new)。
