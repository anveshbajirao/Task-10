# Task: Creating and Using SQL Views (Projects Table)

## Objective
Learn how to create SQL Views using projects and departments tables to simplify queries and enable reporting.

## Tools Used
- MySQL Workbench
- Alternatives: PostgreSQL, SQLite, BigQuery Sandbox

---

## Tables Used
1. departments
2. projects

---

## Key Concepts Covered
- SQL VIEW creation
- JOIN operations
- Filtering & sorting
- Reporting views
- Insert limitations
- Dropping and recreating views

---

## Step-by-Step Implementation

### 1. Create Base Tables
- departments table
- projects table with foreign key

### 2. Insert Sample Data
Added multiple project records across departments.

### 3. Complex Query
Joined projects with departments to retrieve:
- Project Name
- Budget
- Department Name
- Location

### 4. Create View
Converted the JOIN query into a reusable VIEW.

### 5. Query the View
Views behave like virtual tables.

### 6. Filtering & Sorting
Applied WHERE and ORDER BY clauses.

### 7. Insert Limitation
Attempted insert through view showed restrictions.

### 8. Reporting View
Created an aggregated dashboard view showing:
- Total projects per department
- Average budget

---

## Advantages of Views
✔ Simplifies complex queries  
✔ Improves data security  
✔ Supports dashboards  
✔ Reusable logic  

---

## Limitations
✖ Insert/update restrictions  
✖ Performance overhead  
✖ Dependency on base tables  

---

## Final Outcome
Intern can:
- Create SQL Views
- Use views for reporting
- Understand view limitations
- Build reusable query layers
