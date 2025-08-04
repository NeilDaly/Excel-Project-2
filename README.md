# Project 2 Analysis

## Introduction
As a current job seeker, I am interested in exploring what skills are needed to land a data analyst job. This led me to wonder what the most optimal skills are in the data analyst market. I wanted to learn which skills top employers request and the salaries they typically offer.

### Questions to Analyze
To gain an understanding of the data science job market, the following questions were asked:

1. **Do more skills get you better pay?**  
2. **What's the salary for data jobs in different regions?**  
3. **What are the top skills for data professionals?**  
4. **What's the pay for the top 10 skills?**

### Excel Skills Used
The following Excel skills were employed for this analysis:

- **Pivot Tables**
- **Pivot Charts**
- **DAX (Data Analysis Expressions)**
- **Power Query**
- **Power Pivot**

### Data Jobs Dataset
The dataset used for this project contains real-world data science job information from 2023. It was provided through the Excel course I followed, which helped me learn the skills documented here. This dataset provided a solid baseline for analyzing data using Excel.

The data includes detailed information on:

- **Job Titles**
- **Salaries**
- **Locations**
- **Skills**
---

## 1. Do More Skills Get You Better Pay?

### Skill: Power Query (ETL)

**Extract**
- Power Query was the first tool employed for this exercise. It was used to extract the original data from the Excel sheet (`data_salary_all.xlsx`) provided by the course. I created two queries:
    - One containing all data job-related information.
    - One listing all skills associated with each job ID.

**Transform**
- The next step was to transform the queries. This involved changing column data types, removing unneeded columns, cleaning the text (removing specific words), and trimming excess whitespace.
    - `data_jobs_all`  
      ![Steps For All](/Images/data_jobs_all%20steps.png)
    - `data_job_skills`  
      ![Steps for Skills](/Images/data_jobs_skills%20steps.png)

**Load**
- Finally, I loaded the transformed queries into the workbook. This setup laid the foundation for all further analysis.
    - `data_jobs_all`
      ![Power Query All](/Images/data_jobs_all%20power%20query.png)
    - `data_job_skills`
      ![Power Query Skills](/Images/data_jobs_skills%20power%20query.png)

### Analysis

**Insights**
- The results showed a clear positive trend between the number of skills listed in a job posting and the median salary offered. This was especially evident in senior roles like Senior Data Engineer and Data Scientist.
- Roles requiring fewer skills, such as Business Analyst, typically offered lower salaries. This suggests that specialized skill sets command a higher market value.

![Line Graph](/Images/Line%20Graph%20Question%201.png)

**What Does This Mean?**
- Acquiring multiple relevant skills significantly increases your chances of landing higher-paying roles.
---

## 2. What's the Salary for Data Jobs in Different Regions?

### Skills: Pivot Tables and DAX

**Pivot Table**
- The next tool I used was a PivotTable. It was created using the data model formed earlier with Power Pivot.
- I used `job_title_short` for the rows and `salary_year_avg` for the values.
- I then created a new explicit measure to calculate the median salary for jobs located in the United States.

```
=CALCULATE(
    MEDIAN(data_jobs_all[salary_year_avg]),
    data_jobs_all[job_country] = "United States")
```
	
**DAX**
- I used DAX to calculate the median yearly salary.

```
Median Salary := MEDIAN(data_jobs_all[salary_year_avg])
```

### Analysis

**Insights**
- As expected, roles like Senior Data Engineer and Data Scientist offered higher median salaries, both in the U.S. and internationally. This confirms a global demand for high-level data expertise.
- The most notable salary disparity between U.S. and non-U.S. roles was found in high-tech jobs, likely due to the concentration of tech companies in the U.S.

![Pivot Table](/Images/Pivot%20Table%20Question%202.png)

**What Does This Mean?**
- These insights are helpful for salary negotiations and job planning. They help professionals and employers align expectations with market norms and account for geographic differences.

## 3. What Are The Top Skills For Data Professionals??

### Skill: Power Pivot

**Power Pivot**
- Power Pivot was used to create a data model by linking the `data_jobs_all` and `data_jobs_skills` tables.
- Since the data was already scrubbed using Power Query, Power Pivot allowed me to establish a relationship between the two tables via the `job_id` column.

![Relationship](/Images/Relationship%20Diagram.png)

**Power Pivot Menu**
- The Power Pivot menu helped refine the data model, making it easier to create measures for further analysis.

![Data View](/Images/Data%20View.png)

### Analysis
**Insights**
- SQL and Python dominate as top skills in data jobs, reflecting their foundational importance in data processing and analysis.
- Cloud platforms like AWS and Azure also showed strong presence, signaling the industry's shift toward cloud-based services and big data technologies.

![Top SKills](/Images/Top%20skills%20in%20Canada.png)

**What Does This Mean?**
- Knowing the most in-demand skills helps professionals stay competitive and informs training programs to focus on relevant technologies.

## 4. What's The Pay For The Top 10 Skills?

### Skill: Advanced Charts (Pivot Chart)

**PivotChart**
- To complete this section, a combo PivotChart was Created. This was used to plot median salary and skill likelihood (in %) from the previously created PivotTable.
	- The Primary Axis containted the Median Salary represented as a Clustered Column
	- The Secondary Axis contained the Skill Likelihood represented as a Line with Markers
- For chart customization, a title and an axis title was added. Removed the lines (skill likelihood) and changed the markers to diamonds.

### Analysis

**Insights**
- It was found, the higher median salaries are associated with skills like Python, Oracle, and SQL. This suggests they play a critical role in high-paying tech jobs.
- The skills at the other end of the scale were ones like PowerPoint and Word. These are associated with the lowest median salary. This indicates they are less specialized and are not in demand skills in high-salary sectors.

![Top SKills Pay Canada](/Images/Pay%20of%20skills%20canada.png)

**What Does This Mean?**
- This chart displays the importance of one investing their time into learning high-value skills such as Python and SQL. According to findings, they are tied to higher paying roles. Those who are looking to maximize their salary in the tech industry should especially, take note of this.

### Conclusion
As some who is interested at looking into data and being a current job seeker, creating this Excel-based project helped to uncover valuable insights about the data world and it's containing job market. Using a dataset as part of a course I was following, that is based on real-world job postings, it was interesting and helpful to analyze job titles, salaries, locations, and essential skills. By utilizing core analytic features in Excel, such as Power Query, PivotTables, DAX, and charts, there were key correlations observed between multiple skills and higher salaries, most notably in Python, SQL, and cloud technologies.

Working on this project served as a good outline in the data professional world and helped provide an overview of what skills are needed to land those jobs that contain a higher salary