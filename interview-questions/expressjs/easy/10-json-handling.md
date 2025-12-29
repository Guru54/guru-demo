# Question 10: JSON data kaise handle karte hain?

## Answer

Express mein JSON data receive aur send karna bahut common hai. Built-in middleware aur methods iske liye available hain.

### Receiving JSON:

```javascript
const express = require('express');
const app = express();

// JSON body parser middleware
app.use(express.json());

app.post('/api/users', (req, res) => {
    console.log(req.body); // Parsed JSON object
    // { name: 'John', email: 'john@example.com' }
    
    const { name, email } = req.body;
    // Process data...
    
    res.json({ success: true });
});
```

### JSON Parser Options:

```javascript
app.use(express.json({
    limit: '10mb',              // Max body size
    strict: true,               // Only accept arrays and objects
    type: 'application/json',   // Content-type to parse
    verify: (req, res, buf) => {
        // Custom verification
        req.rawBody = buf;
    }
}));
```

### Sending JSON:

```javascript
// Simple JSON response
app.get('/api/user', (req, res) => {
    res.json({
        id: 1,
        name: 'John',
        email: 'john@example.com'
    });
});

// With status code
app.post('/api/users', (req, res) => {
    const newUser = createUser(req.body);
    res.status(201).json(newUser);
});

// Error response
app.get('/api/user/:id', (req, res) => {
    const user = findUser(req.params.id);
    if (!user) {
        return res.status(404).json({
            error: 'User not found'
        });
    }
    res.json(user);
});
```

### Content-Type Checking:

```javascript
app.post('/api/data', (req, res) => {
    // Check if JSON
    if (!req.is('application/json')) {
        return res.status(415).json({
            error: 'Content-Type must be application/json'
        });
    }
    
    res.json({ received: req.body });
});
```

### Complete CRUD Example:

```javascript
const express = require('express');
const app = express();

app.use(express.json());

let users = [];

// CREATE
app.post('/api/users', (req, res) => {
    const user = {
        id: Date.now(),
        ...req.body
    };
    users.push(user);
    res.status(201).json(user);
});

// READ all
app.get('/api/users', (req, res) => {
    res.json(users);
});

// READ one
app.get('/api/users/:id', (req, res) => {
    const user = users.find(u => u.id === parseInt(req.params.id));
    if (!user) {
        return res.status(404).json({ error: 'User not found' });
    }
    res.json(user);
});

// UPDATE
app.put('/api/users/:id', (req, res) => {
    const index = users.findIndex(u => u.id === parseInt(req.params.id));
    if (index === -1) {
        return res.status(404).json({ error: 'User not found' });
    }
    users[index] = { ...users[index], ...req.body };
    res.json(users[index]);
});

// DELETE
app.delete('/api/users/:id', (req, res) => {
    const index = users.findIndex(u => u.id === parseInt(req.params.id));
    if (index === -1) {
        return res.status(404).json({ error: 'User not found' });
    }
    users.splice(index, 1);
    res.status(204).send();
});

app.listen(3000);
```

### JSON Pretty Print:

```javascript
// Development mein readable JSON
app.set('json spaces', 2);

// Or conditionally
if (process.env.NODE_ENV === 'development') {
    app.set('json spaces', 2);
}
```

### Best Practices:
- ✅ Always use `express.json()` middleware
- ✅ Validate incoming JSON
- ✅ Use appropriate status codes
- ✅ Return consistent response structure
- ❌ Don't trust incoming data without validation

> 💡 **Tip**: `res.json()` automatically sets Content-Type header!

---

**[← Previous](./09-static-files.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./11-form-data.md)**
