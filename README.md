# academic-less-ai-tone

中英文学术润色技能，适用于中英文学术论文、研究报告、学术讲座逐字稿及配套幻灯片。当前版本为 **V27（2026-12-13）**。

一次调用完成事实与论证核对、完整句群改写、语气审读和交付核验。默认交付可直接使用的正文或实际修改的文件。规则和示例随包提供，写作润色无需另行调用风格技能。

## 使用

提供原稿、用途与可核实资料，指定`$academic-less-ai-tone`。已有读者、语种（中文或英文）、人称、篇幅、提纲和讲者样稿直接采用。

> 请使用 $academic-less-ai-tone 润色这段英文论文方法与结果分析。每段先说明研究目的再写具体做法，统一核心术语，拆分过长复合句与长括号并去掉代码式表达，保留全部实验数值与统计结论。

> 请使用 $academic-less-ai-tone 润色这份面向社科研究生的讲座逐字稿及配套slides。核对数字、方法和结论，沿用现有提纲，采用正式、专业且可朗读的表述，保留解释深度，实际更新标题和全部相关正文并核验对应关系。

> 请使用 $academic-less-ai-tone 润色论文讨论段。所附事实卡为本次依据；保留引文、作者解释、比较基准与必要限定，交付完整修订正文。

清楚自然的原句少改。专业术语、真实争论、操作定义、自然设问和直接引语按其功能保留。用户指定的禁用句式与编辑范围优先执行。

## V27更新

- **支持中英文学术论文：**扩展主流程至中英文论文方法、实验与结果分析段落，明确原有中文润色与讲述规则全部保留。
- **七项通用结构与行文规则：**新增先写目的再写做法、全篇一物一名（跨标题、正文、表头与图注锁定）、短句直陈与简洁叙述标点、拆解长括号、段落充实与跨节承接及总分点数一致、多层级计数先交代最小单元与精确加总、正文去代码化。
- **结构必需标点与符号保留：**保留引用、比值、正式定义、数学变量与公式中的必要标点，按语境平衡执行。
- **新增参考页：**加入[论文结构与行文规范](references/paper-structure-and-prose.md)（含中英文教学构造对照示例与交稿速查清单）；`references/lecture-and-slides.md`、`references/retained-rewrite-examples.md`、`references/task-fit-style-examples.md` 与两个 Python 脚本保持 V26 原字节。

## 安装与升级

使用与目标版本一致的ZIP，校验SHA-256后，将其中`academic-less-ai-tone`目录安装到助手的技能目录。升级前备份现有同名目录。一个发现路径保留一份当前版本，历史备份另存。下载附件及版本说明见[V27发布页](https://github.com/LeoAndJellyfish/academic-less-ai-tone/releases/tag/v27)；历史版本见[GitHub Releases](https://github.com/LeoAndJellyfish/academic-less-ai-tone/releases)。

Codex可使用`~/.agents/skills/academic-less-ai-tone`或其配置的`$CODEX_HOME/skills/academic-less-ai-tone`。入口为[SKILL.md](SKILL.md)。新安装的技能通常在下一轮对话加载。

## 文件与核验

- [论文结构与行文规范](references/paper-structure-and-prose.md)：中英文论文的七项结构与行文规则及对照示范。
- [术语与作用关系](references/terminology-and-relations.md)：专业称谓、数值角色、条件与句群展开。
- [主张核对与信息保全](references/evidence-and-preservation.md)：对象、数值、比较方向、范围与引文。
- [讲述与幻灯片](references/lecture-and-slides.md)：口头语气、技术解释、配套文件与时长。
- [成稿表达审读](references/final-style-review.md)：第二遍完整段落审读及保留条件。
- [句群示例](references/retained-rewrite-examples.md)、[任务适配示例](references/task-fit-style-examples.md)：具体删改与保留情境。
- [研究与验证记录](references/research-basis.md)：版本、方法、已完成检查及适用范围。

两个Python辅助脚本沿用V23，使用标准库，面向中文修订正文。`scripts/claim_preflight.py`帮助定位来源外候选和信息遗漏；编辑者根据完整语句与资料裁决。`scripts/measure_body.py`按明确区间统计修订正文汉字数。英文稿件按[论文结构与行文规范](references/paper-structure-and-prose.md)与[主张核对与信息保全](references/evidence-and-preservation.md)中的同一核对清单人工审查。

```json
{
  "source": "研究记录：甲组20人，乙组18人；两组分别完成同一任务。",
  "draft": "研究比较了两组受试者。",
  "revision": "研究比较了甲组20人与乙组18人在同一任务中的表现。"
}
```

```bash
python scripts/claim_preflight.py --input input.json --strict
python scripts/measure_body.py --input input.json --min 10 --max 80
```

脚本输出候选信息，逐项裁决后再确认正文。V27执行技能结构与全部相对引用检查、无私有词检查、5个沿用文件与V26原字节一致核验、16项预检脚本回归、4项篇幅检查、12项核心文件散列及安装ZIP一致性核验。六项中英文教学构造编辑任务由本次编辑者执行并自检；本轮新增真人评分、独立评审及V26/V27效果对照均为0。验证范围见研究记录。

## 历史开发结果

各项结果按对应版本解释。

## V26更新

- 补足影响理解的术语中心词，保留规范缩写与通行名称。
- 分别核对调节参数、判定阈值与评价指标，保存条件、方向、主次层级及计划状态。
- 依据说明任务恢复句间联系与必要解释；句长、括号和被动结构按实际功能取舍，清楚原句可保留。
- 正文、公式、图注与表格联合核对，精简内容对应用户授权。
- 新增[术语与作用关系](references/terminology-and-relations.md)参考页；两个辅助脚本保持V25原字节。

V26执行技能结构与引用检查、14项既有预检回归、3项篇幅检查、包内散列及安装一致性核验；六项构造编辑任务由编辑者自检，新增真人评分、独立评审及版本对照均为0。

## V25更新

- 分别审查专业语域与解释是否清楚，依听众基础展开概念和机制，保留完整、可朗读的学术讲述。
- 章节名称、页标题及正文采用一致的专业术语；规范缩写按需定义，模型与产品的通行名称依资料保留。
- 讲稿与幻灯片同步润色覆盖全部相关正文，并核对可编辑来源、导出文件、页序和现场提示。
- 依据语境处理生造比喻、刻意碎句及模板化概括；有效设问、引语和适合受众的解释继续保留。
- 区分资料摘要与唯一可靠来源，逐项保全作者确认的方法、字段依据及用户指定内容。

V24的事实核对、完整句群改写及交付流程继续保留。两个辅助脚本沿用原有字节，润色规则无需调用其他风格技能。

脚本输出候选信息，逐项裁决后再确认正文。V25开发先以四项相同构造任务比较V24与初候选，两名独立AI评审均评为每版3/4项通过，均发现一项操作依据遗漏。规则据此修订，最终候选另作六项实际编辑检查，其中四项为已见回归、两项为新增构造任务，两名独立AI评审均评为6/6项通过。实际真人评分为0；评价条件、失败及范围见研究记录。



## V21 开发评估

最终多领域复测采用六个来源，每个来源重复两次，比较 V21、无技能、lieflat 与 humanizer 四种条件，共 48 份终稿。两名独立 AI 辅助评审按预设量表评分。主要终点要求信息保真、保留句群改写、推断边界、格式及实测篇幅均达标；严格终点增加段落连贯性和具体表达评分。

| 条件 | 两评审共同主要通过 | 两评审共同严格通过 |
| --- | ---: | ---: |
| V21 | 10/12 | 10/12 |
| 无技能 | 8/12 | 6/12 |
| lieflat | 8/12 | 8/12 |
| humanizer | 4/12 | 4/12 |

解盲后的较宽指代恢复口径下，无技能组主要通过为 10/12，与 V21 相同；严格通过为 8/12。此项为事后敏感性分析。测试使用构造稿和固定事实卡，独立来源数为六，实际真人评分为零；结果用于说明开发过程中的具体表现。原始受限材料与本地评分包未收入仓库。

## 版本与文件

当前技能文件的 SHA-256 见 [`SHA256SUMS`](SHA256SUMS)，V27安装包及校验清单见[V27发布页](https://github.com/LeoAndJellyfish/academic-less-ai-tone/releases/tag/v27)，历史版本按 GitHub Releases 的标签提供。历史版本保留在 [v26 标签](https://github.com/LeoAndJellyfish/academic-less-ai-tone/tree/v26)、[v25 标签](https://github.com/LeoAndJellyfish/academic-less-ai-tone/tree/v25)、[v24 标签](https://github.com/LeoAndJellyfish/academic-less-ai-tone/tree/v24)、[v23 标签](https://github.com/LeoAndJellyfish/academic-less-ai-tone/tree/v23)、[v22 标签](https://github.com/LeoAndJellyfish/academic-less-ai-tone/tree/v22)、[v21 标签](https://github.com/LeoAndJellyfish/academic-less-ai-tone/tree/v21)及各自的发布附件中。`references/research-basis.md` 的历史记录按当时版本解释，外部技能的研究记录按文档名称索引。

代码和原创文档按 [MIT License](LICENSE) 发布。引用或复用外部研究资料时，遵守其各自的许可与引文要求。
