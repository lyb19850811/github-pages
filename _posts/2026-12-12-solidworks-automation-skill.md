---
report: 84
title: SolidWorks Automation Skill 深度研究：验证优先的桌面 CAD 自动化基础设施
date: 2026-12-12
tags: [solidworks, cad, automation, mcp, agents, python, com, architecture]
summary: 深度研究 wzyn20051216/solidworks-automation-skill——以「Tool success ≠ Task success」为核心信条的三级验证边界、多后端路由与精确 blocked 声明、三个平级入口，以及工程诚信度异常高的能力等级制。
math: false
---

# SolidWorks Automation Skill 项目研究报告

> 研究对象：`github.com/wzyn20051216/solidworks-automation-skill`
> 调研方式：完整克隆工作树 + 深读 README / SKILL.md / capabilities.yaml / Execution Core 架构文档 / MCP Server 文档 / CI 工作流
> 调研日期：2026-12-12 · 目标版本：v2.2.0（`main` @ `7558a5b`）

---

## 1. 一句话定位

不是又一个"生成 SolidWorks 宏"的工具，而是一套**以"验证优先"（Verification-first）为核心信条的桌面 CAD 自动化基础设施**：让 Codex / Claude / Cursor / OpenClaw 等 Agent 通过自然语言驱动真实 SolidWorks / AutoCAD，并把两条核心主张做成了贯穿架构、CI、文档与每个能力条目的工程约束：

1. **Tool success ≠ Task success** —— 工具调用返回成功不代表任务真的完成。
2. **能力边界必须精确声明** —— 未经验证的版本、API 路径、后端，显式标 `blocked` 或 `pilot`，绝不冒充已验证。

---

## 2. 基础事实

| 维度 | 数据 |
|---|---|
| 作者 / 协作者 | `wzyn20051216`（`zuoliangyu` 参与 micu-ai-lib 聚合） |
| 许可证 | MIT |
| 目标版本 | v2.2.0（`main` 已含尚未发版的"实体身份预览 / 变更快照 / PDF Diff"主线） |
| 工作树规模 | 约 24 MB（`apps/` 桌面端源码约 6 MB） |
| 代码量 | **约 91,000 行 Python + 约 9,000 行 JS/TS** |
| 测试函数 | **1,384 个**（`pytest` 全量 1,045 项 + 治理单测 + eval 场景） |
| 脚本数 | `scripts/` 101 个 · `references/` 30 篇实测文档 · `docs/` 20+ 篇 |
| 子技能 | 5 个自包含 `subskills/` |
| 分支活跃度 | 29 个远端分支（大量 `feat/*`、`fix/*`、`release/*`） |
| 发布节奏 | `v0.1.x → v0.3.x → v2.0.0 → v2.2.0` |
| 平台 | 仅 Windows（原生 CAD）；开放格式能力跨平台 |

---

## 3. 核心设计理念：验证优先

项目最独特的地方是把"不信任工具返回值"这条反直觉的信条，落实为一套**三级验证边界（Verification Boundary）**，并明确"结论不能跨层套用"：

| 层 | 运行位置 | 覆盖内容 | 明确不覆盖 |
|---|---|---|---|
| **L1 离线回归** | 任意机器 | `pytest`（1,045 项）、12 workflow / 43 scenario eval、治理单测（93 项） | 需要 SolidWorks / AutoCAD 进程的一切 |
| **L2 托管 CI** | GitHub `windows-2022` | Python 测试 + 前端/Rust 构建 + 发布契约 + 治理门禁 | 真实 CAD 执行 |
| **L3 真机验收** | 仅维护者本机（Win11 + SW2026 SP01.1） | Golden 五轮真机、装配/工程图/运动算例回归 | 其他机器、其他版本 |

**三点罕见的诚实声明**（写在 README 显眼位置）：

1. **远端不存在 CAD 真机执行证据**。仓库无自托管 Runner，"Windows CAD Regression" 工作流为手动触发且非必需检查，当前无法执行——"任何'远程 CAD CI 已通过'的表述都是错的"。
2. **本机通过 ≠ 跨机器通过**。换机器须按 `Prerequisites` 重新自检，不引用维护者验收结论。
3. **L2 通过 ≠ 治理闭环**。必需检查只保护 `main`；指向特性分支的 PR 不受约束。

这种主动划定"我不知道/我无法证明"边界的做法，在 AI 工具类仓库里极罕见，是整库可信度的重要来源。

---

## 4. 架构分层

```
User/Agent
  ↓
Skill / MCP / CAD Studio（三个平级入口）
  ↓
Execution Core（State · Capability · Verification · Recovery Decision · Trace）
  ↓
Backend Router
  ↓
Python COM / C# PIA / C++ / SWBasic / OCCT / AutoCAD .NET / 外部求解器
  ↓
CAD Software → Artifacts + Evidence → 复核 → 交付
```

### 4.1 Execution Core（内部可靠执行层）

`Execution Core` 是**内部实现**，不是独立服务、不是第四个入口、不是 daemon。核心原则：

> AI 可以自由思考，但执行必须受控、可验证、可恢复、可追踪。

它由六个模块组成（`scripts/core/`），职责边界清晰：

| 模块 | 职责 | 关键设计 |
|---|---|---|
| `state.py` | 轻量执行状态模型 | 不实现复杂 FSM，只做最小转换白名单（拦截 `FAILED→COMPLETED`、`BLOCKED→COMPLETED`） |
| `capability.py` | `capabilities.yaml` 薄 Adapter | 不新建第二份 Registry，真源唯一 |
| `execution.py` | 编排胶水 | 串起 Handler → ExecutionResult → Verification → Recovery → Trace |
| `verification.py` | 把检查结果翻译成统一语言 | 聚合规则 `BLOCKED > FAIL > WARN > PASS`；`reviewer_result` 优先避免重复执行 |
| `recovery.py` | **只做决策、不执行动作** | 10 类 ErrorKind；安全默认不确定即 BLOCK，绝不默认 retry |
| `trace.py` | append-only JSONL | 复用既有事件流，不新建存储；可观测性是旁路能力 |

**角色分离**：Artifact Ledger（最终交付事实）与 Trace（执行过程历史）禁止重叠。Recovery Decision ≠ Recovery Execution——当前版本只产生决策并记录，未默认开启自动 retry/fallback/replan，动作由 Worker/上层 Agent 决定。

### 4.2 能力缺口（CAPABILITY_GAP）

找不到能力/后端时结构化返回 `CAPABILITY_GAP`（`agent_resolution_required`），交还 Agent 查证，而不是"做不了"：

```
Existing Tools → Tool Composition → Backend Fallback → CAPABILITY_GAP
  → Agent 查 references / 官方 API / SDK → 最小实现 → Verification
```

关键区分：**Tool Missing ≠ Capability Missing**——能力存在但工具不可用 → `replan_required`（尝试工具组合）；能力本身缺失 → `CAPABILITY_GAP`。Execution Core 自身**不会自动联网执行未知代码**。

---

## 5. 多后端路由（项目最扎实的部分）

`capabilities.yaml`（583 行）是 Skill / MCP / 队列 / UI 共用的**唯一能力真源**，记录了每个原子操作的精确后端候选、优先级、版本与阻塞原因。

### 后端目录

| 后端 | 运行时 | 适用 | 局限 |
|---|---|---|---|
| `solidworks-com-pywin32` | 进程外 Automation | 短生命周期宏式任务 | 不能调仅进程内非托管 C++ 指针接口 |
| `solidworks-com-comtypes` | 进程外 Automation | pywin32 封送失败回退 | 必须回读产物，不能把调用成功当交付成功 |
| `solidworks-csharp-pia` | 进程外托管 | 强类型 PIA、SAFEARRAY、out 参数 | 同样受主线程/版本行为约束 |
| `solidworks-csharp-addin` | 进程内托管 Add-in | 事件、PMP、TaskPane、长驻 UI | 需注册/签名/受信任部署 |
| `solidworks-native-cpp` | 进程内非托管 | 官方限定的 `I*` 指针接口 | 崩溃风险最高，须隔离+版本限定+真机回归 |
| `solidworks-swbasic` | 主线程宏 | 切回主线程、最小复现诊断 | 不适合大型执行器 |
| `headless-occt-python` | 无头开放格式 | STEP/IGES/BREP/STL 等 | 不能生成/验证原生特征树语义 |
| `autocad-dotnet` | 进程内托管插件 | 原生 DWG、数据库事务 | 需匹配主版本的托管引用 |
| `external-solver-python` | 外部进程 | CalculiX/Elmer 求解编排 | 需工程师复核 |

### 精确到版本的阻塞声明（典型）

- **`fillet_hold_lines_exact`（保持线圆角）**：原生 `ISetHoldLines` 在 SW2026 SP1.1（Revision 34.1.1）经 Python / C# PIA / SWBasic / 原生 C++ **四方交叉验证**仍触发宿主侧故障，显式 `blocked`，禁止自动写入。
- **`solidworks_pointer_array_api`**：`I*` 指针数组接口（`IGetDocuments`、`IGetMassProperties` 等）默认优先同名非 I 方法（如 `GetConfigurationNames` 而非 `IGetConfigurationNames`）。
- **`drawing_exact_text_bounds`**：`IAnnotation` 不提供精确文字包围盒，**直接 `blocked_reason` 声明"换语言也补不出来"**——承认 API 边界，而非绕路硬做。
- **`solidworks_routing_native_authoring`**：缺 Routing 加载项/许可证时，`requires` 不满足即 `blocked`，切换语言无效。

---

## 6. 三个平级入口（选一即可）

| 入口 | 适用人群 | 需要 GUI | 要点 |
|---|---|---|---|
| **Skill** | 支持 skill 导入的 Agent 客户端 | 否 | `npx github:.../solidworks-automation-skill --target claude` |
| **MCP Server** | Codex / Claude / Cursor / Windsurf | 否 | stdio 默认；72 个命名工具；发现模式只暴露 3 个入口 |
| **CAD Studio 桌面版** | 需 GUI 管理项目/任务/预览/交付 | 是 | Tauri + React（早期 PySide6 已归档） |

三者**平级**，共用同一 `capabilities.yaml`、脚本与证据系统。

### 6.1 安装器安全优先（2026-10-28 起）

- 只装到**已存在**的 skills 目录，不主动创建目录。
- 目标目录非本仓库 git 检出时**拒绝安装且不删除任何文件**。
- `--force-reinstall` 也只把旧目录改名 `.bak-<时间戳>`，**从不删除**。
- 缺 Python 3.10+ 时尝试 winget 装 Python 3.12；`--no-install-deps` 关闭。

### 6.2 MCP Server 值得注意的设计

- **发现模式（默认）**：`tools/list` 只暴露 `sw_search_tools` / `sw_describe_tool` / `sw_call_tool`，72 个原生工具按需检索，避免固定工具集臃肿；`SW_MCP_DISCOVERY=full` 显示全部。
- **多级审批**：`SW_MCP_APPROVAL` 支持 `auto` / `task` / `server`（本地逐次审批账本）/ `client` / `elicit` / `off`。
- **远程驱动**：`--transport streamable-http` 让 Linux 上的 agent 远程驱动 Windows 上的 SolidWorks；全局串行锁仍生效；非回环监听强制 `SW_MCP_TOKEN` + `--allow-host`。
- **产物回传**：`artifact_refs`（不透明 ID + URI + 大小 + SHA-256），`cadstudio_read_artifact` 内联预览默认长边 1024 缩放，大文件分块 base64 + SHA-256 校验。
- **串行化**：SolidWorks 是桌面 COM 应用，不适合并发；server 内部全局锁串行执行所有 COM 操作。

### 6.3 诚实的安全边界声明（贯穿全线）

- 审批账本与命令运行在同一 OS 用户权限下；**TTY 检查不能证明输入来自真人**，具备同权限的进程可模拟终端或直接访问账本/签名密钥。
- `document_target` 的 PID + 路径用于定位，**不能证明文档内容或外部引用未变化**；该机制"不应当作已验收的安全边界"。
- `SW_MCP_APPROVAL=server` / `elicit` / `client` / `off` **不能单凭配置名称保证存在人工确认**。

---

## 7. 能力地图（选自 `capabilities.yaml`）

### 7.1 真机验证（`verified` / `stable`）

- 零件建模、草图/拉伸/旋转（SW2024 / SW2026）
- 盲孔/沉孔/沉头孔/螺纹孔（M3–M12，攻丝底孔 + Metric Tap + 重建回读）
- 装配体 + Mate + 干涉检查 + 爆炸视图
- GB/T 工程图、尺寸链、孔表、BOM
- 导出 STEP / STL / IGES / PDF / DXF / DWG
- AutoCAD DWG/DXF 二维绘图、图层/标注
- OCCT 无头写入 STEP/IGES/BREP/STL/OBJ/GLB/DXF/SVG/PDF/PNG
- C# 进程内 Add-in 宿主（SW2026 SP1.1 Revision 34.1.1 真机验证）

### 7.2 试点（`pilot`，已实现待人工复核）

标准直齿轮、钣金/焊件、运动算例、CalculiX FEA（线性/非线性）、DFM 制造复核、Routing、复杂曲面/模具、近似链轮、开口弹簧、改名复制、公差提取、钻孔面板识别、丝杠/皮带电机扭矩初筛。

### 7.3 阻塞（`blocked`）

部分原生 API 路径（`ISetHoldLines` 圆角、无加载项的 Routing 原生写入等），精确到版本与原因。

**精确性样例**（每个 pilot 能力都写清边界）：

- 链轮：「齿廓为折线近似，未验证链条啮合/强度；不能作为生产级标准链轮」
- 弹簧：「输入高度是螺旋中心线轴向行程而非实体自由高度」
- 改名复制：「只在新目录建副本，不修改源文件；图纸/多配置/虚拟组件不支持」
- 网格导入件：「不是参数化实体」

---

## 8. 可靠性主张（需谨慎解读）

| 指标 | 数值 |
|---|---|
| Nominal workflow | 12/12 first-pass（baseline v4） |
| 注入 false-completion | 全被检出 |
| Escaped false completion | 0（当前 deterministic benchmark） |
| 场景 | 12 nominal + 31 robustness = 43 |

**关键限定**（项目自述）：这是 **deterministic engineering benchmark**（Fake Handler/Reviewer + 故障注入），**不是生产 SLA 或真实用户成功率**。用 Fake Handler 验证的是执行控制逻辑而非真实 CAD 行为——知道 benchmark 与现实的差距，本身是加分项。

---

## 9. 技术栈与工程细节

- **Python 3.10+**（主体 91k 行）：`pywin32`、`comtypes`、`ezdxf`、`PyMuPDF`、`matplotlib`、`pydantic`；依赖按任务最小化（`requirements.txt` / `-mesh` / `-occt` 分离）
- **Node.js 20+**（安装器 + MCP 注册）：`install.js`、`register_all_ai_mcp.js`
- **桌面端**：Tauri + React（`apps/workbench-ui`）
- **包管理**：`uv`（`uv.lock`）+ `pyproject.toml`；`setup.py` 保留 setuptools 入口（把 `scripts/` 映射为 `solidworks_automation` 包）
- **5 个子技能**（自包含 SKILL.md + references + examples）：VibeCAD（text-to-CAD 规划）、CNC 圆角/倒角、螺纹孔、工程图、AutoCAD

### 体现工程成熟度的细节

1. **性能实测写进 README**：120×80 板改厚度 0.44s vs 整件重建 23.4s（多 1 文档、多约 555MB 私有内存）——用真实数据论证"项目式修改优先"，而非空谈。
2. **齿轮路由门禁**：严格区分"画齿轮实体"（读 `references/gears.md`）与"Gear Mate"（`add_gear_mate_by_cylinders`），防止把实体需求偷换成配合。
3. **机械图纸底线**：明确"示意 ≠ 可制造"，孔表/槽表优先，禁止长引线替代尺寸链，GB/T 国标风格（仿宋中文、分层线型、中心线）。
4. **Version 真机基线**：原生回归以 SW2026 SP1.1 为基线，部分能力另有 SW2024 记录；`verified_versions` 精确到版本。
5. **CI 治理门禁**：`governance-gate` 自检 guard 完整性（`test_cad_ci_guard.cjs` + `check_governance_drift.cjs`），是 `test-and-build` 必需前置；`concurrency` 策略同一 PR 只保留最新运行。

---

## 10. 局限与观察

1. **真机有效性天然难审计**：L3 验证只在单个维护者的单台机器（Win11 + SW2026 SP01.1）完成，无法独立复现；读者只能信任维护者的真机报告。项目对此完全坦率，但这仍是能力主张的客观边界。
2. **原生能力被锁定在 Windows + 商业授权**：核心价值（原生 SLDPRT/SLDASM/SLDDRW）依赖合法 SolidWorks 许可 + Windows；只有 OCCT 开放格式能力跨平台。
3. **复杂度高**：91k 行 Python + 多后端 + 多入口，是对 CAD COM 极其细节的工程积累；`references/` 下 30 篇实测避坑文档缓解了学习成本，但上手门槛仍不低。
4. **文档以中文为主**：README / SKILL.md 极长（35k+），非中文读者有阅读门槛；英文集中在 manifest.json 与少量 CLI。
5. **可靠性只在确定性基准内证明**：生产环境真实用户成功率无数据，项目本身不宣称。

---

## 11. 结论

这是一个**工程诚信度异常高**的 CAD 自动化项目。它的价值不仅在"能调 SolidWorks API"（很多库都能），而在于把 **验证优先、能力边界精确声明、失败可恢复可追溯** 做成了贯穿架构、CI、文档和每个能力条目的**一等公民**。

**三个最值得借鉴的工程实践：**

1. **验证边界分层**（L1 离线 / L2 CI / L3 真机）+ 明确"结论不跨层套用"。
2. **多后端路由 + 精确 blocked 声明**（四方交叉验证后仍故障的 API 直接 `blocked`，承认边界而非绕路）。
3. **诚实的能力等级制**（`verified` / `stable` / `pilot` / `blocked`）+ 每个 pilot 能力写清精确限制。

**工程诚信度的反面教材对照**：它做到了"不冒充"——不是"已验证"绝不说已验证、不是"生产级"绝不说生产级、不是"安全边界"绝不说安全边界。

**适配场景判断：**

- 若目标是**做 Agent 工具/桌面自动化**：可借鉴其验证边界分层、后端路由 + blocked 声明、诚实能力等级制。
- 若目标是**在 Windows 上让 LLM 驱动 SolidWorks 产出可交付图纸**：这是一个值得真机评估的候选（自检入口 `python scripts/cad_doctor.py`）。
- 若目标是**跨平台/无 SolidWorks 授权**：仅 OCCT 开放格式能力可用，原生能力不可得（项目本身已明说）。

---
*报告完。数据来源：仓库源码与文档（v2.2.0，`main` @ `7558a5b`），未做真机验证。*
