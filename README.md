# NBA Player Clustering: Identifying Player Archetypes with K-Means

K-Means clustering applied to five seasons of NBA per-game statistics to discover natural player groupings based on on-court performance — testing whether unsupervised machine learning can capture player roles more precisely than traditional position labels.

---

## Project Overview

Traditional NBA positions (PG, SG, SF, PF, C) have grown increasingly blurry in the modern game. A "center" who shoots threes and orchestrates pick-and-roll offense looks nothing like a rim-protecting big. This project uses K-Means clustering on normalized per-game stats to let the data define player archetypes organically — without any labels — across 889 players spanning the 2021–2025 NBA seasons.

The result is five statistically distinct clusters that map cleanly onto real functional roles: elite stars, 3-and-D wings, interior bigs, reserves, and end-of-roster/inactive players.

---

## Dataset

**Source:** NBA per-game statistics (2021–2025), scraped/aggregated from publicly available NBA data.

**File:** `nba_data_per_game.csv`

| Field | Description |
|-------|-------------|
| Player | Player name |
| Team | NBA franchise |
| Season | Season year |
| GP, W, L | Games played, wins, losses |
| Min | Minutes per game |
| PTS, FGM, FGA, FG% | Scoring and field goal efficiency |
| 3PM, 3PA, 3P% | Three-point stats |
| FTM, FTA, FT% | Free throw stats |
| OREB, DREB, REB | Rebounding |
| AST, TOV, STL, BLK, PF | Playmaking, defense, fouls |

**Preprocessing steps:**
- Multi-season data aggregated to per-player career averages (889 unique players)
- Non-performance columns dropped (Age, GP, W, L, DD2, TD3, FP, +/-)
- All remaining stats z-score normalized
- Outliers removed based on minutes played (|Z| > 2), leaving **871 players** for clustering

---

## Methodology

### 1. Feature Engineering
- Averaged stats across all seasons a player appeared in the dataset
- Created a `PTS_per_Min` efficiency feature
- Z-score normalized all performance metrics to prevent high-variance stats (like PTS) from dominating distance calculations

### 2. Optimal k Selection
Two methods were used to determine the number of clusters:
- **Elbow Method:** plotted within-cluster sum of squares (WCSS) across k = 1–14
- **Silhouette Method:** evaluated cluster cohesion and separation across k = 2–20

Both methods converged on **k = 5** as the optimal number of clusters.

### 3. K-Means Clustering
- Scikit-learn `KMeans` with k = 5, `random_state=42`
- Fit on 19 normalized performance features (PTS through PF)

### 4. Visualization
- **PCA** (2 components) for a fast linear projection of cluster separation
- **t-SNE** (perplexity=30, 1000 iterations) for a non-linear embedding that better preserves local cluster structure

---

## Key Findings

Five distinct player archetypes emerged from the data:

| Cluster | Label | n | Min | PTS | REB | AST | FG% | 3P% |
|---------|-------|---|-----|-----|-----|-----|-----|-----|
| 0 | Interior Bigs | 79 | 22.1 | 9.4 | 7.0 | 1.6 | 56.7% | 19.6% |
| 1 | End-of-Roster | 158 | 5.9 | 1.4 | 1.0 | 0.5 | 29.1% | 12.5% |
| 2 | 3-and-D Wings / Role Players | 196 | 24.6 | 10.8 | 3.6 | 2.6 | 43.8% | 35.2% |
| 3 | Reserves / Developing Players | 376 | 13.8 | 5.0 | 2.4 | 1.1 | 44.5% | 31.3% |
| 4 | Elite Stars | 62 | 32.8 | 20.8 | 6.3 | 4.8 | 47.1% | 35.0% |

**Cluster 4 (Elite Stars)** is the smallest cluster (62 players) and stands out on every metric — highest minutes, points, rebounds, assists, and shooting efficiency. Top representatives include Nikola Jokić and Victor Wembanyama.

**Cluster 0 (Interior Bigs)** is defined by a uniquely high FG% (56.7%) driven by high-percentage interior scoring, paired with strong rebounding and almost no three-point volume — a signature rim-running / post-scoring profile.

**Cluster 3 (Reserves)** is the largest cluster (376 players, 43% of the dataset), reflecting the NBA's deep bench and two-way contract pool.

**Key takeaway:** K-Means recovers roles that align with basketball intuition but aren't directly encoded in the data — validating that performance statistics carry enough signal to reconstruct functional archetypes without any position labels.

---

## Tools & Libraries

| Tool | Use |
|------|-----|
| Python 3 | Core language |
| pandas | Data manipulation and aggregation |
| scikit-learn | K-Means, PCA, Silhouette Score |
| matplotlib | Static visualizations (elbow, bar charts, scatter) |
| seaborn | Heatmaps and cluster profile plots |
| sklearn.manifold.TSNE | Non-linear dimensionality reduction |

---

## Repository Contents

```
├── Cuellar, David - Final Coding Part.ipynb   # Full analysis notebook
├── Cuellar, David - Final Technical Report.pdf # Written report
├── Cuellar, David - Final Presentation.pdf     # Slide deck
└── nba_data_per_game.csv                       # Raw dataset (5 seasons, 889 players)
```

---

## Running the Notebook

1. Clone the repo and install dependencies:
   ```bash
   pip install pandas scikit-learn matplotlib seaborn openpyxl
   ```
2. Open `Cuellar, David - Final Coding Part.ipynb` in Jupyter and run all cells.
   The notebook reads `nba_data_per_game.csv` from the same directory.

---

## About

Completed as part of an MS in Data Science at Northeastern University.
