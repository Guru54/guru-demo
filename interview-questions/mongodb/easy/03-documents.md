# Question 3: Document kya hai MongoDB mein?

## Answer

Document MongoDB ka basic unit of data hai. Yeh BSON (Binary JSON) format mein store hota hai aur SQL ke row ke equivalent hai.

### Document Structure:

```javascript
{
    "_id": ObjectId("507f1f77bcf86cd799439011"),  // Unique identifier
    "name": "John Doe",                            // String
    "age": 30,                                     // Number (Int32)
    "salary": 75000.50,                           // Number (Double)
    "isActive": true,                              // Boolean
    "email": null,                                 // Null
    "skills": ["JavaScript", "Python", "MongoDB"], // Array
    "address": {                                   // Embedded document
        "street": "123 Main St",
        "city": "Delhi",
        "zip": "110001"
    },
    "createdAt": ISODate("2024-01-15T10:30:00Z")  // Date
}
```

### BSON Data Types:

| Type | Description | Example |
|------|-------------|---------|
| String | UTF-8 string | `"Hello"` |
| Int32 | 32-bit integer | `42` |
| Int64 | 64-bit integer | `NumberLong(123456789)` |
| Double | 64-bit float | `3.14` |
| Boolean | true/false | `true` |
| ObjectId | 12-byte unique ID | `ObjectId("...")` |
| Date | UTC datetime | `ISODate("...")` |
| Array | Ordered list | `[1, 2, 3]` |
| Object | Embedded doc | `{ key: value }` |
| Null | Null value | `null` |
| Binary | Binary data | `BinData(0, "...")` |
| Regex | Regular expression | `/pattern/` |

### Embedded Documents:

```javascript
// Embedded approach - Good for 1:1 or 1:few relationships
{
    "_id": ObjectId("..."),
    "name": "John",
    "address": {
        "street": "123 Main St",
        "city": "Delhi",
        "country": "India"
    },
    "orders": [
        { "product": "Laptop", "price": 50000 },
        { "product": "Mouse", "price": 500 }
    ]
}

// Reference approach - Good for 1:many or many:many
{
    "_id": ObjectId("..."),
    "name": "John",
    "orderIds": [
        ObjectId("order1..."),
        ObjectId("order2...")
    ]
}
```

### Document Size Limit:

```javascript
// Maximum document size: 16 MB
// For larger data, use GridFS

// Check document size
Object.bsonsize({
    name: "John",
    data: "..." // large data
});
```

### Creating Documents:

```javascript
// Insert one
db.users.insertOne({
    name: "John",
    age: 30,
    email: "john@example.com"
});

// Insert many
db.users.insertMany([
    { name: "Jane", age: 25 },
    { name: "Bob", age: 35 }
]);

// With Node.js
const result = await collection.insertOne({
    name: "John",
    age: 30,
    createdAt: new Date()
});
console.log('Inserted ID:', result.insertedId);
```

### Accessing Document Fields:

```javascript
// Dot notation for nested fields
db.users.find({ "address.city": "Delhi" });

// Array element access
db.users.find({ "skills.0": "JavaScript" });

// Array contains
db.users.find({ skills: "Python" });
```

### Best Practices:
- ✅ Keep documents under 16MB
- ✅ Use meaningful field names
- ✅ Embed related data that's queried together
- ✅ Use references for large/frequently updated data
- ❌ Don't create deeply nested structures

> 💡 **Tip**: Document design query patterns ke hisaab se karo!

---

**[← Previous](./02-sql-vs-nosql.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./04-collections.md)**
