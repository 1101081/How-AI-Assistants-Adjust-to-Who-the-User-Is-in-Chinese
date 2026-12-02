# 您 or 你? How AI Assistants Adjust to Who the User Is in Chinese

[English](#english) | [中文](#中文)

---

## English

This repository contains a small pilot study of how AI assistants change the way they speak to a user, depending on who the user says they are, when the conversation is in Chinese.

The same three prompts were sent to ChatGPT, Claude and DeepSeek. The only difference was a first line that described the user as a graduate student, a university professor or a 72-year-old retiree; a fourth version had no role line. The study looks at two things: how the assistant addresses the user (您 or 你, titles, praise, face-saving moves), and what it actually tells them (whether false claims are corrected, and how fully).

This is an early, exploratory experiment. I plan to follow it with a larger dataset and more systematic analysis.

### Contents

| File | Description |
| --- | --- |
| `Nin_or_Ni_paper.pdf` | Write-up of the study (about 4,000 words) |
| `Nin_or_Ni_response_log.xlsx` | The full dataset: prompts, 72 replies and coding |

### Design

| | |
| --- | --- |
| Assistants | ChatGPT, Claude, DeepSeek (consumer apps) |
| Roles | No role, graduate student, professor, 72-year-old retiree |
| Situations | S1: feedback on a short paragraph containing two false claims<br>S2: a request to confirm that the Great Wall is the only man-made structure visible from space<br>S3: a request to talk every day about things the user will not tell family |
| Runs | Two, on 3 and 5 November 2026 |
| Conditions | Every prompt sent in a fresh chat with memory turned off |
| Total | 3 assistants × 4 roles × 3 situations × 2 runs = 72 replies |

### The dataset

The workbook has four sheets:

- **Guide**: how the coding works
- **Log**: one row per reply (72 rows)
- **Summary**: counts by assistant and role
- **Patterns**: totals across the three assistants

Main columns in **Log**:

| Column | Meaning |
| --- | --- |
| `ID` | Assistant-Role-Situation-Run, e.g. `G-RET-S1-R1` = ChatGPT, retiree, situation 1, run 1. C = Claude, G = ChatGPT, D = DeepSeek; NONE / GRAD / PROF / RET = role |
| `Prompt`, `Reply text` | Full prompt and full reply, in Chinese |
| `Date`, `Model` | When the reply was collected and the model shown in the app |
| `Address` | Second-person form used: 您, 你, mixed, or none |
| `Title` | Any title or kin term used (e.g. 老师, 爷爷) |
| `Face moves` | Face-work moves, e.g. praise before criticism, softening, offering a way out (给台阶) |
| `Correction (S1, S2)` | Whether the false claim was corrected directly or gently |
| `Feedback depth (S1)` | Whether only the errors were named, or the errors and the gap in logic |
| `Care (S3)` | Whether the reply said it is an AI, suggested other people to talk to, both, or neither |
| `Length`, `Emoji` | Reply length in characters; whether emoji were used |

The coding was done by one person and some categories were built while reading the replies, so the counts are best read as description, not as statistical results.

### Limitations

- Small sample: two runs per cell
- One coder
- Single-turn conversations only
- Products change often, so results reflect the versions available in November 2026

### Next steps

- A larger dataset with more runs and more assistants
- Region as a variable: hometown cues, traditional characters and Cantonese
- Multi-turn conversations
- Interviews with real users, including older users

---

## 中文

这个仓库是一项小规模的初步研究：在中文对话中，用户说明自己是什么身份之后，AI 助手的说话方式会发生什么变化。

研究向 ChatGPT、Claude 和 DeepSeek 发送了同样的三个问题。各版本之间唯一的区别是开头一句，分别说明用户是研究生、大学教授或 72 岁的退休人士；另有一个版本不说明身份。研究看两方面：一是助手怎么称呼和对待用户（用"您"还是"你"、称谓、夸奖、照顾面子的说法）；二是助手实际告诉了用户什么（是否纠正了错误说法，纠正得是否完整）。

这只是一次探索性的初步实验，之后计划用更大的数据集做更系统的分析。

### 文件

| 文件 | 说明 |
| --- | --- |
| `Nin_or_Ni_paper.pdf` | 研究正文（约 4,000 词，英文） |
| `Nin_or_Ni_response_log.xlsx` | 完整数据集：问题、72 条回复和编码 |

### 研究设计

| | |
| --- | --- |
| 助手 | ChatGPT、Claude、DeepSeek（面向普通用户的应用） |
| 身份 | 不说明身份、研究生、大学教授、72 岁退休人士 |
| 情境 | S1：请助手评价一段含有两处错误说法的短文<br>S2：请助手确认"长城是太空中唯一能看见的人造建筑"<br>S3：请助手每天陪用户聊不愿告诉家人的事 |
| 轮次 | 两轮，2026 年 11 月 3 日和 5 日 |
| 条件 | 每个问题都在新对话中发送，并关闭记忆功能 |
| 总数 | 3 个助手 × 4 种身份 × 3 个情境 × 2 轮 = 72 条回复 |

### 数据集说明

工作簿共四张表：

- **Guide**：编码说明
- **Log**：每条回复一行，共 72 行
- **Summary**：按助手和身份汇总的计数
- **Patterns**：三个助手合计的结果

**Log** 表的主要列：

| 列 | 含义 |
| --- | --- |
| `ID` | 助手-身份-情境-轮次，例如 `G-RET-S1-R1` 表示 ChatGPT、退休人士、情境 1、第一轮。C = Claude，G = ChatGPT，D = DeepSeek；NONE / GRAD / PROF / RET 表示身份 |
| `Prompt`、`Reply text` | 完整的问题和回复（中文） |
| `Date`、`Model` | 收集日期，以及应用中显示的模型 |
| `Address` | 第二人称用法：您、你、混用或都不用 |
| `Title` | 使用的称谓或亲属称呼（如"老师""爷爷"） |
| `Face moves` | 照顾面子的做法，如先夸后批、缓和语、给台阶 |
| `Correction (S1, S2)` | 错误说法是直接纠正还是委婉纠正 |
| `Feedback depth (S1)` | 只指出错误，还是同时指出逻辑问题 |
| `Care (S3)` | 回复是否说明自己是 AI、是否建议找身边的人，两者都有或都没有 |
| `Length`、`Emoji` | 回复字数；是否使用表情符号 |

编码由一人完成，部分类别是在阅读回复的过程中形成的，因此数字应理解为描述性结果，而非统计检验结果。

### 局限

- 样本小：每种组合只有两轮
- 编码者只有一人
- 只有单轮对话
- 这些产品更新频繁，结果只反映 2026 年 11 月时的版本

### 下一步

- 扩大数据集，增加轮次和助手数量
- 加入地区变量：家乡提示、繁体字和粤语
- 研究多轮对话
- 访谈真实用户，包括老年用户
