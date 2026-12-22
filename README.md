# 🌍 Earthquake Tracker – Interactive Tableau Dashboard

**[View the live dashboard on Tableau Public](https://public.tableau.com/app/profile/arailym.amir5535/viz/Earthquakedashboard_17975297215690/EarthquakeTracker)**

![Earthquake Tracker dashboard](earthquake-dashboard.png)

## Overview
A client needed a single dashboard to analyze and visualize global earthquake patterns using a 30-day sample of earthquake data. I built an interactive Tableau dashboard that lets users track earthquakes day by day and see every view update together.

## Client Requirements
- A map showing where earthquakes happened and their magnitude
- A list of the top 10 biggest earthquakes
- The percentage of earthquakes in each broad location (region)
- For each specific location: number of earthquakes, average magnitude and maximum magnitude
- Everything on one dashboard, connected to a single date filter that can step through one day at a time

## Data
- **Source:** Data Science Infinity course dataset
- **Period:** July 11 – August 10, 2022
- **Size:** 2,228 earthquakes across 91 locations and 8 broad regions
- **Fields:** id, datetime, latitude, longitude, magnitude, location, location-broad

> **Note:** Magnitude values are shown as provided in the course dataset (a scaled index, not the standard Richter scale). They still rank earthquakes correctly from smallest to largest.

## Dashboard Features
- **Earthquake Map:** each point is an earthquake, with color and size showing magnitude
- **Top 10 Largest Earthquakes:** table ranked by magnitude
- **% of Earthquakes by Region:** share of all earthquakes in each broad location
- **Location Breakdown:** count, average magnitude and max magnitude per location, side by side
- **Single Date Filter:** applied to all sheets, with arrows to move one day at a time

## Key Insights (full 30-day period)
- **North America** accounted for **53%** of all earthquakes, followed by Central America (20%) and Asia (12%).
- **Puerto Rico** (386), **Hawaii** (348) and **Alaska** (270) had the most earthquakes, but mostly low magnitudes.
- The largest earthquake in the sample was in the **Philippines**, and Chile appears 3 times in the top 10.
- Locations with fewer earthquakes, like **Japan** and **Indonesia**, had much higher average magnitudes. Frequency and intensity don't go together.

## Tools & Skills
- **Tableau Public:** calculated fields, Top N filtering, maps, percent-of-total, dashboard design
- **Data visualization:** building a dashboard from client requirements
- **Data validation:** checked raw data values against real-world scale and documented the difference

## Author
**Arailym Amir** – Data & Business Analyst
[Portfolio](https://arailym-amir.github.io) · [GitHub](https://github.com/arailym-amir)
