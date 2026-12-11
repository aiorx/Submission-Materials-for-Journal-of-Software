# HybridSense · WildDeclCode

[简体中文](#简体中文) | [English](#english)

---

## 简体中文

**《软件学报》投稿配套材料**

《HybridSense：一种面向真实环境下的混合作者代码的检测框架》

作者信息已匿名处理。

[English](#english) · [数据与标签](#数据与标签) · [实验材料](#实验材料) · [主结果](#主结果) · [核验与复跑](#核验与复跑)

本仓库提供 WildDeclCode 代码语料、HybridSense 实验实现与已保存的结果，以及三类基线的评估输出。研究任务是在**文件级**判断开源代码是否含有 AI 贡献；正类文件可能同时包含人工编写和 AI 生成的内容。

| 论文报告的数据规模 | 两阶段去偏后的评估语料 | HybridSense（LightGBM）主结果（表 6） |
| --- | --- | --- |
| WildDeclCode：11,258 个源文件（ProgF 主评估集 8,944 个文件，覆盖 6 种语言） | 7,062 个文件（保留 79.0%） | 六语言平均 AUC **97.02%**，平均 ACC **90.80%**（去偏后 **96.88%** / **90.67%**） |

### 数据与标签

WildDeclCode 的构建流程与标注判例见论文图 1、图 2。正类由开发者的 AI 自声明定位，并经双标注者独立核验；整体标注者间一致性 Cohen's κ 为 **0.863**。人工对照来自最后一次提交早于 2021 年 6 月的仓库，按语言和规模匹配。论文中的文件级子集 **ProgF** 包含 4,472 对文件（8,944 个文件），构成基线评估、分类器选型与主实验（表 4–表 6、图 4–图 5）的评估集；经论文表 1 的两阶段去偏后保留 7,062 个文件（3,401 个正类与 3,661 个人工文件，比例 48.2:51.8），用于消融实验、时间捷径检验及误分类案例分析（表 7–表 8、图 6–图 7）。实验前移除了 ProgF 的 AI 自声明，避免检测器直接利用声明文字。

| 仓库中的语料 | 内容与用途 |
| --- | --- |
| [WildDeclCode](WildDeclCode/) | 顶层的 [AI 贡献语料](WildDeclCode/ai_generated_code/)和[人工语料](WildDeclCode/human_written_code/)包含 `progf/` 和 `funcf/`。`ai_generated_code` 是正类的目录名，不表示整份文件均由 AI 编写。 |
| [Time Factor Removal - Stage 1](WildDeclCode/Time%20Factor%20Removal%20-%20Stage%201/) | 语法规范化快照：按论文表 1 阶段一规则统一编码、行尾和文件头，并改写选定的较新语法。当前快照含 4,469 个正类文件和 4,380 个人工文件。 |
| [Time Factor Removal - Stage 2](WildDeclCode/Time%20Factor%20Removal%20-%20Stage%202/) | 在阶段一基础上，按论文表 1 阶段二规则移除命中依赖、语言特性或残留版权年份清单的文件。当前快照含 3,401 个正类文件和 3,661 个人工文件（共 7,062 个文件）。 |

论文按研究定义统计评估样本，仓库文件数按实际目录统计。顶层语料、阶段一和阶段二是不同版本，不应合并计数。阶段一改写服务于静态特征分析，不保证改写前后的运行语义完全等价。

### 实验材料

HybridSense 的整体框架见论文图 3，融合 **LSF**（传统词法与句法特征）、**HML**（人类微观习惯与编程语言特定特征，选取定义见表 2）和 **DSE**（基于 CodeBERTa 的深度语义特征）。论文按表 3 的固定超参数设置比较了随机森林（RF）、LightGBM 和 HistGB，最终选择单一 LightGBM 分类器。

| 论文中的实验与图表 | 对应材料 | 可查阅内容 |
| --- | --- | --- |
| RQ1 · 基线对比（表 4、图 4） | [传统特征](Traditional%20Feature-based/) · [预训练模型](Pre-trained%20Model-based/) · [困惑度](Perplexity/) | C（Bukhari）和 Python（Idialu）的传统特征报告、GPTSniffer（按 MD5 去重后 8,565 个文件）的逐语言结果，以及 6 个代码大模型在 8 种困惑度度量上的输出（最优 AUC 分布对应图 4）。 |
| RQ2 · 分类器选型与 HybridSense 主结果（表 5、表 6、图 5） | [顶层 ProgF 语料](WildDeclCode/) · [Final Results](HybridSense/Final%20Results/) · [单一分类器结果](HybridSense/Single%20machine%20learning%20method%20Result/) | 论文表 5、表 6 与图 5 均基于去偏前完整 `ProgF`（8,944 个文件）；仓库 `Final Results` 与单一分类器目录归档的是实验脚本与两阶段去偏后（7,062 个文件）的运行报告。 |
| RQ3 · 特征模块消融（表 7、图 6） | [阶段二结果](HybridSense/Time%20Factor%20Removal%20-%20Stage%202%20Result/) · [Final Results](HybridSense/Final%20Results/) · [阶段一结果](HybridSense/Time%20Factor%20Removal%20-%20Stage%201%20Result/) | 表 7 与图 6 在去偏语料（7,062 个文件）上采用单一 LightGBM 评估各模块组合（`LSF`、`DSE`、`HML`）；完整组合 `LSF+DSE+HML` 的 LightGBM 报告保存在 `Final Results` 中，阶段目录另存有部分集成实验。 |
| RQ4 · 时间捷径检验与误分类分析（表 1、表 8、图 7） | [语料快照](WildDeclCode/) · [Final Results](HybridSense/Final%20Results/) · [阶段二结果](HybridSense/Time%20Factor%20Removal%20-%20Stage%202%20Result/) | 表 8 对比去偏前（8,944 个文件）与去偏后（7,062 个文件）结果；`Final Results` 各语言下的报告与 `bad_cases.csv` 对应表 8“去偏后”列及图 7 的 623 个误分类样本（302 个 FP、321 个 FN）。 |

### 主结果

下表对齐论文**表 6**（及**图 5**），均在完整的 **ProgF（8,944 个文件）**上评估，单位为百分比（%），各语言在平均值中等权。AUC 指 ROC 曲线下面积，ACC 指十折交叉验证平均准确率；括号内 `↑` 与 `↓` 表示 HybridSense 相对各语言最优基线（表 4 各基线最高分）的绝对百分点变化。

| 语言 | HybridSense AUC | HybridSense ACC | 最优基线 AUC | 最优基线 ACC |
| --- | ---: | ---: | ---: | ---: |
| C | 96.15 (↑6.89) | 88.96 (↑9.06) | 89.26 | 79.90 |
| C++ | 96.32 (↑11.92) | 90.00 (↑14.04) | 84.40 | 75.96 |
| Java | 96.96 (↑0.95) | 90.74 (↑1.21) | 96.01 | 89.53 |
| Python | 96.64 (↑0.24) | 90.03 (↑0.07) | 96.40 | 89.96 |
| JavaScript | 97.44 (↓0.09) | 91.26 (↑1.00) | 97.53 | 90.26 |
| TypeScript | 98.59 (↓0.23) | 93.80 (↓2.22) | 98.82 | 96.02 |
| **平均** | **97.02 (↑3.28)** | **90.80 (↑3.86)** | **93.74** | **86.94** |

作为基线与选型背景：论文**表 4** 报告 GPTSniffer 的六语言平均 AUC/ACC 为 **93.42%/86.55%**（HybridSense 较其分别高出 **3.60** 与 **4.25** 个百分点），传统特征基线 Idialu（Python）为 **90.98%/83.06%**、Bukhari（C）为 **89.26%/79.90%**，困惑度方法为 **82.48%/68.76%**；论文**表 5** 在完整 ProgF 上的候选分类器选型结果为 LightGBM **97.02%/90.80%**、HistGB **96.90%/90.52%**、RF **95.06%/88.32%**，三者均高于最优基线均值（93.74%/86.94%）。

#### 时间去偏与模块消融对照（表 7、表 8、图 6、图 7）

下表对齐论文**表 8**（去偏前 vs 两阶段去偏后），其中“去偏后（7,062 个文件）”列同时对应论文**表 7** 的完整特征组合 `LSF+DSE+HML`（LightGBM）及仓库 [`Final Results`](HybridSense/Final%20Results/) 中已保存的逐语言归档报告：

| 语言 | 去偏前（8,944 个文件）AUC/ACC | 去偏后（7,062 个文件）AUC/ACC | ΔAUC | ΔACC | 去偏后归档报告 |
| --- | ---: | ---: | ---: | ---: | --- |
| C | 96.15 / 88.96 | 95.88 / 89.02 | −0.27 | +0.06 | [C](HybridSense/Final%20Results/C/results_c/experiment_report.txt) |
| C++ | 96.32 / 90.00 | 96.40 / 89.15 | +0.08 | −0.85 | [C++](HybridSense/Final%20Results/CPP/results_cpp/experiment_report.txt) |
| Java | 96.96 / 90.74 | 97.43 / 91.67 | +0.47 | +0.93 | [Java](HybridSense/Final%20Results/Java/results_java/experiment_report.txt) |
| Python | 96.64 / 90.03 | 96.35 / 89.07 | −0.29 | −0.96 | [Python](HybridSense/Final%20Results/Py/results_python/experiment_report.txt) |
| JavaScript | 97.44 / 91.26 | 97.01 / 91.56 | −0.43 | +0.30 | [JavaScript](HybridSense/Final%20Results/Js/results_js/experiment_report.txt) |
| TypeScript | 98.59 / 93.80 | 98.22 / 93.55 | −0.37 | −0.25 | [TypeScript](HybridSense/Final%20Results/Ts/results_ts/experiment_report.txt) |
| **平均** | **97.02 / 90.80** | **96.88 / 90.67** | **−0.14** | **−0.13** | — |

论文**表 7**（及**图 6**）在去偏后 7,062 个文件上的六语言平均消融结果为：`LSF` **90.81%/82.20%**、`DSE` **92.73%/85.50%**、`LSF+DSE` **94.48%/87.04%**、`LSF+HML` **95.79%/88.83%**、`HML+DSE` **96.20%/89.88%**、`LSF+DSE+HML` **96.88%/90.67%**（去除 HML 模块下降最大，AUC 与 ACC 分别下降 2.40 与 3.63 个百分点）。

这些结果针对论文构建的 GitHub 语料及其评估协议。自声明采集不能覆盖从未声明 AI 使用的样本；跨平台、闭源项目及更新一代代码生成模型上的效果仍需验证。检测分数不能单独作为某个文件作者身份的证据。

### 核验与复跑

#### 核验已保存的结果

打开上表“去偏后归档报告”列链接的报告，查看 `ROC AUC` 与“平均准确率”（对应论文表 7 的 `LSF+DSE+HML` 列与表 8 的“去偏后”列）；同目录下的 `bad_cases.csv` 与混淆矩阵对应论文图 7 的误分类统计。部分实验还提供 JSON 和图表，可查看更高精度的数值或核对个例。以 C 语言去偏后归档报告为例，在仓库根目录运行：

~~~bash
python -c "import json; d=json.load(open('HybridSense/Final Results/C/results_c/experiment_report.json', encoding='utf-8')); print('AUC = %.2f%%; ACC = %.2f%%' % (100*d['roc_curve']['auc'], 100*d['cv_mean']))"
~~~

预期输出：`AUC = 95.88%; ACC = 89.02%`。这里使用 `cv_mean`，即十折平均准确率；分类报告另有合并样本计算的整体准确率。

#### 复跑已有实验脚本

1. 在独立工作副本中选择语言和实验配置。以 C 为例，使用 [C 实验目录](HybridSense/Final%20Results/C/)下的 [`config.py`](HybridSense/Final%20Results/C/config.py) 与 [`main.py`](HybridSense/Final%20Results/C/main.py)。
2. 将 `DATA_PATHS` 中的 `ai_code_dir` 和 `human_code_dir` 改为对应语料快照中 `ai_generated_code/progf/<语言>` 和 `human_written_code/progf/<语言>` 的本地绝对路径。论文表 5、表 6 的主结果对应顶层 `WildDeclCode` 中的完整 `ProgF`（8,944 个文件），表 7、表 8“去偏后”列及 `Final Results` 中的已保存报告对应阶段二去偏语料（7,062 个文件）。为本次运行配置独立的输出和缓存路径，避免覆盖归档结果。
3. 根据所选脚本准备 Python 环境。常用依赖包括 NumPy、pandas、scikit-learn、LightGBM、PyTorch、Transformers、Matplotlib 和 seaborn；解析器因语言而异，例如 C 使用 Tree-sitter 和 `tree-sitter-c`。启用 DSE 时需能加载 `huggingface/CodeBERTa-small-v1`。从该语言目录运行 `python main.py`，并记录依赖版本、输入快照、特征开关、分类器和划分方式。

论文报告的实验环境为两块 NVIDIA RTX 4090（每块 24 GB），超参数设置见论文表 3，并对需训练的方法采用十折交叉验证协议；HybridSense 的推理耗时约为 **442.12 ms/KB**。仓库脚本保留了按输入分组的实现及无分组时的分层回退；仓库未提供锁定的统一依赖环境或可直接复用的论文逐折划分清单。部分脚本保留原实验配置，例如 [C++ 入口使用的训练器](HybridSense/Final%20Results/CPP/model_trainer_plus.py)仍是 LightGBM、Random Forest 与 HistGB 的 voting ensemble，而不是论文主结果所用的单一 LightGBM；直接运行该入口不会复现论文表 5、表 6 的 LightGBM-only 结果。复跑前应核对所用分类器和评估协议；核验归档报告并不能证明从头复跑能得到相同数值。

### 数据可用性与引用

本仓库是稿件配套材料的访问入口。作者信息已匿名处理；正式引用请以投稿系统中的匿名稿件信息为准。引用本仓库时请注明实际使用的 Git 提交；可从[本说明核对的数据与结果快照](https://github.com/aiorx/Submission-Materials-for-Journal-of-Software/tree/main)开始。正式出版信息以期刊记录为准。

仓库当前没有统一的顶层许可证。复用或再分发第三方源文件前，请核对其上游许可和声明。关联数据存缴、审稿访问链接和公开永久地址的要求见[《软件学报》论文关联数据存缴共享政策](https://www.jos.org.cn/jos/news/view/20250311111210001)。已知时间线索的去偏结论仅适用于论文表 1 列出的处理规则，不能排除清单之外的时间信号。

---

## English

**Supplementary materials for a Journal of Software submission**

*HybridSense: A Detection Framework for Mixed-Authorship Code in Real-World Environments*

Author information has been anonymized.

[简体中文](#简体中文) · [Data and labels](#data-and-labels) · [Experiment materials](#experiment-materials) · [Main results](#main-results) · [Verification and reruns](#verification-and-reruns)

This repository provides the WildDeclCode corpora, HybridSense experiment code and saved results, and evaluation outputs for three families of baselines. The task is to detect AI contributions to open-source code **at file level**. A positive file may contain both human-written and AI-generated code.

| Dataset size reported in the paper | Evaluation corpus after two-stage debiasing | Main results for HybridSense (LightGBM, Table 6) |
| --- | --- | --- |
| WildDeclCode: 11,258 source files (ProgF main subset: 8,944 files across six languages) | 7,062 files (79.0% retained) | Mean AUC **97.02%** and mean ACC **90.80%** (post-debiasing: **96.88%** / **90.67%**) |

### Data and labels

Figures 1 and 2 of the paper illustrate the WildDeclCode construction pipeline and AI self-disclosure annotation examples. Positive examples were identified through developers’ AI self-disclosures and independently checked by two annotators; the overall inter-annotator agreement was Cohen’s **κ = 0.863**. Human controls came from repositories whose last commit predates June 2021 and were matched by language and size. The paper’s file-level subset, **ProgF**, contains 4,472 matched pairs (8,944 files) and serves as the main evaluation set for baselines, classifier selection, and main comparisons (Tables 4–6, Figures 4–5). After the two-stage temporal debiasing rules in Table 1, 7,062 files remain (3,401 positive and 3,661 human-written, 48.2:51.8) for module ablation, temporal-shortcut testing, and error analysis (Tables 7–8, Figures 6–7). AI disclosure text was removed from ProgF before evaluation to prevent detectors from using those declarations directly.

| Corpus in this repository | Contents and purpose |
| --- | --- |
| [WildDeclCode](WildDeclCode/) | The top-level [AI-contributed corpus](WildDeclCode/ai_generated_code/) and [human-written corpus](WildDeclCode/human_written_code/) contain `progf/` and `funcf/`. The directory name `ai_generated_code` denotes the positive label; it does not imply that AI wrote every part of a file. |
| [Time Factor Removal - Stage 1](WildDeclCode/Time%20Factor%20Removal%20-%20Stage%201/) | Syntax normalization snapshot following Stage 1 of Table 1: encoding, line endings, and file headers are standardized, and selected newer syntax is rewritten. This snapshot contains 4,469 positive and 4,380 human-written files. |
| [Time Factor Removal - Stage 2](WildDeclCode/Time%20Factor%20Removal%20-%20Stage%202/) | Filters the Stage 1 corpus following Stage 2 of Table 1 by removing files that match period-specific dependencies, newer language features, or residual post-2023 copyright years. This snapshot contains 3,401 positive and 3,661 human-written files (7,062 files in total). |

The paper counts evaluation samples according to its inclusion criteria; the snapshot counts above describe files in the repository. The top-level corpora and the two stages are separate versions and should not be counted together. Stage 1 rewrites support static feature analysis and do not guarantee identical runtime behavior.

### Experiment materials

Figure 3 of the paper presents the overall HybridSense framework, which combines **LSF** (traditional lexical and syntactic features), **HML** (human micro-habits and programming language-specific features, defined in Table 2), and **DSE** (deep semantic features from CodeBERTa). Using the fixed hyperparameters in Table 3, the paper compares Random Forest (RF), LightGBM, and HistGB, selecting a single LightGBM classifier for the final method.

| Experiment and figures/tables in the paper | Repository materials | What to inspect |
| --- | --- | --- |
| RQ1 · Baselines (Table 4, Figure 4) | [Traditional features](Traditional%20Feature-based/) · [Pre-trained model](Pre-trained%20Model-based/) · [Perplexity](Perplexity/) | Traditional-feature reports for C (Bukhari) and Python (Idialu), per-language GPTSniffer results (8,565 MD5-deduplicated files), and perplexity outputs across 6 code LLMs and 8 metrics (best AUC heatmap in Figure 4). |
| RQ2 · Classifier selection and main HybridSense results (Tables 5–6, Figure 5) | [Top-level ProgF](WildDeclCode/) · [Final Results](HybridSense/Final%20Results/) · [Single-classifier results](HybridSense/Single%20machine%20learning%20method%20Result/) | Tables 5–6 and Figure 5 are evaluated on the full pre-debiasing `ProgF` (8,944 files); `Final Results` and the single-classifier directories archive the scripts alongside saved reports from the two-stage debiased corpus (7,062 files). |
| RQ3 · Feature-module ablation (Table 7, Figure 6) | [Stage 2 results](HybridSense/Time%20Factor%20Removal%20-%20Stage%202%20Result/) · [Final Results](HybridSense/Final%20Results/) · [Stage 1 results](HybridSense/Time%20Factor%20Removal%20-%20Stage%201%20Result/) | Table 7 and Figure 6 evaluate module combinations (`LSF`, `DSE`, `HML`) on the debiased corpus (7,062 files) with a single LightGBM classifier; LightGBM reports for the full `LSF+DSE+HML` set are saved under `Final Results`, while stage directories also archive ensemble runs. |
| RQ4 · Temporal-shortcut check and error analysis (Tables 1 and 8, Figure 7) | [Corpus snapshots](WildDeclCode/) · [Final Results](HybridSense/Final%20Results/) · [Stage 2 results](HybridSense/Time%20Factor%20Removal%20-%20Stage%202%20Result/) | Table 8 compares pre-debiasing (8,944 files) and post-debiasing (7,062 files) results; the saved reports and `bad_cases.csv` files under `Final Results` match the post-debiasing column of Table 8 and the 623 misclassified cases (302 FP, 321 FN) in Figure 7. |

### Main results

The table below aligns with **Table 6** (and **Figure 5**) of the paper, evaluated on the full **ProgF (8,944 files)** and reported as percentages (%) with equal weight given to each language in the mean. AUC is the area under the ROC curve, and ACC is ten-fold mean cross-validation accuracy. Parenthesized `↑` and `↓` values indicate absolute percentage-point differences relative to the strongest baseline on each language (from Table 4).

| Language | HybridSense AUC | HybridSense ACC | Best baseline AUC | Best baseline ACC |
| --- | ---: | ---: | ---: | ---: |
| C | 96.15 (↑6.89) | 88.96 (↑9.06) | 89.26 | 79.90 |
| C++ | 96.32 (↑11.92) | 90.00 (↑14.04) | 84.40 | 75.96 |
| Java | 96.96 (↑0.95) | 90.74 (↑1.21) | 96.01 | 89.53 |
| Python | 96.64 (↑0.24) | 90.03 (↑0.07) | 96.40 | 89.96 |
| JavaScript | 97.44 (↓0.09) | 91.26 (↑1.00) | 97.53 | 90.26 |
| TypeScript | 98.59 (↓0.23) | 93.80 (↓2.22) | 98.82 | 96.02 |
| **Mean** | **97.02 (↑3.28)** | **90.80 (↑3.86)** | **93.74** | **86.94** |

For baseline and classifier-selection context: **Table 4** reports six-language mean AUC/ACC of **93.42%/86.55%** for GPTSniffer (HybridSense exceeds it by **3.60** and **4.25** percentage points), **90.98%/83.06%** for Idialu (Python), **89.26%/79.90%** for Bukhari (C), and **82.48%/68.76%** for perplexity-based methods. **Table 5** reports candidate classifiers on the full ProgF: LightGBM (**97.02%/90.80%**), HistGB (**96.90%/90.52%**), and RF (**95.06%/88.32%**), all outperforming the best-baseline mean (93.74%/86.94%).

#### Temporal debiasing and module ablation (Tables 7–8, Figures 6–7)

The table below aligns with **Table 8** of the paper (before vs. after two-stage temporal debiasing). Its post-debiasing column (7,062 files) also corresponds to the full `LSF+DSE+HML` (LightGBM) column of **Table 7** and the per-language reports archived under [`Final Results`](HybridSense/Final%20Results/):

| Language | Pre-debiasing (8,944 files) AUC/ACC | Post-debiasing (7,062 files) AUC/ACC | ΔAUC | ΔACC | Saved post-debiasing report |
| --- | ---: | ---: | ---: | ---: | --- |
| C | 96.15 / 88.96 | 95.88 / 89.02 | −0.27 | +0.06 | [C](HybridSense/Final%20Results/C/results_c/experiment_report.txt) |
| C++ | 96.32 / 90.00 | 96.40 / 89.15 | +0.08 | −0.85 | [C++](HybridSense/Final%20Results/CPP/results_cpp/experiment_report.txt) |
| Java | 96.96 / 90.74 | 97.43 / 91.67 | +0.47 | +0.93 | [Java](HybridSense/Final%20Results/Java/results_java/experiment_report.txt) |
| Python | 96.64 / 90.03 | 96.35 / 89.07 | −0.29 | −0.96 | [Python](HybridSense/Final%20Results/Py/results_python/experiment_report.txt) |
| JavaScript | 97.44 / 91.26 | 97.01 / 91.56 | −0.43 | +0.30 | [JavaScript](HybridSense/Final%20Results/Js/results_js/experiment_report.txt) |
| TypeScript | 98.59 / 93.80 | 98.22 / 93.55 | −0.37 | −0.25 | [TypeScript](HybridSense/Final%20Results/Ts/results_ts/experiment_report.txt) |
| **Mean** | **97.02 / 90.80** | **96.88 / 90.67** | **−0.14** | **−0.13** | — |

In **Table 7** (and **Figure 6**), the six-language mean ablation results on the 7,062 debiased files are: `LSF` **90.81%/82.20%**, `DSE` **92.73%/85.50%**, `LSF+DSE` **94.48%/87.04%**, `LSF+HML` **95.79%/88.83%**, `HML+DSE` **96.20%/89.88%**, and `LSF+DSE+HML` **96.88%/90.67%** (removing HML causes the largest drop: 2.40 percentage points in AUC and 3.63 in ACC).

These results apply to the GitHub corpus and evaluation protocol described in the paper. Collecting examples through self-disclosures misses undisclosed AI use. Performance on other platforms, closed-source projects, and newer code generation models remains to be validated. A detector score alone does not establish who authored a file.

### Verification and reruns

#### Verify saved results

Open the reports linked in the “Saved post-debiasing report” column above and find `ROC AUC` and `平均准确率` (mean accuracy), which correspond to the `LSF+DSE+HML` column of Table 7 and the post-debiasing column of Table 8; `bad_cases.csv` and the confusion matrix in each directory correspond to the misclassification counts in Figure 7. Some runs also provide JSON files and figures for inspecting finer precision or individual cases. To check the saved post-debiasing C report from the repository root:

~~~bash
python -c "import json; d=json.load(open('HybridSense/Final Results/C/results_c/experiment_report.json', encoding='utf-8')); print('AUC = %.2f%%; ACC = %.2f%%' % (100*d['roc_curve']['auc'], 100*d['cv_mean']))"
~~~

Expected output: `AUC = 95.88%; ACC = 89.02%`. This uses `cv_mean`, the mean across ten folds; the classification report separately includes pooled accuracy.

#### Rerun the archived scripts

1. Use a separate working copy and choose a language and experiment configuration. For C, start with [`config.py`](HybridSense/Final%20Results/C/config.py) and [`main.py`](HybridSense/Final%20Results/C/main.py) in the [C experiment directory](HybridSense/Final%20Results/C/).
2. Set `ai_code_dir` and `human_code_dir` in `DATA_PATHS` to local absolute paths under `ai_generated_code/progf/<language>` and `human_written_code/progf/<language>` in the selected snapshot. The main results in Tables 5–6 correspond to the full top-level `ProgF` corpus (8,944 files), whereas Table 7, the post-debiasing column of Table 8, and the saved reports under `Final Results` correspond to the Stage 2 debiased corpus (7,062 files). Set separate output and cache paths so reruns do not overwrite saved results.
3. Set up Python for the selected script. Common dependencies include NumPy, pandas, scikit-learn, LightGBM, PyTorch, Transformers, Matplotlib, and seaborn. Parsers vary by language; C uses Tree-sitter and `tree-sitter-c`. DSE requires access to `huggingface/CodeBERTa-small-v1`. Run `python main.py` from the language directory and record dependency versions, input snapshot, enabled features, classifier, and split strategy.

The paper reports experiments on two NVIDIA RTX 4090 GPUs (24 GB each) with the hyperparameters in Table 3, uses ten-fold cross-validation for methods that require training, and reports HybridSense inference at approximately **442.12 ms/KB**. The scripts implement grouped cross-validation when groups are supplied and stratified cross-validation as a fallback. This repository does not provide a common locked environment or the exact fold manifest for the paper. Some scripts retain experimental settings; for example, the [trainer used by the C++ entry point](HybridSense/Final%20Results/CPP/model_trainer_plus.py) is still a LightGBM + Random Forest + HistGB voting ensemble rather than the single LightGBM classifier used for the paper’s main results. Running this entry point directly will not reproduce the LightGBM-only values in Tables 5–6. Check the classifier and evaluation protocol before rerunning. Verifying the saved reports does not establish that a fresh run will reproduce every value.

### Data availability and citation

This repository is the access point for the manuscript’s supplementary materials. Author information has been anonymized; use the anonymized manuscript record in the submission system for formal citation. Cite the Git commit you used; the [data and results snapshot checked for this README](https://github.com/aiorx/Submission-Materials-for-Journal-of-Software/tree/main) is a starting point. Refer to the journal record for formal publication details.

The repository currently has no top-level license. Check upstream licenses and notices before reusing or redistributing third-party source files. See the [Journal of Software research data deposit and sharing policy](https://www.jos.org.cn/jos/news/view/20250311111210001) for requirements on deposit, reviewer access, and persistent public access. The temporal-debiasing conclusion applies only to the processing rules listed in Table 1; signals outside that list cannot be ruled out.
