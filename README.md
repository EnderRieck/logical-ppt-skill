# logical-ppt · PPT 逻辑衔接

让观众只看幻灯片，也能理解整场演示要解决什么问题、为什么翻到下一页，以及每一步结论从何而来。

`logical-ppt` 是一套中文 Codex Skill，适合从零设计提纲、审阅现有文稿、修改跳步的推导，以及在排版后复查实际画面。它可以与制稿工具配合使用，不依赖固定的配色、版式或页数。

## 在 Codex 中安装

把下面这句话复制到有安装权限的 Codex 对话中。

> 请使用 $skill-installer 从 https://github.com/EnderRieck/logical-ppt-skill/tree/main/logical-ppt 安装 logical-ppt 技能，并验证是否可用。

也可以在支持 Git 的 macOS 或 Linux 终端执行以下命令。目标目录已存在时，先检查旧版和本地改动。

```bash
git clone https://github.com/EnderRieck/logical-ppt-skill.git
mkdir -p "$HOME/.agents/skills"
test ! -e "$HOME/.agents/skills/logical-ppt" && cp -R logical-ppt-skill/logical-ppt "$HOME/.agents/skills/"
```

最终应能找到 `~/.agents/skills/logical-ppt/SKILL.md`。在 Codex 中输入 `$logical-ppt` 选择技能。若列表尚未刷新，重启 Codex 后再试。

安装只影响目标环境。其他云端任务若使用独立的文件系统，可以在目标环境再次安装，或直接引用[完整规则](logical-ppt/SKILL.md)和[案例](logical-ppt/references/scenarios.md)。

## 直接使用

**从零设计**

> 用 $logical-ppt 为产品负责人设计一场订单流失复盘。先明确最后要做的决定，再给出逐页提纲。说明每一页如何服务总目标、承接前页，以及哪些关系必须在排版中保留。

**审阅现有 PPT**

> 用 $logical-ppt 审阅这份演示。先检查开头的问题有没有得到回答，再查相邻页和页内推导。对照实际页面，按影响大小列出问题位置、观众可能产生的误解和具体改法。

**缩短讲解时间**

> 用 $logical-ppt 把这场演示改为 5 分钟。保留原目标和必讲项，重新安排整场讲解，给出各段用时和合计。检查每个结论的依据是否讲清，并给观众留出读图和理解的时间。

## 检查内容

| 层次 | 核心问题 |
| --- | --- |
| 全局逻辑 | 每页对主题有什么贡献？结尾回答了开头的全部关键问题吗？ |
| 限时讲解 | 按正常语速能否在规定时间内讲清主线？超时后如何重排整场内容，保留关键推导？ |
| 页间逻辑 | 读完上一页，为什么需要接着看这一页？ |
| 页内逻辑 | 结论有哪些依据？并列内容在回答哪个共同问题？ |
| 视觉表达 | 实际布局是否保留了递进、因果、条件、层级与对应关系？ |

例如，订单复盘中，“比较支付完成率”“换算减少的订单数”“确定下一步排查方向”存在先后依赖。如果把三段文字排成无标识的等宽卡片，观众可能把它们当成三项独立发现。用同口径表格给出比较依据，紧接着写出差额计算，再把排查建议放在下方，观众就能跟上推导。

## 文件与案例

- [SKILL.md](logical-ppt/SKILL.md) 包含起稿、审稿和渲染后复查的具体规则。
- [scenarios.md](logical-ppt/references/scenarios.md) 包含业务复盘、方案决策、操作培训和展览导览四个虚构案例。
- [限时讲解案例](logical-ppt/references/contrastive-learning.md)从信息论解释无人工类别标签的对比学习。对照 10 分钟、5 分钟和 60 秒的讲法，展示怎样保留关键推导、调整讲解目标，并用水印反例说明适用条件。
- [openai.yaml](logical-ppt/agents/openai.yaml) 定义显示名称、简介和默认提示词。
