# Cogent v2

**Write down what matters. Verify what changed.**

Cogent is an architecture-first coding Skill for reducing avoidable human–AI misunderstanding. It turns hidden assumptions into explicit decisions, change contracts, minimal code changes, and verification evidence.

## What changed in v2

- Replaced the 1056-line monolith with a concise `SKILL.md` and on-demand references.
- Added proportional architecture levels, so a small script does not receive enterprise layering.
- Added authorization gates for destructive, deployment, CI, dependency, data, and publishing actions.
- Replaced fixed requirement questionnaires with a decision tree and dynamic frontier.
- Separated discoverable repository facts from user-owned decisions.
- Added trigger, boundary, pressure, and anti-overengineering eval cases.
- Added Codex UI metadata in `agents/openai.yaml`.

## Core loop

```text
discover facts → map decisions → agree on constraints → implement minimally → verify → update the shared model
```

## Structure

```text
architecture-first-coding/
├── SKILL.md
├── agents/openai.yaml
├── evals/evals.json
└── references/
    ├── existing-codebase.md
    ├── new-project.md
    ├── change-workflow.md
    ├── elicitation.md
    ├── determinism-audit.md
    ├── safety-and-gotchas.md
    └── output-contracts.md
```

## Install

The installed directory should match the frontmatter name: `architecture-first-coding`.

```bash
git clone https://github.com/YeeKuson/Cogent-skill.git architecture-first-coding
```

Place the cloned folder in a Codex Skill discovery location such as `$HOME/.agents/skills/architecture-first-coding`, or install it from the repository with your Skill installer.

Invoke explicitly with:

```text
$architecture-first-coding
```

Cogent can also trigger implicitly for new projects, unfamiliar codebases, multi-file features, architecture changes, and refactors.

## Design principles

1. Find facts; ask for decisions.
2. Ask only questions whose prerequisites are settled.
3. Use the smallest architecture that protects real boundaries.
4. Make side effects, failure behavior, and invariants observable.
5. Treat verification output as evidence; never claim an unrun check passed.
6. Stop for authorization before high-impact actions.

## 中文说明

Cogent v2 是一个「架构先行」的 AI 编程 Skill。目标不是承诺消灭所有不确定性，而是把真正影响实现的人机认知分歧，转成可观察、可确认、可验证的约束。

### v2 的关键变化

- 将 1056 行单体 `SKILL.md` 拆成精简入口和按需加载的参考文件。
- 引入 L0～L3 分级：小改动走轻量合同，跨模块或高风险改动才进行完整设计。
- 引入「设计树＋动态 frontier」：只问前置条件已经明确的问题。
- 仓库里能查到的事实由 Agent 自己查，真正影响产品、数据、安全和架构的决策才交给用户。
- 删除「所有模块必须 Protocol」「彻底禁止 Any」等脱离上下文的绝对规则。
- 补充 destructive、CI、数据、依赖和发布动作的授权门禁。
- 增加 12 个触发、反触发、压力和边界评测案例。

### 适用场景

- 从零设计软件项目或子系统；
- 阅读陌生代码库并建立可靠的项目说明；
- 增加跨文件功能；
- 重构模块、依赖或架构边界；
- 反复出现“代码看起来对，但不是我想要的”这类人机理解偏差。

不用于纯写作、事实查询，或没有实质设计不确定性的机械小修改。

## License

MIT — see [LICENSE](./LICENSE).
