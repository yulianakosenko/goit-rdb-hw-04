---

# 📚 Library Management Database

## Relational Database Design & Advanced SQL Queries

This project demonstrates the design and implementation of a **relational database system for managing a library**, including schema creation, data insertion, and complex analytical queries across multiple tables.

The project focuses on **database modeling, referential integrity, and advanced SQL querying using multi-table JOIN operations**.

---

# 🚀 Project Overview

The goal of this project is to design a relational database capable of managing:

* book authors
* book genres
* book catalog
* library users
* borrowing transactions

Additionally, the project demonstrates **complex SQL data analysis using joins across multiple tables from a transactional dataset**.

---

# 🗄 Database Schema

Database:

```
LibraryManagement
```

The database contains the following tables:

| Table          | Description                                               |
| -------------- | --------------------------------------------------------- |
| authors        | Stores information about book authors                     |
| genres         | Stores book genres                                        |
| books          | Stores book information and references authors and genres |
| users          | Stores registered library users                           |
| borrowed_books | Tracks which books were borrowed and returned             |

---

# 🧩 Entity Relationship Diagram

```mermaid
erDiagram

authors ||--o{ books : writes
genres ||--o{ books : categorizes
books ||--o{ borrowed_books : borrowed
users ||--o{ borrowed_books : borrows

authors {
    int author_id PK
    varchar author_name
}

genres {
    int genre_id PK
    varchar genre_name
}

books {
    int book_id PK
    varchar title
    year publication_year
    int author_id FK
    int genre_id FK
}

users {
    int user_id PK
    varchar username
    varchar email
}

borrowed_books {
    int borrow_id PK
    int book_id FK
    int user_id FK
    date borrow_date
    date return_date
}
```

---

# ⚙ SQL Features Demonstrated

### DDL (Data Definition Language)

* `CREATE DATABASE`
* `CREATE TABLE`
* `PRIMARY KEY`
* `FOREIGN KEY`

### DML (Data Manipulation Language)

* `INSERT INTO`

### DQL (Data Query Language)

* `SELECT`
* `INNER JOIN`
* `LEFT JOIN`
* `WHERE`
* `GROUP BY`
* `HAVING`
* `ORDER BY`
* `LIMIT`
* aggregate functions (`COUNT`, `AVG`)

---

# 🔗 Multi-Table Data Integration

The project includes complex SQL queries that integrate data from the transactional dataset used in the previous assignment:

```
order_details
orders
customers
products
categories
employees
shippers
suppliers
```

These queries demonstrate how relational data can be combined across multiple tables.

---

# 📊 Analytical Query

The final query performs:

* filtering orders by employee range
* grouping results by product category
* calculating record counts
* computing average product quantities
* filtering aggregated results
* sorting results in descending order
* limiting the final result set

Example:

```sql
SELECT 
cat.name AS category_name,
COUNT(*) AS total_rows,
AVG(od.quantity) AS avg_quantity
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers s ON o.shipper_id = s.id
INNER JOIN suppliers sup ON p.supplier_id = sup.id
WHERE e.employee_id > 3 AND e.employee_id <= 10
GROUP BY cat.name
HAVING AVG(od.quantity) > 21
ORDER BY total_rows DESC
LIMIT 4 OFFSET 1;
```

---

# 🧠 Skills Demonstrated

This project highlights practical experience in:

* relational database design
* foreign key relationship implementation
* multi-table SQL joins
* analytical SQL queries
* aggregation and filtering
* structured query writing

---

# 🛠 Technologies

* **MySQL**
* **MySQL Workbench**
* **SQL**
* **Git**
* **GitHub**

---

# 📁 Repository Structure

```
goit-rdb-hw-04
│
├── queries.sql
├── answers.txt
├── README.md
│
├── p1b_tables.png
├── p2_insert.png
├── p3_join.png
├── p4_count.png
├── p4a_left_join.png
├── p4b_filter.png
└── p4c_final_query.png
```

---

# 📌 Learning Outcome

By completing this project, the following competencies were developed:

* designing relational database schemas
* implementing foreign key relationships
* performing complex SQL joins
* writing analytical SQL queries
* managing structured datasets in MySQL

