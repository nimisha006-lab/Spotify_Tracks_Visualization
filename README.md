# Spotify Tracks Dataset — EDA & Data Storytelling

## Dataset Overview
- **Source:** [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) (Kaggle)
- **Raw file:** `spotify_tracks.csv`
- **Shape:** 114,000 rows × 21 columns as loaded (including a leftover `Unnamed: 0` index column); 113,999 rows × 20 columns after cleaning
- **Feature types:**
  - Numerical: `popularity`, `duration_ms`, `danceability`, `energy`, `key`, `loudness`, `mode`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `tempo`, `time_signature`
  - Categorical: `track_id`, `artists`, `album_name`, `track_name`, `explicit`, `track_genre`
- **Genres:** 114 genres, each with exactly 1,000 tracks — the dataset is genre-balanced by design, not a natural sample of genre popularity.

## Images of Visualizations Created
1. ![Popularity Distribution](images/01_popularity_distribution.png)
2. ![Top 10 Genres](images/02_top_genres_bar.png)
3. ![Explicit vs Non-Explicit](images/03_explicit_vs_nonexplicit_count.png)
4. ![Danceability vs Popularity](images/04_danceability_vs_popularity_scatter.png)
5. ![Energy Distribution](images/05_energy_distribution_box.png)
6. ![Correlation Heatmap](images/06_correlation_heatmap.png)

## Data Cleaning Notes
- Dropped the unused `Unnamed: 0` index column (this was needed *before* checking for duplicates — while it was still present, `df.duplicated()` always returned 0, since that column is a unique row number, so it silently masked real duplicate rows).
- Removed 1 row with missing `artists` / `album_name` / `track_name` (all three were missing on the same row) via `dropna()`.
- Stripped extra whitespace from text columns.
- After cleaning: **450 fully duplicate rows** remain and were identifiable once the index column was removed. There are also **24,259 duplicate `track_id` values** — the same track logged once per genre it's tagged with — worth keeping in mind if you dedupe further for modeling, since removing them changes genre-level counts.

## Key Insights from Each Visualization
1. **Popularity distribution (histogram):** Popularity is centered in the low-to-mid range — mean ≈ 33, median = 35 — with a long tail out to 100. Most tracks never reach high popularity scores; big hits are the exception, not the norm.
2. **Top 10 genres (bar chart):** Because the dataset is genre-balanced (1,000 tracks per genre), the "top 10" are effectively tied — this chart reflects the sampling design rather than which genres are actually more popular in the real world.
3. **Explicit vs. non-explicit (count plot):** Non-explicit tracks dominate the dataset by a wide margin — 104,252 vs. 9,747 explicit tracks (roughly 91% vs. 9%).
4. **Danceability vs. popularity (scatter plot):** The relationship is very weak (r ≈ 0.035) — danceability on its own tells you almost nothing about how popular a track becomes, even though many popular tracks do sit in the moderate-to-high danceability range.
5. **Energy distribution (box plot):** Energy skews toward the higher end — median ≈ 0.69, with the middle 50% of tracks between 0.47 and 0.85 — most tracks in this dataset are fairly high-energy, with only a handful of low-energy outliers.
6. **Correlation heatmap:** Energy and loudness are strongly positively correlated (r ≈ 0.76), the clearest relationship in the feature set. Popularity itself, however, is weakly correlated with every individual audio feature — the strongest is `instrumentalness` at only r ≈ 0.095 — so no single audio attribute drives popularity on its own.

## Overall Conclusions
- Popularity is right-skewed and not well explained by any single audio feature — factors outside this dataset (artist recognition, playlist placement, marketing, release timing) are likely bigger drivers than raw acoustic properties.
- Energy and loudness move together closely, so the two carry overlapping information — worth keeping in mind to avoid redundant features in a future model.
- The dataset's exact genre balance (1,000 tracks each) means genre-count visualizations describe the sampling method, not real-world genre popularity — a useful caveat to state explicitly rather than let the chart imply otherwise.
- Non-explicit tracks vastly outnumber explicit ones in this sample.
- Danceability and energy each individually explain very little of the variation in popularity, reinforcing that predicting popularity will likely require combining multiple features (or external signals) rather than relying on any one audio metric.

## Files in this Repository
- `visualization.ipynb` — complete EDA, cleaning, and visualization workflow.
- `images/` — exported chart images referenced above.
- `README.md` — this file.
