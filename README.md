# 持久化人机与多部门多智能体协同的跨学科抗熵增与防偏移架构研究

*An Interdisciplinary Architecture for Entropy Resistance and Drift Prevention in Persistent Human–Multi-Agent and Cross-Departmental Collaboration*

**MOSS Research**　·　[hi@moss.online](mailto:hi@moss.online)　·　技术报告 2.0.0　·　[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)　·　DOI [10.5281/zenodo.25633006](https://doi.org/10.5281/zenodo.25633006)

## 为什么要回查没有唤醒模型的巡检？

在 [正文](paper.source.md) 表 13 的 20,800 次静默巡检中，1,303 次已经告警。若只阅读模型收到的通知，就看不到这些告警，也无法判断系统的冷却规则是否恰当。这是报告讨论的一个具体问题。类似地，审查退回可能缘于版本变化，任务超时也可能发生在执行已经开始之后。

本文结合叙述性综述、架构建模和单站点纵向观察，研究多智能体跨部门交接中的信息损失、验证失误与监督负荷。部署案例 S 取自 MOSS Research 自有的内部生产运维环境，记录经脱敏处理。观察期跨 44 个日历日。按归档文本编码，391 份审查报告中有 113 份归为退回或停审。15 个日历日内，23,609 次实际巡检中有 88.10% 未记录模型唤醒。149 条决策记录显示，后期登记事项中常规内部事务占比较低。同期任务构成和治理措施均有变化，分期差异无法识别单项措施的因果效应。

- **推导与反例**　§3.1 解释了为什么摘要丢失信息后，最优分类错误率仍可能保持在 30%。§6.4 用两层检查说明相关性怎样改变联合漏检率。
- **工程证据**　§5.5 的表 5 只描述公开发行版。§8 的表 9 至表 11 区分契约、建议与本地参数。
- **案例与验证**　§9 的表 12 至表 14 分列审查、巡检与故障处置。§10.2 的表 15 给出三项待检验的方案。报告数、检查次数和决策条目数分别计量。

## 文件与引用

- [论文正文](paper.source.md)含中英文摘要、12 章、2 个附录、15 张表和 6 幅流程图。建议使用支持脚注、数学公式与 Mermaid 的 Markdown 阅读器。
- [推荐引文](CITATION.cff)给出报告的机器可读引文。[参考书目](references.bib)对应正文 72 个引文编号。[报告元数据](zenodo-metadata.json)含双语简介和单列的研究声明。
- [许可说明](LICENSE)适用于本仓原创文字与图表。引用或改编时请署名、附许可链接并标明修改。第三方材料的权利归各自权利人。

MOSS Research（2026）。《持久化人机与多部门多智能体协同的跨学科抗熵增与防偏移架构研究》。技术报告，2.0.0 版。DOI：[10.5281/zenodo.25633006](https://doi.org/10.5281/zenodo.25633006)（Zenodo 永久归档：[https://zenodo.org/records/25633006](https://zenodo.org/records/25633006)）。

表内计数可供复算。原始运行记录和内部提取程序不公开，读者无法据此逐条重做文本分类。

## 人类主责与 AI 辅助声明

MOSS Research 的人类负责人决定研究选题、系统运行方案和最终架构，对全文及发表决定承担全部学术责任。多模型生成式 AI 工具辅助了文献核查、书目整理、提取与校验程序编写、离线统计复算、案例编码、中英文起草与润色、图表编排和元数据整理。AI 工具不列为作者或贡献者。发表前，全部论断与数据均须经过内部独立交叉复核，由未参与初稿撰写与统计生成的成员独立重跑校验，并逐项核对论据。此程序属于团队内部质量控制，不代表外部同行评审。

---

## English guide

Of the 20,800 checks with no recorded model wake-up, 1,303 raised an alert. Looking only at notifications received by agents would miss these checks. Table 13 shows how to identify the subset that needs a closer look.

This report combines a narrative review, architectural modeling and a longitudinal study of information loss, verification errors and oversight in multi-agent handoffs across departments. Case S uses de-identified records from the internal production operations of MOSS Research over 44 calendar days. Text-based coding classified 113 of 391 review reports as rejections or procedural stops. Over 15 calendar days, 88.10% of 23,609 checks had no recorded model wake-up. Among 149 decision entries, routine internal matters accounted for a smaller share in the later period. Concurrent changes in workload and governance preclude causal attribution to any single intervention.

Read the [manuscript](paper.source.md) for the information-loss example in §3.1 and the joint miss model in §6.4. Table 5 documents the defaults in publicly available source code. Tables 12–14 describe review outcomes, monitoring and incident responses in Deployment Case S. Table 15 sets out the proposed tests. Aggregate counts support arithmetic checks. Private records and executable scripts are excluded.

**Citation**　MOSS Research (2026). *An Interdisciplinary Architecture for Entropy Resistance and Drift Prevention in Persistent Human–Multi-Agent and Cross-Departmental Collaboration*. Technical report, version 2.0.0. DOI: [10.5281/zenodo.25633006](https://doi.org/10.5281/zenodo.25633006) ([Zenodo record](https://zenodo.org/records/25633006)). See [CITATION.cff](CITATION.cff) for the original title and [references.bib](references.bib) for cited works.

The [report metadata](zenodo-metadata.json) includes the bilingual summary and a separate disclosure. The [license](LICENSE) covers original material under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the creator, link to the license and indicate changes. Third-party rights remain with their respective holders.

### Human responsibility and AI assistance

The human lead at MOSS Research chose the research question, made operational decisions and finalized the architecture, and takes full scholarly responsibility for the report and its publication. Multiple generative AI models assisted with checking sources, preparing references, writing extraction and validation code, recalculating statistics offline, coding cases, drafting and editing in Chinese and English, and preparing figures, tables and metadata. AI tools are not credited as authors or contributors. Before publication, team members who neither drafted the manuscript nor produced the statistics must independently rerun the checks and verify the evidence for all claims and data. This internal review does not constitute external peer review.
