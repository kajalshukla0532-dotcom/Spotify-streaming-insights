# Spotify-streaming-insights
An interactive Power BI dashboard analyzing personal Spotify streaming history — built from raw JSON/CSV export data, cleaned in Excel, and visualized across four dedicated report pages.
Project Overview-
This project explores personal music listening patterns using Spotify's extended streaming history data, covering 149,000+ streaming events. The goal was to uncover listening habits, favorite artists and songs, platform usage, and skip behavior through a clean, branded, interactive dashboard.
Tools Used-
Microsoft Excel — Data cleaning, transformation, and preparation
Text to Columns for timestamp conversion
Formula-based feature engineering (Hour, Day, Month, Year, Minutes Played)
TRIM and Paste Special (Values) for text cleanup
Power BI Desktop — Data modeling, DAX-based aggregations, and dashboard design
Power Query for error handling and data transformation
Custom Spotify-branded theme (dark background, signature green accents)
Interactive page navigation using buttons
Dataset-
The dataset includes fields such as track name, artist, album, timestamp, derived time components (hour, day, month, year), minutes played, platform used, and playback reason codes (how each track started and ended, e.g. autoplay, skip, track completed).
Dashboard Pages-
1. Home-
Landing page with Spotify branding and navigation to all report sections.
2. Overview-
High-level summary of listening activity:
Total Minutes Played, Total Songs Played, Total Unique Artists, Total Unique Songs
Listening Trend over time
Platform Breakdown (Web Player, Android, iOS, etc.)
Listening by Day of Week
Listening by Hour of Day
3. Artists-
Deep dive into artist-level listening behavior:
Artist Performance Summary (table)
Artist Listening Distribution (treemap)
Top 10 Artists by Minutes Played
Top 5 Artists — Listening Share (donut chart)
Searchable artist list
4. Songs-
Song-level insights and skip behavior analysis:
Top 10 Most Played Songs
Skip Analysis (based on reason_end)
Songs by Reason Start
Searchable song list
Key Insights-
The majority of listening happened via Web Player, accounting for over 90% of total plays.
The Beatles emerged as the most-played artist across the dataset.
Listening activity shows clear peaks at specific hours of the day, reflecting daily routine patterns.
A notable portion of tracks were skipped shortly after starting, offering insight into content engagement.
Notes-
Data was cleaned to handle formatting issues (timestamp parsing, text encoding errors, duplicate rows) before being loaded into Power BI.
A small number of rows with unresolvable encoding errors (non-English special characters in track/album names) were removed during the Power Query error-handling step.
Tools: Excel, Power BI, Power Query
