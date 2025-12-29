# Question 1: MongoDB kya hai? Explain karo.

## Answer

MongoDB ek **open-source, document-oriented NoSQL database** hai. Yeh data ko flexible, JSON-like documents mein store karta hai.

### Key Features:
- **Document-oriented**: Data ko documents mein store karta hai (BSON format)
- **Flexible Schema**: Schema-less design, different documents different structure
- **Scalable**: Horizontal scaling through sharding
- **High Performance**: Built-in caching, indexing support
- **Rich Query Language**: Powerful querying capabilities

### Document Example:

```javascript
{
    "_id": ObjectId("507f1f77bcf86cd799439011"),
    "name": "John Doe",
    "email": "john@example.com",
    "age": 30,
    "address": {
        "street": "123 Main St",
        "city": "Delhi",
        "country": "India"
    },
    "hobbies": ["reading", "coding", "gaming"],
    "isActive": true,
    "createdAt": ISODate("2024-01-01T00:00:00Z")
}
```

### MongoDB vs RDBMS:

| MongoDB | RDBMS |
|---------|-------|
| Database | Database |
| Collection | Table |
| Document | Row |
| Field | Column |
| Embedded Document | Join |
| Primary Key (_id) | Primary Key |

### When to Use MongoDB:
- Content Management Systems
- Real-time Analytics
- IoT Applications
- Mobile Apps
- Catalogs and Product Data
- User Data and Profiles

### When NOT to Use:
- Complex transactions (banking)
- Highly relational data
- Legacy systems requiring SQL

### Basic Operations:

```javascript
// Connect to MongoDB
const { MongoClient } = require('mongodb');
const client = new MongoClient('mongodb://localhost:27017');

async function main() {
    await client.connect();
    const db = client.db('myapp');
    const users = db.collection('users');
    
    // Insert
    await users.insertOne({ name: 'John', age: 30 });
    
    // Find
    const user = await users.findOne({ name: 'John' });
    console.log(user);
    
    await client.close();
}

main();
```

### Best Practices:
- ✅ Use meaningful collection names
- ✅ Create indexes for frequent queries
- ✅ Use embedded documents for related data
- ✅ Plan schema based on query patterns
- ❌ Don't use MongoDB for everything

> 💡 **Tip**: MongoDB Atlas use karo cloud-hosted database ke liye!

---

**[← Back to Easy Questions](./README.md)** | **[Next Question →](./02-sql-vs-nosql.md)**
