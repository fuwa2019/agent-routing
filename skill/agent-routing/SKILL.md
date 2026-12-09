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
- 写 agy 任务卡时，要在卡里注明只能用白名单里的命令（cd、pwd、ls、cat、head、tail、wc、grep、shasum、sha256sum、git status、git rev-parse），避免 `find`、`sed`、`python`、`$(...)` 和反引号，这些会触发精确匹配然后被拒。`rg` 和 `git diff/log/show` 被明确拒绝：它们带 `--pre`、`--output`、`--ext-diff`、`--textconv` 等参数能执行外部程序或写文件，而白名单只按命令前缀匹配，拦不住参数。看历史或 diff 的活交给 Codex 只读卡或由 Claude 自己做。新增命令前先确认它没有能执行命令或写文件的参数，再加进 `templates/agy-readonly-settings.json`；白名单只管命令名、不管路径，cwd 之外的文件仍可被读到。
- agy 卡失败时先看 `.agent-runs/*.stderr.txt`，再检查 `output_exists`。
- agy 的 write 模式（`accept-edits`）在无头状态下跑 shell 命令同样会被拒；write 卡只适合不需要 shell 命令的改动。
- 白名单按命令前缀匹配，不是沙箱：deny 里补了 `rg --pre`、`git diff --output`、`--ext-diff`、`--textconv`、`git -c` 和常见凭据路径，但按参数匹配并不完备。读卡里不要放敏感目录；根本办法是把 read 模式的 agy 放进只读沙箱。
- 派发新会话或子 agent 时，effort 要显式指定并核对实际生效值；遇到“effort 不能超过当前窗口”的提示，不要想当然，以实际报错为准。
- “只用读文件的工具、不执行 shell、不列目录”这句由 `dispatch.py` 自动加在每张 agy 卡的 prompt 最前面（`AGY_PREAMBLE`），不用再手写。
- agy 卡的 inputs 必须是 cwd 内已存在的文件，列目录或写 `../` 路径会被 `dispatch.py` 的校验拒绝。要读的文件（包括截图）先复制到卡的 cwd 下，例如 `.agent-runs/shots/`。
- 退出码 0 但交付物不存在时，dispatch 会直接提示，stderr 里有 `auto-denied` 也会点出来。
- 只看截图、扫描件的核对卡用 `gemini-4-neon-high`，不要用 Hydrogen low 这类轻量档。

## 课程作业、非 git 目录、本地数据库（2026-11-23 数据库实验三的教训）

- 非 git 目录也能派卡：dispatch 会给 codex 自动加 `--skip-git-repo-check`。这时不要填 `worktree`，write 卡只允许新建或修改卡里点名的文件；收口时没有 `git diff`，由 Claude 直接读文件、自己编译运行来验收。
- Codex 的 `workspace-write` 沙箱连不上 Docker socket（colima），连本机容器数据库的验证可能做不了或只做了一部分。凡是要连本地数据库的卡，都以 Claude 收口时亲自跑的结果为准，Codex 报告里的“验证通过”只当线索。
- 卡里写清楚要模仿哪个现有文件的写法（例如“连接配置照 `../实验二/FinanceApp.java` 写成常量”）。不写的话，Codex 会按自己的习惯改成从环境变量读密码，和课程示例、往次实验的写法对不上，收口时还得再改。
- 测试库口令也不写进卡正文。写“连接信息见 `<项目里的说明文件>`”，并把那个文件列进 inputs。
- 课程作业同时遵守 `coursework-project-assistant`：agent 产出的代码和文字，Claude 要按老师手册的口径收口（术语、文件名、截图说明）；报告由 Claude 写，agy 只做“是否覆盖模板每一项、事实是否和代码及截图一致”的核对。

### 报告核对卡怎么写、结果怎么处理

- 核对卡的输入：报告用 `pdftotext -layout` 转成文字放进 cwd；手册和模板各转一份 txt；截图复制进 `.agent-runs/shots/`；外加代码和脚本。这些都要逐个列出文件名。按上面这些规则写的进阶核对卡（T4）第一次就跑通了，用时约 5 分钟。
- 卡里固定要求输出四节：手册/模板要求的满足情况、事实不一致（报告原句 | 证据 | 建议）、代码问题（文件:行号）、夸大或无证据的说法。最后一节最有用，它能找出“报告里写了，但没有截图或输出可以证明”的话。
- 复核卡（核对改完后的版本）要把上一轮的交付物列进 inputs，并要求逐条标出“已修正 / 未修正 / 有意不改 / 改出了新问题”，再对新增内容做一次完整核对。复核值得做：实验三的复核卡（T5）抓到了重拍时截早了的截图（编译还没结束就截了），这是修改本身引入的新问题，第一轮核对不可能发现。
- 对“有意不改”的项，报告里要写一句局限说明和不改的理由；只在回复里说明，复核时仍会被判为“未修正”。
- agy 的结论只是线索，Claude 按类型逐条处理：
  - 标“不确定”的语法或行为：在目标环境里实测（放在事务里执行后回滚），按实测结果改写。实验三里 openGauss 的 `WITH CHECK OPTION`、`DEFINER=` 就是这样被测出来是支持的，推翻了报告原来的说法。
  - 报告描述和代码对不上（例如图注写“失败只打印错误、继续下一个”，代码却只捕获 `SQLException`）：优先改代码让描述成立，改完重新编译、重拍对应截图。不要只改措辞把问题藏起来。
  - 说法没有证据：补一张真实运行的截图（例如重放失败的报错、JDK 版本不匹配的报错），或者删掉这个说法。
  - 超出作业范围的通用性问题（标识符转义、在语法树上原地修改等）：不改，在回复里说明没改的理由。
- 改了代码就要重拍代码截图。截图的行范围按改完后的文件重新计算，图注里写明起止行号，避免“图注说有、截图里没有”的情况。
- 项目级 skill（装在某个仓库的 `.claude/skills/` 下，例如 `_agents/.claude/skills/humanizer-zh`）只在该目录下开的会话里加载。在别的项目里要用时，直接读它的 `SKILL.md`（如 `_agents/.agents/skills/humanizer-zh/SKILL.md`），按规则执行。
- 报告润色（humanizer-zh）之后的复核卡：先用改前的正文脚本备份生成一份“改前”PDF，两版都用 `pdftotext -layout` 转成 txt，再把正文脚本的 `diff -u` 和 humanizer 的 `SKILL.md` 副本一起复制进卡的 cwd。卡里要求输出四节：改动逐条核对（意思是否一致、是否丢失或新增信息、确定程度是否变化）；仍可改进的句子（行号 + 模式编号）；除 diff 外有无其他文字变化，以及模板是否完整；结论。实验三 2026-11-23 的这张卡（T6，gemini-4-neon-high）一次跑通，用时约 3.5 分钟。
- 润色时句子拆得太短，容易丢主语、打乱分号并列的层次；删掉“说明”“可见”这类过渡词，会让“现象→结论”的衔接变弱。复核卡正好能抓到这类问题。agy 的改写建议只是线索：会造成重复的（例如“没有处理的局限（……暂未处理）”），可以不采纳。

## 写代码卡的 worktree 流水线（2026-11-23 融合方法实现的做法）

- write 卡填 `worktree: ../<名字>`，dispatch 会建分支 `agent/<卡id>`；cwd 仍写项目根。卡里要明确：只改 worktree 内的文件，不 commit、不切分支、不 push，不碰 `archive/` 和主表用的补丁目录。
- 同一条线上的后续卡（T2 → T3 → T4）不再新建 worktree，直接把 `cwd` 指到已有 worktree 的绝对路径。上一张 write 卡验收通过后由 Claude 自己 commit，下一张卡从这个提交往后做，日志里的 `git_head` 才对得上。
- worktree 之外的 `output` 写绝对路径（项目的 `.agent-runs/out/`），避免交付物落进待审查的分支。
- 审查卡用 read 模式，cwd 指向 worktree，卡里给出 diff 范围（如 `git diff 787d738..HEAD`）和逐条重点，要求每条缺陷写 `file:line`、触发条件和后果。
- Codex 本机跑 CPU 测试：卡里写死 Python 路径（项目的 `.venv-cpu`）、离线环境变量（`HF_HUB_OFFLINE` 等），说明没有 GPU 和模型权重，CPU 覆盖不了的部分要求写清卡在哪一行、GPU 上怎么验证。
- 耗时参考：high effort 的小模块约 9 分钟，xhigh 的接线加测试约 22 分钟、66 万 token。这类卡放后台跑，不轮询。
- Codex stderr 末尾的 `hook: Stop Failed` 是用户 hook 的噪声，不代表任务失败，以退出码和 `output_exists` 为准。
- 契约里未决的项要先由 Claude 定下来再派写卡；代码地图卡的最后一节固定要求“待决事项清单”，Claude 逐项决定后写回契约。
