# People-Analytics-SQL
The ER Diagram for Recruitment & Post-Hire Performance Data Warehouse

This Entity Relationship Diagram (ERD) models a data warehouse designed to evaluate both recruitment effectiveness and the performance of newly hired employees. It follows a star schema structure comprising:

2 Central Fact Tables:

a. Fact_CostPerHire: Tracks key recruitment metrics including cost per hire, offer acceptance rate, and time to hire.

b. Fact_JobAssessment: Captures post hire performance metrics such as employee performance, efficiency, productivity, and quality of work.

•	6 Supporting Dimension Tables:

a. Dim_RecruitPersonnel: Contains recruitment process details, candidate experience, and interpersonal skills data

b. Dim_Sourcing: Captures the sourcing channel used for each hire.

c. Dim_Diversity: Stores diversity related attributes.

d. Dim_JobSpec: Indicates whether the job specifications were met.

e. Dim_Training: Records whether training was provided before onboarding.

f. Dim_RecruitDate: Provides hire date and recruitment timing.

The Relationships & Structure

a. All dimension tables connect to the fact tables through one-to-many relationships using Recruitment_ID as the common key.

b.The structure adheres to best practices in star schema modeling, ensuring scalability, clarity, and efficient analytical performance. analytics.

In summary, this ERD supports comprehensive analysis across the full talent lifecycle, from recruitment strategies and sourcing effectiveness to job performance evaluation of new hires. It delivers actionable insights to enhance both HR operations and workforce development.

[Final_project_database_tables.sql](https://github.com/user-attachments/files/27576949/Final_project_database_tables.sql)

[Recruitment_Performance_Back_up_File_Final_Project.sql](https://github.com/user-attachments/files/27576866/Recruitment_Performance_Back_up_File_Final_Project.sql)

