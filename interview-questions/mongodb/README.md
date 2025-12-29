# 🟠 MongoDB Interview Questions

> **Complete MongoDB Interview Preparation Guide** | Beginner se Advanced tak!

MongoDB ek popular NoSQL document database hai. Yeh guide aapko MongoDB interviews ke liye thoroughly prepare karega.

---

## 📚 Quick Navigation

| Difficulty | Questions | Topics Covered |
|------------|-----------|----------------|
| [🟢 Easy](./easy/) | 17 Questions | Basics, CRUD, Fundamentals |
| [🟡 Medium](./medium/) | 18 Questions | Aggregation, Indexing, Mongoose |
| [🔴 Hard](./hard/) | 17 Questions | Sharding, Replication, Optimization |

---

## 🎯 Topics Covered

### Core Concepts
- Document Model
- CRUD Operations
- Data Types
- Schema Design

### Querying
- Query Operators
- Aggregation Pipeline
- Text Search
- Geospatial Queries

### Performance
- Indexing Strategies
- Query Optimization
- Profiling
- Caching

### Administration
- Replication
- Sharding
- Backup and Recovery
- Security

### Mongoose ODM
- Schema Definition
- Middleware (Hooks)
- Validation
- Population

---

## 💡 Key Concepts

### Document Structure:
```javascript
{
    "_id": ObjectId("507f1f77bcf86cd799439011"),
    "name": "John Doe",
    "email": "john@example.com",
    "age": 30,
    "address": {
        "city": "Delhi",
        "country": "India"
    },
    "tags": ["developer", "javascript"],
    "createdAt": ISODate("2024-01-01T00:00:00Z")
}
```

### Basic CRUD:
```javascript
// Create
db.users.insertOne({ name: "John", age: 30 });

// Read
db.users.find({ age: { $gte: 25 } });

// Update
db.users.updateOne({ name: "John" }, { $set: { age: 31 } });

// Delete
db.users.deleteOne({ name: "John" });
```

---

## 🔗 Official Resources

- [MongoDB Official Documentation](https://docs.mongodb.com/)
- [MongoDB University](https://university.mongodb.com/)
- [Mongoose Documentation](https://mongoosejs.com/docs/)

---

**[← Back to Main](../README.md)**
