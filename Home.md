# Security Analysis using SQL Filters
## 1. Introduction
As a security analyst, the ability to extract specific data from a database is crucial for investigating potential security issues and maintaining the integrity of an organization's systems. In this report, I will provide an overview of the tasks I completed during the SQL query activity, where I utilized the AND, OR, and NOT operators to filter and retrieve relevant data from a database.
## Scenario
In this scenario, I was tasked with extracting specific information about employees, their machines, and the departments they belong to from the organization's database. This data was crucial for investigating security issues and updating computers. I was responsible for filtering the necessary information from the database.

_Note: In this lab I worked with the organization database and the tables it contains._

### Task 1 Retrieve After-Hours Failed Login Attempts

The team is examining failed login attempts occurring after business hours (after 18:00). This data is retrieved from the 'log_in_attempts' table, which includes a 'login_time' column for the attempt time and a 'success' column with 1 for TRUE and 0 for FALSE, indicating login success or failure.

`SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = 0;`



