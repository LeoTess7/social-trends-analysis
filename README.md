# 📱 Social Media Trends Analysis

Analyzing Google Search trends data using PyTrends API to uncover patterns in music, movies, and seasonal searches from 2019–2026.

## Questions explored
- Which artists dominated search interest from 2019–2026?
- Can we see movie release dates and viral moments in the data?
- Which countries show the highest interest in specific artists?
- What seasonal patterns repeat year over year?

## Key Findings
- Barbenheimer weekend (July 2023) is visible as a double spike in movie search trends
- Twenty One Pilots maintains consistent search interest across Latin America (Mexico leads with 100)
- Seasonal trends like Halloween and Christmas repeat with predictable patterns year over year
- Search interest for related queries shows "twenty one pilots tour" dominates at 100% relative interest
- Movie search data reveals Avatar's recent surge in December 2025

## Tech Stack
- Python 3.9
- PyTrends
- pandas
- matplotlib
- seaborn
- Jupyter Notebook

## How to run
1. Clone this repo
2. Install dependencies: `pip install -r requirements.txt`
3. Open `trends.ipynb`
4. Run all cells — data is fetched live from Google Trends

## Customize it
Change the `keywords` list to any search terms you want:
```python
keywords = ['Twenty One Pilots', 'Linkin Park', 'HEALTH band']
```