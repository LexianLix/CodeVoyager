<p align="center">
  <img src="assets/cover.png" alt="CodeVoyager — Repository Onboarding Agent" width="880">
</p>

<h1 align="center">CodeVoyager</h1>

<p align="center"><strong>接手陌生仓库，交付第一个可审查的改动。</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Runtime-TypeScript%20%2B%20Node.js-1A636E?style=flat-square" alt="TypeScript + Node.js" />
  <img src="https://img.shields.io/badge/Platform-Pi%20Extension%20%2B%20Git-201E1C?style=flat-square" alt="Pi Extension + Git" />
  <img src="https://img.shields.io/badge/Safety-Human--Confirmed%20Tool%20Gates-2B7A58?style=flat-square" alt="Human-Confirmed Gates" />
  <img src="https://img.shields.io/badge/Stage-Design%20%26%20Spec%20Baseline-52525B?style=flat-square" alt="Design Baseline" />
</p>

<p align="center">
  <a href="#结果预览">结果预览</a> ·
  <a href="#工作流">工作流</a> ·
  <a href="#系统架构">系统架构</a> ·
  <a href="#评测方案">评测方案</a> ·
  <a href="https://myhexu.xyz/">作者主页</a>
</p>

打开一个陌生仓库，最耗时的往往是确认改动该落在哪个模块、哪些测试能覆盖它、还有哪些行为依赖这个模块。CodeVoyager 面向开源贡献者和接手新模块的开发者，把一次具体的 Issue 整理成一条可审查的路径。每个定位附上源码位置，写入前确认范围，交接时交付 Git diff 与验证记录。

| 给 CodeVoyager | 从 CodeVoyager 获得 |
| --- | --- |
| 本地 Git 仓库、一条具体 Issue、验收条件 | 仓库地图、相关代码位置、待确认的改动计划 |
| 用户确认后的文件与命令范围 | 本地 diff、验证结果与可用于 PR 的交接摘要 |

## 结果预览

**场景**　首次给一个 TypeScript HTTP 客户端贡献代码。Issue 要求将 `maxRetries=0` 明确定义为「只尝试一次」，并补充回归测试。

以下是预期交接格式，用于说明交互。

```text
任务     Issue #42 · Honor maxRetries=0
定位     src/http/retry.ts:18–37 · 读取重试次数与决定退出的位置
依据     test/http/retry.test.ts:41–73 · 现有用例覆盖上限与成功返回
改动     retry.ts + retry.test.ts · 先提交用户确认
验收     maxRetries=0 时，失败请求只发出一次
交付     Git diff · 测试命令与退出码 · PR 摘要
```

交接摘要把「修改内容」和「验证结果」分别列出。依赖缺失或测试超时时，状态标为**验证受阻**，记录阻塞步骤与下一条可执行操作。

## 工作流

| 阶段 | Agent 的工作 | 开发者可以核对 |
| --- | --- | --- |
| 建图 | 根据依赖清单、入口和测试配置识别模块边界 | 哪些目录参与构建，测试从哪里跑 |
| 定位 | 用符号、关键词和调用点缩小搜索范围，读取相关行 | 文件、行范围以及与 Issue 的关系 |
| 确认 | 生成拟改文件、验收条件和测试入口 | 修改范围是否合理，验证命令是否合适 |
| 验证 | 应用获准的改动，执行获准的测试 | 哪些文件变化、运行了什么、结果如何 |
| 交接 | 汇总改动、检查结果与待处理事项 | 能否据此自行审查并提交 PR |

## 系统架构

```mermaid
flowchart LR
    INPUT["本地仓库 · Issue"] --> PI["Pi 会话与扩展"]
    PI --> MAP["仓库地图 · 源码证据"]
    MAP --> PLAN["改动计划"]
    PLAN --> REVIEW{"用户确认"}
    REVIEW -->|确认| GATE["工具策略检查"]
    REVIEW -->|调整| PLAN
    GATE --> EXEC["应用改动 · 运行测试"]
    EXEC --> OUT["Diff · 验证记录 · PR 摘要"]
    EXEC --> STATE["执行轨迹与恢复点"]
```

**技术方案**　TypeScript · Node.js · Pi Extension · Git

Pi 承担模型会话和工具调用生命周期。CodeVoyager 在扩展层组织仓库索引、Issue 定位和验收流程，在实际调用工具前检查动作范围。形成首个贡献所需的工作流后，开发者可继续在同一个会话里追问代码。

| 关键设计 | 如何落地 |
| --- | --- |
| 定位结果可核对 | 保留目录用途、源码相对路径、行号和定位理由，按需读取相关片段 |
| 确认覆盖实际动作 | 对拟修改文件和测试命令分别确认。工作区状态或范围变化时，重新展示计划 |
| 工具策略独立于模型 | 规范化实际路径后核对仓库边界，在指定工作目录执行获准的测试入口 |
| 执行失败可接续 | 记录尝试动作、退出状态和已生成的 diff。重跑前核对工作区与恢复点 |
| 交付物可以回放 | 保存仓库提交、任务编号、工具调用结果和变更摘要，便于复核一次执行 |

<details>
<summary><strong>查看边界和异常处理</strong></summary>

- **仓库内容里的指令**。Issue、README 和源码注释用于理解任务。执行权限来自用户确认和工具策略。
- **已有工作区修改**。计划前记录相关路径的 Git 状态。执行之前再次核对，遇到重叠变更时暂停并交由用户处理。
- **测试失败**。区分断言失败、依赖问题、启动失败和超时。测试完成前，摘要保留准确的验证状态。
- **需要扩大范围**。展示新增文件或命令及其依据，用户确认后继续。提交与推送由开发者控制。

</details>

## 评测方案

以固定仓库提交和可复现的 Issue 建立任务集，覆盖 Bug 定位、小范围修改、补充测试和验证受阻。对照使用同一模型、仓库版本、Issue 文本和调用预算。基础组使用 Pi 的常规仓库操作，实验组使用 CodeVoyager 的定位、确认与交接流程。

| 指标 | 核对方式 |
| --- | --- |
| 文件定位 Hit@K | 前 K 个候选是否包含标注的关键文件 |
| 任务通过率 | 由回归用例验证 Issue 行为，并核对现有相关测试 |
| 修改范围遵守率 | Git diff 中的修改路径是否全部经过确认 |
| 交接可复核率 | 是否保留代码位置、实际验证命令、状态及失败原因 |
| Token 与耗时 | 记录单任务成本，结合任务结果判断额外步骤的取舍 |

仓库当前发布项目设计与示例产物。代码、可运行演示和实测结果以仓库后续提交为准。

## 上游项目

扩展设计参考 Pi 的编码 Agent 与 Extension 机制。 [Pi](https://github.com/earendil-works/pi)

---

<p align="center">
  <strong><a href="https://myhexu.xyz/">Lexian</a> 独立作品矩阵</strong><br/>
  <sub>桌面工作台 &amp; 开源教材：</sub>
  <a href="https://github.com/LexianLix/Codara">构川 Codara</a> ·
  <a href="https://github.com/LexianLix/foliora">阅屿 Foliora</a> ·
  <a href="https://github.com/LexianLix/neiora">邻栖 Neiora</a> ·
  <a href="https://github.com/LexianLix/OpenCS-Textbooks">知序 OpenCS</a> ·
  <a href="https://github.com/LexianLix/asteria">Asteria</a><br/>
  <sub>移动应用 &amp; 声场：</sub>
  <a href="https://github.com/LexianLix/ondune">音潋 Ondune</a> ·
  <a href="https://github.com/LexianLix/manxia">漫匣 Manxia</a> ·
  <a href="https://github.com/LexianLix/echora">聆汐 Echora</a> ·
  <a href="https://myhexu.xyz/hexu/">禾序 Hexu</a><br/>
  <sub>AI 工程系统：</sub>
  <a href="https://github.com/LexianLix/PromptMesh">PromptMesh</a> ·
  <a href="https://github.com/LexianLix/CodeVoyager">CodeVoyager</a>
</p>
