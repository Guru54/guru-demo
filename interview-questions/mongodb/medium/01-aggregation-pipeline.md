# Question 1: Aggregation Pipeline kya hai MongoDB mein?

## Answer

Aggregation Pipeline documents ko process karke transformed results return karta hai. Yeh multiple stages se milkar banta hai jo sequentially execute hote hain.

### Basic Concept:

```
Documents → Stage 1 → Stage 2 → Stage 3 → Results
            ($match)   ($group)  ($sort)
```

### Simple Aggregation:

```javascript
// Get total sales by category
db.orders.aggregate([
    // Stage 1: Filter completed orders
    { $match: { status: "completed" } },
    
    // Stage 2: Group by category
    { $group: {
        _id: "$category",
        totalSales: { $sum: "$amount" },
        count: { $sum: 1 }
    }},
    
    // Stage 3: Sort by total sales
    { $sort: { totalSales: -1 } },
    
    // Stage 4: Limit results
    { $limit: 10 }
]);
```

### Common Stages:

```javascript
// $match - Filter documents
{ $match: { age: { $gte: 18 } } }

// $group - Group and aggregate
{ $group: {
    _id: "$department",
    avgSalary: { $avg: "$salary" },
    maxSalary: { $max: "$salary" },
    employees: { $push: "$name" }
}}

// $project - Reshape documents
{ $project: {
    name: 1,
    yearOfBirth: { $year: "$dateOfBirth" },
    fullName: { $concat: ["$firstName", " ", "$lastName"] }
}}

// $sort - Order documents
{ $sort: { createdAt: -1 } }

// $limit & $skip - Pagination
{ $skip: 20 }
{ $limit: 10 }

// $unwind - Flatten arrays
{ $unwind: "$tags" }

// $lookup - Join collections
{ $lookup: {
    from: "orders",
    localField: "_id",
    foreignField: "userId",
    as: "userOrders"
}}
```

### Practical Example:

```javascript
// E-commerce analytics
db.orders.aggregate([
    // Filter last 30 days
    { $match: {
        createdAt: { $gte: new Date(Date.now() - 30*24*60*60*1000) },
        status: "delivered"
    }},
    
    // Unwind items array
    { $unwind: "$items" },
    
    // Group by product
    { $group: {
        _id: "$items.productId",
        totalQuantity: { $sum: "$items.quantity" },
        totalRevenue: { $sum: { $multiply: ["$items.price", "$items.quantity"] } },
        orderCount: { $sum: 1 }
    }},
    
    // Lookup product details
    { $lookup: {
        from: "products",
        localField: "_id",
        foreignField: "_id",
        as: "product"
    }},
    
    // Unwind product
    { $unwind: "$product" },
    
    // Project final shape
    { $project: {
        productName: "$product.name",
        category: "$product.category",
        totalQuantity: 1,
        totalRevenue: 1,
        averageOrderValue: { $divide: ["$totalRevenue", "$orderCount"] }
    }},
    
    // Sort by revenue
    { $sort: { totalRevenue: -1 } },
    
    // Top 10 products
    { $limit: 10 }
]);
```

### Mongoose Aggregation:

```javascript
const result = await Order.aggregate([
    { $match: { userId: mongoose.Types.ObjectId(userId) } },
    { $group: {
        _id: null,
        totalSpent: { $sum: "$amount" },
        orderCount: { $sum: 1 }
    }}
]);
```

### Best Practices:
- ✅ Put $match early to reduce documents
- ✅ Use indexes for $match and $sort
- ✅ Use $project to reduce document size
- ✅ Consider memory limits (100MB per stage)
- ❌ Don't aggregate entire collection without $match

> 💡 **Tip**: `allowDiskUse: true` use karo large aggregations ke liye!

---

**[← Back to Medium Questions](./README.md)** | **[Next →](./02-aggregation-stages.md)**
