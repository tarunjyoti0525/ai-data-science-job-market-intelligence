# AI & Data Science Job Market Intelligence

## Project Overview

The **AI & Data Science Job Market Intelligence** project analyzes salary trends, job roles, employment arrangements, company sizes, geographic differences, and in-demand technical skills in the data and AI job market.

The project combines historical salary data with a newer job-postings dataset to identify important employment trends and understand which technical skills are frequently mentioned in job descriptions.

## Business Objectives

- Analyze salary differences across experience levels and job titles.
- Identify higher-paying job roles and company locations.
- Compare salary patterns across remote, hybrid, and on-site work arrangements.
- Understand job distribution across company sizes and countries.
- Identify frequently mentioned technical skills in data and AI job postings.
- Present insights through an interactive Power BI dashboard.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Power BI
- DAX
- Jupyter Notebook

## Datasets Used

### 1. Historical Salary Dataset

**File:** `ds_salaries.csv`

Contains salary-related information, including:

- Job title
- Experience level
- Employment type
- Salary and salary currency
- Salary in USD
- Employee residence
- Remote work ratio
- Company location
- Company size

**Data preparation:**

- Original records: 607
- Duplicate records removed: 42
- Final cleaned records: 565
- Missing values: None

Salary analysis uses `salary_in_usd` for consistent currency comparison.

### 2. Job Postings Dataset

**File:** `historical_it_job_dataset_v2_privacy_safe_v6_ai_modified_candidate.csv`

Contains job posting information, including job titles, descriptions, posting dates, company information, and job categories.

- Original records: 27,665
- Data/AI-related job postings analyzed: 16,607
- Posting date range: January 2023 – September 2026

Technical skills were extracted from job descriptions and analyzed based on their frequency across postings.

## Analysis Performed

### 1. Salary Analysis

- Average and median salary.
- Salary by experience level.
- Highest-paying job titles.
- Salary differences by company location.

### 2. Experience Analysis

- Entry-level, Mid-level, Senior-level, and Executive-level salary comparisons.
- Identification of higher-paying experience categories.

### 3. Remote Work Analysis

- Remote, hybrid, and on-site job distribution.
- Average salary comparison by remote work arrangement.

### 4. Geographic Analysis

- Salary comparison across countries.
- Job distribution by company location.
- Identification of higher-paying locations.

### 5. Company Size Analysis

- Average salary
