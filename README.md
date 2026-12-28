# IPL 2022 Capstone Project — Exploratory Data Analysis

An exploratory data analysis (EDA) of match-level data from the **2022 Indian Premier League (IPL)** season. This project uses Python to uncover insights into team performances, toss decision trends, standout individual performances, and venue distributions.

## Dataset Overview

* **File:** `IPL.csv`
* **Dimensions:** 74 rows × 20 columns (zero missing values)
* **Key Columns:**
  * `date`, `venue`, `stage`: Match scheduling and location details
  * `team1`, `team2`, `match_winner`: Participating franchises and outcome
  * `toss_winner`, `toss_decision`: Toss results and choices
  * `first_ings_score`, `first_ings_wkts`, `second_ings_score`, `second_ings_wkts`: Innings totals
  * `won_by`, `margin`: Victory method (Runs vs. Wickets) and margin
  * `player_of_the_match`, `top_scorer`, `highscore`, `best_bowling`, `best_bowling_figure`: Individual match highlights

## Key Analyses & Insights

### 1. Team Performance & Match Outcomes
* **Most Match Wins:** Gujarat topped the chart with **12 wins**, followed by Rajasthan (**10**), Banglore (**9**), and Lucknow (**9**). Delhi and Punjab won **7** each, Kolkata and Hyderabad won **6** each, and Chennai and Mumbai won **4** each.
* **Toss Impact:** Winning the toss correlated with winning the match **48.65%** of the time.
* **Toss & Win Trends:** Visualized distributions for `toss_decision` (Field vs. Bat) and `won_by` (Runs vs. Wickets).

### 2. Key Player Performances
* **Most Player of the Match Awards:**
  * Kuldeep Yadav: **4**
  * Jos Buttler: **3**
  * Umesh Yadav, Quinton de Kock, David Miller, Umran Malik, K L Rahul, Rahul Tripathi, Hardik Pandya, Jasprit Bumrah: **2 each**
* **Top Scorers (cumulative match-high scores):** Jos Buttler (**651**) and Quinton de Kock (**377**).
* **Top Bowlers:** Extracted wickets taken from `best_bowling_figure` and visualized the top 10 bowlers by cumulative wickets in best-bowling spells.

### 3. Venue Analysis
Matches were heavily concentrated across four venues in Maharashtra:
| Venue | Matches Played |
| :--- | :---: |
| Wankhede Stadium, Mumbai | 21 |
| Dr DY Patil Sports Academy, Mumbai | 20 |
| Brabourne Stadium, Mumbai | 16 |
| Maharashtra Cricket Association Stadium, Pune | 13 |
| Eden Gardens, Kolkata | 2 |
| Narendra Modi Stadium, Ahmedabad | 2 |

### 4. Season Records & Highlights
* **Largest Victory Margin (by Runs):** Chennai — **91 runs**
* **Highest Individual Score:** Quinton de Kock — **140**
* **Best Bowling Figures (5-wicket hauls):**
  * Jasprit Bumrah: `5--10`
  * Wanindu Hasaranga: `5--18`
  * Umran Malik: `5--25`
  * Yuzvendra Chahal: `5--40`

## Tech Stack
* **Python**
* **Pandas** & **NumPy** — Data manipulation and aggregation
* **Matplotlib** & **Seaborn** — Data visualization
* **Jupyter Notebook** — Interactive analysis


