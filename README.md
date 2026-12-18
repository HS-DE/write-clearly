# Bio Report Writer · 生信与虚拟细胞汇报

把分析笔记写成项目负责人能快速判断、同行能核对的中文汇报。适合生信质控周报、组会图注、虚拟细胞模型评估和简短技术答复。

[写作规则](skills/bio-report-writer/SKILL.md) · [四组虚构示例](skills/bio-report-writer/references/examples.md)

## 两个分数，能不能选模型？

**原始笔记（虚构）**

> 周五决定是否换模型。A 在随机划分的测试集上 Pearson r 为 0.72，B 在未见供体上为 0.68。两者没有同条件结果。团队开了三次讨论会，评估工作整体推进顺利。

**给项目负责人的版本**

> 建议暂缓切换模型。A 的 0.72 来自随机划分，B 的 0.68 来自训练时未见的供体。测试条件不同，这两个相关系数不足以判断谁更好。

这里删掉了会议次数，留下了两种测试条件。漏掉后者，读者很容易把分数差当成模型能力差。

## 怎么用

在 Codex 项目中，将 [bio-report-writer](skills/bio-report-writer) 整个目录放进项目的 `.agents/skills/`。若希望多个项目共用，可放在 `~/.agents/skills/`。任选一处即可，详见 [Codex 文档](https://developers.openai.com/codex/skills/)。

下载本仓库后，在仓库根目录运行以下命令即可为当前用户安装。若有同名目录则保留原目录。

```sh
dest="$HOME/.agents/skills/bio-report-writer"
if [ ! -e "$dest" ]; then
    mkdir -p "$HOME/.agents/skills" && cp -R skills/bio-report-writer "$dest"
fi
```

在下面的指令后附上笔记即可。普通对话中也能用这段提示词，去掉开头的 `$bio-report-writer` 即可。

```text
$bio-report-writer 把以下笔记写成给项目负责人的周报，控制在一分钟内读完。
第一句写最影响判断的结果或阻碍。保留关键数字、比较条件和限制。
有待决定的事就写清楚。缺少依据时说明还不能判断什么。
只给成稿。
```

### 其他用法

- `$bio-report-writer 把这页单细胞质控结果改成一句组会标题和两句图注。`
- `$bio-report-writer 给算法组写模型对比摘要，保留基线、测试集划分和表现变差的分组。`
- `$bio-report-writer 只润色这段讨论，保留假设、否定和引用，不缩成摘要。`

此 Skill 只整理已有材料，不运行分析或训练。示例不含真实项目数据，数字也不代表推荐阈值。

## 规则从哪里来

本项目独立撰写了中文规则和示例。下表列出取舍和所参考的原文版本。

| 来源 | 采用的做法 | 针对科研汇报的调整 |
| --- | --- | --- |
| [Peter Yang · no-ai-slop](https://github.com/petergyang/no-ai-slop/blob/000650b156983f5159695b441477f4e63b25dc85/skills/no-ai-slop/SKILL.md) | 检查一句话能否原样套用到别的项目 | 用具体对照和结果替换空话。缺证据就说明缺口。 |
| [Anthropic · 3P Updates](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/internal-comms/examples/3p-updates.md)、[Status Report](https://github.com/anthropics/knowledge-work-plugins/blob/8c4d3998a134409430a7596fff7167de6260ed16/operations/skills/status-report/SKILL.md) | 简写进展、计划和阻碍，提前交代要决定的事 | 按读者取舍，省去没有内容的栏目，不强制填满表格。 |
| [歸藏 · Humanizer-zh](https://github.com/op7418/Humanizer-zh/blob/f4518a8eab97b8bfebc66a89d34320a89bef6930/SKILL.md) | 合并重复表达，保留语气、条件和事实 | 区分供体与细胞、未检测与未通过、预测与实测。 |

原项目许可见 [no-ai-slop](https://github.com/petergyang/no-ai-slop/blob/main/LICENSE)、[internal-comms](https://github.com/anthropics/skills/blob/main/skills/internal-comms/LICENSE.txt)、[knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/blob/main/LICENSE) 和 [Humanizer-zh](https://github.com/op7418/Humanizer-zh/blob/main/LICENSE)。
