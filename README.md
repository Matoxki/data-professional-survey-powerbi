# Data Professional Survey Dashboard — Power BI

## Overview
A Power BI dashboard analyzing survey responses from 630 data professionals, covering salary, job satisfaction, career-switch patterns, and demographics. The project explores what the data field actually looks like from the inside — compensation by role, satisfaction across multiple dimensions, and how difficult people found breaking into the industry.

## Business Questions Addressed
- How does salary vary by job title (Data Analyst, Data Engineer, Data Scientist, Data Architect, etc.)?
- What are the most popular programming languages among data professionals, and does this vary by role?
- How satisfied are professionals with their salary, work/life balance, coworkers, management, and growth opportunities?
- How difficult is it, in practice, to break into a data career?
- What does the demographic makeup of the field look like (age, gender, country, ethnicity, education)?

## Dataset
Survey data with 630 responses across 28 fields, including:
- Role, industry, years, and salary band
- Multi-dimension satisfaction ratings (salary, work/life balance, coworkers, management, upward mobility, learning opportunities) on a 1–10 scale
- Career-switch history and difficulty rating for breaking into the field
- Demographics: age, gender, country, education level, ethnicity

## Process
1. **Data cleaning (Power Query):** Salary bands (e.g., "106k–125k") required parsing into usable numeric ranges for aggregation and averaging. Categorical fields (job title, country, ethnicity) were standardized for consistent grouping.
2. **Data modeling:** Built measures to average satisfaction scores across multiple sub-dimensions and calculate weighted averages by job title and country.
3. **Visualization:** Built KPI cards (average age, participant count), salary-by-role comparison, favorite language breakdown by role, geographic distribution, satisfaction gauges, and a career-difficulty breakdown chart.

## Key Insights
- Average participant age: **29.87**, across **630** respondents.
- Work/life balance satisfaction averaged **5.74/10** and salary contentment averaged **4.27/10** — professionals report being notably less satisfied with pay than with balance.
- **42.7%** found breaking into the data field "difficult," with a further **6.98%** rating it "very difficult" — nearly half the field reports a challenging entry, an honest counterpoint to "just learn SQL and get hired" narratives.
- The United States and India represented the largest participant pools, with the UK and Canada also well represented.
- Python was the clear favorite programming language overall, though this varied notably by role.

## Tools Used
Power BI Desktop (Power Query, Data Modeling, DAX)

## Notes on Data
This project was built following a guided tutorial (Alex The Analyst — Data Professional Survey Breakdown), using a real, publicly shared survey dataset. It was completed to strengthen skills in categorical data cleaning, satisfaction/rating aggregation, and demographic segmentation — distinct from the transactional/financial modeling focus of the retail sales dashboard project in my other repository.

## Screenshots

![Data Professional Survey Dashboard](./screenshots/survey-dashboard.png)
