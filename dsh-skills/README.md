# DSH 本地技能备份

共 40 个技能，从本机 `~/.dsh/skills` 与 `~/.agents/skills` 汇总，软链接已展开为实际文件。

| 技能 | 说明 | 调用 |
|---|---|---|
| `agent-reach` | > 只读读取各平台内容：搜索、读帖、看评论、取字幕、查行情和职位。 Use when 用户提到或贴出链接：小红书/xiaohongshu、B站/bilibili、Twitter/X、Reddit、 YouTube（字幕、转录）、Git... | 自动 |
| `ask-matt` | Ask which skill or flow fits your situation. A router over the skills in this repo. | /ask-matt |
| `cavecrew` | > When to delegate to `cavecrew-investigator` (locate code), `cavecrew-builder` (1-2 file edit) or `cavecrew-reviewer... | 自动 |
| `caveman` | > Terse caveman voice: answer first, fluff gone, every technical fact kept. Use for /caveman, "caveman mode", "talk l... | 自动 |
| `caveman-commit` | > Write a Conventional Commits message compressed to intent only. Use for "write a commit", "commit message", /commit... | 自动 |
| `caveman-compress` | > Compress a memory file such as CLAUDE.md or a todo list into caveman format to save input tokens, keeping a readabl... | 自动 |
| `caveman-discover` | > Find and label every LLM workflow in the repository so Caveman Cloud groups spend by workflow instead of one bucket... | 自动 |
| `caveman-evidence-review` | > Read-only review of Caveman Cloud evidence: cost, Cave Score, workflows, traces, latency, errors, routing, savings.... | 自动 |
| `caveman-explore` | Read-only repository explorer for cold-start orientation, broad cross-file localization, or when a direct search fail... | 自动 |
| `caveman-help` | > Quick-reference card for the three caveman skills and their commands. Trigger: /caveman-help or "caveman help". | 自动 |
| `caveman-learn` | Act on a Caveman learn report - review the ranked token sinks, apply cost-lowering fixes with per-edit consent, and r... | 自动 |
| `caveman-manage` | > Inspect Caveman Cloud's experiment lifecycle and block unsafe execution. Use when asked to start, approve, cancel, ... | 自动 |
| `caveman-optimize` | > Turn a Caveman optimization observation into an operator-chosen candidate with a paired baseline evaluation. Use wh... | 自动 |
| `caveman-review` | > Compressed code review - one line per finding with location, problem and fix. Use for /caveman-review, "review this... | 自动 |
| `caveman-setup` | > Wire a repository through the Caveman Cloud gateway so every LLM request is measured, with no behavior change. Use ... | 自动 |
| `caveman-stats` | > Show recorded output and cache-read token usage and mode attribution for the current Claude Code session, or locate... | 自动 |
| `gov-doc-writing` | 按"单位性质 × 部门 × 文种 × 角色"参数化生成党政机关、企事业单位各类公文。当用户要求写/改/审公文时使用——包括请示、报告、通知、函、领导讲话稿、工作方案、汇报材料、工作总结、述职述廉、对照检查材料、调研报告、会议纪要、简报... | 自动 |
| `graphify` | any input (code, docs, papers, images) → knowledge graph → clustered communities → HTML + JSON + audit report | 自动 |
| `grill-me` | A relentless interview to sharpen a plan or design. | /grill-me |
| `handoff` | Compact the current conversation into a handoff document for another agent to pick up. | /handoff |
| `home-assistant-best-practices` | > Home Assistant (HA) best practices. Load first, before answering or exploring, on any HA request. | 自动 |
| `humanizer` | Remove signs of AI-generated writing from text. Use when editing or reviewing text to make it sound more natural and ... | 自动 |
| `investigate-first` | Diagnose ambiguous failures before editing. Use for unknown causes, intermittent behavior, performance regressions, o... | 自动 |
| `lean-build` | Build feature work with high overbuilding risk. Use for new behavior, product slices, or integrations where repositor... | 自动 |
| `megacave` | > Caveman in Classical Chinese: 文言文 register, far fewer characters, technical terms verbatim. Invoke only with /megac... | /megacave |
| `migration` | Implement reversible compatibility-safe transitions. Use for schema, data, API, protocol, configuration, or dependenc... | 自动 |
| `perfect-docs` | The target state for a library's documentation site: quick starts, Learn, Guides and Reference, one home per fact, co... | 自动 |
| `research` | Investigate a question against high-trust primary sources and capture the findings as a Markdown file in the repo. Us... | 自动 |
| `safe-refactor` | Restructure code while preserving behavior. Use for extraction, consolidation, ownership moves, or cleanup where veri... | 自动 |
| `substation-operation-rules` | 变电站运行规范（江苏地区 10kV/35kV/110kV/220kV/500kV 变电运维）。当用户询问或要求编制变电运行相关的运行制度、巡检标准、倒闸操作、两票管理（工作票/操作票）、交接班、设备巡视、异常与事故处置、防误闭锁（五防... | 自动 |
| `surgical-patch` | Fix bugs and small behavior changes at the narrowest responsible layer. Use when regression proof, preserved surround... | 自动 |
| `teach` | Teach the user a new skill or concept, within this workspace. | /teach |
| `to-questionnaire` | Turn a decision you can't fully answer into a questionnaire for someone else to fill in. | /to-questionnaire |
| `ultracave` | > Caveman at maximum compression: fragments, one word when one word is enough, each fact once. Invoke only with /ultr... | /ultracave |
| `verify-and-stop` | Prove existing work meets acceptance conditions without expanding scope. Use for validation-only tasks, completion ch... | 自动 |
| `wait-what` | Stop. That last message did not land: re-pitch it. | /wait-what |
| `writing-beats` | Writing, exploit; assemble raw material into a journey of beats, grounding each term before a beat leans on it. | /writing-beats |
| `writing-for-agents` | Writing documents for agents. Use when creating or editing skills, or modifying AGENTS.md or CLAUDE.md. | 自动 |
| `writing-fragments` | Writing, explore: mine raw fragments, no structure yet. | /writing-fragments |
| `writing-shape` | Writing, exploit: shape raw material into an article, paragraph by paragraph. | /writing-shape |
