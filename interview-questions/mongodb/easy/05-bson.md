# Question 5: BSON kya hai?

## Answer

BSON (Binary JSON) MongoDB ka internal data format hai. Yeh JSON ka binary representation hai with additional data types.

### JSON vs BSON:

| Feature | JSON | BSON |
|---------|------|------|
| Format | Text | Binary |
| Data Types | Limited (6) | Rich (20+) |
| Size | Larger | Smaller (usually) |
| Speed | Slower to parse | Faster to parse |
| Traversal | Sequential | Random access |

### BSON Data Types:

```javascript
// Common BSON types
{
    // String
    name: "John Doe",
    
    // Numbers
    age: 30,                        // Int32
    salary: NumberLong(5000000),    // Int64
    rating: 4.5,                    // Double
    decimal: NumberDecimal("99.99"), // Decimal128
    
    // Boolean
    isActive: true,
    
    // Date
    createdAt: new Date(),
    isoDate: ISODate("2024-01-01"),
    
    // ObjectId
    _id: ObjectId(),
    userId: ObjectId("507f1f77bcf86cd799439011"),
    
    // Array
    tags: ["mongodb", "database"],
    
    // Embedded document
    address: {
        city: "Delhi",
        country: "India"
    },
    
    // Null
    middleName: null,
    
    // Binary data
    avatar: BinData(0, "base64data"),
    
    // Regular expression
    pattern: /^user/i,
    
    // Timestamp (internal)
    ts: Timestamp(0, 0),
    
    // Min/Max keys (internal)
    minKey: MinKey(),
    maxKey: MaxKey()
}
```

### ObjectId Structure:

```javascript
ObjectId("507f1f77bcf86cd799439011")
//       |------|------|--|-----|
//       Timestamp  Random  Counter
//       (4 bytes) (5 bytes)(3 bytes)

// Create ObjectId
const id = new ObjectId();

// Extract timestamp
id.getTimestamp();  // Date object

// Create from timestamp
ObjectId.createFromTime(Date.now() / 1000);
```

### Working with BSON Types:

```javascript
// In Node.js with MongoDB driver
const { 
    ObjectId, 
    Long, 
    Decimal128, 
    Binary,
    Timestamp 
} = require('mongodb');

// Insert with specific types
await collection.insertOne({
    _id: new ObjectId(),
    views: Long.fromNumber(1000000000),
    price: Decimal128.fromString("99.99"),
    data: new Binary(Buffer.from("hello")),
    createdAt: new Date()
});

// Query with type
await collection.find({
    _id: new ObjectId("507f1f77bcf86cd799439011")
});
```

### Type Checking:

```javascript
// Check field type in queries
db.users.find({ age: { $type: "int" } });
db.users.find({ age: { $type: 16 } });  // 16 = Int32

// Type numbers
// 1: Double
// 2: String
// 3: Object
// 4: Array
// 5: Binary
// 7: ObjectId
// 8: Boolean
// 9: Date
// 10: Null
// 16: Int32
// 18: Int64
// 19: Decimal128

// Multiple types
db.users.find({ 
    age: { $type: ["int", "double"] } 
});
```

### BSON Size:

```javascript
// Check document size
Object.bsonsize({ name: "John", age: 30 });
// Returns size in bytes

// Maximum document size: 16 MB
// If larger, use GridFS
```

### Best Practices:
- ✅ Use appropriate numeric types
- ✅ Use Decimal128 for currency
- ✅ Use Binary for file data
- ✅ Understand ObjectId structure
- ❌ Don't use string for numbers
- ❌ Don't exceed 16MB document limit

> 💡 **Tip**: BSON size smaller rakhne ke liye short field names use kar sakte ho!

---

**[← Previous](./04-collections.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./06-objectid.md)**
