# Roblox Games Data Analysis

Exploratory data analysis on the top 1,000 Roblox games dataset (from Kaggle) using Python, pandas, and NumPy.

## Key Findings
- **Total games analyzed:** 1,000
- **Mean active players:** 5,736
- **Median visits:** ~91.8M
- **Top active titles:** Blox Fruits, Brookhaven RP, Dress To Impress
- **Engagement insight:** Among games with 100M+ visits, tycoon and simulator titles achieved some of the highest like ratios.

## Cleaning & Metrics
- Removed commas and cast `Active`, `Visits`, `Favourites`, `Likes`, `Dislikes`, and `Rating` to numeric types.
- Computed `fav_to_visit_pct` and `like_ratio_pct`.
