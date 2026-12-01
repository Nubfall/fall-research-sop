# Fall Research SOP

面向科研全生命周期的 Codex 编排技能，将课题构思、文献证伪、实验门禁、双轨监工以及论文返修与发表后核查串成可验证的工作流。

[English](#english) · [技能入口](SKILL.md) · [MIT 许可证](LICENSE)

## 适用场景与核心流程

这个技能定位为科研总控层，按当前阶段只加载对应参考文档，并协同调用环境中已有的写作、汇报、检索和文档技能。

- **构思、立项与导师闭环（Stage 01–06）**：先用文献证伪想法，写出“一句话核心问题”冻结 RQ，再对照真实数据边界起草活方案、整理组会 PPT 并对账导师纪要。见 [references/ideation-and-proposal.md](references/ideation-and-proposal.md)。
- **实验规划、数据与预登记门禁（Stage 07–10）**：把方案拆成编号台账与算力预算，明确一次性授权（`AUTH`）和硬熔断（`M1/M2/M3`），守住时间截断与封存集零开盲边界；先跑本机 E0 和逐案例行动诊断，再推进预登记门禁。见 [references/experiment-gates-and-data.md](references/experiment-gates-and-data.md)。
- **执行与监工双轨协作（Stage 11）**：执行主对话负责按冻结方案改代码、跑实验和分阶段提交；独立监工对话定期巡检产物与提交、排查卡点根因、下发结构化续跑指令，并在重启或跨阶段时按交接单对齐状态。见 [references/supervisor-worker-protocol.md](references/supervisor-worker-protocol.md)。
- **写作、返修与发表后闭环（Stage 12–14）**：对标目标期刊结构精修手稿，修改 `.docx` 时保护 Zotero 域、公式和人工编辑并用黄色高亮标注改动；返修补充实验放隔离目录；在线 Proof 严格只检不改；发表后完成科普改写与高频经验沉淀。见 [references/manuscript-revision-and-publish.md](references/manuscript-revision-and-publish.md)。

这些默认规则源于 Fall 的科研实践；当前会话中用户的明确要求始终优先，适合按自己的学科和习惯微调。

## 安装

可以在 Codex 中直接提出以下请求，让内置 skill installer 从仓库根目录安装：

```text
请从 https://github.com/Nubfall/fall-research-sop 安装 skill，技能位于仓库根目录，安装名称为 fall-research-sop
```

也可以将仓库克隆到本机技能目录：

```powershell
git clone https://github.com/Nubfall/fall-research-sop.git "$HOME/.codex/skills/fall-research-sop"
```

如果本机已有同名目录，先备份并对比差异，避免覆盖已有改动。设置了 `CODEX_HOME` 时，克隆到该目录下的 `skills/fall-research-sop`。安装完成后，在新对话或重启 Codex 后即可使用。

## 使用示例

```text
使用 $fall-research-sop，结合我现有的研究方案和本地数据，拆解成带门禁、预算和硬熔断条件的分阶段实验计划
```

```text
使用 $fall-research-sop 担任这个项目的监工对话：先核对最新方案文档、产物目录和提交记录，分析当前门禁卡点，再写一份给主对话的结构化续跑指令
```

```text
使用 $fall-research-sop 对照这次组会纪要逐条检查研究方案的遗漏项，并同步更新活方案
```

## 依赖与边界

- 技能本身为纯文档编排规则，不依赖额外运行时或脚本。
- 具体执行环节会按环境实际可用情况协同调用 `nature-academic-search`、`ref-downloader`、`zotero`、`geo-event-text-pipeline`、`fall-academic-ppt`、`nature-writing`、`nature-polishing`、`nature-response`、`reader-first-writing`、`anti-defensive-writing`、`documents` 等外部技能。缺失某项能力时应如实说明并改用可用方案，不假定其已安装。
- 涉及开盲封存集、启动付费或远程算力、推翻已冻结 RQ 或对外提交稿件时，仍须停下来等待用户明确确认。

## 许可证与引用

本仓库原创文档按 [MIT 许可证](LICENSE) 开放，不打包外部工具、付费服务或其他第三方 skill。

引用格式：Nubfall. (2026). *Fall Research SOP* (Version 1.0.0) [Codex skill]. https://github.com/Nubfall/fall-research-sop

## English

Fall Research SOP is a Codex orchestration skill covering the full research lifecycle: evidence-grounded ideation, RQ freezing, proposal review and advisor feedback loops, gate-controlled experiment planning, dual-thread supervisor-worker execution, manuscript revision, proof checking, and post-publication reuse.

### Structure

The entrypoint ([SKILL.md](SKILL.md)) holds the stage router, five core rules, and authorization boundaries, and loads phase references only when needed:

- `references/ideation-and-proposal.md` (Stages 01–06): literature falsification, RQ freeze, feasibility audit, living proposal, and advisor meeting reconciliation.
- `references/experiment-gates-and-data.md` (Stages 07–10): task ledgers, compute budgets, data quality checks, anti-leakage holds, E0 closed-loop diagnostics, and preregistered gates.
- `references/supervisor-worker-protocol.md` (Stage 11): decoupled worker and supervisor threads, structured continuation prompts, and cross-session handoffs.
- `references/manuscript-revision-and-publish.md` (Stages 12–14): journal-aligned revisions with Zotero/equation protection, isolated revision experiments, read-only proof checks, and workflow reuse.

### Installation and use

Ask Codex to install `https://github.com/Nubfall/fall-research-sop` from repository path `.` as `fall-research-sop`, or clone it into `~/.codex/skills/fall-research-sop` (or `$CODEX_HOME/skills/fall-research-sop`). Start a new conversation or restart Codex after installation.

Example: "Use `$fall-research-sop` to turn this research plan into a staged experiment protocol with preregistered gates, budgets, and stop conditions."

### License

Released under the [MIT License](LICENSE). Referenced companion skills and external tools remain under their own licenses and are not bundled here.
