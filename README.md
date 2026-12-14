# Mobile Phone Usage During FC Barcelona Matches
**More than just football: Força Barça, Just One Quick Check…**

## Overview
This repository contains the data and exploratory data analysis (EDA) investigating personal mobile phone usage patterns during 14 official FC Barcelona matches. The study examines screen time, unlock frequency, and usage dynamics across match contexts (pre-match, first half, half-time, second half, and post-match) as well as external factors such as match results, competition type, and watching environment.

## Repository Structure
* `fcb_mobile_usage.ipynb`: Main Jupyter Notebook containing data cleaning, exploratory visualizations, and statistical hypothesis testing.
* `matches_fcb_results.csv`: Dataset containing match metadata (date, opponent, competition, final score, outcome, and viewing context).
* `matches_fcb_mobile.csv`: Dataset containing mobile phone usage metrics (screen time in minutes, number of unlocks, and primary app categories used per match phase).
* `requirements.txt`: Python dependencies required to reproduce the analysis.

## Setup & Reproducibility
To reproduce the analysis locally, ensure all files remain in the root directory and run:

1. **Clone the repository:**
   `git clone https://github.com/bernatnogueras/fcb-matches-mobile-usage.git`
   `cd fcb-matches-mobile-usage`

2. **Install dependencies:**
   `pip install -r requirements.txt`

3. **Run the notebook:**
   `jupyter notebook`

## Key Hypotheses Explored
* **Match Outcome & Screen Time:** Evaluating whether unfavorable results (draws/losses) trigger higher phone usage compared to victories.
* **Match Phase Dynamics:** Analyzing peaks in screen time and unlocks across pre-match, active play halves, half-time, and post-match intervals.
* **Social & Competition Context:** Assessing how watching alone versus with friends/family and the importance of the competition influence distraction levels.

## Generative AI Statement
Generative AI tools (Claude, ChatGPT, and Gemini) were used during this project to assist with code structuring, debugging visualization scripts, and refining the clarity of the documentation. All data collection, analytical decisions, and interpretations were performed and verified by the author.
