# 🏏 IPL 2022 – Exploratory Data Analysis

## 📌 Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on IPL 2022 match-level data using Python.

The objective is to analyse team performances, toss decisions, match outcomes, venue statistics, scoring patterns and selected player performances through data manipulation and visualisation.

The analysis helps identify patterns and trends within the IPL 2022 dataset and presents them through meaningful charts and observations.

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

Some important observations from the analysis:

1. Gujarat recorded the highest number of match wins (12).
2. Gujarat achieved the highest calculated win percentage (75%).
3. Chennai and Mumbai recorded the highest number of losses (10 each).
4. Hyderabad won the highest number of tosses (10).
5. The toss winner also won 36 out of 74 matches (48.6%).
6. Teams chasing and defending each won 37 matches (50% each).
7. Wankhede Stadium hosted the highest number of matches (21).
8. The average first-innings score was 171.12, while the average second-innings score was 158.54.
9. Quinton de Kock recorded the highest individual score of 140 runs.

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

*The structure above is a suggested organisation. Adjust the filenames to match the files you actually upload.*

## ⚠️ Limitations

- The analysis uses only the available columns and records in the supplied dataset.
- Match-level summaries do not provide ball-by-ball details or complete player-season statistics.
- Top-scorer and best-bowler frequencies represent appearances in summary columns, not total runs or wickets.
- Team win percentage uses appearances in the two team columns as the matches-played denominator.
- Venue-level observations are descriptive and do not establish that a stadium inherently favours batting, bowling, chasing or defending.
- Descriptive relationships do not establish causation.

## 📝 Conclusion

This project demonstrates how Python can be used to explore cricket match data, perform data preparation, create meaningful visualisations and extract insights.

Through this analysis, I strengthened my practical understanding of data cleaning, feature engineering, exploratory data analysis and data visualisation.

This project is part of my ongoing journey in **Data Analytics**, and I look forward to applying these skills to more real-world datasets and projects.

---

**If you find this project interesting, feel free to explore the notebook and report!**

⭐ Thank you for visiting this repository.

### Author
**Satwik Kumar Reddy Konala**

B.Tech – Computer Science and Engineering (Data Science)
