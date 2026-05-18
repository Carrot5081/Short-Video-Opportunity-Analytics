# 短视频内容机会洞察系统

**语言**: [English](README.md) | **中文**

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python)
![pandas](https://img.shields.io/badge/pandas-2.0%2B-150458?logo=pandas)
![matplotlib](https://img.shields.io/badge/matplotlib-3.7%2B-blue)
![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey)

---

## 项目简介

大多数短视频分析工具告诉创作者**哪些内容已经火了**。
本系统回答的是一个更有行动价值的问题：

> **小型创作者或品牌现在应该做什么内容，才能更有机会获得增长？**

系统处理公开短视频元数据，为每个内容类别计算多维度**机会分数**，
找出**高潜力 + 低竞争**的内容方向——这是大多数分析仪表板所遗漏的关键视角。

**核心创新：** 不依赖原始播放量排名，而是将速度、互动质量、传播性、
收藏价值和竞争饱和度五个信号整合为一套评分体系。
最终输出为可立即执行的、区分平台的、时间精准的内容行动建议。

---

## 系统架构

```
┌──────────────────────────────────────────────────────┐
│  原始数据层                                           │
│  YouTube Shorts & TikTok Trends 2025                 │
│  48,079 条视频 · 56 个字段 · 2 个平台                 │
└───────────────────────┬──────────────────────────────┘
                        │  数据清洗 + 特征工程
                        ▼
┌──────────────────────────────────────────────────────┐
│  衍生特征表                                           │
│  ├── analysis_features.csv      (视频级别)            │
│  ├── category_summary.csv       (类别级别)            │
│  ├── hashtag_summary.csv        (标签级别)            │
│  └── posting_time_by_cat.csv    (时间 × 类别)         │
└───────────────────────┬──────────────────────────────┘
                        │
                        ▼
┌──────────────────────────────────────────────────────┐
│  分析引擎  [本仓库]                                   │
│                                                      │
│  Task 3  内容机会排名                                 │
│  Task 4  类别机会矩阵        ← 核心                   │
│  Task 5  有效 Hashtag 分析                            │
│  Task 6  最佳发布时间分析                             │
│  Task 7  平台对比分析                                 │
│  Task 8  推荐结果生成                                 │
└───────────────────────┬──────────────────────────────┘
                        │
                        ▼
┌──────────────────────────────────────────────────────┐
│  输出结果                                             │
│  ├── charts/    6 张可发布级别图表（PNG）              │
│  └── outputs/   6 个结构化 CSV 结果文件               │
└──────────────────────────────────────────────────────┘
```

### 核心模块说明

| 模块 | 设计动机 |
|---|---|
| **机会分数** | 7 个百分位信号加权合成，消除跨平台的量纲偏差 |
| **饱和度分数** | 对过度竞争的内容方向惩罚，发现尚未被充分挖掘的方向 |
| **机会矩阵** | 机会 vs. 饱和度二维散点，直观揭示高回报低竞争象限 |
| **发布时间热力图** | 按类别给出最优时段，打破"晚上发最好"的不准确经验法则 |
| **推荐引擎** | 整合矩阵象限、最优时段和类别级精准 hashtag，输出可执行建议 |

### 机会分数公式

```
opportunity_score =
    0.25 × velocity_percentile
  + 0.20 × engagement_rate_percentile
  + 0.15 × share_rate_percentile
  + 0.15 × save_rate_percentile
  + 0.10 × comment_rate_percentile
  + 0.10 × creator_lift_percentile
  + 0.05 × (100 - saturation_score)

saturation_score =
    0.6 × category_frequency_percentile
  + 0.4 × primary_hashtag_frequency_percentile

creator_lift = 视频播放量 / 该创作者历史平均播放量
```

所有百分位排名在平台内部计算，确保类别间对比的公平性。

---

## 数据集

| 字段 | 内容 |
|---|---|
| 名称 | YouTube Shorts & TikTok Trends 2025 |
| 作者 | Tarek Masryo |
| 来源 | [Hugging Face Datasets](https://huggingface.co/datasets/tarekmasryo/youtube-shorts-tiktok-trends-2025) |
| 授权 | CC BY 4.0 |
| 规模 | 48,079 行 · 56 列 |
| 时间范围 | TikTok + YouTube Shorts，2025 年 1 月至 8 月 |
| 核心字段 | `views` `likes` `comments` `shares` `saves` `category` `hashtag` `time_slot` `platform` |

> **注意：** 原始数据集不包含在本仓库中。
> 请从以上 Hugging Face 链接下载后放入 `data/` 目录再运行分析。

---

## 实验结果

### 平台对比

| 指标 | TikTok | YouTube Shorts | TikTok 领先 |
|---|---|---|---|
| 分析视频数 | 28,844 | 19,235 | — |
| 中位播放量 | 59,564 | 59,718 | 基本持平 |
| 平均互动率 | **0.0918** | 0.0509 | +80% |
| 平均传播率 | **0.0068** | 0.0037 | +84% |
| 平均收藏率 | **0.0072** | 0.0040 | +80% |
| 平均机会分数 | **58.97** | 36.56 | +61% |
| 高机会视频占比 | **31.9%** | 2.1% | **×15** |

**发现 1：** 两平台中位播放量相近，但 TikTok 在全部互动指标上领先约 80%。
高机会视频占比差距达 15 倍。

### 最值得投入的内容方向（TikTok — Best Opportunity 象限）

| 排名 | 类别 | 机会分数 | 饱和度 | 最佳发布时间 |
|---|---|---|---|---|
| 1 | Sports（体育） | 60.50 | 21.7（低） | 下午 |
| 2 | Education（教育） | 60.44 | 30.9（低） | 早上 |
| 3 | Gaming（游戏） | 60.24 | 34.0（低） | 晚上 |
| 4 | Travel（旅行） | 60.08 | 36.6（低） | 深夜 |
| 5 | Comedy（搞笑） | 60.02 | 27.8（低） | 下午 |

**发现 2：** 前五名内容方向均处于机会矩阵的低饱和度区域，
说明在高互动潜力的同时，仍有充足的进入空间。

### 发布时间——关键发现

**发现 3：** 最优发布时间因内容类别而显著不同，
"晚上发最好"的经验法则在大多数类别中统计上不成立。

| 类别 | 最佳时段 | 机会分数 |
|---|---|---|
| Comedy（搞笑） | 下午（Afternoon） | 61.4 |
| Education（教育） | 早上（Morning） | 61.0 |
| Sports（体育） | 下午（Afternoon） | 60.9 |
| Travel（旅行） | 深夜（Night） | 60.9 |
| Gaming（游戏） | 晚上（Evening） | 60.7 |

---

## 可视化图表

### 类别机会矩阵
*X 轴 = 竞争饱和度；Y 轴 = 机会分数；气泡大小 = 视频数量。*
*TikTok 全部 19 个类别集中在上半区；YouTube 全部 19 个类别落在下半区。*

![类别机会矩阵](charts/opportunity_matrix.png)

### 内容机会排名

![内容机会排名](charts/opportunity_ranking.png)

### 最佳发布时间 — TikTok

![发布时间热力图 TikTok](charts/posting_time_heatmap_tiktok.png)

### 最佳发布时间 — YouTube Shorts

![发布时间热力图 YouTube](charts/posting_time_heatmap_youtube.png)

### 有效 Hashtag 分析

![有效 Hashtag](charts/effective_hashtags.png)

### 平台对比

![平台对比](charts/platform_comparison.png)

---

## 实验迭代记录

### v0.1 — 基线版本
- 基础 groupby 机会排名和静态散点图。
- 指标验证仅在均值层面比较。
- TikTok 与 YouTube 共用同一张热力图。

### v0.2 — 严格验证 + 强化矩阵
- 指标验证升级为**逐行容差检验**
  （validated_rows、均值/中位数/最大绝对误差、1×10⁻⁹ 容差内匹配率）。
- 机会矩阵气泡大小改为正比于 `n_videos`，增加第三个数据维度。
- 数据质量报告引入结构化分区设计（overview / field_presence / missing_ratio / numeric_check）。

### v1.0 — 最终版本（当前）
- 发布时间热力图拆分为两张独立平台图，提升可读性。
- 平台对比重构为 2×3 分面板图，避免量纲混用导致的可视化错误。
- 推荐引擎升级为**类别级精准 hashtag 提取**：
  从每个类别的高机会视频中提取最常用标签，再按 `hashtag_effectiveness_score` 重新排序。
- 发布时间输出新增 `reason` 字段；推荐结果新增 `action_priority` 字段
  （`Launch first` / `Launch if resources allow` / `Test selectively` / `Deprioritise`）。

---

## 环境配置

```bash
git clone https://github.com/<your-username>/short-video-opportunity-analytics.git
cd short-video-opportunity-analytics
pip install -r requirements.txt
```

从 Hugging Face 下载数据集后放入 `data/` 目录。

---

## 使用说明

### 直接使用预计算结果（无需运行代码）

所有输出结果已包含在本仓库中：

```
outputs/
├── recommendations.csv               # 各类别的可执行内容建议
├── category_opportunity_matrix.csv   # 全类别象限标注
├── top_content_categories.csv        # 内容方向机会排名
├── platform_comparison.csv           # 平台对比（11 项指标）
├── best_posting_time_by_category.csv # 各类别最优发布时段 + 原因
└── top_effective_hashtags.csv        # 有效 hashtag 排名

charts/
├── opportunity_matrix.png
├── opportunity_ranking.png
├── effective_hashtags.png
├── posting_time_heatmap_tiktok.png
├── posting_time_heatmap_youtube.png
└── platform_comparison.png
```

### 核心实现说明

本次公开发布不包含分析引擎的完整实现代码，以保护推荐系统的核心实现细节。
完整方法论（包括所有公式、数据流和设计决策）已在本 README 中详细记录，
足以支持独立复现。

---

## 参考文献

1. Masryo, T. (2025). *YouTube Shorts & TikTok Trends 2025*.
   Hugging Face Datasets. CC BY 4.0.
   https://huggingface.co/datasets/tarekmasryo/youtube-shorts-tiktok-trends-2025

---

## License 声明

本仓库中的**结果、图表和文档**以
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 协议发布。

可在**非商业目的**下自由分享和改编，需注明来源。

> 核心分析引擎**未开源**。方法论已在上文完整描述，供学术参考。
