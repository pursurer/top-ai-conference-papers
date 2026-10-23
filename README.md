# 🎓 AI 顶会论文数据集 (Top AI Conference Papers Dataset)

本仓库收集整理了 10 个人工智能顶级学术会议 2025 年度的论文元数据，共 23,197 篇，便于研究人员快速检索、分析和追踪最新学术动态。数据由 [paper_scraper](https://github.com/pursurer/paper_scraper) 采集。

English summary: metadata (title, abstract, links; keywords where the source provides them) for 23,197 papers from the 2025 editions of 10 AI conferences, as CSV.

## 📊 数据概览

| 会议 | 全称 | 领域 | 论文数 | 数据文件 |
|------|------|------|-------:|----------|
| **AAAI** | AAAI Conference on Artificial Intelligence | 人工智能综合 | 3,730 | `AAAI/aaai_papers.csv` |
| **AAMAS** | International Conference on Autonomous Agents and Multiagent Systems | 多智能体系统 | 480 | `AAMAS/aamas_2025_unified.csv` |
| **ACL** | Annual Meeting of the Association for Computational Linguistics | 自然语言处理 | 1,966 | `ACL/acl_papers.csv` |
| **AISTATS** | International Conference on Artificial Intelligence and Statistics | 人工智能与统计 | 583 | `AISTATS/aistats_papers.csv` |
| **EMNLP** | Conference on Empirical Methods in Natural Language Processing | 自然语言处理 | 2,085 | `EMNLP/emnlp_papers.csv` |
| **ICLR** | International Conference on Learning Representations | 深度学习 | 3,704 | `ICLR/iclr_papers.csv` |
| **ICML** | International Conference on Machine Learning | 机器学习 | 3,257 | `ICML/icml_papers.csv` |
| **IJCAI** | International Joint Conference on Artificial Intelligence | 人工智能综合 | 1,283 | `IJCAI/ijcai_papers.csv` |
| **NAACL** | Annual Conference of the North American Chapter of the ACL | 自然语言处理 | 834 | `NAACL/naacl_papers.csv` |
| **NeurIPS** | Conference on Neural Information Processing Systems | 机器学习/神经网络 | 5,275 | `NeurIPS/neurips_papers.csv` |
| **合计** | | | **23,197** | |

## 📁 数据格式

每个 CSV 文件包含以下字段：

| 字段名 | 描述 |
|--------|------|
| `id` | 论文唯一标识符 |
| `title` | 论文标题 |
| `keywords` | 关键词（仅 ICLR、ICML、NeurIPS、AAMAS 有值，其余会议为空） |
| `abstract` | 摘要 |
| `pdf` | PDF 下载链接 |
| `forum` | 论坛/讨论页面链接 |
| `year` | 发表年份 |
| `presentation_type` | 展示类型 (如 Oral, Poster 等) |

> ⚠️ 已知限制：AISTATS 的 `year` 字段未填写年份、`pdf` 字段为空（可用 `forum` 链接）；AAMAS 的 `presentation_type` 全部为 `poster`，未区分实际类型。

## 🚀 快速使用

### Python

```python
import pandas as pd

# 读取 CSV 文件
df = pd.read_csv('NeurIPS/neurips_papers.csv')

# 查看数据
print(df.head())
print(f"共 {len(df)} 篇论文")
```

### 搜索特定主题

```python
# 搜索包含 "reinforcement learning" 的论文
rl_papers = df[df['title'].str.contains('reinforcement learning', case=False, na=False)]
print(f"找到 {len(rl_papers)} 篇强化学习相关论文")
```

## 📈 数据来源

数据由 [paper_scraper](https://github.com/pursurer/paper_scraper) 从以下官方来源获取。标题、摘要等论文内容的权利仍归原作者及出版方，按各来源条款使用：

| 会议 | 来源 | 被复制元数据的条款 |
|------|------|--------------------|
| ICLR、ICML、NeurIPS、AISTATS、部分 AAAI（244 篇） | [OpenReview](https://openreview.net/) | 元数据（含标题、摘要）在 OpenReview 或提交者享有权利的范围内以 CC0 1.0 贡献到公有领域（[Terms of Use](https://openreview.net/legal/terms)） |
| ACL、EMNLP、NAACL | [ACL Anthology](https://aclanthology.org/) | 2016 年起的 ACL 材料采用 CC BY 4.0（[版权说明](https://aclanthology.org/faq/copyright/)） |
| AAMAS | [IFAAMAS Proceedings](https://www.ifaamas.org/Proceedings/aamas2025/) | AAMAS 2025 论文首页标注 CC BY 4.0 |
| AAAI（3,486 篇） | [AAAI Proceedings](https://ojs.aaai.org/index.php/AAAI) | © AAAI，保留所有权利；摘要仅作研究引用 |
| IJCAI | [IJCAI Proceedings](https://www.ijcai.org/proceedings/2025/) | © IJCAI，保留所有权利；摘要仅作研究引用 |

权利人如需移除相关内容，请提交 Issue。

## ⚠️ 免责声明

- 本数据集仅供学术研究使用
- 论文版权归原作者及出版方所有
- 请遵守各会议网站的使用条款

## 📝 License

本仓库的整理成果（论文汇总、字段结构、文件组织）采用 [CC BY 4.0](LICENSE) 许可，署名："top-ai-conference-papers by Haojie Song (pursurer)"，并附本仓库链接。

论文标题、摘要、关键词和链接来自上表所列来源，不在本许可范围内，仍按原条款使用。

## ✍️ 引用

使用具体论文时请引用原论文；引用本数据集可使用：

```bibtex
@misc{song2025topaiconferencepapers,
  author       = {Song, Haojie},
  title        = {top-ai-conference-papers: Metadata of 23,197 papers from 10 AI conferences (2025)},
  year         = {2025},
  howpublished = {\url{https://github.com/pursurer/top-ai-conference-papers}}
}
```

## 🤝 贡献

欢迎提交 Issue 或 Pull Request 来完善数据集！

---

⭐ 如果这个项目对你有帮助，请给一个 Star！
