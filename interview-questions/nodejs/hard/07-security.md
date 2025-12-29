# Question 7: Security Best Practices Node.js mein explain karo.

## Answer

Security multi-layered approach require karta hai - input validation se lekar infrastructure security tak.

### 1. Input Validation & Sanitization:

```javascript
const Joi = require('joi');
const xss = require('xss');
const validator = require('validator');

// Schema validation
const userSchema = Joi.object({
    email: Joi.string().email().required(),
    password: Joi.string().min(8).pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/).required(),
    name: Joi.string().max(100).required()
});

app.post('/users', async (req, res) => {
    const { error, value } = userSchema.validate(req.body);
    if (error) {
        return res.status(400).json({ error: error.details });
    }
    
    // XSS sanitization
    value.name = xss(value.name);
    
    // Create user with validated data
    const user = await createUser(value);
    res.json(user);
});

// SQL Injection prevention - Use parameterized queries
// ❌ Vulnerable
const query = `SELECT * FROM users WHERE id = ${userId}`;

// ✅ Safe
const query = 'SELECT * FROM users WHERE id = $1';
await pool.query(query, [userId]);

// NoSQL Injection prevention
// ❌ Vulnerable
const user = await User.findOne({ email: req.body.email });

// ✅ Safe
const email = String(req.body.email);
const user = await User.findOne({ email });
```

### 2. Authentication & Authorization:

```javascript
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');

// Password hashing
async function hashPassword(password) {
    return bcrypt.hash(password, 12); // 12 rounds
}

async function verifyPassword(password, hash) {
    return bcrypt.compare(password, hash);
}

// JWT tokens
function generateTokens(user) {
    const accessToken = jwt.sign(
        { userId: user.id, role: user.role },
        process.env.JWT_SECRET,
        { expiresIn: '15m' }
    );
    
    const refreshToken = jwt.sign(
        { userId: user.id },
        process.env.REFRESH_SECRET,
        { expiresIn: '7d' }
    );
    
    return { accessToken, refreshToken };
}

// Auth middleware
function authenticate(req, res, next) {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
        return res.status(401).json({ error: 'No token provided' });
    }
    
    try {
        req.user = jwt.verify(token, process.env.JWT_SECRET);
        next();
    } catch (err) {
        res.status(401).json({ error: 'Invalid token' });
    }
}

// Role-based authorization
function authorize(...roles) {
    return (req, res, next) => {
        if (!roles.includes(req.user.role)) {
            return res.status(403).json({ error: 'Forbidden' });
        }
        next();
    };
}

app.delete('/users/:id', authenticate, authorize('admin'), deleteUser);
```

### 3. Security Headers:

```javascript
const helmet = require('helmet');
const express = require('express');
const app = express();

// Helmet sets secure headers
app.use(helmet());

// Custom CSP
app.use(helmet.contentSecurityPolicy({
    directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'", "'unsafe-inline'"],
        styleSrc: ["'self'", "'unsafe-inline'"],
        imgSrc: ["'self'", "data:", "https:"],
        connectSrc: ["'self'", "https://api.example.com"]
    }
}));

// CORS
const cors = require('cors');
app.use(cors({
    origin: ['https://example.com'],
    methods: ['GET', 'POST', 'PUT', 'DELETE'],
    credentials: true
}));
```

### 4. Rate Limiting:

```javascript
const rateLimit = require('express-rate-limit');
const RedisStore = require('rate-limit-redis');
const Redis = require('ioredis');

// Basic rate limiting
const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100,                  // 100 requests per window
    message: 'Too many requests'
});

app.use('/api/', limiter);

// Stricter for auth endpoints
const authLimiter = rateLimit({
    windowMs: 60 * 60 * 1000, // 1 hour
    max: 5,                    // 5 attempts
    message: 'Too many login attempts'
});

app.use('/auth/login', authLimiter);

// Redis store for distributed systems
const redisLimiter = rateLimit({
    store: new RedisStore({
        client: new Redis()
    }),
    windowMs: 15 * 60 * 1000,
    max: 100
});
```

### 5. Secrets Management:

```javascript
// Environment variables
require('dotenv').config();

const config = {
    jwtSecret: process.env.JWT_SECRET,
    dbUrl: process.env.DATABASE_URL,
    apiKey: process.env.API_KEY
};

// Validate required secrets
const requiredSecrets = ['JWT_SECRET', 'DATABASE_URL'];
for (const secret of requiredSecrets) {
    if (!process.env[secret]) {
        console.error(`Missing required secret: ${secret}`);
        process.exit(1);
    }
}

// Never log secrets
console.log('Config loaded'); // ✅
console.log(config); // ❌ Never!
```

### 6. Dependency Security:

```bash
# Regular audits
npm audit

# Fix vulnerabilities
npm audit fix

# Use lockfiles
npm ci  # Uses package-lock.json

# Check for outdated packages
npm outdated
```

```json
// package.json - Use exact versions
{
    "dependencies": {
        "express": "4.18.2",
        "lodash": "4.17.21"
    }
}
```

### 7. Error Handling:

```javascript
// Don't leak stack traces in production
app.use((err, req, res, next) => {
    console.error(err.stack); // Log for debugging
    
    if (process.env.NODE_ENV === 'production') {
        res.status(500).json({
            error: 'Internal server error'
        });
    } else {
        res.status(500).json({
            error: err.message,
            stack: err.stack
        });
    }
});

// Custom error classes
class AppError extends Error {
    constructor(message, statusCode) {
        super(message);
        this.statusCode = statusCode;
        this.isOperational = true;
    }
}
```

### Security Checklist:
- ✅ Input validation (Joi, validator)
- ✅ Parameterized queries (SQL/NoSQL injection)
- ✅ Password hashing (bcrypt/argon2)
- ✅ JWT with short expiry
- ✅ Helmet for headers
- ✅ CORS configuration
- ✅ Rate limiting
- ✅ Regular npm audit
- ❌ Never log secrets
- ❌ Never expose stack traces in production

> 💡 **Tip**: OWASP Top 10 regularly review karo security vulnerabilities ke liye!

---

**[← Previous](./06-microservices.md)** | **[Back to Hard Questions](./README.md)** | **[Next →](./08-rate-limiting.md)**
