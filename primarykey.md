# Primary Key in Database (Complete Notes)

---

# 📌 What is a Primary Key?

A **Primary Key (PK)** is a column or a group of columns that **uniquely identifies each record (row) in a table**.

👉 Simple meaning:  
**Primary Key = Unique ID of every row**

---

# 🧱 Why Do We Need a Primary Key?

Without a primary key, duplicate records cannot be identified.

## Example Without Primary Key

| name   | marks |
|--------|--------|
| Devesh | 90 |
| Devesh | 85 |

👉 We cannot distinguish between two Devesh.

---

## Example With Primary Key

| id | name   | marks |
|----|--------|-------|
| 1  | Devesh | 90 |
| 2  | Devesh | 85 |

👉 Now every row is unique.

---

# ✅ Properties of Primary Key

1. **Unique** – No duplicate values allowed  
2. **Not NULL** – Cannot contain NULL values  
3. **Only One Primary Key per Table** (but it can have multiple columns)  
4. **Stable** – Should never change  

---

# 🧩 How to Create Primary Key in SQL

---

# 1️⃣ Create Primary Key While Creating Table

```sql
CREATE TABLE users (
  id INT PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100)
);
