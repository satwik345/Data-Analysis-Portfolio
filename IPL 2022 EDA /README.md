# 🏏 IPL 2022 – Exploratory Data Analysis

## 📌 Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on IPL 2022 match-level data using Python.

The objective is to analyse team performances, toss decisions, match outcomes, venue statistics, scoring patterns and player performances through data manipulation and visualisation.

The analysis identifies patterns and trends within the IPL 2022 dataset and presents them through meaningful charts and observations.

## 🎯 Project Objectives

- Analyse team-wise match wins and losses.
- Examine the relationship between toss results and match outcomes.
- Compare matches won while chasing and defending.
- Explore venue-wise match distribution and performance.
- Analyse average innings scores and wickets.
- Identify notable batting and bowling performances.
- Summarise important findings using visualisations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Development environment |

## 📂 Dataset Description

The dataset contains IPL 2022 match-level information.

| Property | Details |
|---|---|
| Total records | 74 matches |
| Total columns | 20 |
| Teams | 10 |
| Unique venues | 6 |
| Missing values | 0 |

The dataset includes information about:
- Teams participating in each match
- Toss winner and toss decision
- First and second innings scores
- Wickets lost in each innings
- Match winner and victory margin
- Player of the Match
- Top scorer and highest score
- Best bowling performance

## ⚙️ Project Workflow

### 1. Data Loading and Inspection
- Imported the dataset using Pandas.
- Examined the dataset structure, columns and data types.
- Checked missing values and dataset dimensions.

### 2. Data Preparation and Feature Engineering

Created additional analytical columns:

- `match_loser` – Identifies the losing team.
- `venue_city` – Extracts the city from venue information.
- `venue_stadium` – Extracts the stadium name.
- `toss_match_winners` – Identifies whether the toss winner also won the match.
- `highest_wickets` – Extracts the wicket component from the best bowling figures.

### 3. Exploratory Data Analysis

The project covers the following analysis:

**Team Performance**
- Total matches won and lost by each team.
- Team-wise win percentage.
- Total tosses won.
- Teams winning both the toss and match.

**Toss Analysis**
- Relationship between toss results and match outcomes.
- Toss decision analysis (batting or fielding).
- Comparison of toss winners who won or lost their matches.

**Chasing vs Defending**
- Matches won while chasing.
- Matches won while defending.
- Team-wise chasing and defending performance.

**Venue Analysis**
- Number of matches played at each stadium.
- Venue-wise chasing and defending results.
- Average innings scores across venues.
- Average wickets lost across venues.

**Player Performance**
- Highest individual score.
- Highest wickets taken in a match.
- Player of the Match award frequency.
- Players frequently listed as top scorers and best bowlers.

## 📊 Key Findings

The following insights were identified through the analysis of IPL 2022 match data:

### Team Performance
1. Gujarat had the most wins (12), while Chennai and Mumbai had the most losses (10 each).
2. Gujarat had the highest win percentage (75%).

### Toss Analysis
3. Gujarat had the most matches won after winning the toss (7), while Mumbai had the most toss wins followed by match losses (6).
4. Hyderabad won the most tosses (10).
5. Winning the toss does not guarantee winning the match, as the toss winner and match winner were the same in only 48.6% of matches.

### Chasing vs Defending
6. Gujarat won the most matches while chasing (8), while Rajasthan and Lucknow won the most matches while defending (7 each).
7. Chasing and defending had almost equal success rates (50%), with 37 wins each.

### Venue Analysis
8. Maharashtra Cricket Association Stadium appeared to favour defending teams, with more wickets falling in the second innings.
9. Wankhede Stadium appeared to favour chasing teams.
10. Narendra Modi Stadium appeared to be bowling-friendly, with more wickets falling in the first innings and generally lower scores. However, the small sample size makes it difficult to confirm this trend.
11. Eden Gardens appeared to be batting-friendly, with the highest average scores and lowest bowling average. However, the small sample size makes this trend difficult to confirm.
12. The average first-innings score was 171.12, while the average second-innings score was 158.54.

### Player Performance
13. Quinton de Kock won 2 Player of the Match awards, was his team's top scorer 5 times, and scored the highest individual score of 140.
14. Yuzvendra Chahal, Umran Malik, Jasprit Bumrah and Wanindu Hasaranga took the most wickets in a single match (5 each).
15. Jos Buttler won 3 Player of the Match awards and was his team's top scorer 7 times.
16. Yuzvendra Chahal recorded the best bowling figures, taking 5 wickets in a match.
17. Kuldeep Yadav won 4 Player of the Match awards and recorded 3 five-wicket bowling performances.

## 📈 Visualisations

The project uses multiple visualisation techniques, including:

- Horizontal bar charts
- Grouped bar charts
- Pie charts
- Comparative statistical charts

These visualisations help communicate team performance, toss outcomes, venue statistics and player performances.

## 📁 Project Structure

```text
IPL-2022-EDA/
│
├── IPL_2022_EDA.ipynb
├── IPL_2022_EDA_Report.pdf
├── IPL_2022_EDA_Report.docx
├── README.md
│
└── dataset/
    └── ipl.csv
```

*Adjust the filenames to match the files you actually upload.*

## ⚠️ Limitations

- The analysis uses only the available columns and records in the supplied dataset.
- Match-level summaries do not provide ball-by-ball details or complete player-season statistics.
- Top-scorer and best-bowler frequencies represent appearances in summary columns, not total runs or wickets.
- Team win percentage uses appearances in the two team columns as the matches-played denominator.
- Venue-level observations are descriptive and do not establish that a stadium inherently favours batting, bowling, chasing or defending.
- Small sample sizes at certain venues limit the reliability of venue-based conclusions.
- Descriptive relationships do not establish causation.

## 📝 Conclusion

This project demonstrates how Python can be used to explore cricket match data, perform data preparation, create meaningful visualisations and extract insights.

Through this analysis, I strengthened my practical understanding of data cleaning, feature engineering, exploratory data analysis and data visualisation.

This project is part of my ongoing journey in **Data Analytics**, and I look forward to applying these skills to more real-world datasets and projects.

---

⭐ If you find this project interesting, feel free to explore the notebook and report!

**Thank you for visiting this repository.**

### Author
**Satwik Kumar Reddy Konala**

B.Tech – Computer Science and Engineering (Data Science)
