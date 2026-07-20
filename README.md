# Covid 19 Dashboard: [Live Report](https://app.fabric.microsoft.com/view?r=eyJrIjoiMzFiZWI2YmMtNDNkNy00NGI3LTgzZTEtOTU1ZDY1ZThmMTBiIiwidCI6IjZhNjhlMmQxLWQ4OGQtNDEyYi1iOTgyLWQ0YWVkNWY1MTcxNiJ9)

## Table of Contents

- [1) Introduction](#1-introduction)
- [2) Data Model](#2-data-model)
- [3) Dashboard Pages](#3-dashboard-pages)
- [4) Insights](#4-insights)
- [5) Conclusions](#5-conclusions)

## 1) Introduction: 
This Power BI dashboard provides a comprehensive analysis of COVID-19 trends across European Union countries, built on a star-schema data model covering cases & deaths, testing volumes, and hospital/ICU capacity. The dashboard is designed to help public health stakeholders, policymakers, and analysts monitor pandemic trends, assess healthcare system strain, and identify country-level patterns over time.

As a continuation of covid 19 project on Azure, the link for the Azure resource exported can be accessed [Here](https://github.com/minhD03/covid19-project.git)

The dashboard aims to answer these questions:
- Which countries are experiencing disproportionate healthcare strain relative to their population, and is there a meaningful relationship between population size and hospital/ICU occupancy?
- How effectively is testing capacity keeping pace with case growth and where are positivity rates signaling under-testing?
- Which countries have the highest case fatality rates and are these outliers explained by testing gaps, healthcare capacity or reporting differences?
  
## 2) Data Model: 
![alt text](https://github.com/minhD03/covid19-dashboard/blob/2208e6f706657553063479bc346e112de76b3969/images/diagram-2.jpg)

Using Cases and Deaths record; testing and hospital admissions datasets, I combined it with my dim date to easier navigate the dashboard.

In covid19 project, I have used Azure Data Factory to Import data from ECDC using HTTP import and population dataset, followed by ingesting it into Azure Data Lake Gen 2. Using both Databricks and Azure Data Flow, I applied transformation to all 3 files and store it in Azure SQL Database as my Data Warehouse before using Power BI to take data from there:
![alt text](https://github.com/minhD03/covid19-dashboard/blob/2208e6f706657553063479bc346e112de76b3969/images/diagram-1.jpg)

For further detaails about transformation steps in Azure Data Factory, I have attached my Databricks transformation code and the steps for Cases and Deaths, Hosiptal Admissions and Testing below:

![alt text](https://github.com/minhD03/covid19-dashboard/blob/2208e6f706657553063479bc346e112de76b3969/images/transform-1.jpg)
![alt text](https://github.com/minhD03/covid19-dashboard/blob/2208e6f706657553063479bc346e112de76b3969/images/transform-2.jpg)
![alt text](https://github.com/minhD03/covid19-dashboard/blob/2208e6f706657553063479bc346e112de76b3969/images/transform-3.jpg)

## 3) Dashboard Pages:
![alt text](https://github.com/minhD03/covid19-dashboard/blob/2208e6f706657553063479bc346e112de76b3969/images/dashboard-1.jpg)
![alt text](https://github.com/minhD03/covid19-dashboard/blob/2208e6f706657553063479bc346e112de76b3969/images/dashboard-2.jpg)


## 4) Insights:
### a) Cases and Death Overview:
- With nearly 300k cases at peak, the number of cases withness a slight increase in the middle of 2020 before surging in October.
- Fortunately, the number of deaths recorded were not increased significantly, this indicated that the medical services are professional enough to hold the covid 19 pandemic.
- Although Russia, Germany and Turkey have the largest population, France, Spain and United Kingdowm were demonstrated with the most number of cases and deaths (45k and 38k).
- Furthermore, while Armenia and Luxembourg hold the most case rate (around 0.14), Ireland and San Marino had the most fatality rate (around 0.17).
### b) Testing and Hospital Capacity:
- While the Hospital cases increased remarkably with nearly 100k, it dropped down to nearly 50k at the end of 2020.
- Luckily, the ICU cases went up slowly before stablizing at around 10k.
- With the fast acts of medical services, the positive rate decreased from 0.46 to only 0.07.
- This can be further proven by a huge number of tested surging up with a slow rise of new cases  at the end of 2020.
- Among those countries, Luxembourg and Denmark demonstrated the most alert to this pandemic with 11 and 20 tested per 100 person.
- While most of the countries had high population with huge cases of hospital and icu cases, Bulgaria stands out with the least number of hospital and icu cases.

## 5) Conclusions:
Overall, the data tells a story of a pandemic that hit hard but was met with an increasingly effective response. While case counts surged dramatically toward the end of 2020, the relatively controlled death toll suggests that healthcare systems across the EU adapted quickly to manage patient outcomes, even under pressure. This is reinforced by the testing and hospital trends: as testing capacity ramped up significantly, positivity rates fell sharply and hospital occupancy, despite an initial spike, was brought back down by year-end, pointing to more effective case detection and patient management over time. With that said, the impact was far from uniform across countries. Larger nations like France, Spain, and the UK bore the heaviest absolute burden in cases and deaths, while smaller countries such as Armenia, Luxembourg, and San Marino saw disproportionately high rates relative to their population, a reminder that population size alone doesn't determine pandemic severity. Meanwhile, countries like Luxembourg and Denmark stood out for proactive testing strategies and Bulgaria's notably low hospital and ICU numbers, despite a sizable population, raises questions worth exploring further, whether that reflects genuinely lower spread, differences in healthcare capacity, or gaps in reporting. Together, these patterns suggest that response speed, testing intensity and healthcare infrastructure played a larger role in outcomes than population size alone, highlight the importance of country-specific strategies rather than a one-size-fits-all pandemic response.
