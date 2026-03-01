# Databases

## Overview

Learn how to store and retrieve data using both SQL and NoSQL databases. This module covers database fundamentals, SQL, Node.js integration, ORMs, and modern database patterns.

**Time:** 15-20 hours

---

## Why Databases Matter

**Every application needs to store data:**
- ✅ User accounts
- ✅ Application state
- ✅ Business data
- ✅ Analytics
- ✅ Logs

**Without databases:**
- ❌ Data lost on server restart
- ❌ Can't scale to multiple servers
- ❌ No data relationships
- ❌ Poor performance with large data

---

## Module Contents

### 1. Database Fundamentals
- Types of databases
- SQL vs NoSQL
- When to use which
- Database design principles

### 2. SQL Basics
- SELECT, INSERT, UPDATE, DELETE
- WHERE clauses and filtering
- JOINs and relationships
- Aggregations (COUNT, SUM, AVG)
- NULL handling

### 3. Database Design
- Normalization (1NF, 2NF, 3NF)
- Primary and foreign keys
- One-to-many, many-to-many
- ER diagrams

### 4. Node.js + MySQL ⭐ NEW
- mysql2 package
- Connection configuration
- Query execution
- Prepared statements
- Connection pooling
- Transactions

### 5. Prisma ORM ⭐ NEW
- Modern ORM for Node.js
- Schema definition
- Migrations
- Type-safe queries
- Relations
- Why Prisma over Sequelize

### 6. PostgreSQL ⭐ NEW
- PostgreSQL vs MySQL
- PostgreSQL-specific features
- pg package
- When to choose PostgreSQL

### 7. MongoDB Basics ⭐ NEW
- NoSQL introduction
- Document-based storage
- Mongoose ODM
- When to use NoSQL

### 8. Database Performance ⭐ NEW
- Indexing strategies
- Query optimization
- N+1 problem
- Connection pooling
- Caching strategies

### 9. Projects
- E-commerce database design
- Blog with MySQL + Prisma
- User management system

---

## Learning Path

**Complete Beginner:**
1. Database Fundamentals
2. SQL Basics (SQLBolt exercises)
3. Database Design
4. Node.js + MySQL
5. Prisma ORM
6. Projects

**Have SQL Experience:**
1. Database Design (review)
2. Node.js + MySQL
3. Prisma ORM
4. PostgreSQL
5. MongoDB Basics
6. Database Performance
7. Projects

---

## Key Technologies

### SQL Databases
- **MySQL** - Most popular, good for most apps
- **PostgreSQL** - More features, better for complex queries
- **SQLite** - Serverless, good for small apps

### NoSQL Databases
- **MongoDB** - Document-based, flexible schema
- **Redis** - In-memory, caching and sessions

### ORMs/ODMs
- **Prisma** - Modern, type-safe (recommended)
- **Sequelize** - Mature, widely used
- **Mongoose** - For MongoDB

---

## Prerequisites

**You should be comfortable with:**
- JavaScript basics
- Async/await
- Node.js fundamentals

---

## Tools You'll Need

- **MySQL** (v8+) or **PostgreSQL** (v14+)
- **MySQL Workbench** or **pgAdmin** (GUI tools)
- **Node.js** (v18+)
- **Prisma CLI**

---

## Database Comparison

### When to Use SQL

✅ **Use SQL when you need:**
- Structured data with relationships
- ACID transactions
- Complex queries and joins
- Data integrity constraints
- Mature ecosystem

**Examples:** Banking, e-commerce, HR systems

### When to Use NoSQL

✅ **Use NoSQL when you need:**
- Flexible schema
- Horizontal scalability
- High write throughput
- Document-based data
- Real-time applications

**Examples:** Social media, IoT, real-time analytics

---

## Common Pitfalls

### 1. Not Using Prepared Statements
```javascript
// ❌ SQL Injection vulnerability
const query = `SELECT * FROM users WHERE email = '${email}'`;

// ✅ Prepared statement (safe)
const query = 'SELECT * FROM users WHERE email = ?';
db.query(query, [email]);
```

### 2. N+1 Query Problem
```javascript
// ❌ N+1 queries (slow!)
const users = await User.findAll();
for (const user of users) {
  user.posts = await Post.findAll({ where: { userId: user.id } });
}

// ✅ Single query with join
const users = await User.findAll({
  include: [{ model: Post }]
});
```

### 3. Not Using Indexes
```sql
-- ❌ Slow query (full table scan)
SELECT * FROM users WHERE email = 'user@example.com';

-- ✅ Add index for fast lookups
CREATE INDEX idx_users_email ON users(email);
```

---

## Success Metrics

By the end of this module, you should be able to:

- [ ] Design normalized database schemas
- [ ] Write SQL queries (SELECT, INSERT, UPDATE, DELETE)
- [ ] Connect Node.js to databases
- [ ] Use Prisma ORM effectively
- [ ] Understand SQL vs NoSQL trade-offs
- [ ] Optimize database queries
- [ ] Prevent SQL injection
- [ ] Handle database errors
- [ ] Use transactions
- [ ] Build apps with databases

---

## Estimated Timeline

- **Database Fundamentals:** 2-3 hours
- **SQL Basics:** 4-5 hours
- **Database Design:** 2-3 hours
- **Node.js Integration:** 3-4 hours
- **Prisma ORM:** 3-4 hours
- **Advanced Topics:** 2-3 hours
- **Projects:** 4-6 hours
- **Total:** 15-20 hours

---

## Let's Get Started!

Begin with **Database Fundamentals** to understand the big picture!

**Remember:** Databases are the foundation of every application. Take your time to understand the concepts well - it will pay off in every project you build!
