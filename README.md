# CSGO-DATAMINING-PROJECT
repository for comp 418-001 datamining CSGO project.


# Gameplay Patterns Associated with Winning Rounds on Dust2 in Competitive CS:GO

## Project Overview

This project uses data mining techniques to analyze competitive Counter-Strike: Global Offensive (CS:GO) matches played on Dust2. The goal is to identify gameplay patterns and relationships between in-game events and round outcomes that may help explain what contributes to winning rounds.

## Dataset

The project uses the **CS:GO Competitive Matchmaking Data** dataset from Kaggle.

- [Kaggle Dataset – CS:GO Competitive Matchmaking Data](https://www.kaggle.com/skihikingkevin/csgo-matchmaking-damage)
- Original file used: `mm_master_demos.csv`
- The analysis filters the original dataset to include Dust2 matches and aggregates damage events into round-level data.

The original dataset is not included in this repository due to its size.

## Methods

Three data mining techniques were used:

- **DBSCAN:** Identifies clusters in player positioning during successful post-plant scenarios.
- **Apriori:** Discovers associations between gameplay events, economy conditions, and round outcomes.
- **Random Forest:** Classifies round winners using round-level gameplay features and identifies influential variables.

## Key Results

- **DBSCAN:** Identified distinct player-positioning clusters at both bombsites.
- **Apriori:** Found strong associations between economic advantages, bomb plants, and round outcomes.
- **Random Forest:** Achieved **85.51% accuracy** when predicting round winners on a match-separated test set.

## Repository Contents

- `notebooks/` – Jupyter notebook containing the analysis, code, and explanations.
- `report/` – Final project report.

## Requirements

The project uses Python and the following libraries:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- mlxtend
- jupyter

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Reproducing the Analysis

1. Download the original dataset from Kaggle.
2. Place the required CSV file in the expected data location.
3. Install the required Python packages.
4. Open and run `notebooks/CSGO_gameplay_patterns.ipynb` in Jupyter Notebook.

## Author

Aaron Fowler

Data Mining 418-001 Project w/ Dr. Kumari