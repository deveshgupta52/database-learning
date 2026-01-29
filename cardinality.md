# Cardinality in Database (Detailed Notes)

---

# 📌 What is Cardinality?

**Cardinality** in a database means **the number of records in one table that are associated with records in another table**.

👉 In simple words:  
**Cardinality = how many relationships exist between entities.**

---

# 🧠 Cardinality in Database Relationships

Cardinality is used in **ER Diagrams** to describe how entities are connected.

---

# ✅ Types of Cardinality

---

# 1️⃣ One-to-One (1:1)

## Definition  
One record in Table A is related to **only one record** in Table B.

## Example  
- Person → Passport  
- User → Profile  

## Representation  

## Table Example

### Users
| id | name |
|----|------|
| 1 | Devesh |

### Profiles
| id | user_id | bio |
|----|---------|-----|
| 101 | 1 | Developer |

---

# 2️⃣ One-to-Many (1:N) 🔥 MOST IMPORTANT

## Definition  
One record in Table A is related to **many records** in Table B.

## Example  
- User → Posts  
- Customer → Orders  
- Teacher → Students  

## Representation  

## Table Example

### Users
| id | name |
|----|------|
| 1 | Devesh |

### Posts
| id | title | user_id |
|----|--------|--------|
| 101 | Hello | 1 |
| 102 | Database | 1 |

👉 `user_id` is a **Foreign Key**

---

# 3️⃣ Many-to-One (N:1)

## Definition  
Many records in Table A relate to **one record** in Table B.

## Example  
- Many students → One college  
- Many employees → One company  

## Representation  

👉 This is just reverse of One-to-Many.

---

# 4️⃣ Many-to-Many (M:N) 🔥 ADVANCED

## Definition  
Many records in Table A relate to **many records** in Table B.

## Example  
- Students ↔ Courses  
- Products ↔ Categories  
- Users ↔ Roles  

## Representation  

## Important Rule  
👉 SQL cannot store M:N directly.  
👉 You MUST use a **Junction Table (Bridge Table)**.

### Students Table
| id | name |
|----|------|
| 1 | Devesh |

### Courses Table
| id | course |
|----|--------|
| 101 | DBMS |

### StudentCourses (Junction Table)
| student_id | course_id |
|------------|-----------|
| 1 | 101 |

---

# 🧠 Cardinality vs Relationship

| Term | Meaning |
|------|----------|
| Relationship | Connection between tables |
| Cardinality | Number of records in relationship (1:1, 1:N, M:N) |

---

# 📊 Cardinality vs Degree (Exam Question)

| Term | Meaning |
|------|----------|
| Cardinality | Number of rows (tuples) in a table |
| Degree | Number of columns (attributes) in a table |

---

# 📐 Cardinality in ER Diagrams

## Symbols Used
- 1 = One  
- N or * = Many  
- M = Many  

## Examples

---

# 🏢 Real World Examples of Cardinality

## Instagram
- User → Posts (1:N)
- Post → Comments (1:N)
- User ↔ User (M:N friends)

## Amazon
- Customer → Orders (1:N)
- Order ↔ Products (M:N)
- Product → Reviews (1:N)

## Banking System
- Customer → Accounts (1:N)
- Account → Transactions (1:N)
- Customer ↔ Loans (M:N)

---

# 🧠 Cardinality in SQL (Foreign Key Example)

```sql
CREATE TABLE users (
  id INT PRIMARY KEY,
  name VARCHAR(100)
);

CREATE TABLE posts (
  id INT PRIMARY KEY,
  title VARCHAR(100),
  user_id INT,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```


# Relationship vs Cardinality in Database

---

# 📌 What is a Relationship?

A **relationship** means a **connection or association between two entities (tables)**.

### Examples
- User **has** Profile  
- Student **enrolls in** Course  
- Customer **places** Order  

👉 Relationship = Connection between entities.

---

# 📌 What is Cardinality?

**Cardinality tells how many records of one entity are associated with records of another entity.**

👉 It answers:
- One-to-One?
- One-to-Many?
- Many-to-Many?

---

# ⚔️ Relationship vs Cardinality (Main Difference)

| Concept | Meaning |
|----------|----------|
| Relationship | Connection between entities |
| Cardinality | Number/type of connections (1:1, 1:N, M:N) |

---

# 🧩 Example 1: User and Profile

## Relationship
User **has** Profile

## Cardinality
One User → One Profile (1:1)

---

# 🧩 Example 2: User and Posts

## Relationship
User **writes** Posts

## Cardinality
One User → Many Posts (1:N)

---

# ❌ Common Confusion

Many students think:

- Relationship = 1:1  
- Cardinality = 1:1  

👉 This is WRONG.

- Relationship is just the connection.
- Cardinality defines how many connections exist.

---

# 🧠 Easy Analogy

## Relationship = Friendship  
## Cardinality = Number of friends  

- If you have 1 friend → 1:1  
- If you have many friends → 1:N  

---

# 📊 Cardinality Types

## 1️⃣ One-to-One (1:1)
- Person → Passport  
- User → Profile  

## 2️⃣ One-to-Many (1:N)
- User → Posts  
- Customer → Orders  

## 3️⃣ Many-to-Many (M:N)
- Student ↔ Course  
- Product ↔ Category  

---

# 📐 ER Diagram Representation

## Relationship
