# Movie Data Analysis

Exploratory data analysis of a movie dataset covering 3,000 films released between 1980 and 2023. The project explores distributions, outliers, genre trends, director performance, and the relationship between budget, revenue, and audience ratings.

---

## Project Structure

```
.
movies-analysis/
│
├── data/
│   └── movies.csv
│
├── notebooks/
│   └── movies.ipynb
│
└── README.md
```

---

## Dataset

**File:** `movies.csv`  
**Rows:** 3,000 movies  
**Columns:** 14

| Column | Type | Description |
|---|---|---|
| `movie_id` | int | Unique identifier |
| `title` | str | Movie title |
| `release_year` | int | Year of release (1980–2023) |
| `genre` | str | Genre (8 categories) |
| `budget` | float | Production budget, $M |
| `revenue` | float | Box office revenue, $M |
| `runtime` | int | Duration, minutes |
| `imdb_rating` | float | IMDb rating (0–10) |
| `metascore` | float | Metacritic score (0–100) |
| `votes` | float | Number of IMDb votes, K |
| `director` | str | Director name |
| `main_actor` | str | Lead actor name |
| `oscar_nominations` | int | Number of Oscar nominations |
| `oscar_wins` | int | Number of Oscar wins |

**Genres:** Drama, Animation, Thriller, Action, Horror, Sci-Fi, Romance, Comedy

**Missing values:** `metascore` has ~14% missing values (422 rows); all other columns are complete.

---

## Analysis Overview

### 1. Data Cleaning
- Detected and handled missing `metascore` values using median imputation grouped by `imdb_rating`
- Validated data integrity (no negative budgets, revenues, or runtimes; Oscar wins ≤ nominations; IMDb ratings within 0–10)

### 2. Descriptive Statistics
- Computed mean, median, mode, standard deviation, IQR, skewness, and five-number summaries for all numerical features
- Analyzed frequency distributions for categorical features (genre, director, main actor)

### 3. Outlier Detection
- Applied IQR method across all numerical columns
- `budget`, `revenue`, and `votes` showed the most significant outliers, driven by blockbuster films

### 4. Distributions & Visualizations
- Histograms + KDE and box plots for: `oscar_nominations`, `oscar_wins`, `imdb_rating`, `runtime`
- Q-Q plot for `imdb_rating` to assess normality (compared to 68/95/99.7% rule)
- Correlation heatmap of all numerical features
- Budget vs. Revenue scatter plot

### 5. Genre Analysis
- Violin plots of IMDb rating distributions by genre
- Average profit margin per genre
- Genre with the highest median budget
- Genre with the most consistent ratings (lowest standard deviation)

### 6. Time Trends
- Average budget and IMDb rating over time (1980–2023) with 3-year moving averages
- Comparison of early-decade vs. late-decade rating averages

### 7. Director Performance
- Top 10 most prolific directors by movie count
- Per-director averages: IMDb rating, profit margin, Oscar nominations

---

## Requirements

```bash
pip install pandas numpy matplotlib seaborn scipy missingno
```

| Library | Purpose |
|---|---|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical computations |
| `matplotlib` | Base plotting |
| `seaborn` | Statistical visualizations |
| `scipy` | Q-Q plots, statistical tests |
| `missingno` | Missing value visualization |

---

## Getting Started

```bash
# Clone or download the project
git clone <your-repo-url>
cd movie-analysis

# Install dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook movies.ipynb
```

---

## Key Findings

- **Revenue and votes** show the highest variability across the dataset — blockbusters heavily skew the distributions.
- **Budget and revenue** are positively correlated, but a higher budget does not guarantee profitability.
- **Highly rated movies are not always the most profitable** — critical reception and commercial success diverge frequently.
- **Genre matters** for both ratings and profit margins; some genres consistently over- or underperform relative to their budgets.
- **Financial outliers** (a small number of blockbusters) account for a disproportionate share of total revenue.