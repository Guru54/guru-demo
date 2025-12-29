# Question 4: Collection kya hai MongoDB mein?

## Answer

Collection MongoDB mein documents ka group hai. Yeh SQL ke table ke equivalent hai, lekin schema flexible hai.

### Collection Basics:

```javascript
// Collections are created automatically on first insert
db.users.insertOne({ name: "John", age: 30 });

// Explicitly create collection with options
db.createCollection("logs", {
    capped: true,
    size: 5242880,      // 5MB
    max: 5000           // Max documents
});

// List collections
db.getCollectionNames();
// ["users", "products", "orders"]

// Collection info
db.users.stats();
```

### Collection Naming:

```javascript
// Valid names
db.users
db.user_profiles
db.userProfiles
db["my-collection"]  // Special characters need bracket notation

// Naming conventions
// snake_case: user_profiles
// camelCase: userProfiles
// lowercase: users

// Reserved names (cannot use)
// system.* (reserved for system collections)
// $ (cannot contain)
// null character
```

### Collection Operations:

```javascript
// Drop collection
db.users.drop();

// Rename collection
db.users.renameCollection("customers");

// Count documents
db.users.countDocuments();
db.users.countDocuments({ age: { $gt: 25 } });

// Estimated count (faster)
db.users.estimatedDocumentCount();
```

### Capped Collections:

```javascript
// Fixed-size collection (circular buffer)
db.createCollection("logs", {
    capped: true,
    size: 10485760,  // 10MB
    max: 10000       // Max 10000 documents
});

// Properties:
// - Fixed size
// - Oldest documents automatically removed
// - Insertion order preserved
// - Very fast writes
// - No _id index by default

// Use cases:
// - Log files
// - Cache data
// - Real-time data

// Check if capped
db.logs.isCapped();
```

### Collection Indexes:

```javascript
// Create index
db.users.createIndex({ email: 1 });
db.users.createIndex({ name: 1, age: -1 });

// Unique index
db.users.createIndex({ email: 1 }, { unique: true });

// List indexes
db.users.getIndexes();

// Drop index
db.users.dropIndex("email_1");
db.users.dropIndexes();  // Drop all except _id
```

### Collection Validation:

```javascript
// Create with validation
db.createCollection("users", {
    validator: {
        $jsonSchema: {
            bsonType: "object",
            required: ["name", "email"],
            properties: {
                name: {
                    bsonType: "string",
                    description: "must be a string"
                },
                email: {
                    bsonType: "string",
                    pattern: "^.+@.+$",
                    description: "must be a valid email"
                },
                age: {
                    bsonType: "int",
                    minimum: 0,
                    maximum: 120
                }
            }
        }
    },
    validationLevel: "moderate",  // "off", "moderate", "strict"
    validationAction: "warn"      // "error", "warn"
});

// Modify validation
db.runCommand({
    collMod: "users",
    validator: { $jsonSchema: {...} }
});
```

### Best Practices:
- ✅ Use plural nouns for collection names
- ✅ Use consistent naming convention
- ✅ Create indexes for frequent queries
- ✅ Use capped collections for logs
- ✅ Add validation for data integrity
- ❌ Don't prefix with "collection" or "coll"

> 💡 **Tip**: Collection creation automatic hai - pehle se create karne ki zaroorat nahi!

---

**[← Previous](./03-documents.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./05-bson.md)**
