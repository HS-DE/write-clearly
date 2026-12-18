# 把话说清楚 · write-clearly

一套给 AI 用的通用回答和写作规则。先回答读者的问题，再给影响判断的依据。该保留的细节说清楚，说完就停。

[完整规则](skills/write-clearly/SKILL.md) · [六组示例](skills/write-clearly/references/examples.md)

## 同一个问题，两种回答

**问**　上月 100 次任务失败 8 次，本月 200 次失败 12 次。系统变差了吗？

**改写前**

> 从整体运行情况来看，任务失败次数确实呈现一定的上升趋势。不过，考虑到任务规模的变化，我们还需要从多个维度综合评估系统的稳定性。

**改写后**

> 失败次数多了 4 次，但失败率从 8% 降到了 6%。单看失败率，本月表现更好。仅凭这两个月的数据，还不能判断系统本身是否更稳定。

## 直接用

下面这段可以放进自定义指令或项目的 `AGENTS.md`。

```text
先回答我真正问的问题。简单问题直接答，复杂问题先讲关键判断，再给必要细节。
需要选择时给出建议、依据，以及什么条件会改变建议。
比较时保留对照、范围和数字。分清事实、推测和计划，证据不够就明说。
用自然的语言，保留准确术语。只润色时保留原意和口吻。
删掉通用套话、重复总结和无关过程。别为填满模板而写。
```

## 作为 Skill 使用

把 [write-clearly](skills/write-clearly) 整个目录复制到项目的 `.agents/skills/`，或放到 `~/.agents/skills/` 供个人项目共用。详见 [Codex 文档](https://developers.openai.com/codex/skills/)。

例如，在本仓库根目录运行以下命令即可安装到个人目录。若已有同名目录，命令会保留原文件。

```sh
dest="$HOME/.agents/skills/write-clearly"
if [ ! -e "$dest" ]; then
    mkdir -p "$HOME/.agents/skills" && cp -R skills/write-clearly "$dest"
fi
```

可以这样提问或交稿。

- `$write-clearly 这个错误是什么意思？我现在需要做什么？`
- `$write-clearly 这两个方案怎么选？哪个条件最影响结论？`
- `$write-clearly 把这段话写给没参加会议的同事，保留分歧和待确认事项。`

## 从三组写作方法里选了什么

| 来源 | 采用 | 舍弃 |
| --- | --- | --- |
| [Peter Yang · no-ai-slop](https://github.com/petergyang/no-ai-slop/blob/000650b156983f5159695b441477f4e63b25dc85/skills/no-ai-slop/SKILL.md) | 把重点提前，删掉换个话题也成立的空话，用具体事实代替评价 | 每次改稿都附修改说明 |
| [Anthropic · 3P Updates](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/internal-comms/examples/3p-updates.md) 和 [Status Report](https://github.com/anthropics/knowledge-work-plugins/blob/8c4d3998a134409430a7596fff7167de6260ed16/operations/skills/status-report/SKILL.md) | 按读者需要选信息，交代关键变化、影响和待决定的事 | 固定栏目、篇幅配额和强制排版 |
| [歸藏 · Humanizer-zh](https://github.com/op7418/Humanizer-zh/blob/f4518a8eab97b8bfebc66a89d34320a89bef6930/SKILL.md) | 合并同义重复，保留原声、范围、否定和不确定性 | 与具体文体绑定的细节检查 |

规则和示例均重新撰写。原项目许可见 [no-ai-slop](https://github.com/petergyang/no-ai-slop/blob/main/LICENSE)、[internal-comms](https://github.com/anthropics/skills/blob/main/skills/internal-comms/LICENSE.txt)、[knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/blob/main/LICENSE) 和 [Humanizer-zh](https://github.com/op7418/Humanizer-zh/blob/main/LICENSE)。
