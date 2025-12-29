# Question 2: Express app kaise create karte hain?

## Answer

Express application create karna simple hai - npm install karke aur basic setup karne se ho jaata hai.

### Step 1: Project Setup

```bash
# Create directory
mkdir my-app
cd my-app

# Initialize npm
npm init -y

# Install Express
npm install express
```

### Step 2: Basic Server

```javascript
// app.js
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Routes
app.get('/', (req, res) => {
    res.send('Welcome to Express!');
});

app.get('/api/users', (req, res) => {
    res.json([
        { id: 1, name: 'John' },
        { id: 2, name: 'Jane' }
    ]);
});

// Start server
app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

### Step 3: package.json Scripts

```json
{
    "name": "my-app",
    "version": "1.0.0",
    "main": "app.js",
    "scripts": {
        "start": "node app.js",
        "dev": "nodemon app.js"
    },
    "dependencies": {
        "express": "^4.18.2"
    },
    "devDependencies": {
        "nodemon": "^3.0.1"
    }
}
```

### Project Structure (Recommended):

```
my-app/
├── node_modules/
├── src/
│   ├── routes/
│   │   ├── index.js
│   │   └── users.js
│   ├── controllers/
│   │   └── userController.js
│   ├── middleware/
│   │   └── auth.js
│   ├── models/
│   └── app.js
├── package.json
├── .env
└── .gitignore
```

### Modular Setup:

```javascript
// src/app.js
const express = require('express');
const userRoutes = require('./routes/users');

const app = express();

app.use(express.json());
app.use('/api/users', userRoutes);

module.exports = app;

// src/routes/users.js
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => {
    res.json({ message: 'Get all users' });
});

router.get('/:id', (req, res) => {
    res.json({ message: `Get user ${req.params.id}` });
});

module.exports = router;

// server.js
const app = require('./src/app');
const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

### Best Practices:
- ✅ Use modular structure
- ✅ Separate app and server
- ✅ Use environment variables
- ✅ Add scripts in package.json
- ❌ Don't put everything in one file

> 💡 **Tip**: `express-generator` use karo quick scaffolding ke liye!

---

**[← Previous](./01-what-is-express.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./03-middleware-basics.md)**
