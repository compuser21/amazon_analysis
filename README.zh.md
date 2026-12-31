# 🛒 亚马逊商品数据分析

[English](README.md) | **简体中文**

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Requests](https://img.shields.io/badge/Requests-HTTP%20Library-blue.svg)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-Web%20Scraping-green.svg)
![openpyxl](https://img.shields.io/badge/openpyxl-Excel%20Files-brightgreen.svg)
![Excel](https://img.shields.io/badge/Excel-Data%20Export-217346.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458.svg)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![Github](https://img.shields.io/badge/API-GitHub-black.svg)
![Data Cleaning](https://img.shields.io/badge/Focus-Data%20Analysis-red.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

## 📌 项目概述

本项目分析来自 **亚马逊（Amazon）** 的商品数据，以了解市场趋势、定价策略和客户参与模式。数据通过网页抓取收集，并经过处理以提炼可指导行动的商业洞察。

本次分析的主要目标是：
- 📊 **探索**商品价格、评分与受欢迎程度之间的关系。
- 💰 **识别**最常见的价格区间和潜在的市场空白。
- 🏷️ **发现**哪些品牌主导市场，以及它们如何定价。
- 🔍 **找出异常值**和表现突出的商品。

本项目展示了以下方面的实践技能：
- 网页抓取（`BeautifulSoup`、`Requests`）
- 数据清洗与预处理（`Pandas`、`NumPy`）
- 探索性数据分析（EDA）
- 数据可视化（`Matplotlib`、`Seaborn`）
- 统计分析与洞察提炼

---

## 📂 数据集

数据集通过抓取亚马逊商品页面收集而成。

每条商品记录包含以下信息：
- `Product Name`（商品名称）
- `Price`（价格，美元）
- `Rating`（评分，满分 5 星）
- `Number of Reviews`（评论数）
- `Availability`（库存状态：有货 / 缺货）
- `ASIN`（亚马逊标准识别号）
- `Product Link`（商品链接）

**数据集规模：**
- **500 件商品**
- **6 个关键特征**
- **0 条重复记录**（清洗后）

---

## 🛠 使用的技术

| 工具 | 用途 |
| :--- | :--- |
| **Python** | 编程语言 |
| **BeautifulSoup** | 网页抓取中的 HTML 解析 |
| **Requests** | 发送 HTTP 请求以采集数据 |
| **Excel** | 人工查看与编辑数据 |
| **Pandas** | 数据处理与清洗 |
| **NumPy** | 数值分析 |
| **Matplotlib** | 数据可视化 |
| **Jupyter Notebook** | 分析环境 |

---

## 🔄 项目流程

```text
亚马逊商品页面
↓
网页抓取
↓
原始数据（Excel）
↓
数据清洗
↓
特征工程
↓
探索性分析
↓
可视化
↓
关键洞察
```

---

## 🧹 数据清洗与特征工程

为确保数据准确、一致，对数据集进行了以下处理：

1.  **价格格式化：** 清理价格字符串，去除货币符号和逗号，统一转换为数值格式（float）。
2.  **评分处理：** 将评分字符串转换为数值，以便进行统计分析。
3.  **评论数：** 清洗并标准化评论数列。
4.  **缺失值：** 检查并处理缺失值或空值。

**结果：**
- ✅ 所有列的数据类型一致。
- ✅ 没有重复的商品记录。
- ✅ 可用于探索性分析。

---

## 📊 探索性数据分析

### 💲 价格分布

![价格分布](/charts/price_distribution.png)

笔记本电脑的价格分布呈现出明显的市场集中现象。大多数竞品的定价在 **100–400 美元区间**，说明这一平价细分市场是竞争最激烈的领域。相比之下，定价在 **3,700 美元及以上**的商品极少，表明这一高端细分市场竞争最弱，可能尚未得到充分满足。

### ⭐ 价格与评分的相关性

![价格与评分的相关性](/charts/price_vs_rating.png)

分析显示价格与评分之间存在较强的正相关。高价笔记本电脑几乎不会获得低评分，而大多数平价机型的评分低于 4–4.5 分。这印证了价格与质量之间的明显联系：客户对高价商品的满意度始终更高。获得高评分的平价笔记本电脑属于少数例外。

### 🏆 表现最佳的商品

- **评论最多：** 评论数最多的商品拥有超过 **2,000 条评论**，表明其市场影响力很强。

---

## 🔍 关键洞察

### 1. 价格竞争区间
大多数商品集中在 **100–400 美元价格区间**，这是卖家竞争最激烈的区间。要想脱颖而出，商品需要有强有力的差异化优势，例如独特的功能或明显更高的评分。

### 2. 价格是满意度的主要驱动因素
价格与评分之间的强相关性表明，在该品类中，客户确实将更高的价格等同于更高的质量。这限制了新进入者的机会：平价笔记本电脑很少获得高评分，因此很难在较低价位上靠质量竞争。

### 3. 评论的力量
拥有数千条评论的热门商品巩固了自身的市场领先地位。分析表明，积累大量评论对于占据市场主导地位至关重要，因为评论较少的商品被发现的几率要低得多。

---

## 📁 项目结构

```text
amazon_analysis/
│
├── scraper/                    # 网页抓取脚本
│   ├── excel.py
│   ├── main.py
│   └── scraper.py
│
├── charts/                     # 生成的可视化图表
│   ├── price_distribution.png
│   ├── price_vs_rating.png
│   └── reviews_vs_rating.png
│
├── analysis.ipynb              # 包含完整分析的 Jupyter Notebook
├── products.xlsx               # 清洗处理后的最终数据集
├── README.md                   # 项目说明
└── requirements.txt            # Python 依赖列表
```

---

## 🎯 结论

本项目完整展示了对电商数据集进行网页抓取、数据清洗和探索性数据分析的工作流程。对亚马逊商品数据的分析得出以下几点洞察：
- 市场上存在一个竞争非常激烈的价格区间。
- 定价策略必须建立在“价格越高 = 质量越高”这一明确假设之上。
- 积累扎实的评论基础对长期成功和曝光度至关重要。

本项目展示了数据科学技能在真实电商场景中的应用，能够为市场进入或定价策略优化提供可执行的情报。

---

## 作者

- 李炤（compuser21）
- 志向：数据分析师 / 机器学习工程师
- 专注领域：数据分析、机器学习及实际数据项目
- [GitHub：@compuser21](https://github.com/compuser21)
