# SkillFlow Issues

> Public issue tracker for **SkillFlow**, and the public issue hub of SkillFlow's self-healing dogfooding pipeline.

本仓库是 **SkillFlow** 的公开问题追踪库，同时承接 SkillFlow 团队内部的 Dogfooding 自动化研发闭环：收集脱敏后的真实缺陷与体验反馈，并公开追踪从发现、自动修复验证到发版闭环的完整状态。

---

## 自动化闭环流程

```mermaid
flowchart LR
  A["1. 全员使用与本机巡检<br/>SkillFlow 本机 Agent"] --> B["2. 归并去重与脱敏提单<br/>SkillFlow Triage Agent"]
  B --> C["3. 公开 Issue 追踪<br/>PenStairs/skillflow-issues"]
  C --> D["4. 自动修复与跨端验证<br/>外围 Coding Agent 系统"]
  D -. "Webhook 回写修复结果与 @ 复验" .-> A
```

1. **采集上报**：团队成员日常使用 SkillFlow，本机 Agent 定期或按需扫描异常线索，在本机完成前置脱敏后上报至 SkillFlow Dogfooding 项目。
2. **归并提单**：整理 Agent 对新上报线索做语义去重与二次脱敏；命中已有 Issue 时追加复现记录，确认新问题时在本仓库创建结构化 Issue。
3. **监听修复与验证**：独立的外围自动修复系统监听本仓库 Issue，按策略评估处理路径：
   - **明确缺陷**：由 Coding Agent 定位源码、编写修复并执行单元测试与跨端 QA 回归验证；
   - **复杂或高风险变更**：自动暂停改码，附上根因排查与候选方案，标记为 `status:needs-human` 转入人工决策。
4. **闭环回写**：外围系统通过 Webhook 将处理进展、验证结论与发版信息回写至 SkillFlow Dogfooding 项目，自动更新原上报记录并通知发现者复验。

---

## 标签约定（Labels）

为便于自动化监听与状态追踪，本仓库使用三组标准标签：

### 状态（`status:*`）

| 标签 | 含义 |
| --- | --- |
| `status:triaged` | 已完成去重归类与脱敏，等待外围系统监听评估 |
| `status:fixing` | 外围 Coding Agent 已认领，正在修复与自动化验证 |
| `status:verified` | 修复已通过自动化回归验证，等待发版或发现者复验 |
| `status:released` | 修复已随正式版本发布 |
| `status:needs-human` | 外围策略判定涉及复杂架构或高风险变更，已附排查结论等待人工处理 |

### 来源（`source:*`）

| 标签 | 含义 |
| --- | --- |
| `source:dogfooding` | 由 SkillFlow Dogfooding 流程自动归并并提交 |
| `source:community` | 由用户或社区成员手动提交 |

### 模块（`area:*`）

| 标签 | 适用范围 |
| --- | --- |
| `area:super-agent` | Super Agent 调度、直通展示与多 Agent 协作 |
| `area:collaboration` | 协作项目、任务交付、`@mention` 与项目触发器 |
| `area:desktop-ui` | 桌面端与网页端界面交互、媒体预览与设计系统 |
| `area:host-runtime` | 本地 Host、Runtime、会话生命周期与 CLI |
| `area:site-hosting` | 独立项目主页、Worker/D1 数据入库与边缘访问 |
| `area:cross-platform` | macOS / Windows 跨端兼容与打包安装 |

---

## 提交新 Issue

欢迎用户与社区成员直接在本仓库新建 Issue，请尽量提供以下信息以便快速定位：

1. **环境信息**：操作系统、SkillFlow 客户端/CLI 版本号；
2. **现象描述**：期望行为与实际结果；
3. **复现步骤**：最小可复现操作路径；
4. **脱敏证据**：必要的报错摘要或截图。

---

## 安全与隐私提示

- **请脱敏后提交**：本仓库对公网公开，请在正文、日志与截图中移除 API Key、Token、Cookie、私人对话原文、客户信息与本机绝对路径中的个人目录名。通过 Dogfooding 自动创建的 Issue 会经过本机与提单节点双层脱敏。
- **安全漏洞上报**：涉及权限绕过、凭据泄露或远程执行等安全漏洞，请勿在公开 Issue 披露利用细节，请通过 GitHub 仓库的 **Security → Report a vulnerability**（Private Vulnerability Reporting）或团队安全联系通道私下反馈。

---

## 仓库范围（非目标）

- 本仓库仅用于公开追踪产品 Issue、复现线索与自动化修复状态，不托管 SkillFlow 产品源码、内部流水线配置或发行构建产物。原因：保持公开追踪面轻量且避免暴露内部基础设施细节。代码修复、PR 审核与跨端验证均在内部仓库与外围自动化系统中完成，并将脱敏后的结论同步回写至对应 Issue 与 SkillFlow 项目主页。

