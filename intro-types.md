# Databases Notes

---

# 📌 What is a Database?
A database is a system used to store, manage, and retrieve data efficiently.

---

# 🧱 Types of Databases

---

# ✅ 1. Structured / Organized / Arranged Databases  
These are **Relational (SQL) databases**.  
Data is stored in **tables (rows & columns)** with a fixed schema.

## Examples of Structured Databases

- Oracle  
- MySQL  
- MariaDB  
- PostgreSQL  
- IBM DB2  
- InfinixDB  
- SolarisDB  
- SQLite  
- AWS Redshift  

## Key Features
- Fixed schema (table structure defined before inserting data)  
- Uses SQL language  
- Supports relationships (foreign keys, joins)  
- ACID properties (Atomicity, Consistency, Isolation, Durability)  

---

# ❌ Unstructured / Unorganized Databases  
These are **NoSQL databases**.  
Data is stored in **documents, key-value pairs, graphs, columns, or vectors**.

---

# 📦 2. NoSQL Databases (2-Dimensional / Document / Key-Value / Column)

## Document Databases
- MongoDB  
- Firebase Firestore  
- Firebase Realtime Database (RTDB)  

## Key-Value Databases
- DynamoDB (AWS)  
- Redis  
- Memcached  

## Column-Based Databases
- Apache HBase  
- Apache Hive  
- Apache Cassandra  
- Apache Pig  

## Other NoSQL
- CouchDB  
- RabbitMQ (Message Queue, not a database but used with DB systems)  

---

# 🧠 NoSQL Features
- Schema-less (flexible structure)  
- Scales horizontally (distributed systems)  
- Stores JSON-like documents  
- Very fast for big data and real-time apps  

---

# 🧩 3. Graph Databases (3-Dimensional NoSQL)

Graph databases store **nodes and relationships**.

## Examples
- Neo4j  

## Use Cases
- Social networks  
- Recommendation systems  
- Fraud detection  

---

# 🔢 4. Vector Databases (AI Databases)

Vector databases store **AI embeddings (numbers)**.

## Examples
- VectorDB (generic concept)
- Pinecone (popular)
- Weaviate
- Milvus  

## Use Cases
- ChatGPT-like AI search  
- Semantic search  
- Image & text similarity  

---

# ⛓️ 5. Blockchain Databases

Blockchain databases store data in **immutable blocks**.

## Examples
- PolygonDB  

## Use Cases
- Cryptocurrency  
- Smart contracts  
- Decentralized apps (Web3)  

---

# ⚔️ SQL vs NoSQL Comparison

| Feature | SQL Database | NoSQL Database |
|----------|--------------|----------------|
| Structure | Tables | JSON, Key-Value, Graph |
| Schema | Fixed | Flexible |
| Scaling | Vertical | Horizontal |
| Relationships | Strong | Limited |
| Example | MySQL, PostgreSQL | MongoDB, DynamoDB |

---

# 🏢 Real World Usage

## Big Companies Use:
- Banking → Oracle, PostgreSQL  
- Facebook/Instagram → MySQL + Cassandra  
- Amazon → DynamoDB  
- Google → BigTable / Firebase  
- AI Systems → Vector Databases  
- Crypto → Blockchain Databases  

---

# 🎯 Summary

- Structured DB = SQL (Tables)  
- Unstructured DB = NoSQL (JSON, Key-Value, Graph)  
- Graph DB = Relationship-focused  
- Vector DB = AI embeddings  
- Blockchain DB = Decentralized storage  

---

# ❓ Interview Questions

1. Difference between SQL and NoSQL?
2. What is schema-less database?
3. Why MongoDB is faster for big data?
4. What is a graph database?
5. What is a vector database used for?
6. When to use Redis instead of MongoDB?

