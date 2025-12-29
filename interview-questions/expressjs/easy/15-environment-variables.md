# Question 15: Environment Variables Express mein kaise use karte hain?

## Answer

Environment variables sensitive data aur configuration manage karne ka best practice hai. Different environments (dev, prod) ke liye different values use ho sakti hain.

### Using dotenv:

```bash
npm install dotenv
```

```
# .env file
PORT=3000
NODE_ENV=development
DATABASE_URL=mongodb://localhost:27017/myapp
JWT_SECRET=your-super-secret-key
API_KEY=abc123xyz
```

```javascript
// app.js - Load at very beginning
require('dotenv').config();

const express = require('express');
const app = express();

const PORT = process.env.PORT || 3000;
const isProduction = process.env.NODE_ENV === 'production';

app.get('/api/data', (req, res) => {
    res.json({
        environment: process.env.NODE_ENV,
        apiVersion: process.env.API_VERSION
    });
});

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

### Configuration Module:

```javascript
// config/index.js
require('dotenv').config();

const config = {
    port: parseInt(process.env.PORT, 10) || 3000,
    env: process.env.NODE_ENV || 'development',
    
    database: {
        url: process.env.DATABASE_URL,
        name: process.env.DB_NAME
    },
    
    jwt: {
        secret: process.env.JWT_SECRET,
        expiresIn: process.env.JWT_EXPIRES_IN || '1d'
    },
    
    email: {
        host: process.env.EMAIL_HOST,
        port: parseInt(process.env.EMAIL_PORT, 10),
        user: process.env.EMAIL_USER,
        password: process.env.EMAIL_PASSWORD
    }
};

module.exports = config;

// Usage
const config = require('./config');
console.log(config.port);
console.log(config.database.url);
```

### Environment Validation:

```javascript
// config/validate.js
const requiredEnvVars = [
    'DATABASE_URL',
    'JWT_SECRET',
    'NODE_ENV'
];

function validateEnv() {
    const missing = requiredEnvVars.filter(envVar => !process.env[envVar]);
    
    if (missing.length > 0) {
        throw new Error(`Missing required environment variables: ${missing.join(', ')}`);
    }
}

module.exports = validateEnv;

// app.js
require('dotenv').config();
require('./config/validate')();
```

### Different .env Files:

```
project/
├── .env                 # Default
├── .env.development     # Development
├── .env.production      # Production
├── .env.test            # Testing
└── .env.example         # Template (commit this)
```

```javascript
// Load based on environment
const path = require('path');
require('dotenv').config({
    path: path.resolve(__dirname, `.env.${process.env.NODE_ENV}`)
});
```

### .gitignore:

```
# .gitignore
.env
.env.local
.env.development
.env.production
.env.test

# Keep example
!.env.example
```

### Express Settings:

```javascript
const app = express();

// Trust proxy (for production behind nginx/load balancer)
if (process.env.NODE_ENV === 'production') {
    app.set('trust proxy', 1);
}

// JSON pretty print in development
if (process.env.NODE_ENV === 'development') {
    app.set('json spaces', 2);
}
```

### Best Practices:
- ✅ Never commit .env files
- ✅ Create .env.example template
- ✅ Validate required variables
- ✅ Use descriptive variable names
- ✅ Type-cast when needed (parseInt, etc.)
- ❌ Don't log sensitive environment variables
- ❌ Don't use .env in production (use proper secrets management)

> 💡 **Tip**: Production mein environment variables CI/CD pipeline se inject karo!

---

**[← Previous](./14-error-handling.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./16-express-generator.md)**
