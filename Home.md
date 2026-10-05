# MLB Road Team Impact on Ticket Prices 

## Project Overview

This project explores how the identity of a visiting MLB team impacts ticket prices in the home team's market.

The goal is to answer a simple question:

> **Do certain MLB teams increase ticket demand and prices when they play on the road?**

Some MLB franchises have large national fan bases, superstar players, historic brands, and strong rivalries. Because of this, hosting teams such as the New York Yankees or Los Angeles Dodgers may generate more demand than hosting an average MLB team.

Using game-level get-in ticket prices, I built a regression model to estimate the impact associated with each visiting team while controlling for other factors that can influence ticket prices.

---

## Research Questions

This project focuses on three questions:

1. Which MLB teams generate the highest ticket prices when playing on the road?
2. Does the visiting team still have an impact after accounting for the home market and timing of the game?
3. Which franchises generate the largest estimated **road-team ticket premium**?

---

## Methodology

The analysis was completed in Python using:

- **Pandas** for data cleaning and feature engineering
- **Statsmodels** for regression analysis
- **Matplotlib** for data visualization
- **Jupyter Notebook** for analysis and documentation

The original matchup data was separated into home and road teams.

For example:

`New York Yankees at Boston Red Sox`

becomes:

- **Road Team:** New York Yankees
- **Home Team:** Boston Red Sox

Additional features were created for:

- Month
- Day of the week
- Weekend vs. weekday

An OLS regression model was then used to estimate the road-team effect while controlling for the home team and calendar-related factors.

---

## Key Findings

The model identified several teams with particularly large estimated road-team ticket premiums:

| Road Team | Estimated Ticket Premium |
|---|---:|
| Los Angeles Dodgers | ~$27 |
| New York Yankees | ~$21 |
| Chicago Cubs | ~$10 |
| Boston Red Sox | ~$7 |
| New York Mets | ~$6 |

The **Los Angeles Dodgers and New York Yankees** showed the largest estimated road-market effects in the dataset.

These findings suggest that certain franchises may act as **"traveling demand engines,"** generating additional ticket-market demand outside of their home markets.

---

## Business Impact

Understanding road-team demand can potentially help sports organizations make better decisions around:

- Dynamic ticket pricing
- Revenue forecasting
- Marketing strategy
- Premium game classification
- Promotional planning
- Staffing and operations

For example, if historical data shows that a particular visiting team consistently produces higher ticket demand, an organization could account for that expected demand when developing its pricing and marketing strategy.

---

## Limitations

The current model does not account for every factor that could influence ticket prices.

Future versions of the analysis could incorporate:

- Team winning percentage
- Superstar players
- Starting pitchers
- Rivalry games
- Playoff implications
- Stadium capacity
- Weather
- Promotions
- Ticket inventory
- Secondary-market supply
- Time remaining until the game

Because of these limitations, the estimated premiums should be interpreted as **associations within the current dataset rather than purely causal effects**.

---

## Future Development

The next phase of this project will focus on incorporating additional data to better understand what drives MLB ticket demand.

Potential extensions include:

- Measuring the impact of team performance
- Identifying a "superstar player effect"
- Comparing ticket-price effects with attendance
- Measuring rivalry premiums
- Predicting ticket prices using machine learning
- Estimating the broader revenue impact of high-demand visiting teams

---

## Explore the Project

Use this Wiki to learn more about the project:

- **Data & Feature Engineering**
- **Regression Methodology**
- **Results & Visualizations**
- **Limitations & Future Work**
- **Reproducing the Analysis**

The complete Python analysis is available in the project's Jupyter Notebook.
