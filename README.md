# 数字CEO｜纪要与汇报评估

一个用于会议纪要审核和管理层汇报预审的 Codex 技能。

- **纪要**。核对发言归属、共识、决议及执行责任，按原文位置逐条给修改意见。
- **汇报**。判断材料是否可上会、能支持什么决定，指出成果证据、下一步和关键页的改法。

## 安装到 Codex

在要使用这个技能的 Codex 项目中发送下面这句话。

> 请把 https://github.com/feakeyzheng-boop/digital-ceo-review 安装成当前项目的 Codex 技能，放到 `.agents/skills/digital-ceo-review/`，保留仓库的文件结构。

也可以在项目根目录执行以下命令。

```bash
mkdir -p .agents/skills
git clone --depth 1 https://github.com/feakeyzheng-boop/digital-ceo-review.git .agents/skills/digital-ceo-review
```

## 使用示例

在同一项目中附上待审文件，再点名调用技能。

- “用 `$digital-ceo-review` 审核这份会议纪要，重点看个人建议有没有被写成会议决议，按原文给改法。”
- “用 `$digital-ceo-review` 从董事长视角评估这份汇报。给出能否上会的判断，标出最该改的页和需要补的证据。”

适用关键词包括 `会议纪要审核`、`董事长视角`、`汇报材料评估`、`上会预审`。随包案例使用通用场景，技能根据本次提供的材料形成判断。

[技能入口](SKILL.md) · [纪要审核规则](references/minutes-review.md) · [汇报评估规则](references/report-review.md)
