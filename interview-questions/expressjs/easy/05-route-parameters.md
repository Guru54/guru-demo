# Question 5: Route Parameters kaise use karte hain?

## Answer

Route parameters URL ke dynamic segments hain jo colon (`:`) prefix ke saath define hote hain. Yeh `req.params` object mein available hote hain.

### Basic Route Parameters:

```javascript
// Single parameter
app.get('/users/:id', (req, res) => {
    const userId = req.params.id;
    res.json({ userId });
});

// URL: /users/123
// req.params = { id: '123' }
```

### Multiple Parameters:

```javascript
app.get('/users/:userId/posts/:postId', (req, res) => {
    const { userId, postId } = req.params;
    res.json({ userId, postId });
});

// URL: /users/1/posts/42
// req.params = { userId: '1', postId: '42' }

// Nested resources
app.get('/categories/:categoryId/products/:productId/reviews/:reviewId', (req, res) => {
    console.log(req.params);
    // { categoryId: '5', productId: '10', reviewId: '3' }
});
```

### Parameter Validation with Router.param():

```javascript
const express = require('express');
const router = express.Router();

// Pre-process :id parameter
router.param('id', (req, res, next, id) => {
    // Validate ID format
    if (!/^\d+$/.test(id)) {
        return res.status(400).json({ error: 'Invalid ID format' });
    }
    
    // Convert to number
    req.params.id = parseInt(id, 10);
    next();
});

router.get('/users/:id', (req, res) => {
    // req.params.id is now a number
    res.json({ id: req.params.id });
});
```

### Optional Parameters:

```javascript
// Using ? for optional segments
app.get('/posts/:year/:month?', (req, res) => {
    const { year, month } = req.params;
    if (month) {
        res.json({ year, month });
    } else {
        res.json({ year });
    }
});

// /posts/2024 → { year: '2024' }
// /posts/2024/01 → { year: '2024', month: '01' }
```

### Regex Constraints:

```javascript
// Only match numeric IDs
app.get('/users/:id(\\d+)', (req, res) => {
    res.json({ id: req.params.id });
});

// /users/123 → matches
// /users/abc → 404

// UUID pattern
app.get('/items/:uuid([a-f0-9-]{36})', (req, res) => {
    res.json({ uuid: req.params.uuid });
});
```

### Wildcard Parameters:

```javascript
// Catch-all with *
app.get('/files/*', (req, res) => {
    const filePath = req.params[0]; // Everything after /files/
    res.json({ path: filePath });
});

// /files/documents/report.pdf
// req.params[0] = 'documents/report.pdf'

// Named catch-all
app.get('/download/:path(*)', (req, res) => {
    res.json({ path: req.params.path });
});
```

### Practical Example - CRUD:

```javascript
const express = require('express');
const router = express.Router();

// Validate user exists
router.param('id', async (req, res, next, id) => {
    try {
        const user = await User.findById(id);
        if (!user) {
            return res.status(404).json({ error: 'User not found' });
        }
        req.user = user;
        next();
    } catch (err) {
        next(err);
    }
});

// Get user
router.get('/:id', (req, res) => {
    res.json(req.user);
});

// Update user
router.put('/:id', async (req, res) => {
    const updated = await User.findByIdAndUpdate(req.params.id, req.body, { new: true });
    res.json(updated);
});

// Delete user
router.delete('/:id', async (req, res) => {
    await User.findByIdAndDelete(req.params.id);
    res.status(204).send();
});

module.exports = router;
```

### Best Practices:
- ✅ Validate parameters (type, format)
- ✅ Use `router.param()` for common validation
- ✅ Convert types where needed
- ✅ Handle not found cases
- ❌ Don't trust parameter values blindly

> 💡 **Tip**: Parameters always strings hote hain - numeric operations ke liye convert karo!

---

**[← Previous](./04-routing-basics.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./06-query-strings.md)**
