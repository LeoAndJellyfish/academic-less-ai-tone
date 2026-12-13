# 论文结构与行文规范

供中英文学术论文（尤其方法、实验设计与结果分析章节）与研究报告的改写和审读使用。以下示例均为教学构造材料，实际润色与事实核对均以用户提供的原稿、数据和资料为准。

## 1. 先写目的，再写做法

方法、实验设计与结果分析段落应先点明研究目的、科学问题或检验动机，再引出具体实验配置、步骤与对应图表结果。避免段首直接报操作流水账，也避免直接以 `Table X reports...`、`In Table X, ...` 或“表X展示了……”开段。

常见过渡连接包括英文 `To this end, we...`、`Specifically, we...` 与中文“为此，我们……”、“具体而言，……”。

**教学构造示例（英文方法段）：**

> 原稿：Under the 5-minute window setting, we repeat inference twice at temperature 0.0 and five times at temperature 0.7 on the validation split.
>
> 修订：To evaluate whether the classifier produces consistent predictions across repeated runs and whether sampling variance reflects predictive uncertainty, we test repeated-measurement reliability on the validation split under the 5-minute window setting. To this end, we examine two decoding regimes, comparing two runs at temperature 0.0 for deterministic reproducibility and five runs at temperature 0.7 for uncertainty estimation.

**教学构造示例（英文结果段）：**

> 原稿：Table 2 reports accuracy on the 180 long sequences when comparing fixed head truncation against full-sequence pooling.
>
> 修订：To test whether truncating inputs omits discriminative signals near the end of long recordings, we compare fixed head truncation against full-sequence pooling on the 180 extended sequences (Table 2 and Fig. 3).

**保留边界：**引言末段概括本文结构或摘要首句点明核心发现时，依相应体裁与期刊惯例组织句序。

## 2. 一物一名，禁止近义词轮换

同一核心概念在全篇（包括章节标题、正文、表头、表注与图注）必须锁定唯一固定用词，严禁在同一所指上交替使用近义词（例如同一批样本轮换称为 `dataset / corpus / collection`，同一观察记录轮换称为 `sample / entry / item`，同一评测设置轮换称为 `evaluation setup / evaluation methodology / evaluation protocol`）。

若两个概念处于不同层级或确有细微区分，必须在首次出现时用一句话界定两者的包含关系或边界。用户提供指定术语表时优先严格遵守；未提供时，在内部先建立术语锁定表，再动笔改写。

**教学构造示例（术语锁定）：**

- 固定使用 `dataset` 指代完整数据集，`record` 指代单条观测记录，`evaluation setup` 指代评测设置；全文不再交替混用 `corpus`、`entry`、`collection` 或 `evaluation protocol`。

## 3. 短句直陈与简洁标点

坚持一句一意，英文叙述句长度宜控制在约 15–28 词（作实用参考，不作机械配额），中文叙述句同样避免多层从句嵌套。

正文叙述句中，避免用分号（`;`）、句中解释性冒号（`:`）或破折号（`---` / `—`）拼接多个独立分句；应拆分为主谓清楚、自然衔接的独立短句。

**保留边界：**文献引用、比值表示、正式数学或术语定义、公式与代码标识中结构必需的冒号和分号，以及用户明确约定的符号格式予以保留。

**教学构造示例（英文长句拆分）：**

> 原稿：We standardize sensor readings within each clinic to remove site bias; however, cross-site calibration still fails when sampling rates differ—especially for low-frequency telemetry streams: 1 Hz vs. 10 Hz.
>
> 修订：We standardize sensor readings within each clinic to remove site-specific scale bias. Cross-site calibration still degrades when sampling rates differ, particularly between 1 Hz and 10 Hz telemetry streams.

## 4. 拆解长括号

禁止在括号内塞入半句话、原因解释、样本排除说明或附录指引。凡承担独立说明任务的内容，一律拆成正文独立短句写明。

**保留范围：**括号仅用于简短缩写、符号绑定、文献引用和紧凑统计数值，例如 `(PCA)`、`(N = 420)`、`(p = 0.003)`。

**教学构造示例（长括号拆解）：**

> 原稿：Each clinic profile is encoded as structured summary features, denoted by `S` (an example feature vector together with unit conversion rules and multi-visit aggregation thresholds is provided in Appendix A, where incomplete baseline records are also excluded).
>
> 修订：Each clinic profile is encoded as structured summary features (`S`). Appendix A provides a complete example vector together with unit conversion rules and multi-visit aggregation thresholds. Records missing baseline measurements are excluded prior to aggregation.

## 5. 段落充实、跨节承接与总分点数严格一致

- **段落均衡充实：**避免仅有两三句话的干瘪导语段或碎片小段。同主题的过短段落应与相邻段落自然合并，或依据资料补足缺失的机制与逻辑链条；严禁为凑篇幅添加空洞套话。
- **跨节承上启下：**首次引入任何数据子集、划分集合或评测模块时，必须先定性说明其具体用途（例如哪组用于主对比、哪组用于诊断分析、哪组用于排除校准样本后的留出稳健性检验），并在下一节或下一小节开头承上启下（如 `Building on the diagnostic subset defined above, we next evaluate...`），不空降新名词。
- **总分计数一致：**总起句承诺的点数（如 `three robustness checks`、`四项消融实验`）必须与后文实际列举项数（`First / Second / Third`）以及对应表格或图表的分块数严格一致。

## 6. 多层级计数先讲清包含与加总关系

同一段落涉及多个颗粒度层级的计数（例如机构数、患者数与就诊记录数；项目数与子文件数）时，必须先交代最小评测或标注单元，再用明确算术关系讲清各层级的对应与加总（`a + b = total`），避免读者猜测包含关系。

**教学构造示例（多层级计数）：**

> 原稿：After cleaning, we evaluate 500 cases across 540 follow-up logs, including 30 multi-visit episodes.
>
> 修订：Each clinical case serves as the primary evaluation unit with one ground-truth severity label. After cleaning, the 500 cases correspond to 540 follow-up logs. Specifically, 470 single-visit cases account for one log each (470 logs), while 30 multi-visit cases contain two to three logs per case (70 logs, 470 + 70 = 540).

## 7. 正文去代码化

正文中不得直接出现 `round(0.25N)`、`clip(x, 0, 1)`、`flag_a == 0 & flag_b == 0` 等代码或伪代码式表达式。正文应使用通顺、准确的中英文学术 prose 说明其物理、统计或领域含义；精确取整算式、边界条件与实现细则统一放入正式公式或附录。

**保留边界：**方法中已规范定义的数学符号、变量名与正式算法块中的伪代码按各自位置功能保留。

**教学构造示例（去代码化）：**

> 原稿：We sample windows by taking frame `1`, `round(0.25L)`, `round(0.60L)`, and `L`, and retain samples satisfying `qc_pass == 1 & missing_ratio < 0.05`.
>
> 修订：We sample the first frame, the frames nearest one-quarter and three-fifths of the sequence length, and the final frame. We retain sequences that pass quality control and have less than five percent missing observations, with exact indexing bounds detailed in Appendix B.

## 8. 论文交稿前七项速查清单

中英文论文改稿完成后，依此清单逐项复核；其中 `scripts/claim_preflight.py` 与 `scripts/measure_body.py` 仅用于中文修订正文，英文论文按本表及[主张核对与信息保全](evidence-and-preservation.md)逐项人工核验：

1. **目的先行：**每段方法、实验或结果段落是否先说明研究目的或检验动机，且未直接以流水账或 `Table X reports...` 开段。
2. **一物一名：**核心概念跨标题、正文、表头与图注是否锁定唯一名称，无同指近义词轮换。
3. **短句与标点：**长复合句是否拆分，正文叙述句是否消除不必要的分号、解释性冒号与破折号。
4. **长括号拆解：**括号内是否只剩简短缩写、符号绑定、引文或紧凑统计量，无解释句与附录指引残留。
5. **段落实质与总分一致：**碎片小段是否已合并或补足逻辑；新引入子集是否先定性且跨节承接；总起点数与分项及图表分块是否完全相等。
6. **层级加总清晰：**多层级的最小单元、包含关系与精确加总等式是否已在正文交代。
7. **正文去代码化：**正文叙述是否已改写为自然学术语言，仅将精确取整与边界公式留给正式公式或附录。
