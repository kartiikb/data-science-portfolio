---
title: Karthik Babu Thelukuntla | Data Science Portfolio
---

# Karthik Babu Thelukuntla

## About me

I am a student at the University of Macau, taking CISC7204 (Data Science). I like turning messy public data into clear, honest answers: careful cleaning, simple statistics, and charts that a non-specialist can read.

## Technical skills

- **Python**: data cleaning and analysis scripts
- **pandas**: merging, reshaping and summarising tabular data
- **SQL**: querying and aggregating relational data
- **PySpark**: distributed processing of larger datasets
- **matplotlib**: publication-style charts
- **GitHub**: version control, documentation and GitHub Pages

## Project showcase

### World Happiness 2015–2019: Who Changed Most, and What Goes With Happiness?

**Research question:** How did national happiness scores change from 2015 to 2019, which countries changed the most, and how did the factors associated with happiness compare across years and regions?

**Data:** World Happiness Report 2015–2019 (Kaggle, CC0 Public Domain). I harmonised five yearly files with different column names and country spellings.

![Largest increases and decreases in happiness score, 2015-2019](images/01_score_change_top_bottom.png)

**Key findings**

- Across the 152 countries present in both 2015 and 2019, the average score barely moved (mean change +0.057 points on a 0–10 scale). 80 countries improved and 72 declined.
- Benin rose the most (+1.543) and Venezuela fell the most (−2.103).
- Central and Eastern Europe had the largest regional gain (+0.229), and Latin America and Caribbean fell (−0.184).
- In every year, GDP per capita (r = 0.78–0.82), social support and healthy life expectancy were the factors most strongly associated with the score. Generosity's correlation fell from 0.185 to 0.091.

**Limitation:** The factor columns are the report's own estimated contributions to the score, not independent measurements. The results therefore show association only, not causation.

**Code and full write-up:** [github.com/kartiikb/data-science-project](https://github.com/kartiikb/data-science-project)

**Status:** Completed
