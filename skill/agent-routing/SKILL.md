---
name: agent-routing
description: 把任务拆给 Claude、Codex CLI、agy（Gemini）多个 agent 并行或串行完成。用户说“分给几个 agent / 让 codex 或 gemini 做 / 多模型分工 / 安排 agent”时使用，或任务明显包含整仓长文阅读 + 代码实现 + 独立审查多个阶段时使用。适用于 ~/Workspace 下所有项目。
---

# 多 Agent 调度

规则全文在 `~/Workspace/_agents/ROUTING.md`，开始前先读它，再读当前项目的 `AGENTS.md` / `CLAUDE.md`。项目规则优先，比如远端服务器授权、禁止事项、汇报口径。

## 步骤

1. **判断要不要拆。** 几次工具调用就能完成的事直接做，不派 agent。写代码只派接口已经定死、和页面无关、成块的模块；几十行的改动、修审查发现的问题、要和页面来回对接口的，自己做（派活本身有成本：写卡、读 diff、重跑检查）。
   - 大方案（架构、数据怎么存、长期绑定哪个服务、系统整体怎么改）先走 ROUTING.md 的“大方案流水线”：自己出一份，同时用 `dispatch.py new <路径> --kind plan` 让 Gemini 独立出一份，卡里只放用户原话和必要背景，不放你的草稿和倾向。合成稿写明一致的、采纳的、不采纳的和理由，再交用户拍板。
2. **拆任务。** 按 ROUTING.md 的“任务类型 → 模型”表给每个子任务定 tool、model、effort、mode。写代码类任务按标准流水线：契约 → 代码地图 → 实现 → 审查 + 一致性核对 → 收口。契约和收口由你自己做，不写成卡。审查卡用 `--kind review`，按“阻断 / 建议”分级，最多两轮，两轮后还有阻断交用户决定。
3. **写任务卡。** 放到项目的 `.agent-runs/cards/<id>.md`，可以用 `python3 ~/Workspace/_agents/dispatch.py new <路径> --id <id>` 生成。每张卡必须写明：
   - `inputs`：具体文件或目录，不写“相关文件”
   - `output`：一个文件路径，正文写清交付物的章节和表格结构
   - `depends`：前置卡
   - 正文：目标、要求、验收标准。要可以独立执行，不能依赖本对话的上下文
4. **空跑并给用户看分工。** 运行 `dispatch.py run <卡...> --dry-run`，确认命令和 prompt 正确。然后给用户一张表：编号、工具、模型/effort、模式、输入、输出、依赖。第一次派发前等用户确认；用户已经明确说“直接跑”时可以不等。
5. **派发。** 运行时间可能超过 2 分钟的用 Bash 后台运行，不轮询，等完成通知。
   - 有依赖关系的卡按顺序传给同一个 `run`
   - 互不依赖、只读的卡用 `--parallel`
   - 同一组文件同一时间只派一个写手
6. **验收。** 读每张卡的交付物和 `.agent-runs/*.json`，确认退出码为 0、交付物存在。对 write 卡看 worktree 的 `git diff`，自己跑项目要求的检查。agent 的报告只当线索，你确认过才算数。
7. **收口。** 在 worktree 分支上审过之后再合并，提交按项目约定进行。按项目规则写 journal、更新 handoff。向用户汇报时先说做成了什么、用户会看到什么变化，再写清每张卡的结论、哪些通过了你的验证、哪些没有；不贴命令和排查过程。
8. **把教训变成检查。** 这次踩的坑能用脚本判断的，加进 `dispatch.py` 的校验或项目的测试；做不成检查才写进本文件，并写明原因。已经有检查守着的文字规则，只留一句并写明是哪个检查。

## 注意

- 失败先看对应的 `.agent-runs/*.stderr.txt`，再检查 json 日志里的 `output_exists`。同一张卡失败一次后，先改 prompt 或升一档模型，不要原样重试。
- 不要把凭据、`.env`、私人数据写进任务卡。
- `ultra`、`max` 档和 Codex 的 `gpt-6.2-*` xhigh 成本高，只用于表里标明的场景。

## agy 的权限坑（无头模式）

- agy 在 `-p` 无头模式下默认权限策略是 `request-review`。不在白名单里的 shell 命令无法弹窗确认，会被自动拒绝，整次运行没有输出：退出码是 0，但交付物不存在，stderr 里有 `auto-denied`。
- `dispatch.py` 给 read 卡自动挂上会话级白名单（`--settings templates/agy-readonly-settings.json`）。不改用户的全局 agy 设置，也不用 `--dangerously-skip-permissions`。
- agy 卡里不用列可用命令：`AGY_PREAMBLE` 已要求不执行 shell，白名单只是兜底。看历史或 diff 的活交给 Codex 只读卡或由 Claude 自己做。往 `templates/agy-readonly-settings.json` 加命令前，先确认它没有能执行外部程序或写文件的参数（`rg`、`git diff/log/show` 就因此被拒）；白名单只管命令名、不管路径，cwd 之外的文件仍可被读到。
- agy 卡失败时先看 `.agent-runs/*.stderr.txt`，再检查 `output_exists`。
- agy 的 write 模式（`accept-edits`）在无头状态下跑 shell 命令同样会被拒；write 卡只适合不需要 shell 命令的改动。
- 白名单按命令前缀匹配，不是沙箱：deny 里补了 `rg --pre`、`git diff --output`、`--ext-diff`、`--textconv`、`git -c` 和常见凭据路径，但按参数匹配并不完备。读卡里不要放敏感目录；根本办法是把 read 模式的 agy 放进只读沙箱。
- 派发新会话或子 agent 时，effort 要显式指定并核对实际生效值；遇到“effort 不能超过当前窗口”的提示，不要想当然，以实际报错为准。
- “只用读文件的工具、不执行 shell、不列目录”这句由 `dispatch.py` 自动加在每张 agy 卡的 prompt 最前面（`AGY_PREAMBLE`），不用再手写。
- agy 卡的 inputs 必须是 cwd 内已存在的文件，列目录或写 `../` 路径会被 `dispatch.py` 的校验拒绝。要读的文件（包括截图）先复制到卡的 cwd 下，例如 `.agent-runs/shots/`。
- 退出码 0 但交付物不存在时，dispatch 会直接提示，stderr 里有 `auto-denied` 也会点出来。
- 只看截图、扫描件的核对卡用 `gemini-4-neon-high`，不要用 Flash。

## 按场景再读

- 课程作业、非 git 目录、连本地数据库、报告核对或润色复核：读 [references/coursework.md](references/coursework.md)。
- 派写代码的 worktree 卡：读 [references/worktree.md](references/worktree.md)。
