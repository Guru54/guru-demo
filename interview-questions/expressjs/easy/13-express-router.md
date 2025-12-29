# Question 13: Express Router kaise use karte hain?

## Answer

Express Router ek mini-application hai jo routes aur middleware ko modular way mein organize karne ki capability deta hai.

### Basic Router:

```javascript
// routes/users.js
const express = require('express');
const router = express.Router();

// Routes relative to mount path
router.get('/', (req, res) => {
    res.json({ message: 'Get all users' });
});

router.get('/:id', (req, res) => {
    res.json({ message: `Get user ${req.params.id}` });
});

router.post('/', (req, res) => {
    res.json({ message: 'Create user' });
});

module.exports = router;
```

```javascript
// app.js
const express = require('express');
const userRouter = require('./routes/users');

const app = express();

// Mount router at /api/users
app.use('/api/users', userRouter);

// Now routes:
// GET /api/users → Get all users
// GET /api/users/123 → Get user 123
// POST /api/users → Create user
```

### Router with Middleware:

```javascript
// routes/admin.js
const express = require('express');
const router = express.Router();

// Middleware for all admin routes
router.use((req, res, next) => {
    console.log('Admin route accessed');
    next();
});

// Auth middleware
const adminAuth = (req, res, next) => {
    if (!req.user || req.user.role !== 'admin') {
        return res.status(403).json({ error: 'Admin only' });
    }
    next();
};

router.use(adminAuth);

router.get('/dashboard', (req, res) => {
    res.json({ dashboard: 'data' });
});

router.get('/users', (req, res) => {
    res.json({ users: [] });
});

module.exports = router;
```

### router.param():

```javascript
const express = require('express');
const router = express.Router();

// Pre-process :userId parameter
router.param('userId', async (req, res, next, id) => {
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

// Now req.user is available in these routes
router.get('/:userId', (req, res) => {
    res.json(req.user);
});

router.put('/:userId', (req, res) => {
    // Update req.user
});

router.delete('/:userId', (req, res) => {
    // Delete req.user
});

module.exports = router;
```

### Nested Routers:

```javascript
// routes/users.js
const express = require('express');
const router = express.Router();
const postRouter = require('./posts');

// Mount posts router under users
router.use('/:userId/posts', postRouter);

router.get('/', getUsers);
router.get('/:userId', getUser);

module.exports = router;

// routes/posts.js
const express = require('express');
const router = express.Router({ mergeParams: true }); // Access parent params

router.get('/', (req, res) => {
    const { userId } = req.params; // From parent router
    res.json({ message: `Posts for user ${userId}` });
});

router.get('/:postId', (req, res) => {
    const { userId, postId } = req.params;
    res.json({ userId, postId });
});

module.exports = router;

// Final routes:
// GET /users/1/posts → Posts for user 1
// GET /users/1/posts/5 → Post 5 of user 1
```

### Route Chaining:

```javascript
router.route('/')
    .get((req, res) => {
        res.json({ action: 'get all' });
    })
    .post((req, res) => {
        res.json({ action: 'create' });
    });

router.route('/:id')
    .get((req, res) => {
        res.json({ action: 'get one' });
    })
    .put((req, res) => {
        res.json({ action: 'update' });
    })
    .delete((req, res) => {
        res.json({ action: 'delete' });
    });
```

### Project Structure:

```
src/
├── routes/
│   ├── index.js        # Main router
│   ├── users.js        # User routes
│   ├── products.js     # Product routes
│   └── auth.js         # Auth routes
├── middleware/
│   └── auth.js
├── controllers/
│   ├── userController.js
│   └── productController.js
└── app.js
```

### Best Practices:
- ✅ One router per resource
- ✅ Use mergeParams for nested routers
- ✅ Apply common middleware at router level
- ✅ Use router.param() for parameter validation
- ❌ Don't put business logic in routes

> 💡 **Tip**: Controllers mein logic rakho, routes sirf glue code!

---

**[← Previous](./12-use-vs-get.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./14-error-handling.md)**
