# The Three-Point Era: What Actually Predicts Winning in the NBA?

## Author: Ahmed Shahzad (AhmedS05)

## Project Description:

This project examines how the NBA's shift away from mid-range shots towards three-point shooting has changed which team statistics are most tied to winning. It uses team data from the 1990-91 season to the most recent completed season (2025-2026), cleaned for analysis.Statistical tests are used to examine which statistics are most strongly related to win percentage and whether differences in three-point attempts and shooting between teams and across eras play a role in this. The findings are presented with static charts and an interactive dashboard allowing users to explore the data. Finally, the project discusses its conclusions and limitations, along with how external factors, such as rule changes, influenced the result

**Live Dashboard:** https://ahmeds05.github.io/nba-three-point-analysis/dashboard/three_point_era_dashboard.html


## Project Outline:

Overall Plan - Collect and clean the data, describe it, and test the research questions using statistical methods and tests. Then visualize the results and build an interactive dashboard to display the findings. Finally, present the conclusions and the scope/limitations of the findings.

### Research Questions:
- How has the number of three-point attempts per game changed over time (1991-2026)?
- Do playoff and non-playoff teams differ in their three-point shooting?
- Which team statistics best predict win percentage, and does this change from era to era?

### Interface:
- Analysis is done in Jupyter notebooks so each step can be documented, explained, and rerun
- An interactive dashboard is built using Plotly
- Users can filter by stat and era (defined by me) to view statistics
- Charts are labeled and clear to read/decipher

### Data Collection and Storage:
- NBA team statistics come from NBA Stats (1947-present) by Sumitro Datta, scraped from Basketball-Reference (https://www.kaggle.com/datasets/sumitrodatta/nba-aba-baa-stats)
- The fields used include team, season, wins, losses, win percentage, playoffs, three-point attempts and percentage, field-goal percentage, ratings, pace, etc.
- Raw data is stored in data/raw/ and cleaned data in data/cleaned/


### Data Analysis and Visualization:

**Cleaning:**
- Filter the data to the seasons and teams relevant to the analysis
- Use per-game statistics and win percentage so shortened seasons are comparable
- Check for missing values and decide how/whether to drop or fill values based on MCAR, MAR, MNAR
- Remove duplicates, standardize the format, fix incorrect data, and check for outliers
- Group seasons by era to compare eras

**Descriptive Statistics:**
-  Compute mean, median, mode, standard deviation, and confidence intervals for key statistics and check distribution

**Statistical Tests:**
- ANOVA with Tukey test
- Two-sample t-test to compare teams (playoff vs non-playoff)
- Correlation to see which statistics are most related to win percentage
- Effect sizes and p-values computed

**Visualizations:**
- Matplotlib and Seaborn for static charts (line charts, box plots, bar charts, a heatmap, and scatter plots)
- Plotly for an interactive dashboard with dropdown filters
- Each chart includes an explanation of what it represents

## Repository Structure:
- `data/`: raw and cleaned data
- `notebooks/`: data audit, cleaning and statistics, static visualizations, and dashboard notebooks (01-04) with code and markdown
- `figures/`: saved static charts
- `dashboard/`: interactive dashboard HTML file

## How to Run:
1. Install the required packages: `pip install -r requirements.txt`
2. Run the notebooks in order (01 to 04)