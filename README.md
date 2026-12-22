# AI PRD

一个中文 Codex Skill，帮你把模糊的产品想法写成一份开发 AI 能独立读懂、实现和验收的 PRD。

从一句话、几张原型图或一份旧文档开始都可以。它先了解用户想解决的问题，说明这份 PRD 准备怎么写，再完成正文。设计 Agent 产品时，它还会追问哪些决定可以交给 Agent、哪些操作要人确认，以及如何验证事情真的办成了。

[看一份 Agent PRD](references/agent-example.md) · [看一次产品访谈](references/product-example.md) · [查看技能指令](SKILL.md)

## 先看一个例子

> $ai-prd 我想做一个会后助手。开完会把纪要贴进去，它就能帮我建任务、提醒负责人。先帮我把这个产品想清楚，再写一份给开发 AI 的 PRD。

有个问题会直接影响产品设计。用户同意创建任务，是否也同意给负责人发消息？

假设用户希望建任务和发消息分别授权，文档就需要把这条决定落实到界面、行为和验收中。

| 场景 | 可以验证的结果 |
| --- | --- |
| 只勾选建任务 | 系统只创建一条任务，不发私信。若系统自带通知，执行前核对实际通知范围。 |
| 两位成员同名 | 保留待办草稿，等用户选定账号再指派。 |
| 任务已创建，私信发送超时 | 保留任务链接，将发送结果标为待核实，避免重复建单或盲目补发。 |
| 用户在执行中叫停 | 不再发起新操作，列出已经完成、尚未开始和仍在等待结果的事项。 |

[完整示例](references/agent-example.md)包含访谈、撰写方案、产品规则、六组验收场景和开发顺序。示例使用虚构数据。写 PRD 本身不会向团队派单或发消息。

## 安装到 Codex

在 macOS 或 Linux 终端中运行以下命令。若已经安装过同名技能，请先检查原有目录，避免重复安装。

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Enzo0407/ai-prd.git "$HOME/.agents/skills/ai-prd"
```

在 Codex 中输入 `$ai-prd` 和你的想法。若技能没有出现，可重启 Codex。其他安装位置见 [Codex 技能文档](https://developers.openai.com/codex/skills/)。

更新通过上述方式安装的技能时运行以下命令。

```bash
git -C "$HOME/.agents/skills/ai-prd" pull --ff-only
```

## 三种使用方式

**只有一句想法，先聊清楚**

> $ai-prd 我想给摄影工作室做一个选片工具，客人现在通过聊天截图选照片，经常改来改去。先问我最影响产品方向的问题，再规划和撰写 PRD。

**已经有资料，直接出稿**

> $ai-prd 根据项目里的产品说明和原型写一份 PRD。暂时不要追问，把尚未确定的规则单独列出，标明它们影响哪些任务。

**修改已有 PRD**

> $ai-prd 更新 docs/prd/search.md，把搜索改成标题开头匹配，导出移到二期。保留原有编号，同步修改验收场景和给开发 AI 的指令。

默认生成中文 Markdown。优先使用指定路径或项目的文档约定，均未指定时写到 `docs/prd/<product>.md`。也可以要求只在对话里输出正文。

## 按需查阅

| 想了解什么 | 从这里开始 |
| --- | --- |
| 怎样从真实场景识别用户想做的产品 | [摄影工作室选片](references/product-example.md) |
| 有部分需求没定时，如何让其余功能先开工 | [个人待办筛选](references/prd-example.md) |
| 如何写清 Agent 的授权、工具、记忆、停止条件与评测 | [Agent 产品写法](references/agent-product.md) |
| 如何把需求和验收场景交接给新会话 | [开发交接写法](references/development-handoff.md) |

## 许可证

[MIT](LICENSE) © 2026 Enzo0407
