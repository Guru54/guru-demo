# Question 2: SQL vs NoSQL - kya difference hai?

## Answer

SQL aur NoSQL databases ka fundamental approach data storage aur querying mein different hai.

### Key Differences:

| Feature | SQL (RDBMS) | NoSQL (MongoDB) |
|---------|-------------|-----------------|
| Data Model | Tables with rows | Documents/Collections |
| Schema | Fixed, predefined | Flexible, dynamic |
| Scaling | Vertical (scale-up) | Horizontal (scale-out) |
| Joins | Native support | Embedded docs / $lookup |
| Transactions | ACID by default | ACID in 4.0+ |
| Query Language | SQL | JSON-based queries |

### SQL Example:

```sql
-- Create table
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100),
    age INT
);

-- Insert data
INSERT INTO users (name, email, age) VALUES ('John', 'john@example.com', 30);

-- Query
SELECT * FROM users WHERE age > 25;

-- Join
SELECT users.name, orders.total
FROM users
JOIN orders ON users.id = orders.user_id;
```

### NoSQL (MongoDB) Example:

```javascript
// Collection automatically created
db.users.insertOne({
    name: "John",
    email: "john@example.com",
    age: 30,
    // Embedded document (no join needed)
    orders: [
        { product: "Laptop", total: 50000 },
        { product: "Phone", total: 20000 }
    ]
});

// Query
db.users.find({ age: { $gt: 25 } });

// Join (if needed)
db.users.aggregate([
    {
        $lookup: {
            from: "orders",
            localField: "_id",
            foreignField: "userId",
            as: "userOrders"
        }
    }
]);
```

### When to Use SQL:
- Complex transactions (banking, e-commerce checkout)
- Highly structured data
- Mature tooling required
- ACID compliance critical
- Complex relationships

### When to Use NoSQL:
- Flexible/evolving schema
- Large scale data
- High write throughput
- Real-time applications
- Content management
- Catalog/product data

### Hybrid Approach:

```javascript
// Many companies use both:
// - SQL for transactions, financial data
// - NoSQL for user sessions, analytics, catalogs

// Example architecture:
// PostgreSQL → User accounts, payments
// MongoDB → Product catalog, user activity
// Redis → Session cache, real-time data
```

### CAP Theorem:

```
┌─────────────────────────────────────┐
│           CAP Theorem               │
├──────────┬──────────┬───────────────┤
│ C        │ A        │ P             │
│Consistency│Availability│Partition    │
│          │          │ Tolerance     │
└──────────┴──────────┴───────────────┘

SQL: Prioritizes C + A
MongoDB: Prioritizes A + P (tunable)
```

### Best Practices:
- ✅ Choose based on use case, not trends
- ✅ Consider team expertise
- ✅ Think about scaling needs
- ✅ Evaluate query patterns
- ❌ Don't force one solution for all

> 💡 **Tip**: Many modern apps use polyglot persistence - different DBs for different needs!

---

**[← Previous](./01-what-is-mongodb.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./03-documents.md)**
