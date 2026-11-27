<div align="center">

<!-- 顶部动态渐变横幅 -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:3b82f6&height=205&section=header&text=Liang%20Sheng%20%C2%B7%20%E5%87%89%E7%AC%99&fontSize=40&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Software%20Engineer%20%7C%20Interactive%20System%20Builder%20%7C%20Indie%20Game%20Dev&descAlignY=62&descSize=15" width="100%" />

<!-- 动态打字机 -->
<a href="https://github.com/liangshengsheng12333">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=3000&pause=1200&color=3B82F6&center=true&vCenter=true&width=780&lines=Software+Engineer+%7C+Rust+%2F+C%2B%2B20+%2F+WASM+%2F+TypeScript;Open+Source+Contributor+%7C+openKylin+SIG+163;Indie+Game+Dev+%7C+STARBREAK;Applied+AI+Engineering+%7C+Agent+Skills+%26+Workflows" alt="Typing SVG" />
</a>

<p align="center">
  <a href="mailto:liangshengsheng06@gmail.com"><img src="https://img.shields.io/badge/Email-liangshengsheng06%40gmail.com-2563EB?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/liangshengsheng12333?tab=repositories"><img src="https://img.shields.io/badge/Repositories-Browse%20All-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repos" /></a>
  <img src="https://img.shields.io/badge/Affiliation-TUST%20SE-0284C7?style=for-the-badge" alt="Affiliation" />
  <img src="https://img.shields.io/badge/Open%20Source-openKylin%20SIG%20163-10B981?style=for-the-badge" alt="Open Source" />
  <img src="https://img.shields.io/badge/Location-Tianjin%2C%20China-059669?style=for-the-badge" alt="Location" />
</p>

</div>

---

### 👨‍💻 个人简介 (Profile Summary)

专注于系统工程、算法优化、现代 Web 交互及 AI 工程化落地。在系统级开源软件与多媒体底层（Rust / openKylin SIG 163）、高性能计算（C++20 / WebAssembly）、跨端独立游戏架构（TypeScript / PixiJS / Tauri 2）、前沿 Web 交互应用以及多智能体（Agent Skills）确定性工具链开发领域拥有多项完整落地项目经验。

注重代码工程质量、模块化解耦与可量化的性能指标，坚持以规范化设计文档、自动化单元测试与跨端可复现交付驱动工程实践。

---

### 🏆 核心项目与研发成果 (Featured Projects)

#### 1. 🎬 系统级开源多媒体引擎 ·《Oak Video Editor》(openKylin 官方 SIG 163 贡献)
> **技术栈**：`Rust 1.85+` · `GPUI` · `wgpu` · `openKylin SIG 163` · `单元测试与零拷贝优化`  
> **开源归档**：[liangshengsheng12333/oak-contributions](https://github.com/liangshengsheng12333/oak-contributions) · **上游主仓**：[OakVideoEditorCommunity/oak](https://github.com/OakVideoEditorCommunity/oak)

- **项目定位**：参与国产非线性视频剪辑开源项目 **Oak Video Editor**（基于老牌开源剪辑器 Olive 用现代化 Rust 重写，入驻 openKylin 官方 SIG 163，面向国产操作系统与 GPU 生态适配；上游主仓已合入 **3 项 PR**，另有 **1 项 Draft PR** 持续推进）。
- **示波器数学防御与二维波形重构（PR #89 / PR #93，已合并）**：针对 `oak-app::scopes` 底层数学与波形图模块，建立五重非有限浮点数防御机制拦截极端 HDR 下的 `NaN` / `±Inf` 污染（Issue #83 / PR #89）；修复波形图按一维行片段而非图像 X 列聚合亮度的映射缺陷，引入 `u128` 防溢出区间映射与行主序缓存友好扫描（Issue #82 / PR #93），合计 **25 组单元测试全量通过**。
- **零拷贝采样优化与导出迭代（PR #95 已合并 / PR #96 进行中）**：将 `LumaDataSource` 与 `ChromaDataSource` 重构为零拷贝切片引用并基于 `Arc` 共享帧采样，消除绘制路径全帧克隆开销并补齐零拷贝回归单测（Issue #81 / PR #95）；同步推进导出弹窗 CRF/CQP 视频质量控制恢复及多语言与单测补齐（Issue #72 / PR #96 Draft）。

---

#### 2. 🍽️ 校园离线算法系统 ·《天科食客》(Tianke Canteen Planner)
> **技术栈**：`C++20` · `WebAssembly (Emscripten)` · `WeChat MiniProgram` · `CMake/Clang`  
> **开源仓库**：[liangshengsheng12333/tianke-canteen-planner](https://github.com/liangshengsheng12333/tianke-canteen-planner)

- **业务背景**：针对我校西院食堂多档口复杂餐品，解决学生在预算受限条件下的多目标营养均衡规划痛点。
- **架构创新**：摒弃传统中心化服务器架构，采用纯 **C++20** 构建多维离线求解内核，编译为 **WebAssembly** 嵌入微信客户端沙箱离线推演，实现零云端运维成本与端侧瞬时响应。
- **性能攻坚**：面对高维状态空间爆炸问题（初版求解卡顿耗时 23.46 秒），主导重构算法引擎：设计**网格状态桶（Grid-Bucketized DP）**并结合**分支限界剪枝（Branch & Bound）**，将极端算力场景下的求解延迟大幅压缩至 **71 毫秒（提速 330.4 倍）**，并在工程内固化 2.1 万次跨状态回归测试集。

---

#### 3. 🎙️ 智能终端与端侧语音系统 ·《LingoCue》(华北五省计算机应用大赛作品)
> **技术栈**：`Android / Kotlin` · `sherpa-onnx (端侧流式 ASR)` · `3D-Speaker (声纹辨识)` · `LLM 异步复核` · `AR/智能眼镜前沿交互`  
> **团队角色**：项目统筹与系统架构 · 天津科技大学 TTQ 团队（2026 年华北五省大学生计算机应用大赛 · 移动互联网创新赛道）

- **项目定位**：面向跨境交流与外语学习真实场景构建的“即时理解 → 动态表达 → 持续复练”三位一体智能交互辅助系统，统筹三人团队接口契约与 Git 多人分支协作规范，探索轻量级 AR / 智能眼镜前台沉浸式辅助形态。
- **混合 ASR 与双轨纠偏机制**：端侧基于开源 **sherpa-onnx** 实现毫秒级离线流式出字，同步引入 **3D-Speaker 声纹特征聚类**实现本人与对方说话人自适应区分；云端通过异步 LLM API 执行语义级纠偏，攻破噪声环境下的识别断裂痛点。
- **语义锚定与意图不变性**：提出基于严格语义锚定的 A/B/C 三重表达梯度生成方案，在确保用户原始交流意图不变的前提下提供地道句式建议，配合悬浮窗即时点读与本地生词库无感沉淀，形成长效学习闭环。

---

#### 4. 🎨 创意 Web 与数字非遗交互 ·《津彩入画》(Jincai Ruhua)
> **技术栈**：`JavaScript (ES Modules)` · `HTML5 Canvas` · `Web Audio API` · `响应式现代 Web`  
> **开源仓库**：[liangshengsheng12333/jincai-ruhua](https://github.com/liangshengsheng12333/jincai-ruhua) · **赛事进展**：第十一届“AI梦工坊”网页设计大赛（赛道二）晋级决赛

- **项目定位**：担任三人团队队长与核心前端交互研发，将首批国家级非物质文化遗产“天津杨柳青木版年画”进行数字化活化，完整复刻“勾描选稿、刻版套印、人工彩绘、落款钤印”四大传统手工工序。
- **图形与掩码渲染管线**：基于原生 **JavaScript (ES Modules)** 与 **HTML5 Canvas** 自研多图层渲染引擎，实现双轴归一化容差套印、`TypedArray` 包围盒扫描与 Base64 位图掩码彩绘，兼顾实时交互精度与像素级绘制性能。
- **细腻人机工效与离线导出**：结合 Web Audio 声效仿真、印压物理回弹动效及自定义调色系统，支持 `1600×2000` 高清作品卡零插件离线导出，兼顾文化传承与现代 Web 交互美学。

---

#### 5. 🎮 原创独立游戏研发 ·《碎星：绝响》(STARBREAK: The Final Resonance)
> **技术栈**：`TypeScript` · `PixiJS 7` · `Tauri 2` · `分层有限状态机 (HFSM)` · `蒙特卡洛数值仿真`  
> **研发模式**：个人独立研发 · **研发进展**：首届 OPC 创新应用挑战赛参赛作品（RC5） / “幻启星途”赛事晋级复赛（RC6 迭代中，私有仓库研发）

- **项目定位与跨端架构**：个人独立研发的原创科幻题材 2D 动作 Roguelike 独立游戏；基于 **TypeScript / PixiJS 7 / Tauri 2** 全权负责核心架构、战斗渲染管线、主 PRD 编制及 Windows / macOS 跨端交付，携第一章「残云墟」参与双赛历练，其中“幻启星途”已顺利晋级复赛。
- **战斗与状态机架构**：设计严密的分层有限状态机（HFSM）驱动角色动作、受击定格（Hitstop）、霸体判定与帧同步输入缓存，打磨高响应的动作手感与反馈节奏。
- **万局级数值仿真校验**：搭建自动化蒙特卡洛数值平衡仿真工具与校验脚本，针对角色成长曲线、构筑期望与敌人 AI 行为进行万局级压力推演，确保战斗系统与数值闭环的长期可玩性。

---

#### 6. 🤖 规范化 AI 工程工具链 · Agent Skills 体系
> **技术栈**：`Python 3.10+` · `JavaScript / Node.js` · `Multi-Agent DAG` · `Pytest / 自动化集成测试` · `OpenAlex / CNKI API`  
> **开源仓库**：[liangsheng-learning-open](https://github.com/liangshengsheng12333/liangsheng-learning-open) · [humanities-writing](https://github.com/liangshengsheng12333/humanities-writing) · [liangsheng-workflow](https://github.com/liangshengsheng12333/liangsheng-workflow-friend) · [liangsheng-theater](https://github.com/liangshengsheng12333/liangsheng-theater)

- **《凉笙学习》(liangsheng-learning-open)**：StudyMate × Good-Learning 融合增强版全学科自主学习与备考引擎，采用 **Multi-Agent DAG** 知识图谱编排与双窗协同架构，集成双轨错题本、内置离线 KaTeX 交互式课件网页（含「试卷留白打印模式」）及 `2048×1180` 高清 SVG 复盘导图。
- **《人文写作与学术论证》(humanities-writing)**：拒绝不可控的黑盒 Prompting，以软件工程手段约束大模型输出；集成 **27 项自动化集成测试**、Python 离线保守审校脚本与 OpenAlex / CNKI 多源学术检索，彻底抑制引文虚构。
- **《凉笙工作流》与《凉笙歌剧院》**：面向研发协作构建的多智能体角色调度与拓扑状态机框架，实现结构化需求确认（PRD）、任务依赖派发与进度断点恢复。

---

### 🛠️ 技术栈与工具矩阵 (Skills Matrix)

<div align="center">

| 技术领域 | 核心语言、框架与环境 |
| :--- | :--- |
| **底层系统与高性能计算** | ![Rust](https://img.shields.io/badge/Rust-DEA584?style=flat-square&logo=rust&logoColor=black) ![C++20](https://img.shields.io/badge/C++20-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **客户端与现代 Web 开发** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![PixiJS 7](https://img.shields.io/badge/PixiJS%207-E72264?style=flat-square) ![Tauri 2](https://img.shields.io/badge/Tauri%202-24C8D8?style=flat-square&logo=tauri&logoColor=white) ![HTML5 Canvas](https://img.shields.io/badge/HTML5%20Canvas-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![WeChat MiniProgram](https://img.shields.io/badge/微信小程序-07C160?style=flat-square&logo=wechat&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) |
| **工程构建、工具与测试** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Cargo](https://img.shields.io/badge/Cargo-000000?style=flat-square&logo=rust&logoColor=white) ![Clang/MSVC](https://img.shields.io/badge/Clang%20%2F%20MSVC-262B30?style=flat-square) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest%20%2F%20CI-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Linux / openKylin](https://img.shields.io/badge/openKylin%20%2F%20Linux-0078D7?style=flat-square&logo=linux&logoColor=white) |
| **智能应用与工程知识体系** | ![sherpa-onnx](https://img.shields.io/badge/sherpa--onnx-FF6B6B?style=flat-square) ![Agent Skills](https://img.shields.io/badge/Agent%20Skills-0EA5E9?style=flat-square) ![Obsidian PKM](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white) |

</div>

---

### 📦 核心公开仓库速览 (Repositories Directory)

| 仓库名称 | 领域分类 | 核心特性与技术指标 |
| :--- | :--- | :--- |
| 🎬 **[oak-contributions](https://github.com/liangshengsheng12333/oak-contributions)** | Rust / 开源多媒体 | openKylin 官方 SIG 163 (Oak Video Editor) 个人贡献与补丁归档，涵盖示波器数学防御、二维 X 列波形重构与零拷贝采样优化（PR #89 / #93 / #95 已合并）。 |
| 🎥 **[oak](https://github.com/liangshengsheng12333/oak)** | Rust / 上游分支 | 国产开源非线性视频剪辑软件 Oak 的个人开发分支，保持与社区上游代码同步演进。 |
| 🍽️ **[tianke-canteen-planner](https://github.com/liangshengsheng12333/tianke-canteen-planner)** | C++20 / WASM | 客户端离线多约束膳食优化系统。网格动态规划与剪枝优化，求解延迟由 23.46 秒降至 71 毫秒（提速 330.4 倍）。 |
| 🎓 **[liangsheng-learning-open](https://github.com/liangshengsheng12333/liangsheng-learning-open)** | Agent Skill / DAG | 全学科自主学习与备考系统：Multi-Agent 知识图谱编排、双轨错题本、离线 KaTeX 课件与试卷留白打印模式、2048×1180 SVG 导图。 |
| ✍️ **[humanities-writing](https://github.com/liangshengsheng12333/humanities-writing)** | Agent Skill / Python | 学术论证与文本规范 AI 技能套件。配备 27 项自动化集成测试、离线保守审校脚本及知网/OpenAlex 学术文献多源检索。 |
| 🎨 **[jincai-ruhua](https://github.com/liangshengsheng12333/jincai-ruhua)** | HTML5 Canvas | 天津杨柳青木版年画数字化交互工坊（“AI梦工坊”晋级决赛作品），集成双轴容差套印、`TypedArray` 扫描与 Base64 掩码彩绘及高清作品卡导出。 |
| 🎭 **[liangsheng-theater](https://github.com/liangshengsheng12333/liangsheng-theater) & [workflow](https://github.com/liangshengsheng12333/liangsheng-workflow-friend)** | AI 工作流规范 | 面向软件研发的多智能体协作框架。实现需求确认、任务拆解与上下文管理的确定性流转。 |
| 🎯 **[career-planning-contest](https://github.com/liangshengsheng12333/career-planning-contest)** | Python 数据分析 | 大学生职业规划大赛辅助材料量化分析与评估工具脚本。 |
| 🧠 **[obsidian-codex-starter](https://github.com/liangshengsheng12333/obsidian-codex-knowledge-base-starter)** | PKM 知识架构 | 借鉴 Andrej Karpathy 个人知识库理念构建的极简模板，面向高密度技术积累与本地 AI 协同。 |
| 🎙️ **LingoCue (比赛作品)** | 智能交互 Android/AR | 华北五省计算机应用大赛参赛作品，基于 sherpa-onnx 与 3D-Speaker 声纹辨识的智能交流辅助系统。 |
| 🌌 **STARBREAK: The Final Resonance** *(复赛迭代中)* | 独立游戏 TS/PixiJS/Tauri | 原创 2D 动作 Roguelike 独立游戏，采用 TypeScript / PixiJS 7 / Tauri 2 构建，结合万局级蒙特卡洛数值仿真（私有仓库）。 |

---

### 🤝 开源理念与社区合作 (Community & Connect)

持续致力于将实践中验证有效的工程方案与工具链开源共享，注重清晰的文档规范、可复现的基准测试与长期的代码维护。

欢迎开源社区同行、指导教师及技术开发者在**高性能系统架构、开源多媒体工程、游戏开发、创意 Web 交互或端侧 AI 规范化工具链**等方向交流与协作。
- **GitHub**: [@liangshengsheng12333](https://github.com/liangshengsheng12333)
- **Email**: [liangshengsheng06@gmail.com](mailto:liangshengsheng06@gmail.com)
- **Institution**: Tianjin University of Science and Technology (TUST)

---

# 🌍 English Overview

<details open>
<summary><b>Read in English</b></summary>

<br/>

**Liang Sheng (凉笙)** is a software engineer and software engineering student at Tianjin University of Science and Technology (TUST), China. His engineering work spans high-performance systems, algorithm optimization, open-source multimedia software, cross-platform indie game architecture, interactive Web graphics, and deterministic AI engineering workflows.

He is an active open-source contributor and has led engineering teams across competitions including the **North China Five Provinces Computer Application & Design Competition** (Mobile Internet Innovation Track), the **AI Dream Workshop Web Design Contest** (Finalist), the **OPC Innovation Challenge**, the **Huanqi Xingtu Contest** (Semifinalist), and the **National College Career Planning Competition**.

- **Open Source Systems & Multimedia Contribution**: Active contributor to **Oak Video Editor** (openKylin SIG 163, upstream: **[OakVideoEditorCommunity/oak](https://github.com/OakVideoEditorCommunity/oak)**) with **3 merged PRs** and **1 open draft PR**. Authored **[PR #89](https://github.com/OakVideoEditorCommunity/oak/pull/89)** (non-finite `NaN` / `±Inf` float defense in `oak-app::scopes::math`), **[PR #93](https://github.com/OakVideoEditorCommunity/oak/pull/93)** (2D X-column waveform luma envelopes with `u128` overflow-safe mapping, 25 unit tests passing across both), **[PR #95](https://github.com/OakVideoEditorCommunity/oak/pull/95)** (zero-copy `LumaDataSource`/`ChromaDataSource` refactor with `Arc`-shared frame sampling eliminating full-frame draw clones), and **[PR #96](https://github.com/OakVideoEditorCommunity/oak/pull/96)** (draft restoring CRF/CQP export quality control); maintainer of **[oak-contributions](https://github.com/liangshengsheng12333/oak-contributions)**.
- **Systems & Performance Engineering**: Architected **[Tianke Canteen Planner](https://github.com/liangshengsheng12333/tianke-canteen-planner)**, a client-side multi-constraint meal solver implemented in **C++20** and compiled to **WebAssembly** for WeChat MiniProgram. Re-engineered the dynamic programming algorithm using grid-bucketized states and branch-and-bound pruning, reducing solve latency from **23.46s to 71ms (330.4x speedup)** with 21k regression test cases.
- **On-Device Speech & Smart Interfaces**: Co-developed and coordinated **LingoCue** (TTQ Team) for the North China Computer Competition, an intelligent communication assistance system featuring on-device streaming ASR (**sherpa-onnx**), acoustic speaker verification (**3D-Speaker**), asynchronous LLM correction, semantic intention anchoring, and lightweight AR/smart glasses interface design.
- **Creative Web & Interactive UX**: Team lead and core frontend developer of **[Jincai Ruhua](https://github.com/liangshengsheng12333/jincai-ruhua)** (Finalist in the 11th AI Dream Workshop Web Design Contest), building a native **JavaScript (ES Modules) + HTML5 Canvas + Web Audio** rendering pipeline for Yangliuqing woodblock printmaking with dual-axis tolerance registration, `TypedArray` bounding-box scanning, Base64 bitmap-mask coloring, and `1600×2000` offline artwork export.
- **Indie Game Development**: Solo developer of ***STARBREAK: The Final Resonance***, a cross-platform 2D action Roguelike built with **TypeScript, PixiJS 7, and Tauri 2** (Windows/macOS). Delivered Chapter 1 (RC5 for OPC; RC6 semifinalist in Huanqi Xingtu) with hierarchical finite state machines (HFSM) and 10,000-run Monte Carlo numerical balance simulations in private development.
- **Applied AI & Agent Toolchains**: Open-sourced **[liangsheng-learning-open](https://github.com/liangshengsheng12333/liangsheng-learning-open)** (Multi-Agent DAG learning system with dual-track error notebooks, offline KaTeX interactive web exports with blank-exam print mode, and `2048×1180` SVG mind maps), **[humanities-writing](https://github.com/liangshengsheng12333/humanities-writing)** (27 automated integration tests, conservative review scripts, and CNKI/OpenAlex citation lookup), **[Liangsheng Opera House](https://github.com/liangshengsheng12333/liangsheng-theater)**, and **[Liangsheng Workflow](https://github.com/liangshengsheng12333/liangsheng-workflow-friend)**.

Always open to technical discussions and collaboration across systems optimization, game engineering, and robust developer tooling.

</details>

---

### 📊 数据看板 (Live Metrics)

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

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:3b82f6,50:1e3a8a,100:0f172a&height=110&section=footer" width="100%" />
  <sub>Engineering with Precision · Liang Sheng (凉笙) · TUST</sub>
</div>
