# College Town Housing Dashboard

Explore residential sales in college towns through an interactive dashboard built from the College-town home sales dataset. The analysis compares prices, market timing, property taxes, monthly sales, and distance from campus across 18 cities and 11 university areas.

## Live website

[Open the College Town Housing Dashboard](https://erenaksoy24.github.io/college-town-housing-dashboard/)

## What the dashboard covers

The ten questions examine:

1. Which city has the highest median sale price?
2. Which city's mean sale price is furthest above its median, including extreme prices?
3. How city mean-price rankings change when the valid-price rule is applied.
4. How campus-area median prices changed from 2024 to 2025.
5. Median days on market by campus area.
6. Annual property tax as a share of sale price by campus area.
7. The lowest median sale price for a selected exact bedroom count.
8. The shortest median days on market within a selected price range.
9. Monthly sale counts for a selected city and year.
10. Sale distances from campus within a selected budget and bedroom requirement.

Q1–Q6 present fixed results. Q7–Q10 have controls that update their answers and charts.

### Interactive Housing Explorer

The Explorer filters valid-price sales by city, year, bedrooms, price, living area, and garage status. It displays a median price and sale count, maps selectable city locations, compares two cities, and provides a sortable results table. Filter selections can be shared through the page URL, and the display supports light and dark modes.

### Insights

The Insights section discusses data quality and the use of a coding agent. Its Athens comparison shows how excluding four sales above $5 million changes the mean while leaving the median unchanged.

## Data and methods

The site reads the original 35,442-row dataset at `data/college_town_home_sales.csv`; the source data is unchanged. Unless a question specifies otherwise, valid-price analyses include sales from $10,000 through $5,000,000, inclusive. Q2 includes all sale prices to show how extreme values affect the mean, and Q9 counts dated sales without filtering by price. Days on market is the contract date minus the list date; records without both dates are excluded.

**Dataset citation:** College-town home sales dataset, version 1.0 (2026). University of Illinois–Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.

## Development

The website was built with OpenAI Codex using HTML, CSS, and JavaScript. Development proceeded through iterative implementation and review: first the dashboard and Housing Explorer, then improvements to the interactive map, followed by typography, layout, chart styling, and finishing details for controls and accessibility.
