# IPL-2022-_ANALYSIS
# 🏏 IPL 2022 Data Analysis | Capstone Project

## 📌 Project Overview

This project is an **IPL 2022 Data Analysis Capstone Project** developed using **Python in Google Colab**.

The objective of this project is to explore IPL 2022 match data and extract meaningful insights about **team performance, toss decisions, match outcomes, player performance, batting, bowling, and venues**.

The dataset contains **74 matches and 20 columns**, including match details, teams, toss information, innings scores, match winners, margins, Player of the Match, top scorers, highest scores, and best bowling figures.

## 🎯 Objectives

The project aims to answer questions such as:

* Which team won the most matches?
* What were the major trends in toss decisions?
* Does winning the toss increase the chances of winning the match?
* How many matches were won by runs versus wickets?
* Which players delivered standout performances?
* Which player achieved the highest individual score?
* Which bowlers recorded the best bowling figures?
* Which venues hosted the most matches?

## 🛠️ Tools & Technologies

* 🐍 **Python**
* ☁️ **Google Colab**
* 🐼 **Pandas**
* 🔢 **NumPy**
* 📊 **Matplotlib**
* 📈 **Seaborn**

The notebook imports Pandas, NumPy, Seaborn, and Matplotlib for data manipulation, statistical analysis, and visualization.

## 📂 Dataset

The project uses an IPL dataset loaded into a Pandas DataFrame from `IPL.csv`.

### Dataset Details

* **Rows:** 74
* **Columns:** 20
* **Total values:** 1,480
* **Missing values:** None

The dataset includes fields such as:

```text
match_id
date
venue
team1
team2
stage
toss_winner
toss_decision
first_ings_score
first_ings_wkts
second_ings_score
second_ings_wkts
match_winner
won_by
margin
player_of_the_match
top_scorer
highscore
best_bowling
best_bowling_figure
```

The notebook checks the dataset structure, size, missing values, and descriptive statistics before beginning the analysis.

## 🔍 Exploratory Data Analysis

### 1. Team Performance

The project analyzes the number of matches won by each team to identify the strongest-performing team in the tournament.

### 2. Toss Decision Analysis

The project examines whether teams chose to **Bat** or **Field** after winning the toss and identifies the overall toss-decision trend.

### 3. Toss Winner vs Match Winner

The analysis compares the team winning the toss with the team eventually winning the match to understand the impact of the toss on match results.

### 4. Wins by Runs vs Wickets

The project analyzes match victories based on whether teams won by **runs** or **wickets**, along with winning margins.

### 5. Player Performance

The project examines individual player performances, including top scorers, Player of the Match awards, and outstanding bowling performances.

### 6. Venue Analysis

The project analyzes the number of matches played at different venues during IPL 2022.

## ⭐ Key Findings

Based on the analysis performed in the notebook:

* 🏆 **Gujarat** was identified as the most successful team, with the highest win rate.
* 🪙 Teams generally preferred to **field first after winning the toss**.
* Toss victory did **not guarantee match victory**, indicating that the toss had limited impact on the final result.
* Matches were almost equally divided between victories by **runs and wickets**.
* Teams winning by runs generally recorded higher first-innings totals.
* 🏏 **Jos Buttler** was identified as one of the most consistent top-scoring batsmen.
* 🎯 **Yuzvendra Chahal** had the highest number of standout bowling performances in the analysis.
* 🏅 **Kuldeep Yadav** recorded the most Player of the Match awards.
* 💯 **Quinton de Kock** recorded the highest individual score in the dataset with **140 runs**.
* 🎯 The analysis identified **Yuzvendra Chahal (5/40), Umran Malik (5/25), Wanindu Hasaranga (5/18), and Jasprit Bumrah (5/10)** among the highest-wicket bowling performances.

## 📊 Visualizations

The project uses visualizations to make the analysis easier to understand, including:

* Team match-win bar charts
* Toss-decision count plots
* Toss winner vs match winner analysis
* Run vs wicket victory analysis
* Player-performance analysis
* Venue-wise match analysis

## 🧠 Conclusion

The analysis shows that IPL 2022 was highly competitive. Team performance, batting strength, bowling quality, and individual player performances had a greater influence on match results than simply winning the toss.

The dataset also demonstrates that both **batting first and chasing** can be successful strategies in T20 cricket.

## 📁 Project Structure

```text
IPL-2022-Capstone-Project/
│
├── IPL(2022)_CAPSTONE_PROJECT.ipynb
├── IPL.csv
└── README.md
```

## 🚀 How to Run the Project

1. Download or clone this repository.
2. Open `IPL(2022)_CAPSTONE_PROJECT.ipynb`.
3. Open the notebook in **Google Colab**.
4. Upload `IPL.csv` to the Colab environment.
5. Run the notebook cells sequentially.
6. Explore the analysis and visualizations.

## 👨‍💻 Author

**Your Name**

### ⭐ If you found this project interesting, please consider starring the repository!
