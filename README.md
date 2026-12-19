\# AI \& Data Science Job Market Intelligence



\## Project Overview



The \*\*AI \& Data Science Job Market Intelligence\*\* project analyzes salary trends, job roles, employment arrangements, company sizes, geographic differences, and in-demand technical skills in the data and AI job market.



The project combines historical salary data with a newer job-postings dataset to identify important employment trends and understand which technical skills are frequently mentioned in job descriptions.



\## Business Objectives



\- Analyze salary differences across experience levels and job titles.

\- Identify higher-paying job roles and company locations.

\- Compare salary patterns across remote, hybrid, and on-site work arrangements.

\- Understand job distribution across company sizes and countries.

\- Identify the most frequently mentioned technical skills in data and AI job postings.

\- Present insights through an interactive Power BI dashboard.



\## Tools \& Technologies



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Power BI

\- DAX

\- Jupyter Notebook



\## Datasets Used



\### 1. Historical Salary Dataset



File: `ds\_salaries.csv`



Contains salary-related information, including:



\- Job title

\- Experience level

\- Employment type

\- Salary and salary currency

\- Salary in USD

\- Employee residence

\- Remote work ratio

\- Company location

\- Company size



\*\*Data preparation:\*\*

\- Original records: 607

\- Duplicate records removed: 42

\- Final cleaned records: 565

\- Missing values: None



Salary analysis uses `salary\_in\_usd` to ensure consistent currency comparison.



\### 2. Job Postings Dataset



File: `historical\_it\_job\_dataset\_v2\_privacy\_safe\_v6\_ai\_modified\_candidate.csv`



Contains job posting information, including job titles, descriptions, posting dates, company information, and job categories.



\- Original records: 27,665

\- Data-focused job postings analyzed: 16,607

\- Posting date range: January 2023 – September 2026



Technical skills were extracted from job descriptions and analyzed based on their frequency across postings.



\## Analysis Performed



\### 1. Salary Analysis

\- Average and median salary.

\- Salary by experience level.

\- Highest-paying job titles.

\- Salary differences by company location.



\### 2. Experience Analysis

\- Entry-level, Mid-level, Senior-level, and Executive-level salary comparisons.

\- Identification of higher-paying experience categories.



\### 3. Remote Work Analysis

\- Remote, hybrid, and on-site job distribution.

\- Average salary comparison by remote work arrangement.



\### 4. Geographic Analysis

\- Salary comparison across countries.

\- Job distribution by company location.

\- Identification of higher-paying locations.



\### 5. Company Size Analysis

\- Average salary comparison across small, medium, and large companies.



\### 6. AI Skills Intelligence

Technical skills analyzed include:

\- Python

\- SQL

\- Machine Learning

\- AWS

\- Azure

\- Tableau

\- Power BI

\- Data Engineering

\- LLMs

\- Generative AI



\## Key Findings



\### Salary Analysis



Average salary by experience level:



| Experience Level | Average Salary (USD) |

|---|---:|

| Entry | $61,643 |

| Mid | $87,793 |

| Senior | $138,375 |

| Executive | $199,392 |



The analysis shows higher average salaries across the more experienced job categories.



\*\*Highest average-paying job titles:\*\*

\- Data Analytics Lead – $405,000

\- Principal Data Engineer – $328,333

\- Financial Data Analyst – $275,000



These are dataset averages and should be interpreted with consideration for the number of records in each role.



\### Remote Work Analysis



| Work Arrangement | Job Records |

|---|---:|

| Fully Remote | 346 |

| On-site | 121 |

| Hybrid | 98 |



Fully remote roles account for the largest share of records in the historical salary dataset.



\### AI Skills Intelligence



Most frequently mentioned skills in the analyzed job postings:



| Skill | Job Postings | Percentage |

|---|---:|---:|

| Python | 11,357 | 68.39% |

| SQL | 11,051 | 66.54% |

| Machine Learning | 5,418 | 32.62% |

| AWS | 5,402 | 32.53% |

| Data Engineering | 4,363 | 26.27% |

| Azure | 3,505 | 21.11% |

| Tableau | 3,485 | 20.99% |

| Power BI | 2,952 | 17.78% |

| LLMs | 1,172 | 7.06% |

| Generative AI | 1,151 | 6.93% |



Python and SQL are the most frequently mentioned skills in the analyzed job postings.



\## Power BI Dashboard



The interactive dashboard contains two pages.



\### Page 1 – Salary \& Employment Overview



\- Median Salary

\- Most Common Role

\- Remote Job %

\- Average Salary by Experience Level

\- Top 10 Highest-Paying Job Titles

\- Job Distribution by Work Arrangement



\### Page 2 – Geography \& AI Skills Intelligence



\- Most Demanded Skill

\- Highest-Paying Role

\- Top 10 Countries by Average Salary

\- Average Salary by Company Size

\- Most Demanded Skills in Job Postings



\## Project Structure



```text

AI-Data-Science-Job-Market-Intelligence/

│

├── Dashboard/

│   └── AI\_Job\_Market\_Intelligence.pbix

│

├── Notebook/

│   └── AI\_Job\_Market\_Analytics.ipynb

│

├── Data/

│   ├── ds\_salaries.csv

│   └── historical\_it\_job\_dataset\_v2\_privacy\_safe\_v6\_ai\_modified\_candidate.csv

│

├── Output/

│   ├── cleaned\_salary\_data.csv

│   └── ai\_skills\_analysis.csv

│

└── README.md

```



\## Business Recommendations



1\. Job seekers should prioritize Python and SQL because they appear frequently in data and AI job descriptions.

2\. Developing cloud skills such as AWS and Azure can help candidates prepare for a wider range of technical roles.

3\. Experience and specialization are important factors to consider when evaluating salary opportunities.

4\. Employers can use skill-demand insights to identify frequently requested technical capabilities.

5\. Salary comparisons should consider job title, experience, location, and company size rather than relying on a single average.



\## Limitations



\- The salary dataset covers historical records from 2020–2022 and does not represent current salary offers.

\- The job-postings dataset covers January 2023 to September 2026.

\- The two datasets have different time periods and should not be treated as one combined salary dataset.

\- Skill frequencies are based on mentions in job descriptions; a mention does not necessarily mean a skill is mandatory.

\- Some job titles and country averages may be based on relatively small sample sizes.



\## Conclusion



This project demonstrates an end-to-end data analytics workflow involving data cleaning, exploratory data analysis, salary analysis, skill-demand analysis, data visualization, and interactive dashboard development.



The findings provide insights into salary patterns, employment arrangements, and frequently mentioned technical skills across data and AI job postings.

