# 🎓 AI 顶会论文数据集 (Top AI Conference Papers Dataset)

本仓库收集整理了人工智能领域各大顶级学术会议的论文元数据，便于研究人员快速检索、分析和追踪最新学术动态。

## 📊 数据概览

| 会议 | 全称 | 领域 | 数据文件 |
|------|------|------|----------|
| **AAAI** | AAAI Conference on Artificial Intelligence | 人工智能综合 | `AAAI/aaai_papers.csv` |
| **AAMAS** | International Conference on Autonomous Agents and Multiagent Systems | 多智能体系统 | `AAMAS/aamas_2025_unified.csv` |
| **ACL** | Annual Meeting of the Association for Computational Linguistics | 自然语言处理 | `ACL/acl_papers.csv` |
| **AISTATS** | International Conference on Artificial Intelligence and Statistics | 人工智能与统计 | `AISTATS/aistats_papers.csv` |
| **EMNLP** | Conference on Empirical Methods in Natural Language Processing | 自然语言处理 | `EMNLP/emnlp_papers.csv` |
| **ICLR** | International Conference on Learning Representations | 深度学习 | `ICLR/iclr_papers.csv` |
| **ICML** | International Conference on Machine Learning | 机器学习 | `ICML/icml_papers.csv` |
| **IJCAI** | International Joint Conference on Artificial Intelligence | 人工智能综合 | `IJCAI/ijcai_papers.csv` |
| **NAACL** | Annual Conference of the North American Chapter of the ACL | 自然语言处理 | `NAACL/naacl_papers.csv` |
| **NeurIPS** | Conference on Neural Information Processing Systems | 机器学习/神经网络 | `NeurIPS/neurips_papers.csv` |

## 📁 数据格式

每个 CSV 文件包含以下字段：

| 字段名 | 描述 |
|--------|------|
| `id` | 论文唯一标识符 |
| `title` | 论文标题 |
| `keywords` | 关键词 |
| `abstract` | 摘要 |
| `pdf` | PDF 下载链接 |
| `forum` | 论坛/讨论页面链接 |
| `year` | 发表年份 |
| `presentation_type` | 展示类型 (如 Oral, Poster 等) |

> 💡 同时提供 `.pkl` 格式文件，方便 Python 用户直接使用 pandas 加载。

## 🚀 快速使用

### Python

```python
import pandas as pd

# 读取 CSV 文件
df = pd.read_csv('NeurIPS/neurips_papers.csv')

# 或直接读取 pickle 文件
df = pd.read_pickle('NeurIPS/neurips_papers.pkl')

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

数据通过爬虫从各会议官方网站获取，包括：
- [OpenReview](https://openreview.net/)
- [ACL Anthology](https://aclanthology.org/)
- [AAAI Digital Library](https://ojs.aaai.org/)
- [IFAAMAS Proceedings](https://www.ifaamas.org/)

## ⚠️ 免责声明

- 本数据集仅供学术研究使用
- 论文版权归原作者及出版方所有
- 请遵守各会议网站的使用条款

## 📝 License

MIT License

## 🤝 贡献

欢迎提交 Issue 或 Pull Request 来完善数据集！

---

⭐ 如果这个项目对你有帮助，请给一个 Star！
