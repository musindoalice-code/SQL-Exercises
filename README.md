# SQL Exercises

## 📌 About This Repository

Welcome to my SQL Exercises repository!

This repository contains the SQL exercises I completed as part of my Data Analytics learning journey. The exercises have helped me move beyond simply learning SQL syntax and start thinking about how data can be used to answer meaningful questions.

As I work through each exercise, I focus on understanding the question first, identifying the information I need from the database, and then choosing the correct SQL statement or function to produce the answer.

This repository represents my practical SQL learning, the exercises I have completed, and my growth as an aspiring Data Analyst.

---

## 🎯 Purpose of These Exercises

The purpose of these exercises is to strengthen my understanding of SQL and develop practical problem-solving skills.

Through the exercises, I have practised how to:

- Retrieve information from a database
- Filter and organise data
- Perform calculations on data
- Summarise large amounts of information
- Group related records together
- Identify trends and patterns
- Answer business questions using SQL

One of the most important things I am learning is that SQL is not only about writing code. It is also about understanding the question and knowing what the data is telling us.

---

# 📚 SQL Topics Covered

## 1. SQL Fundamentals

The SQL Fundamentals exercises helped me build a foundation for working with databases.

I practised using basic SQL statements to retrieve and explore data. These concepts are important because they form the starting point for almost every data analysis task.

The skills covered include:

- `SELECT`
- `FROM`
- `WHERE`
- `ORDER BY`
- `LIMIT`

These statements help answer questions such as:

- What information is stored in a table?
- Which records meet a specific condition?
- How can I arrange the results from highest to lowest?
- How can I view only a certain number of records?

---

## 2. Aggregate Functions and Grouping

One of the main exercises in this repository focuses on SQL Aggregate Functions and Grouping.

For this exercise, I worked with an `employees` table containing information such as employee names, departments, salaries, hire dates, and cities.

The goal was to use SQL to answer practical questions about employees and their data.

### The topics I practised include:

### 🔹 COUNT()

I used `COUNT()` to determine how many records or employees are available in the data.

For example:

> How many employees are in the company?

This helped me understand how SQL can quickly count information in a database.

---

### 🔹 SUM()

I used `SUM()` to calculate totals.

For example:

> What is the total salary paid to employees in a specific department?

This is useful in business because organisations often need to calculate totals such as total sales, total expenses, or total salaries.

---

### 🔹 AVG()

I practised using `AVG()` to calculate the average value.

For example:

> What is the average salary of employees in a department?

This showed me how averages can help us understand the overall performance or typical value within a group.

---

### 🔹 MIN() and MAX()

I used `MIN()` and `MAX()` to identify the lowest and highest values in the data.

For example:

> What is the lowest salary in the company?

> What is the highest salary in the company?

These functions are useful when comparing values and identifying extremes in a dataset.

---

### 🔹 GROUP BY

I practised using `GROUP BY` to organise records into meaningful categories.

For example, employees can be grouped by:

- Department
- City

This makes it possible to calculate information for each group instead of looking at every employee individually.

For example:

> What is the total salary paid in each department?

or

> How many employees work in each city?

---

### 🔹 GROUP BY and ORDER BY

I also practised combining grouping and sorting.

For example, I calculated the average salary for each department and arranged the results from the highest average salary to the lowest.

This is important because it helps make results easier to analyse and compare.

---

### 🔹 HAVING Clause

The `HAVING` clause was used to filter grouped results.

For example:

> Which departments have a total salary exceeding a specific amount?

This helped me understand the difference between filtering individual records and filtering grouped results.

---

### 🔹 Combining SQL Concepts

The exercises also required me to combine different SQL concepts in one query.

For example, I practised combining:

- `GROUP BY`
- Aggregate functions
- `HAVING`
- `ORDER BY`

I also worked on identifying cities with more than one employee and finding the department with the highest average salary.

These exercises helped me understand that real SQL questions often require more than one SQL command working together.

---

## 3. NULL Functions

This repository also includes exercises on working with `NULL` values.

Missing information is common in real-world datasets, so it is important to understand how to identify and handle incomplete data.

Through these exercises, I am developing my understanding of how missing values can affect analysis and how SQL can be used to work with them appropriately.

---

## 4. Date Functions

The SQL Date Functions exercises helped me understand how dates can be used in data analysis.

Dates are important because they allow us to analyse information over time and answer questions about when events happened.

Working with dates is a valuable skill for analysing trends, periods, and changes over time.

---

## 5. CASE Statements

I also completed exercises involving SQL `CASE` statements.

`CASE` statements allow us to apply conditions and create categories based on the data.

This is useful when raw data needs to be grouped or classified into more meaningful categories for analysis.

Learning conditional logic is helping me understand how SQL can be used not only to retrieve data, but also to transform data into useful information.

---

# 🧠 How I Approach a SQL Question

As I continue learning SQL, I have developed a simple approach to solving problems.

## Step 1: Understand the Question

Before writing any SQL code, I first ask myself:

**What is the question asking me to find?**

For example, is the question asking for:

- A total?
- An average?
- A count?
- The highest or lowest value?
- A comparison between groups?

Understanding the question helps me decide what I need to do before I start writing the query.

---

## Step 2: Identify the Data I Need

Next, I look at the table and ask:

- Which table contains the information?
- Which columns do I need?
- Do I need all the records or only specific records?

---

## Step 3: Choose the Right SQL Tool

I then decide which SQL function or statement will help answer the question.

| Question or Task | SQL Tool |
|---|---|
| Retrieve data | `SELECT` |
| Filter records | `WHERE` |
| Count records | `COUNT()` |
| Calculate a total | `SUM()` |
| Calculate an average | `AVG()` |
| Find the lowest value | `MIN()` |
| Find the highest value | `MAX()` |
| Group records | `GROUP BY` |
| Filter grouped results | `HAVING` |
| Sort results | `ORDER BY` |
| Work with missing values | NULL Functions |
| Apply conditions | `CASE` |
| Work with time-based data | Date Functions |

---

## Step 4: Write and Review the Query

After choosing the correct SQL tools, I write the query and carefully review the results.

I ask myself:

**Does this result actually answer the original question?**

This step is important because writing a query that runs successfully does not always mean it answers the business question correctly.

---

# 💡 Key Skills I Am Developing

Through these SQL exercises, I am developing practical skills in:

- Retrieving and filtering data
- Sorting and organising query results
- Performing calculations using aggregate functions
- Grouping and comparing data
- Analysing salaries, departments, cities, and other categories
- Using multiple SQL clauses together
- Working with dates
- Understanding missing values
- Applying conditional logic
- Translating questions into SQL queries
- Developing analytical and problem-solving skills

---

# 📂 Repository Contents

This repository contains exercises and learning materials covering different SQL topics, including:

- SQL Fundamentals
- Aggregate Functions and Grouping
- Date Functions
- NULL Functions
- CASE Statements

Each exercise is part of my ongoing effort to build a strong foundation in SQL and become more confident when working with data.

---

# 🚀 My Learning Journey

Learning SQL has taught me that data analysis is not just about knowing commands or memorising syntax.

The most important lesson I am learning is to start with the question.

Once I understand what I am trying to find, I can break the problem down and choose the appropriate SQL tools to answer it.

These exercises represent an important part of my journey as a Data Analyst. I am continuing to practise regularly, challenge myself with new questions, and build my confidence in analysing data.

Every exercise I complete is helping me improve my ability to think critically, solve problems, and communicate insights from data.

---

# 🔜 What's Next?

As I continue my SQL learning journey, I plan to build on these foundations by learning and practising more advanced topics such as:

- SQL Joins
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- Data Cleaning with SQL
- More complex business questions
- Real-world data analysis projects

My goal is to apply these SQL skills to real datasets and continue building a portfolio that demonstrates both my technical skills and my ability to think like a Data Analyst.

---

# 🛠️ Tools Used

- SQL
- Databricks
- GitHub

---

## 👩🏾‍💻 Author

**Alice Musindo**

Data Analyst | SQL | Excel | Power BI | Data Analytics| Data Studio | Data Bricks

🌱 *Learning, practising, and growing one query at a time.*time.
