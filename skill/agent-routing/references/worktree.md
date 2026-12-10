## 写代码卡的 worktree 流水线（2026-11-23 融合方法实现的做法）

- write 卡填 `worktree: ../<名字>`，dispatch 会建分支 `agent/<卡id>`；cwd 仍写项目根。卡里要明确：只改 worktree 内的文件，不 commit、不切分支、不 push，不碰 `archive/` 和主表用的补丁目录。
- 同一条线上的后续卡（T2 → T3 → T4）不再新建 worktree，直接把 `cwd` 指到已有 worktree 的绝对路径。上一张 write 卡验收通过后由 Claude 自己 commit，下一张卡从这个提交往后做，日志里的 `git_head` 才对得上。
- worktree 之外的 `output` 写绝对路径（项目的 `.agent-runs/out/`），避免交付物落进待审查的分支。
- 审查卡用 read 模式，cwd 指向 worktree，卡里给出 diff 范围（如 `git diff 787d738..HEAD`）和逐条重点，要求每条缺陷写 `file:line`、触发条件和后果。
- Codex 本机跑 CPU 测试：卡里写死 Python 路径（项目的 `.venv-cpu`）、离线环境变量（`HF_HUB_OFFLINE` 等），说明没有 GPU 和模型权重，CPU 覆盖不了的部分要求写清卡在哪一行、GPU 上怎么验证。
- 耗时参考：high effort 的小模块约 9 分钟，xhigh 的接线加测试约 22 分钟、66 万 token。这类卡放后台跑，不轮询。
- Codex stderr 末尾的 `hook: Stop Failed` 是用户 hook 的噪声，不代表任务失败，以退出码和 `output_exists` 为准。
- 契约里未决的项要先由 Claude 定下来再派写卡；代码地图卡的最后一节固定要求“待决事项清单”，Claude 逐项决定后写回契约。
