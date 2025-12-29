# Question 6: Query Strings kaise handle karte hain?

## Answer

Query strings URL mein `?` ke baad aate hain aur key-value pairs contain karte hain. Express mein yeh `req.query` object mein available hote hain.

### Basic Query String:

```javascript
// URL: /search?q=javascript&limit=10
app.get('/search', (req, res) => {
    console.log(req.query);
    // { q: 'javascript', limit: '10' }
    
    const { q, limit } = req.query;
    res.json({ searchTerm: q, limit: parseInt(limit) });
});
```

### Multiple Values:

```javascript
// URL: /filter?color=red&color=blue
app.get('/filter', (req, res) => {
    console.log(req.query.color);
    // ['red', 'blue'] - Array of values
    
    res.json({ colors: req.query.color });
});
```

### Nested Objects:

```javascript
// URL: /users?filter[age]=25&filter[city]=Delhi
app.get('/users', (req, res) => {
    console.log(req.query);
    // { filter: { age: '25', city: 'Delhi' } }
    
    res.json(req.query);
});
```

### Pagination Example:

```javascript
app.get('/api/products', (req, res) => {
    // Default values
    const page = parseInt(req.query.page) || 1;
    const limit = parseInt(req.query.limit) || 10;
    const sort = req.query.sort || 'createdAt';
    const order = req.query.order === 'asc' ? 1 : -1;
    
    // Calculate skip
    const skip = (page - 1) * limit;
    
    res.json({
        page,
        limit,
        sort,
        order,
        skip
    });
});

// URL: /api/products?page=2&limit=20&sort=price&order=asc
```

### Filtering Example:

```javascript
app.get('/api/products', (req, res) => {
    const {
        category,
        minPrice,
        maxPrice,
        inStock,
        search
    } = req.query;
    
    // Build filter object
    const filter = {};
    
    if (category) filter.category = category;
    if (minPrice) filter.price = { $gte: parseFloat(minPrice) };
    if (maxPrice) filter.price = { ...filter.price, $lte: parseFloat(maxPrice) };
    if (inStock !== undefined) filter.inStock = inStock === 'true';
    if (search) filter.name = { $regex: search, $options: 'i' };
    
    res.json({ filter });
});

// URL: /api/products?category=electronics&minPrice=100&maxPrice=500&inStock=true
```

### Query Validation:

```javascript
const Joi = require('joi');

const querySchema = Joi.object({
    page: Joi.number().min(1).default(1),
    limit: Joi.number().min(1).max(100).default(10),
    sort: Joi.string().valid('name', 'price', 'date').default('date'),
    order: Joi.string().valid('asc', 'desc').default('desc'),
    search: Joi.string().max(100),
    category: Joi.string()
});

app.get('/api/products', (req, res) => {
    const { error, value } = querySchema.validate(req.query);
    
    if (error) {
        return res.status(400).json({ error: error.details });
    }
    
    // value has validated and default values
    res.json(value);
});
```

### Query vs Params:

```javascript
// Route Parameters - Required, part of URL path
// /users/123 → req.params.id = '123'
app.get('/users/:id', (req, res) => {
    res.json({ id: req.params.id });
});

// Query Strings - Optional, after ?
// /users?role=admin → req.query.role = 'admin'
app.get('/users', (req, res) => {
    res.json({ role: req.query.role });
});

// Both together
// /users/123?include=posts
app.get('/users/:id', (req, res) => {
    res.json({
        id: req.params.id,          // '123'
        include: req.query.include  // 'posts'
    });
});
```

### Best Practices:
- ✅ Always provide default values
- ✅ Validate and sanitize query params
- ✅ Parse numbers where needed
- ✅ Use query for filtering, sorting, pagination
- ❌ Don't put sensitive data in query strings

> 💡 **Tip**: Query strings browser history mein visible hote hain - sensitive data mat bhejo!

---

**[← Previous](./05-route-parameters.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./07-request-object.md)**
