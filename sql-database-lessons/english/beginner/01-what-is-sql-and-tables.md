# Beginner 01: What is SQL & Relational Tables?

## In Simple Words

Imagine a neat Excel spreadsheet where every sheet stores one kind of thing—one sheet for **Students**, another for **Courses**. A **Relational Database** works the same way, except it can handle millions of rows safely and connect tables together.

**SQL** (Structured Query Language) is the standard language you use to talk to relational databases like **PostgreSQL**, **MySQL**, and **SQLite**—to create tables, add data, search for answers, and update records.

---

## Step-by-Step Examples

### Example 1: Visualizing a Table
A table named `students` looks like this:

| id | full_name | age | major |
| :--- | :--- | :--- | :--- |
| 1 | Sokha Chan | 20 | Computer Science |
| 2 | Dara Kim | 22 | Business |
| 3 | Bopha Meas | 19 | Design |

- **Table:** The whole grid (`students`).
- **Column:** A vertical field describing one attribute (`full_name`, `age`).
- **Row (Record):** One horizontal entry (`1 | Sokha Chan | 20 | Computer Science`).

### Example 2: Reading Data from a Table
```sql
-- Ask the database for all columns (*) from the 'students' table
SELECT * FROM students;

-- Ask for only specific columns
SELECT full_name, major FROM students;
```

### Example 3: Counting Rows
```sql
-- Count how many students are stored in the table
SELECT COUNT(*) AS total_students
FROM students;
```

---

## Key Concepts & Rules

| Term | Meaning | Analogy |
| :--- | :--- | :--- |
| **Database** | A container holding multiple related tables | A workbook file |
| **Table** | A collection of structured rows on one topic | A single spreadsheet tab |
| **Column** | A named field with a specific data type | A column header (`name`, `price`) |
| **Row** | One complete record in a table | One horizontal line in a sheet |
| **SQL Query** | A command sent to the database | Asking a question or giving an instruction |

---

## Common Mistakes / Tips

> **Tip:** SQL keywords like `SELECT`, `FROM`, and `WHERE` are **case-insensitive** (`select` works the same as `SELECT`), but writing keywords in `UPPERCASE` and table/column names in `lowercase_snake_case` makes your queries much easier to read!

> **Tip:** Always end your SQL statements with a semicolon (`;`) so the database knows where one command finishes and the next begins.

---

## Mini Exercise

1. Think of an app you use daily (like a bookstore or music app).
2. On paper or in a text file, design two tables for it: e.g., `books` and `authors` (or `songs` and `artists`).
3. List at least 4 columns for each table and write 2 sample rows for each.
4. Write a `SELECT` query to fetch only two columns from your first table.
