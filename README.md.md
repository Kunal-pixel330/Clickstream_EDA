# Online Shopping Clickstream & Customer Behaviour Analysis

Exploratory Data Analysis (EDA) of the UCI Clickstream Data for Online Shopping (`e-shop clothing 2008`) using Python, Pandas, Matplotlib, and Seaborn.

## Project Overview

This project analyses **165,474 clickstream events** across **24,026 browsing sessions** and **217 unique clothing models** (April 1 – August 13, 2008) to uncover product category demand, page-depth drop-off, screen-grid layout effects, geographic concentration, and session-level conversion intent.

- **Dataset:** [UCI Clickstream Data for Online Shopping](https://archive.ics.uci.edu/dataset/553/clickstream+data+for+online+shopping)
- **Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Repository Structure

```text
Project 4 Clickstream EDA/
├── data/
│   ├── e-shop clothing 2008.csv
│   └── processed/
├── notebooks/
│   └── 04_Online_Shopping_Clickstream_Analysis.ipynb
├── reports/
│   └── *.png                                         # Exported EDA visualisations
├── Online_Shopping_Clickstream_EDA_Report.pdf        # Detailed EDA findings report
├── Online_Shopping_Clickstream_Presentation.pptx     # 7-slide project presentation
├── .gitignore
└── README.md
```

## Key Findings

- **Category & price dynamics:** Trousers capture the largest share of clicks (`30.1%`, `49,742` clicks), followed closely by Sale (`23.4%`), Blouses (`23.3%`), and Skirts (`23.2%`). Skirts carry the highest mean price (`$51.19`) and Sale the lowest (`$36.23`). Across 218 model-category pairs, price shows a weak-to-moderate positive correlation with clicks (`r = +0.26`, Spearman `ρ = +0.23`).
- **Pagination & screen layout:** Page 1 captures `56.5%` of all clicks (`93,452`) and Page 2 adds `24.8%`, leaving under `19%` across Pages 3–5. On the 2×3 photo grid, **Top Left (`20.9%`)** and **Top Middle (`20.2%`)** draw over `41%` of total clicks. En-face photography drives `74.0%` of clicks at a higher average price (`$45.38` vs. `$39.31` for profile shots).
- **Geography & time trends:** Poland (`81.0%`, `133,963` clicks) and the Czech Republic (`10.9%`, `18,003` clicks) account for over `91%` of traffic, with Czech visitors browsing slightly deeper (`7.96` vs. `6.84` clicks/session). Daily clicks peaked in April (`1,606.6/day`) before stabilising around `1,075–1,150/day` across May–August.
- **Engagement & conversion-intent proxy:** Overall bounce rate (1-click sessions) is `21.0%` (`5,042` sessions). Deep / High-Intent sessions (`16+` clicks) make up just `10.3%` of sessions (`2,471`) yet generate `40.2%` of all clicks, browse `3.11` categories on average, and revisit the same product in `73.9%` of sessions.

## Business Recommendations

1. **Prioritise Page 1 Top-Left & Top-Middle slots:** Rotate high-margin and seasonal hero items into the highest-visibility grid positions (`41%` combined click share).
2. **Reduce early-page drop-off:** Add smarter filters, quick-view previews, and related-style recommendations on Page 1 to lower the `21.0%` bounce rate.
3. **Standardise en-face thumbnails:** Lead product listings with en-face model photography (`74.0%` click share) and use profile shots as secondary views.
4. **Nudge high-intent repeat viewers:** Trigger size-availability cues or bundle prompts for shoppers revisiting models or browsing 3+ categories.
5. **Localise for Central Europe:** Prioritise Polish and Czech language, currency, and shipping clarity (`>91%` of total clicks).

## Limitations

- **No explicit checkout/purchase flag:** The dataset logs browsing clicks rather than confirmed orders, so session depth and repeat product views serve as conversion-intent proxies.
- **Partial August 2008 window:** Data ends on August 13, 2008 (`13` active days), requiring daily-average normalisation for monthly comparisons.
- **Generic TLD IP buckets:** Some traffic resolves to `.net`, `.com`, or unidentified IP codes rather than specific countries.

## How to Run

1. Download `e-shop clothing 2008.csv` from the [UCI repository](https://archive.ics.uci.edu/dataset/553/clickstream+data+for+online+shopping) and place it in `data/`.
2. Install required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter from the project root and run `notebooks/04_Online_Shopping_Clickstream_Analysis.ipynb`.

## Resume Project Description

> **E-Commerce Clickstream & Customer Behaviour Analysis using Python** — Analysed 165K+ online shopping clickstream events across 24,026 sessions using Python, Pandas, Matplotlib, and Seaborn to uncover page-depth drop-off, 2×3 screen-layout hotspots, pricing dynamics, and high-intent browsing segments.