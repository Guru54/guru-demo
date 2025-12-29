# Question 1: Replica Sets kya hain MongoDB mein?

## Answer

Replica Set MongoDB ka high availability solution hai - same data ka multiple copies maintain karta hai different servers par.

### Replica Set Architecture:

```
┌─────────────────────────────────────────────────┐
│                  Replica Set                     │
├─────────────────────────────────────────────────┤
│                                                  │
│    ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│    │ Primary  │  │Secondary │  │Secondary │    │
│    │ (Write)  │  │ (Read)   │  │ (Read)   │    │
│    └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│         │             │             │           │
│         └─────────────┼─────────────┘           │
│                 Replication                      │
└─────────────────────────────────────────────────┘
```

### Key Concepts:

```javascript
// Primary: Accepts all write operations
// Secondary: Replicates data from primary, can serve reads
// Arbiter: Votes in elections, doesn't store data

// Minimum recommended: 3 members
// - 1 Primary + 2 Secondary
// - or 1 Primary + 1 Secondary + 1 Arbiter
```

### Setting Up Replica Set:

```javascript
// mongod.conf
replication:
  replSetName: "myReplicaSet"

// Initialize replica set
rs.initiate({
    _id: "myReplicaSet",
    members: [
        { _id: 0, host: "mongo1:27017" },
        { _id: 1, host: "mongo2:27017" },
        { _id: 2, host: "mongo3:27017" }
    ]
});

// Check status
rs.status();

// Add member
rs.add("mongo4:27017");

// Remove member
rs.remove("mongo4:27017");

// Add arbiter
rs.addArb("arbiter:27017");
```

### Write Concern:

```javascript
// Write concern controls acknowledgment
db.users.insertOne(
    { name: "John" },
    { 
        writeConcern: { 
            w: "majority",  // Acknowledge after majority
            j: true,        // Wait for journal
            wtimeout: 5000  // Timeout in ms
        }
    }
);

// Options:
// w: 1 - Primary only
// w: 2 - Primary + 1 secondary
// w: "majority" - Majority of members
// w: 0 - No acknowledgment (fire and forget)
```

### Read Preference:

```javascript
// Where to read from
db.users.find().readPref("secondaryPreferred");

// Options:
// primary - Only primary (default)
// primaryPreferred - Primary, fallback to secondary
// secondary - Only secondaries
// secondaryPreferred - Secondary, fallback to primary
// nearest - Lowest network latency

// Node.js driver
const client = new MongoClient(uri, {
    readPreference: 'secondaryPreferred'
});
```

### Automatic Failover:

```javascript
// When primary fails:
// 1. Secondaries detect failure (heartbeat)
// 2. Election starts
// 3. New primary elected (majority vote)
// 4. Driver automatically reconnects

// Election timeout: 10 seconds (default)

// Priority settings
rs.reconfig({
    members: [
        { _id: 0, host: "mongo1:27017", priority: 2 },  // Higher priority
        { _id: 1, host: "mongo2:27017", priority: 1 },
        { _id: 2, host: "mongo3:27017", priority: 0 }   // Never primary
    ]
});
```

### Connection String:

```javascript
// Include all members for automatic failover
const uri = "mongodb://mongo1:27017,mongo2:27017,mongo3:27017/mydb?replicaSet=myReplicaSet";

// With Node.js
const client = new MongoClient(uri, {
    useUnifiedTopology: true,
    retryWrites: true,
    w: 'majority'
});
```

### Monitoring:

```javascript
// Replica set status
rs.status();

// Replication lag
rs.printSlaveReplicationInfo();

// Config
rs.conf();

// Step down primary (maintenance)
rs.stepDown(60);  // Step down for 60 seconds
```

### Best Practices:
- ✅ Use odd number of members (3, 5, 7)
- ✅ Spread across availability zones
- ✅ Use appropriate write concern
- ✅ Monitor replication lag
- ✅ Test failover regularly
- ❌ Don't use single server in production

> 💡 **Tip**: MongoDB Atlas automatically manages replica sets for you!

---

**[← Back to Hard Questions](./README.md)** | **[Next →](./02-sharding.md)**
