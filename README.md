# YouTube Trending Video Analytics

## Objective
Analyze the "Trending YouTube Video Statistics" dataset (US region) to uncover patterns in what content trends and performs best on YouTube — specifically, which video categories and individual videos achieve the highest reach.

## Dataset
- Source: [Trending YouTube Video Statistics](https://www.kaggle.com/datasets/datasnaek/youtube-new) (Kaggle, by datasnaek)
- File used: `USvideos.csv`
- Not included in this repo due to size — download it from the link above and place it in the project folder to reproduce results.

## Tools Used
- SQLite (DB Browser for SQLite)
- SQL
- Excel

## Steps
1. Imported the Trending YouTube Video dataset (US region) into SQLite using DB Browser.
2. Checked data quality — confirmed no missing values in key fields (views, category, title).
3. Identified and removed true duplicate records (same video and same trending date appearing twice) by creating a deduplicated table (`videos_clean`) using SQL.
4. Wrote SQL aggregation queries to rank video categories by average views and to surface the top-performing individual videos.
5. Mapped numeric category IDs to their real names (e.g., 10 = Music, 20 = Gaming) for readability.
6. Visualized average views by category as a bar chart in Excel.

## Key Findings
- **Music** dominates trending content by a wide margin, averaging **6.2M+ views** per trending video — nearly double the next-highest category (Film & Animation).
- **"This Is America" by Childish Gambino** was the top-performing individual video in the dataset.
- Category ranking by average views: Music > Film & Animation > Nonprofits & Activism > Gaming > Entertainment.

## Files in this Repo
| File | Description |
|---|---|
| `queries.sql` | SQL queries used for deduplication and category/video ranking |
| `youtube_trending.db` | SQLite database with the cleaned dataset |
| `category_chart.png` | Bar chart of average views by category |
| `YouTube_Trending_Video_Analytics_Report.pdf` | Final 2-page project report |

## Conclusion
These findings suggest that content creators and marketers aiming for broad visibility on YouTube should prioritize music-related content and cross-promotion, given music's outsized reach on the platform.

> Note: Dataset (.csv) and database (.db) files are not included in this repo due to file size limits — see the Dataset section above to download them.