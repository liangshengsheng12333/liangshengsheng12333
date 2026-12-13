<p align="center">
  <a href="https://github.com/liangshengsheng12333"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E5%88%87%E6%8D%A2%20%E2%86%92-1E293B?style=flat-square" alt="Switch to Simplified Chinese Profile" /></a>
  <img src="https://img.shields.io/badge/English-Current-2563EB?style=flat-square" alt="English (Current)" />
</p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Liang Sheng (凉笙) — Systems, Multimedia &amp; Deterministic AI Engineer, OakVideoEditorCommunity member (openKylin SIG 163), 10+2 Oak/Quercus PRs, 330.4x C++20/WASM speedup, 6 public Agent Skill repos" />
</p>

<p align="center">
  <a href="mailto:liangshengsheng06@gmail.com"><img src="https://img.shields.io/badge/Email-liangshengsheng06%40gmail.com-2563EB?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/liangshengsheng12333?tab=repositories"><img src="https://img.shields.io/badge/Repositories-Browse%20All-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repos" /></a>
  <img src="https://img.shields.io/badge/Affiliation-TUST%20SE-0284C7?style=for-the-badge" alt="Affiliation" />
  <a href="https://github.com/OakVideoEditorCommunity"><img src="https://img.shields.io/badge/Open%20Source-Oak%20Team%20%C2%B7%20SIG%20163-10B981?style=for-the-badge" alt="Open Source" /></a>
  <img src="https://img.shields.io/badge/Location-Tianjin%2C%20China-059669?style=for-the-badge" alt="Location" />
</p>

---

### 👨‍💻 Profile Summary

**Liang Sheng (凉笙)** is a software engineer and software engineering student at Tianjin University of Science and Technology (TUST), China. As an active member of **[OakVideoEditorCommunity](https://github.com/OakVideoEditorCommunity)** (openKylin SIG 163), he contributes across both the **Oak Video Editor** application and the **Quercus Engine** nonlinear editing core (Rust / C ABI), spanning audio subsystem roadmap planning and community PR reviews. His engineering portfolio also covers offline high-performance solvers (C++20 / WebAssembly), local-first desktop workbenches (Java 17 / Swing / FlatLaf), cross-platform indie game architecture (TypeScript / PixiJS 7 / Tauri 2), interactive Web Canvas graphics, and deterministic AI Agent Skills.

He focuses on engineering rigor, clean module boundaries, explicit interface contracts, measurable performance improvements, and reproducible cross-platform delivery backed by automated test gates.

---

### 🏆 Featured Projects & Contributions

<p align="center">
  <img src="./assets/readme/engineering-map-en.svg" width="100%" alt="Engineering Footprint across four core domains: Open-Source Multimedia (Oak &amp; Quercus Engine, 10 merged + 2 open PRs), High-Performance &amp; Desktop (Tianke Canteen 330.4x speedup, Ejia Club Manager v1.0.0 with 230 tests), Interactive &amp; Games (STARBREAK Champion, Jincai Ruhua Runner-Up, LingoCue), and Agent Skills &amp; Gates (6 public repos)" />
</p>

#### 1. 🎬 Open-Source Multimedia Software & Engine · *Oak Video Editor & Quercus Engine* (Oak Team · openKylin SIG 163)
> **Stack**: `Rust 1.85+` · `C ABI (cdylib)` · `GPUI` · `wgpu` · `OpenFX` · `FFmpeg` · `openKylin SIG 163`  
> **Upstream Org & Repos**: [OakVideoEditorCommunity](https://github.com/OakVideoEditorCommunity) · [oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor) · [quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine) · [oak](https://github.com/OakVideoEditorCommunity/oak)  
> **Companion Tooling & Notes**: [oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review) · [oak-contributions](https://github.com/liangshengsheng12333/oak-contributions)

- **Role & Cross-Repo Overview**: Active member of **[OakVideoEditorCommunity](https://github.com/OakVideoEditorCommunity)** contributing to **Oak Video Editor** (legacy `oak` and active `oak-editor`) and its underlying C ABI / Rust nonlinear editing core **Quercus Engine**. Shipped **10 merged upstream PRs** (**6** in `oak` + **4** in `quercus-engine`), with **2 open PRs** in `oak-editor`, 6 community PR reviews (OpenFX ABI / CUDA / AI tools), and 10 cross-repo audio roadmap issues (engine P0–P2 & UI/AI integration).
- **Merged Upstream Highlights (10 PRs)**:
  - **Scope Math Defense & Zero-Copy Sampling**: Added five-layer non-finite float guards against HDR `NaN` / `±Inf` contamination ([oak#89](https://github.com/OakVideoEditorCommunity/oak/pull/89)), rebuilt 2D X-column waveform luma envelopes with `u128` overflow-safe mapping and cache-friendly scans ([oak#93](https://github.com/OakVideoEditorCommunity/oak/pull/93), 25 unit tests passing across both), and refactored `LumaDataSource`/`ChromaDataSource` onto `Arc`-shared zero-copy slices ([oak#95](https://github.com/OakVideoEditorCommunity/oak/pull/95)).
  - **Export Rate Control & OpenFX Keyframes**: Wired CRF/CQP video quality control end to end across engine and UI ([quercus#26](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/26) / [oak#96](https://github.com/OakVideoEditorCommunity/oak/pull/96)), and bridged OpenFX ordinary parameters to node keyframes, time-based evaluation, and effects panel controls ([quercus#28](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/28) / [oak#98](https://github.com/OakVideoEditorCommunity/oak/pull/98)).
  - **Audio Mixing Semantics & E2E Regression**: Implemented audio track solo/mute mixing semantics in the engine ([quercus#52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52)), built an E2E audio mixing/resampling/export consistency test suite fixing resampling and export bugs ([quercus#53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53)), and added dB scale labels and numeric peak readouts to the app audio meter ([oak#102](https://github.com/OakVideoEditorCommunity/oak/pull/102)).
- **Active PRs & Contributor Infrastructure**: Advancing timeline audio track solo wiring ([oak-editor#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)) and full master-bus effect chain controls in Audio Properties ([oak-editor#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)) in the migrated `oak-editor` repo; also open-sourced **[oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review)** for tailored Oak/Quercus PR reviews and local CI gates (see Section 7).

---

#### 2. 🍽️ Offline Optimization Solver · *Tianke Canteen Planner*
> **Stack**: `C++20` · `WebAssembly (Emscripten)` · `WeChat MiniProgram` · `CMake/Clang`  
> **Repository**: [liangshengsheng12333/tianke-canteen-planner](https://github.com/liangshengsheng12333/tianke-canteen-planner)

- **Problem**: Multi-objective campus meal and nutrition planning under tight student budgets across complex multi-stall canteen menus.
- **Architecture**: Eliminated server-side compute costs by implementing a pure **C++20** discrete optimization kernel compiled to **WebAssembly**, executing fully offline inside the WeChat MiniProgram sandbox with zero network latency.
- **Performance Breakthrough**: Re-engineered the dynamic programming engine using **20K grid-bucketized energy states (Grid-Bucketized DP)** paired with **Branch & Bound** pruning, cutting extreme-case solve latency from **23.46s to 71ms (330.4× speedup)**, backed by core algorithm unit tests and multi-state solver regression checks.

---

#### 3. 🎙️ On-Device Speech & Smart Interfaces · *LingoCue* (North China Computer Competition)
> **Stack**: `Android / Kotlin` · `sherpa-onnx (Streaming ASR)` · `3D-Speaker (Speaker Verification)` · `Async LLM Correction` · `AR / Smart Glasses UX`  
> **Role**: Project Coordinator & System Architect · TTQ Team, TUST (2026 North China Five Provinces Computer Application & Design Competition — Mobile Internet Innovation Track)

- **Scope**: Built an end-to-end "Instant Comprehension → Dynamic Expression → Continuous Review" communication assistant for cross-border scenarios; coordinated interface contracts and Git branch workflows across a 3-person team while exploring lightweight AR / smart glasses presentation.
- **Hybrid On-Device / Cloud Pipeline**: Combined low-latency offline streaming ASR (**sherpa-onnx**) with **3D-Speaker** voiceprint clustering for adaptive speaker separation, layered with asynchronous cloud LLM semantic correction to recover noisy transcripts.
- **Semantic Anchoring**: Designed A/B/C expression gradient suggestions anchored to the speaker's original intent, paired with instant floating-window audio playback and frictionless local vocabulary capture.

---

#### 4. 🎨 Creative Web & Digital Heritage · *Jincai Ruhua* (Yangliuqing Woodblock Printmaking)
> **Stack**: `JavaScript (ES Modules)` · `HTML5 Canvas` · `Web Audio API` · `Responsive Web`  
> **Repository (Preliminary Baseline)**: [liangshengsheng12333/jincai-ruhua](https://github.com/liangshengsheng12333/jincai-ruhua) · **Award**: **Runner-Up (2nd Place)**, 11th AI Dream Workshop Web Design Contest (Track 2)

- **Scope**: Team lead and core frontend developer bringing Yangliuqing woodblock printmaking (China's National Intangible Cultural Heritage) online across three classic artworks, faithfully reproducing sketching, block registration, hand coloring, and seal stamping.
- **Canvas Rendering Pipeline**: Built a native **ES Modules + HTML5 Canvas** multi-layer engine featuring dual-axis normalized tolerance registration, `TypedArray` bounding-box scanning, and Base64 bitmap-mask coloring for pixel-accurate, responsive interaction.
- **Final Build & Verification**: Combined Web Audio sound design, interactive gallery features, and plugin-free `1600×2000` offline artwork card export; its local finals trio build (`TRIO-FINAL-RC03`) passed **166 build checks, 46/46 engine tests, and 24/24 browser regressions**.

---

#### 5. 🎮 Original Indie Game · *STARBREAK: The Final Resonance*
> **Stack**: `TypeScript` · `PixiJS 7` · `Tauri 2` · `Hierarchical FSM (HFSM)` · `Monte Carlo Simulation`  
> **Role**: Lead Creator & Core Architect · **Award**: OPC Innovation Challenge Entry (RC5) / **Champion (1st Place), Huanqi Xingtu Contest** (`FINAL06` Windows x64 build & final submission package delivered; private repository)

- **Cross-Platform Architecture**: Original sci-fi 2D action Roguelike built with **TypeScript / PixiJS 7 / Tauri 2** (Windows/macOS). Led core architecture, combat rendering pipeline, main PRD specification, and cross-platform packaging for Chapter 1 across both contests, winning **1st Place (Champion)** in the Huanqi Xingtu Contest with the `FINAL06` desktop build and showcase package.
- **Combat State Machine**: Engineered a strict Hierarchical Finite State Machine (HFSM) driving character animation states, hitstop frames, super-armor windows, and frame-synchronized input buffering for crisp action feel.
- **Numerical Balance Simulation**: Built automated 10,000-run Monte Carlo simulation and validation scripts to stress-test progression curves, build synergy expectations, and enemy AI behavior.

---

#### 6. 🏛️ Local-First Campus Workbench · *Ejia Club Manager*
> **Stack**: `Java 17 LTS` · `Swing` · `FlatLaf 3.5.4` · `JUnit 5` · `GitHub Actions CI` · `jpackage`  
> **Delivery Status**: **v1.0.0** delivered (11 vertical slices · 230 automated tests · v2.0 UI refresh in progress · private repository)

- **Zero-Server Restraint**: Local-first desktop management workbench built for real multi-department campus student club governance on standard Java SE + FlatLaf (zero Web/ORM frameworks), anchored by `Club → Dynamic Department` many-to-many role modeling, a domain glossary, and ADRs.
- **End-to-End Operational Safety**: Covers cross-department roster CSV preflight imports, dual-mode fullscreen Kiosk on-site signup, SHA-256 immutable attachment hosting with an immersive check-in gallery reviewer, `BigDecimal` cent-accurate financial ledgers, one-click star-rating export bundles, and dual-tier ZIP snapshots with a 4-state rollback-safe restore state machine.
- **CI Gates & Portable Delivery**: Backed by GitHub Actions CI and **230 automated tests** in the v1.0.0 baseline (covering service seams and real local-IO failure recovery E2E tests), packaged via JDK `jpackage` into a JRE-bundled portable Windows `.exe`.

---

#### 7. 🤖 Deterministic AI Toolchains · Agent Skills Suite
> **Stack**: `Python 3.10+` · `Node.js / TypeScript` · `Multi-Agent DAG` · `Word OOXML` · `Pytest / Automated Gates` · `OpenAlex / CNKI API`  
> **Repositories**: [oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review) · [contract-review-skill](https://github.com/liangshengsheng12333/contract-review-skill) · [liangsheng-learning-open](https://github.com/liangshengsheng12333/liangsheng-learning-open) · [humanities-writing](https://github.com/liangshengsheng12333/humanities-writing) · [liangsheng-workflow](https://github.com/liangshengsheng12333/liangsheng-workflow-friend) · [liangsheng-theater](https://github.com/liangshengsheng12333/liangsheng-theater)

- ***Oak PR Review & CI Gate* ([oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review))**: Tailored contributor workflow for Oak & Quercus Rust repositories combining a cross-platform read-only context/risk-domain collector, CLA `Signed-off-by` and submodule boundary detection, two-axis code review, local pre-push CI verification, and structured English PR drafting.
- ***Commercial Contract Review & Redlining* ([contract-review-skill](https://github.com/liangshengsheng12333/contract-review-skill))**: Lean Chinese & bilingual commercial contract lifecycle Skill organized around a compact progressive `SKILL.md`, 30 contract templates, 6-dimension red/yellow/green Playbook guardrails, mandatory real-time statutory verification, a Python clause validation gate, and deterministic Word OOXML native `<w:del>`/`<w:ins>` Track Changes with risk-grouped comments (4/4 self-tests passing).
- ***Liangsheng Learning* ([liangsheng-learning-open](https://github.com/liangshengsheng12333/liangsheng-learning-open)) & *Humanities Academic Writing* ([humanities-writing](https://github.com/liangshengsheng12333/humanities-writing))**: `liangsheng-learning-open` fuses StudyMate × Good-Learning into a dual-window **Multi-Agent DAG** study engine with dual-track error notebooks, offline KaTeX interactive web exports (including blank-exam print mode), and `2048×1180` SVG mind maps; `humanities-writing` enforces citation integrity with **27 automated integration tests**, offline conservative review scripts, and OpenAlex / CNKI multi-source literature search.
- ***Liangsheng Workflow* ([liangsheng-workflow-friend](https://github.com/liangshengsheng12333/liangsheng-workflow-friend)) & *Liangsheng Opera House* ([liangsheng-theater](https://github.com/liangshengsheng12333/liangsheng-theater))**: Multi-agent orchestration and topological state-machine frameworks for structured PRD alignment, dependency-ordered dispatch, and progress checkpoint recovery.

---

### 🛠️ Skills Matrix

<div align="center">

| Domain | Core Languages, Frameworks & Tooling |
| :--- | :--- |
| **Systems & High-Performance Computing** | ![Rust](https://img.shields.io/badge/Rust-DEA584?style=flat-square&logo=rust&logoColor=black) ![C++20](https://img.shields.io/badge/C++20-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) ![C / C ABI](https://img.shields.io/badge/C%20%2F%20C%20ABI-A8B9CC?style=flat-square&logo=c&logoColor=black) ![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white) ![Java 17](https://img.shields.io/badge/Java%2017-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Desktop, Game & Modern Web** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Swing / FlatLaf](https://img.shields.io/badge/Swing%20%2F%20FlatLaf-4B5563?style=flat-square) ![PixiJS 7](https://img.shields.io/badge/PixiJS%207-E72264?style=flat-square) ![Tauri 2](https://img.shields.io/badge/Tauri%202-24C8D8?style=flat-square&logo=tauri&logoColor=white) ![HTML5 Canvas](https://img.shields.io/badge/HTML5%20Canvas-E34F26?style=flat-square&logo=html5&logoColor=white) ![WeChat MiniProgram](https://img.shields.io/badge/WeChat%20MiniProgram-07C160?style=flat-square&logo=wechat&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) |
| **Multimedia, Build & Testing** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Cargo](https://img.shields.io/badge/Cargo-000000?style=flat-square&logo=rust&logoColor=white) ![FFmpeg / OpenFX](https://img.shields.io/badge/FFmpeg%20%2F%20OpenFX-007808?style=flat-square&logo=ffmpeg&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white) ![Pytest / JUnit 5](https://img.shields.io/badge/Pytest%20%2F%20JUnit%205-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![openKylin / Linux](https://img.shields.io/badge/openKylin%20%2F%20Linux-0078D7?style=flat-square&logo=linux&logoColor=white) |
| **Applied AI & Knowledge Systems** | ![Agent Skills](https://img.shields.io/badge/Agent%20Skills-0EA5E9?style=flat-square) ![Multi-Agent DAG](https://img.shields.io/badge/Multi--Agent%20DAG-2563EB?style=flat-square) ![Word OOXML](https://img.shields.io/badge/Word%20OOXML-2B579A?style=flat-square) ![sherpa-onnx](https://img.shields.io/badge/sherpa--onnx-FF6B6B?style=flat-square) ![Obsidian PKM](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white) |

</div>

---

### 📦 Repositories Directory

| Repository | Category | Highlights & Key Metrics |
| :--- | :--- | :--- |
| 🛡️ **[oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review)** | Python / CI Gate | Tailored PR review, read-only context/CLA/submodule collector, local pre-push CI gate, and English PR drafting Skill for Oak & Quercus. |
| 🎬 **[oak-contributions](https://github.com/liangshengsheng12333/oak-contributions)** | Rust / Multimedia | Early openKylin SIG 163 oscilloscope patch archive & deep study notes (PR #89 / #93); all 10 merged PRs and 2 open PRs live upstream in `oak` / `quercus-engine` / `oak-editor`. |
| 🎥 **[oak-editor](https://github.com/liangshengsheng12333/oak-editor) & [quercus-engine](https://github.com/liangshengsheng12333/quercus-engine)** | Rust / C ABI Forks | Active personal development forks synced with upstream Oak Video Editor and Quercus Engine. |
| 📜 **[contract-review-skill](https://github.com/liangshengsheng12333/contract-review-skill)** | Agent Skill / OOXML | Lean commercial contract review & drafting Skill: progressive `SKILL.md`, 30 templates, 6-dimension red/yellow/green Playbook, clause gate, and native Word `<w:del>`/`<w:ins>` redlining (4/4 self-tests). |
| 🍽️ **[tianke-canteen-planner](https://github.com/liangshengsheng12333/tianke-canteen-planner)** | C++20 / WASM | Client-side offline multi-constraint meal optimizer. 20K grid-bucketized DP + Branch & Bound pruning reducing latency from 23.46s to 71ms (330.4× speedup). |
| 🎓 **[liangsheng-learning-open](https://github.com/liangshengsheng12333/liangsheng-learning-open)** | Agent Skill / DAG | Multi-Agent DAG study & exam engine with dual-track error notebooks, offline KaTeX web exports (blank-exam print mode), and `2048×1180` SVG mind maps. |
| ✍️ **[humanities-writing](https://github.com/liangshengsheng12333/humanities-writing)** | Agent Skill / Python | Academic writing & citation integrity Skill with 27 automated integration tests, offline conservative review scripts, and CNKI/OpenAlex search. |
| 🎨 **[jincai-ruhua](https://github.com/liangshengsheng12333/jincai-ruhua)** | HTML5 Canvas | Yangliuqing woodblock printmaking digital workshop (**Runner-Up**, 11th AI Dream Workshop Track 2; public repo hosts preliminary baseline; finals build `TRIO-FINAL-RC03` passed 166 build checks, 46/46 engine tests, and 24/24 browser regressions). |
| 🎭 **[liangsheng-theater](https://github.com/liangshengsheng12333/liangsheng-theater) & [workflow](https://github.com/liangshengsheng12333/liangsheng-workflow-friend)** | AI Workflow | Multi-agent software collaboration frameworks for deterministic PRD alignment, task dispatch, and checkpoint recovery. |
| 🎯 **[career-planning-contest](https://github.com/liangshengsheng12333/career-planning-contest)** | Python Analytics | Quantitative analysis and evaluation scripts for the National College Career Planning Competition. |
| 🧠 **[obsidian-codex-starter](https://github.com/liangshengsheng12333/obsidian-codex-knowledge-base-starter)** | PKM Architecture | Minimal Obsidian & local AI knowledge base starter inspired by high-density personal knowledge workflows. |
| 🎙️ **LingoCue** *(Competition Entry)* | Android / AR Speech | North China Computer Competition entry combining `sherpa-onnx` streaming ASR, `3D-Speaker` voiceprint verification, and async LLM correction. |
| 🌌 **STARBREAK: The Final Resonance** *(Champion · Private)* | Indie Game TS/Tauri | Original 2D action Roguelike (TypeScript / PixiJS 7 / Tauri 2) with 10k-run Monte Carlo simulations; won **1st Place (Champion)** in Huanqi Xingtu with the `FINAL06` Windows x64 build. |
| 🏛️ **Ejia Club Manager** *(v1.0.0 Delivered · Private)* | Java 17 / Swing | Local-first campus club workbench (zero Web/ORM frameworks) with Kiosk signup, SHA-256 attachment review, financial ledgers, ZIP snapshots, 230 tests, and `jpackage` portable `.exe` (v2.0 refresh in progress). |

---

### 🤝 Community & Connect

Committed to sharing battle-tested engineering patterns, clear documentation, reproducible benchmarks, and maintainable developer tools with the open-source community.

Always open to technical discussions and collaboration across **high-performance systems, open-source multimedia, desktop/game engineering, interactive Web graphics, and deterministic AI tooling**:
- **GitHub**: [@liangshengsheng12333](https://github.com/liangshengsheng12333)
- **Organization**: [OakVideoEditorCommunity](https://github.com/OakVideoEditorCommunity)
- **Email**: [liangshengsheng06@gmail.com](mailto:liangshengsheng06@gmail.com)
- **Institution**: Tianjin University of Science and Technology (TUST)

---

### 📊 Live Metrics

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=liangshengsheng12333&theme=tokyonight" width="96%" alt="Profile Summary Details" />
  <br/>
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=liangshengsheng12333&theme=tokyonight" width="47%" alt="GitHub Stats" />
  <img src="https://streak-stats.demolab.com?user=liangshengsheng12333&theme=tokyonight&hide_border=true" width="47%" alt="GitHub Streak" />
  <br/>
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=liangshengsheng12333&theme=tokyonight" width="47%" alt="Repos Per Language" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=liangshengsheng12333&theme=tokyonight&utcOffset=8" width="47%" alt="Productive Time" />
</div>

<br/>

<p align="center">
  <img src="./assets/readme/footer.svg" width="100%" alt="Engineering with Precision · Liang Sheng (凉笙) · TUST SE · OakVideoEditorCommunity · openKylin SIG 163" />
</p>
