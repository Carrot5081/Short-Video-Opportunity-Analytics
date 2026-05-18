# Short Video Content Opportunity Intelligence System

**Language**: **English** | [中文](README.zh-CN.md)

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python)
![pandas](https://img.shields.io/badge/pandas-2.0%2B-150458?logo=pandas)
![matplotlib](https://img.shields.io/badge/matplotlib-3.7%2B-blue)
![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey)

---

## Overview

Most short-video analytics tools tell creators **which content has already gone viral**.
This system answers a more actionable question:

> **What content should a small creator or brand produce *right now* to maximise growth opportunity?**

The system processes public short-video metadata, computes a multi-dimensional
**opportunity score** for every content category, and surfaces content directions that
combine **high potential with low competition** — the sweet spot most dashboards miss.

**Key innovation:** Rather than ranking by raw view count, every recommendation integrates
five signals — velocity, engagement quality, spreadability, utility value, and competitive
saturation. The output is a prioritised, platform-aware, time-specific action plan a
creator can act on immediately.

---

## System Architecture

```
┌─────────────────────────────────────────────────────┐
│  Raw Data Layer                                     │
│  YouTube Shorts & TikTok Trends 2025                │
│  48,079 videos · 56 fields · 2 platforms            │
└──────────────────────┬──────────────────────────────┘
                       │  Cleaned & feature-engineered
                       ▼
┌─────────────────────────────────────────────────────┐
│  Derived Feature Tables                             │
│  ├── analysis_features.csv      (video-level)       │
│  ├── category_summary.csv       (category-level)    │
│  ├── hashtag_summary.csv        (hashtag-level)     │
│  └── posting_time_by_cat.csv    (time × category)   │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│  Analytics Engine  [this repository]                │
│                                                     │
│  Task 3  Content Opportunity Ranking                │
│  Task 4  Category Opportunity Matrix   ← CORE       │
│  Task 5  Effective Hashtag Analysis                 │
│  Task 6  Best Posting Time by Category              │
│  Task 7  Platform Comparison                        │
│  Task 8  Recommendation Generator                   │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│  Outputs                                            │
│  ├── charts/    6 publication-ready PNG figures     │
│  └── outputs/   6 structured CSV result files       │
└─────────────────────────────────────────────────────┘
```

### Module Design

| Module | Design Rationale |
|---|---|
| **Opportunity Score** | Composite of 7 percentile-ranked signals; removes scale bias across platforms |
| **Saturation Score** | Penalises oversupplied content directions; exposes under-served niches |
| **Opportunity Matrix** | 2-D scatter of opportunity vs. saturation reveals the high-reward / low-competition quadrant |
| **Posting-Time Heatmap** | Per-category optimal time slot; disaggregates the misleading blanket "post at night" rule |
| **Recommendation Engine** | Integrates matrix quadrant, optimal time slot, and category-specific effective hashtags into one actionable row |

### Opportunity Score Formula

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

creator_lift = video_views / creator_avg_views
```

Percentile ranks are computed within each platform to ensure fair cross-category comparison.

---

## Dataset

| Field | Value |
|---|---|
| Name | YouTube Shorts & TikTok Trends 2025 |
| Author | Tarek Masryo |
| Source | [Hugging Face Datasets](https://huggingface.co/datasets/tarekmasryo/youtube-shorts-tiktok-trends-2025) |
| License | CC BY 4.0 |
| Size | 48,079 rows · 56 columns |
| Coverage | TikTok + YouTube Shorts, January – August 2025 |
| Key fields | `views` `likes` `comments` `shares` `saves` `category` `hashtag` `time_slot` `platform` |

> **Note:** The raw dataset is not included in this repository.
> Download it from the Hugging Face link above before running the pipeline.

---

## Results

### Platform Comparison

| Metric | TikTok | YouTube Shorts | TikTok lead |
|---|---|---|---|
| Videos analysed | 28,844 | 19,235 | — |
| Median views | 59,564 | 59,718 | ≈ equal |
| Avg engagement rate | **0.0918** | 0.0509 | +80% |
| Avg share rate | **0.0068** | 0.0037 | +84% |
| Avg save rate | **0.0072** | 0.0040 | +80% |
| Avg opportunity score | **58.97** | 36.56 | +61% |
| High-opportunity share | **31.9%** | 2.1% | **×15** |

**Finding 1:** While median view counts are nearly identical across platforms, TikTok leads
YouTube Shorts on every engagement metric by ~80%. The share of videos classified as
"High-opportunity" is 15× higher on TikTok.

### Top Content Directions — TikTok Best Opportunity Quadrant

| Rank | Category | Opp Score | Saturation | Best Time |
|---|---|---|---|---|
| 1 | Sports | 60.50 | 21.7 (low) | Afternoon |
| 2 | Education | 60.44 | 30.9 (low) | Morning |
| 3 | Gaming | 60.24 | 34.0 (low) | Evening |
| 4 | Travel | 60.08 | 36.6 (low) | Night |
| 5 | Comedy | 60.02 | 27.8 (low) | Afternoon |

**Finding 2:** All five top directions sit in the low-saturation half of the opportunity
matrix, indicating significant room for new entrants despite high engagement potential.

### Posting Time — Key Insight

**Finding 3:** Optimal posting time varies substantially by content category.
The common heuristic "post in the evening" is statistically inaccurate for most categories.

| Category | Best Time | Opp Score |
|---|---|---|
| Comedy | Afternoon | 61.4 |
| Education | Morning | 61.0 |
| Sports | Afternoon | 60.9 |
| Travel | Night | 60.9 |
| Gaming | Evening | 60.7 |

---

## Visualisations

### Category Opportunity Matrix
*X-axis = competitive saturation; Y-axis = opportunity score; bubble size = video count.*
*All 19 TikTok categories cluster in the upper half; all 19 YouTube categories fall in the lower half.*

![Category Opportunity Matrix](charts/opportunity_matrix.png)

### Content Opportunity Ranking

![Opportunity Ranking](charts/opportunity_ranking.png)

### Best Posting Time — TikTok

![Posting Time Heatmap TikTok](charts/posting_time_heatmap_tiktok.png)

### Best Posting Time — YouTube Shorts

![Posting Time Heatmap YouTube](charts/posting_time_heatmap_youtube.png)

### Effective Hashtag Analysis

![Effective Hashtags](charts/effective_hashtags.png)

### Platform Comparison

![Platform Comparison](charts/platform_comparison.png)

---

## Experiment History

### v0.1 — Baseline
- Basic groupby opportunity ranking and static category scatter plot.
- Metric validation at mean level only.
- Single combined posting-time heatmap for both platforms.

### v0.2 — Rigorous Validation + Enhanced Matrix
- Metric validation upgraded to **row-level tolerance checking**
  (validated_rows, mean/median/max absolute error, share within 1×10⁻⁹ tolerance).
- Bubble size in opportunity matrix made proportional to `n_videos`,
  adding a third data dimension.
- Structured quality report: section-based layout
  (overview / field_presence / missing_ratio / numeric_check).

### v1.0 — Final Implementation *(current)*
- Posting-time heatmaps separated into per-platform figures for clarity.
- Platform comparison refactored as a 2×3 subplot panel to eliminate
  mixed-scale visualisation errors present in grouped bar charts.
- Recommendation engine upgraded to **category-specific hashtag extraction**:
  hashtags are drawn from high-opportunity videos within each category,
  then re-ranked by `hashtag_effectiveness_score`.
- `reason` field added to posting-time output.
- `action_priority` field added to recommendations
  (`Launch first` / `Launch if resources allow` / `Test selectively` / `Deprioritise`).

---

## Setup

```bash
git clone https://github.com/<your-username>/short-video-opportunity-analytics.git
cd short-video-opportunity-analytics
pip install -r requirements.txt
```

Download the dataset from Hugging Face and follow the data preparation instructions
in the data source section.

---

## Usage

### Pre-computed Results

All outputs are available directly without running any code:

```
outputs/
├── recommendations.csv               # Actionable recommendations per category
├── category_opportunity_matrix.csv   # Quadrant labels for all categories
├── top_content_categories.csv        # Categories ranked by opportunity score
├── platform_comparison.csv           # TikTok vs YouTube (11 metrics)
├── best_posting_time_by_category.csv # Optimal time slot per category + reason
└── top_effective_hashtags.csv        # Hashtags ranked by effectiveness score

charts/
├── opportunity_matrix.png
├── opportunity_ranking.png
├── effective_hashtags.png
├── posting_time_heatmap_tiktok.png
├── posting_time_heatmap_youtube.png
└── platform_comparison.png
```

### Core Implementation Note

The analytics engine is not included in this public release to protect implementation
details of the recommendation system. The complete methodology — including all formulae,
data flow, and design decisions — is documented above and is sufficient to reconstruct
the pipeline independently.

---

## References

1. Masryo, T. (2025). *YouTube Shorts & TikTok Trends 2025*.
   Hugging Face Datasets. CC BY 4.0.
   https://huggingface.co/datasets/tarekmasryo/youtube-shorts-tiktok-trends-2025

---

## License

Results, figures, and documentation are released under
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

Free to share and adapt for **non-commercial** purposes with attribution.

> The core analytics implementation is **not open-sourced** in this release.
