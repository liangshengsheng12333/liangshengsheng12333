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

### 👨‍💻 个人简介 (Profile Summary)

专注于系统工程、算法优化、桌面与现代 Web 交互及确定性 AI 工程化落地。作为 **[OakVideoEditorCommunity](https://github.com/OakVideoEditorCommunity)** 正式成员，深度参与开源非线性剪辑软件 **Oak Video Editor** 与底层引擎 **Quercus Engine**（Rust / C ABI / openKylin SIG 163）的跨仓研发、音频子系统路线规划与社区评审；同时在高性能离线算法（C++20 / WebAssembly）、本地优先桌面应用（Java 17 / Swing / FlatLaf）、跨端独立游戏架构（TypeScript / PixiJS 7 / Tauri 2）、数字非遗 Web 图形引擎以及规范化多智能体（Agent Skills）工具链领域拥有多项完整落地成果。

注重代码工程质量、模块化解耦、接口契约与可量化的性能指标，坚持以规范化设计文档、自动化测试门禁与跨端可复现交付驱动工程实践。

---

### 🏆 核心项目与研发成果 (Featured Projects)

<p align="center">
  <img src="./assets/readme/engineering-map.svg" width="100%" alt="Engineering Footprint across four domains: Open-Source Multimedia (Oak &amp; Quercus Engine, 10 merged + 2 open PRs), High-Performance &amp; Desktop (Tianke Canteen 330.4x speedup, Ejia Club Manager v1.0.0 with 230 tests), Interactive Web &amp; Indie Game (STARBREAK, Jincai Ruhua, LingoCue), and Deterministic Agent Skills (6 public repos)" />
</p>

#### 1. 🎬 系统级开源多媒体软件与引擎 ·《Oak Video Editor & Quercus Engine》(Oak Team · openKylin SIG 163)
> **技术栈**：`Rust 1.85+` · `C ABI (cdylib)` · `GPUI` · `wgpu` · `OpenFX` · `FFmpeg` · `openKylin SIG 163`  
> **上游组织与仓库**：[OakVideoEditorCommunity](https://github.com/OakVideoEditorCommunity) · [oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor) · [quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine) · [oak](https://github.com/OakVideoEditorCommunity/oak)  
> **配套工具与归档**：[oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review) · [oak-contributions](https://github.com/liangshengsheng12333/oak-contributions)

- **社区角色与双仓贡献总览**：**[OakVideoEditorCommunity](https://github.com/OakVideoEditorCommunity)** 正式成员，长期参与国产开源非线性视频剪辑软件 **Oak Video Editor**（原主仓 `oak` / 新主仓 `oak-editor`）与底层剪辑引擎 **Quercus Engine**（C ABI `cdylib` & Rust SDK）的跨仓研发；上游累计合入 **10 项 PR**（`oak` **6 项** + `quercus-engine` **4 项**），新主仓 `oak-editor` 另有 **2 项在审 PR**，并参与 OpenFX ABI / CUDA / AI 工具链等 6 项社区 PR 评审及音频路线跨仓拆解（发起 10 项音频 Issue，涵盖引擎 P0–P2 路线与 UI/AI 配套）。
- **双仓核心研发落地（10 项已合并 PR）**：
  - **示波器数学防御与零拷贝**：在 `oak` 建立五重非有限浮点数防御拦截极端 HDR 下的 `NaN` / `±Inf` 污染（[oak#89](https://github.com/OakVideoEditorCommunity/oak/pull/89)）；引入 `u128` 防溢出区间映射与行主序缓存友好扫描重构二维 X 列波形图（[oak#93](https://github.com/OakVideoEditorCommunity/oak/pull/93)，两项合计 25 组单测全通过）；基于 `Arc` 零拷贝切片消除绘制路径全帧克隆开销（[oak#95](https://github.com/OakVideoEditorCommunity/oak/pull/95)）。
  - **导出码率控制与 OpenFX 关键帧**：跨引擎与 UI 双仓贯通视频导出 CRF/CQP 质量控制（[quercus#26](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/26) / [oak#96](https://github.com/OakVideoEditorCommunity/oak/pull/96)），以及 OpenFX 普通参数节点关键帧桥接、时间求值与效果面板交互（[quercus#28](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/28) / [oak#98](https://github.com/OakVideoEditorCommunity/oak/pull/98)）。
  - **音频混音语义与 E2E 回归**：在引擎端实现音轨 Solo / Mute 混音语义（[quercus#52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52)），构建端到端音频混音/重采样/导出一致性回归测试集并修复重采样与导出缺陷（[quercus#53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53)），同步在应用端补齐音频电平表 dB 刻度与数值峰值读数（[oak#102](https://github.com/OakVideoEditorCommunity/oak/pull/102)）。
- **新主仓演进与社区工程基建**：持续在迁移后的新主仓 `oak-editor` 推进时间轴音轨 Solo 开关接线（[oak-editor#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)）与 Audio Properties 主总线全链路效果控制面板（[oak-editor#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)）；并配套开源社区专属 PR 评审与本地 CI 门禁工具 **[oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review)**（详见下方 Agent Skills 体系）。

---

#### 2. 🍽️ 校园离线算法系统 ·《天科食客》(Tianke Canteen Planner)
> **技术栈**：`C++20` · `WebAssembly (Emscripten)` · `WeChat MiniProgram` · `CMake/Clang`  
> **开源仓库**：[liangshengsheng12333/tianke-canteen-planner](https://github.com/liangshengsheng12333/tianke-canteen-planner)

- **业务背景**：针对我校西院食堂多档口复杂餐品，解决学生在预算受限条件下的多目标营养均衡规划痛点。
- **架构创新**：摒弃传统中心化服务器架构，采用纯 **C++20** 构建多维离线求解内核，编译为 **WebAssembly** 嵌入微信客户端沙箱离线推演，实现零云端运维成本与端侧瞬时响应。
- **性能攻坚**：面对高维状态空间爆炸问题（初版求解卡顿耗时 23.46 秒），主导重构算法引擎：设计**20K 能量网格状态桶（Grid-Bucketized DP）**并结合**分支限界剪枝（Branch & Bound）**，将极端算力场景下的求解延迟大幅压缩至 **71 毫秒（提速 330.4 倍）**，并配套核心算法单元测试与多状态求解回归验证。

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
> **开源仓库（初赛基线）**：[liangshengsheng12333/jincai-ruhua](https://github.com/liangshengsheng12333/jincai-ruhua) · **赛事进展**：第十一届“AI梦工坊”网页设计大赛（赛道二）晋级决赛

- **项目定位**：担任三人团队队长与核心前端交互研发，将首批国家级非物质文化遗产“天津杨柳青木版年画”进行数字化活化，围绕三幅经典题材完整复刻“勾描选稿、刻版套印、人工彩绘、落款钤印”四大传统手工工序。
- **图形与掩码渲染管线**：基于原生 **JavaScript (ES Modules)** 与 **HTML5 Canvas** 自研多图层渲染引擎，实现双轴归一化容差套印、`TypedArray` 包围盒扫描与 Base64 位图掩码彩绘，兼顾实时交互精度与像素级绘制性能。
- **决赛体验升级与工程验收**：结合 Web Audio 声效仿真、展厅互动体验及 `1600×2000` 高清作品卡零插件离线导出，决赛三画版（`TRIO-FINAL-RC03`）已完成本机 **166 项构建校验、46/46 引擎测试与 24/24 浏览器回归**验收。

---

#### 5. 🎮 原创独立游戏研发 ·《碎星：绝响》(STARBREAK: The Final Resonance)
> **技术栈**：`TypeScript` · `PixiJS 7` · `Tauri 2` · `分层有限状态机 (HFSM)` · `蒙特卡洛数值仿真`  
> **研发模式**：项目主创与核心架构 · **赛事进展**：首届 OPC 创新应用挑战赛参赛作品（RC5） / “幻启星途”赛事晋级决赛（已完成决赛版 FINAL06 Windows x64 同源构建与决赛包交付，私有仓库研发）

- **项目定位与跨端架构**：原创科幻题材 2D 动作 Roguelike 独立游戏；基于 **TypeScript / PixiJS 7 / Tauri 2** 负责核心架构、战斗渲染管线、主 PRD 编制及 Windows / macOS 跨端交付，携第一章「残云墟」参与双赛历练，在“幻启星途”晋级决赛并完成 FINAL06 桌面同源构建、实机展示影片与决赛提交包验收。
- **战斗与状态机架构**：设计严密的分层有限状态机（HFSM）驱动角色动作、受击定格（Hitstop）、霸体判定与帧同步输入缓存，打磨高响应的动作手感与反馈节奏。
- **万局级数值仿真校验**：搭建自动化蒙特卡洛数值平衡仿真工具与校验脚本，针对角色成长曲线、构筑期望与敌人 AI 行为进行万局级压力推演，确保战斗系统与数值闭环的长期可玩性。

---

#### 6. 🏛️ 本地优先高校社团桌面系统 ·《易佳社团管理系统》(Ejia Club Manager)
> **技术栈**：`Java 17 LTS` · `Swing` · `FlatLaf 3.5.4` · `JUnit 5` · `GitHub Actions CI` · `jpackage`  
> **研发进展**：v1.0.0 完整交付（11 项垂直切片迭代 · 230 项自动化测试 · v2.0 UI 重构推进中 · 私有仓库研发）

- **零服务器架构与依赖克制**：面向高校社团多部门治理痛点设计的零服务器、本地优先 Java 桌面工作台，坚持纯标准 Java SE + FlatLaf 轻量技术栈（零 Web/ORM 重型框架），通过 `社团 → 动态部门` 多对多任职解耦、领域词汇表与 ADR 架构决策保障长期可维护性。
- **高频业务闭环与数据安全**：集成跨部门成员花名册 CSV 预检导入、双姿态全屏 Kiosk 现场快速报名页、SHA-256 不可变附件托管与沉浸式打卡画廊快审、`BigDecimal` 精确财务流水台账、星级评定一键导出包以及轻/全双档安全 ZIP 快照（含四态还原状态机与回滚保护）。
- **自动化门禁与便携交付**：落地 GitHub Actions CI 自动化门禁与 v1.0.0 基线 **230 项自动化测试**（覆盖服务层与真实本地 IO 故障恢复 E2E 验收），通过 JDK `jpackage` 构建免装 JRE 的 Windows 便携 `.exe` 应用包，实现换机换届开箱即用。

---

#### 7. 🤖 规范化 AI 工程工具链 · Agent Skills 体系
> **技术栈**：`Python 3.10+` · `Node.js / TypeScript` · `Multi-Agent DAG` · `Word OOXML` · `Pytest / 自动化门禁` · `OpenAlex / CNKI API`  
> **开源仓库**：[oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review) · [contract-review-skill](https://github.com/liangshengsheng12333/contract-review-skill) · [liangsheng-learning-open](https://github.com/liangshengsheng12333/liangsheng-learning-open) · [humanities-writing](https://github.com/liangshengsheng12333/humanities-writing) · [liangsheng-workflow](https://github.com/liangshengsheng12333/liangsheng-workflow-friend) · [liangsheng-theater](https://github.com/liangshengsheng12333/liangsheng-theater)

- **《Oak PR 评审门禁》([oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review))**：面向 Oak / Quercus Rust 双仓定制的开源贡献门禁 Skill，集成跨平台只读上下文/风险域采集、CLA `Signed-off-by` 与 submodule 边界探测、双轴代码审查、本地 Pre-push CI 预检及结构化英文 PR 起草。
- **《商事合同审阅修订》([contract-review-skill](https://github.com/liangshengsheng12333/contract-review-skill))**：面向中文与双语商事合同的精简全生命周期 Skill，以百余行渐进式 `SKILL.md` 组织 30 份实务范本、6 维度 Playbook 红黄绿灯谈判底线与强制法条实时核验，配套 Python 示范条款门禁与 Word OOXML 原生 `<w:del>`/`<w:ins>` 修订及风险分级批注引擎（4/4 自测通过）。
- **《凉笙学习》([liangsheng-learning-open](https://github.com/liangshengsheng12333/liangsheng-learning-open)) & 《人文写作与学术论证》([humanities-writing](https://github.com/liangshengsheng12333/humanities-writing))**：`liangsheng-learning-open` 融合 StudyMate × Good-Learning 双窗与 **Multi-Agent DAG** 知识图谱编排，集成双轨错题本、离线 KaTeX 交互式课件网页（含「试卷留白打印模式」）及 `2048×1180` 高清 SVG 复盘导图；`humanities-writing` 集成 **27 项自动化集成测试**、Python 离线保守审校脚本与 OpenAlex / CNKI 多源学术检索，抑制引文虚构。
- **《凉笙工作流》([liangsheng-workflow-friend](https://github.com/liangshengsheng12333/liangsheng-workflow-friend)) & 《凉笙歌剧院》([liangsheng-theater](https://github.com/liangshengsheng12333/liangsheng-theater))**：面向软件研发协作构建的多智能体角色调度与拓扑状态机框架，实现结构化 PRD 确认、任务依赖派发与进度断点恢复。

---

### 🛠️ 技术栈与工具矩阵 (Skills Matrix)

<div align="center">

| 技术领域 | 核心语言、框架与环境 |
| :--- | :--- |
| **底层系统与高性能计算** | ![Rust](https://img.shields.io/badge/Rust-DEA584?style=flat-square&logo=rust&logoColor=black) ![C++20](https://img.shields.io/badge/C++20-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) ![C / C ABI](https://img.shields.io/badge/C%20%2F%20C%20ABI-A8B9CC?style=flat-square&logo=c&logoColor=black) ![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white) ![Java 17](https://img.shields.io/badge/Java%2017-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **客户端与现代 Web 开发** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Swing / FlatLaf](https://img.shields.io/badge/Swing%20%2F%20FlatLaf-4B5563?style=flat-square) ![PixiJS 7](https://img.shields.io/badge/PixiJS%207-E72264?style=flat-square) ![Tauri 2](https://img.shields.io/badge/Tauri%202-24C8D8?style=flat-square&logo=tauri&logoColor=white) ![HTML5 Canvas](https://img.shields.io/badge/HTML5%20Canvas-E34F26?style=flat-square&logo=html5&logoColor=white) ![WeChat MiniProgram](https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F-07C160?style=flat-square&logo=wechat&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) |
| **多媒体、构建与自动化测试** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Cargo](https://img.shields.io/badge/Cargo-000000?style=flat-square&logo=rust&logoColor=white) ![FFmpeg / OpenFX](https://img.shields.io/badge/FFmpeg%20%2F%20OpenFX-007808?style=flat-square&logo=ffmpeg&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white) ![Pytest / JUnit 5](https://img.shields.io/badge/Pytest%20%2F%20JUnit%205-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![openKylin / Linux](https://img.shields.io/badge/openKylin%20%2F%20Linux-0078D7?style=flat-square&logo=linux&logoColor=white) |
| **智能应用与工程知识体系** | ![Agent Skills](https://img.shields.io/badge/Agent%20Skills-0EA5E9?style=flat-square) ![Multi-Agent DAG](https://img.shields.io/badge/Multi--Agent%20DAG-2563EB?style=flat-square) ![Word OOXML](https://img.shields.io/badge/Word%20OOXML-2B579A?style=flat-square) ![sherpa-onnx](https://img.shields.io/badge/sherpa--onnx-FF6B6B?style=flat-square) ![Obsidian PKM](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white) |

</div>

---

### 📦 核心公开仓库速览 (Repositories Directory)

| 仓库名称 | 领域分类 | 核心特性与技术指标 |
| :--- | :--- | :--- |
| 🛡️ **[oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review)** | Python / 开源工程门禁 | 面向 Oak Video Editor & Quercus Engine 的专属 PR 评审、只读上下文/CLA/submodule 探测、本地 Pre-push CI 门禁与英文 PR 起草 Skill。 |
| 🎬 **[oak-contributions](https://github.com/liangshengsheng12333/oak-contributions)** | Rust / 开源多媒体 | openKylin SIG 163 早期示波器补丁（PR #89 / #93）与深度技术复盘笔记归档；全部 10 项已合并 PR 与 2 项在审 PR 详见上游 `oak` / `quercus-engine` / `oak-editor`。 |
| 🎥 **[oak-editor](https://github.com/liangshengsheng12333/oak-editor) & [quercus-engine](https://github.com/liangshengsheng12333/quercus-engine)** | Rust / C ABI 上游分支 | 国产开源非线性视频剪辑软件 Oak 与底层剪辑引擎 Quercus Engine 的个人开发分支，持续与社区上游同步演进。 |
| 📜 **[contract-review-skill](https://github.com/liangshengsheng12333/contract-review-skill)** | Agent Skill / OOXML | 精简商事合同起草、审阅与修订 Skill：百余行渐进式主指令、30 份范本、6 维度 Playbook 红黄绿灯底线、示范条款门禁与 Word 原生 `<w:del>`/`<w:ins>` 修订批注（4/4 自测通过）。 |
| 🍽️ **[tianke-canteen-planner](https://github.com/liangshengsheng12333/tianke-canteen-planner)** | C++20 / WASM | 客户端离线多约束膳食优化系统。20K 网格动态规划与剪枝优化，求解延迟由 23.46 秒降至 71 毫秒（提速 330.4 倍）。 |
| 🎓 **[liangsheng-learning-open](https://github.com/liangshengsheng12333/liangsheng-learning-open)** | Agent Skill / DAG | 全学科自主学习与备考系统：Multi-Agent 知识图谱编排、双轨错题本、离线 KaTeX 课件与试卷留白打印模式、2048×1180 SVG 导图。 |
| ✍️ **[humanities-writing](https://github.com/liangshengsheng12333/humanities-writing)** | Agent Skill / Python | 学术论证与文本规范 AI 技能套件。配备 27 项自动化集成测试、离线保守审校脚本及知网/OpenAlex 学术文献多源检索。 |
| 🎨 **[jincai-ruhua](https://github.com/liangshengsheng12333/jincai-ruhua)** | HTML5 Canvas | 天津杨柳青木版年画数字化交互工坊（公开仓为初赛基线；决赛三画版 `TRIO-FINAL-RC03` 已通过本机 166 项构建校验、46/46 引擎测试与 24/24 浏览器回归）。 |
| 🎭 **[liangsheng-theater](https://github.com/liangshengsheng12333/liangsheng-theater) & [workflow](https://github.com/liangshengsheng12333/liangsheng-workflow-friend)** | AI 工作流规范 | 面向软件研发的多智能体协作框架。实现需求确认、任务拆解与上下文管理的确定性流转。 |
| 🎯 **[career-planning-contest](https://github.com/liangshengsheng12333/career-planning-contest)** | Python 数据分析 | 大学生职业规划大赛辅助材料量化分析与评估工具脚本。 |
| 🧠 **[obsidian-codex-starter](https://github.com/liangshengsheng12333/obsidian-codex-knowledge-base-starter)** | PKM 知识架构 | 借鉴 Andrej Karpathy 个人知识库理念构建的极简模板，面向高密度技术积累与本地 AI 协同。 |
| 🎙️ **LingoCue** *(比赛作品)* | 智能交互 Android/AR | 华北五省计算机应用大赛参赛作品，基于 sherpa-onnx 与 3D-Speaker 声纹辨识的智能交流辅助系统。 |
| 🌌 **STARBREAK: The Final Resonance** *(晋级决赛 · 私有仓库)* | 独立游戏 TS/PixiJS/Tauri | 原创 2D 动作 Roguelike 独立游戏（TypeScript / PixiJS 7 / Tauri 2），结合万局级蒙特卡洛数值仿真，完成“幻启星途”决赛版 FINAL06 Windows x64 构建交付。 |
| 🏛️ **Ejia Club Manager** *(v1.0.0 交付 · 私有仓库)* | Java 17 / Swing / FlatLaf | 本地优先高校社团桌面管理系统（零 Web/ORM 框架），覆盖 Kiosk 报名、SHA-256 审图、财务台账与双档安全快照，含 230 项自动化测试与免 JRE 便携 `.exe` 打包（v2.0 重构推进中）。 |

---

### 🤝 开源理念与社区合作 (Community & Connect)

持续致力于将实践中验证有效的工程方案与工具链开源共享，注重清晰的文档规范、可复现的基准测试与长期的代码维护。

欢迎开源社区同行、指导教师及技术开发者在**高性能系统架构、开源多媒体工程、桌面/游戏开发、创意 Web 交互或确定性 AI 工程工具链**等方向交流与协作。
- **GitHub**: [@liangshengsheng12333](https://github.com/liangshengsheng12333)
- **Organization**: [OakVideoEditorCommunity](https://github.com/OakVideoEditorCommunity)
- **Email**: [liangshengsheng06@gmail.com](mailto:liangshengsheng06@gmail.com)
- **Institution**: Tianjin University of Science and Technology (TUST)

---

# 🌍 English Overview

<details open>
<summary><b>Read in English</b></summary>

<br/>

**Liang Sheng (凉笙)** is a software engineer and software engineering student at Tianjin University of Science and Technology (TUST), China. His engineering work spans open-source multimedia systems (Rust / C ABI), high-performance algorithms (C++20 / WebAssembly), local-first desktop engineering (Java 17 / Swing / FlatLaf), cross-platform indie game architecture, interactive Web graphics, and deterministic AI Agent workflows.

He is an active member of **[OakVideoEditorCommunity](https://github.com/OakVideoEditorCommunity)** (openKylin SIG 163), has led engineering and creative builds across the **North China Five Provinces Computer Application & Design Competition** (Mobile Internet Innovation Track), the **11th AI Dream Workshop Web Design Contest** (Finalist), the **OPC Innovation Challenge**, and the **Huanqi Xingtu Contest** (Finalist), and also open-sourced quantitative evaluation scripts for the **National College Career Planning Competition**.

- **Open-Source Multimedia Systems (`Oak Video Editor` & `Quercus Engine`)**: Active member of **[OakVideoEditorCommunity](https://github.com/OakVideoEditorCommunity)** with **10 merged upstream PRs** (**6** in **[oak](https://github.com/OakVideoEditorCommunity/oak)** and **4** in **[quercus-engine](https://github.com/OakVideoEditorCommunity/quercus-engine)**), **2 open PRs** in the new **[oak-editor](https://github.com/OakVideoEditorCommunity/oak-editor)** repo, 6 community PR reviews (OpenFX ABI / CUDA / AI tools), and 10 cross-repo audio roadmap issues (engine P0–P2 & UI/AI integration).
  - *Merged highlights*: Non-finite `NaN`/`±Inf` scope math defense (**[oak#89](https://github.com/OakVideoEditorCommunity/oak/pull/89)**), `u128` overflow-safe 2D X-column waveform envelopes (**[oak#93](https://github.com/OakVideoEditorCommunity/oak/pull/93)**, 25 unit tests passing across both), `Arc`-shared zero-copy scope sampling (**[oak#95](https://github.com/OakVideoEditorCommunity/oak/pull/95)**), cross-repo CRF/CQP export rate control (**[quercus#26](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/26)** / **[oak#96](https://github.com/OakVideoEditorCommunity/oak/pull/96)**), OpenFX ordinary parameter keyframes & time evaluation (**[quercus#28](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/28)** / **[oak#98](https://github.com/OakVideoEditorCommunity/oak/pull/98)**), audio track solo/mute mixing (**[quercus#52](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/52)**), E2E audio regression testing & resampling/export fixes (**[quercus#53](https://github.com/OakVideoEditorCommunity/quercus-engine/pull/53)**), and audio meter dB scale/peak readouts (**[oak#102](https://github.com/OakVideoEditorCommunity/oak/pull/102)**).
  - *Active PRs & tooling*: Timeline track solo wiring (**[oak-editor#3](https://github.com/OakVideoEditorCommunity/oak-editor/pull/3)**) and master-bus effect chain controls (**[oak-editor#4](https://github.com/OakVideoEditorCommunity/oak-editor/pull/4)**); authored **[oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review)** and maintains early patch notes in **[oak-contributions](https://github.com/liangshengsheng12333/oak-contributions)**.
- **Systems & Performance Engineering**: Architected **[Tianke Canteen Planner](https://github.com/liangshengsheng12333/tianke-canteen-planner)**, a client-side multi-constraint meal solver implemented in **C++20** and compiled to **WebAssembly** for WeChat MiniProgram. Re-engineered the dynamic programming algorithm using 20K grid-bucketized states and branch-and-bound pruning, reducing solve latency from **23.46s to 71ms (330.4x speedup)**, backed by core algorithm unit tests and multi-state solver regression checks.
- **On-Device Speech & Smart Interfaces**: Co-developed and coordinated **LingoCue** (TTQ Team) for the North China Computer Competition, an intelligent communication assistance system featuring on-device streaming ASR (**sherpa-onnx**), acoustic speaker verification (**3D-Speaker**), asynchronous LLM correction, semantic intention anchoring, and lightweight AR/smart glasses interface design.
- **Creative Web & Interactive UX**: Team lead and core frontend developer of **[Jincai Ruhua](https://github.com/liangshengsheng12333/jincai-ruhua)** (Finalist in the 11th AI Dream Workshop Web Design Contest; public repo hosts the preliminary baseline), building a native **JavaScript (ES Modules) + HTML5 Canvas + Web Audio** rendering pipeline for Yangliuqing woodblock printmaking with dual-axis tolerance registration, `TypedArray` bounding-box scanning, Base64 bitmap-mask coloring, and `1600×2000` offline artwork export. Its local finalist trio build (`TRIO-FINAL-RC03`) passed **166 build checks, 46/46 engine tests, and 24/24 browser regressions**.
- **Indie Game Development**: Lead creator and core architect of ***STARBREAK: The Final Resonance***, a cross-platform 2D action Roguelike built with **TypeScript, PixiJS 7, and Tauri 2** (Windows/macOS). Delivered Chapter 1 (**RC5** for the OPC Innovation Challenge; **FINAL06** Windows x64 build and final submission package as a **Huanqi Xingtu Finalist**) with hierarchical finite state machines (HFSM) and 10,000-run Monte Carlo numerical balance simulations (private repository).
- **Local-First Desktop Engineering**: Built **Ejia Club Manager** (private repository, **v1.0.0** delivered; v2.0 UI refresh in progress), a zero-server campus organization workbench in **Java 17 LTS + Swing + FlatLaf 3.5.4** (zero Web/ORM frameworks) delivered across 11 vertical slices with Kiosk signup mode, SHA-256 immutable attachment review, `BigDecimal` financial ledgers, dual-tier ZIP snapshots, **230 automated tests**, GitHub Actions CI, and JRE-bundled portable Windows `.exe` packaging via `jpackage`.
- **Deterministic AI & Agent Toolchains**: Open-sourced **[oak-pr-review](https://github.com/liangshengsheng12333/oak-pr-review)** (read-only context/CLA/submodule collector, two-axis code review, and local pre-push CI gate for Oak & Quercus), **[contract-review-skill](https://github.com/liangshengsheng12333/contract-review-skill)** (lean progressive `SKILL.md`, 30 templates, 6-dimension red/yellow/green Playbook guardrails, real-time statutory verification, clause validation gate, and native Word OOXML `<w:del>`/`<w:ins>` Track Changes & risk-grouped comments; 4/4 self-tests passing), **[liangsheng-learning-open](https://github.com/liangshengsheng12333/liangsheng-learning-open)** (Multi-Agent DAG learning system with dual-track error notebooks, offline KaTeX web exports with blank-exam print mode, and `2048×1180` SVG mind maps), **[humanities-writing](https://github.com/liangshengsheng12333/humanities-writing)** (27 automated integration tests, offline conservative review scripts, and CNKI/OpenAlex citation lookup), **[Liangsheng Opera House](https://github.com/liangshengsheng12333/liangsheng-theater)**, and **[Liangsheng Workflow](https://github.com/liangshengsheng12333/liangsheng-workflow-friend)**.

Always open to technical discussions and collaboration across systems optimization, open-source multimedia, desktop/game engineering, and deterministic developer tooling.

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

<p align="center">
  <img src="./assets/readme/footer.svg" width="100%" alt="Engineering with Precision · Liang Sheng (凉笙) · TUST SE · OakVideoEditorCommunity · openKylin SIG 163" />
</p>
