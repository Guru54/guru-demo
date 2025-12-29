# Question 3: Session Management Express mein kaise karte hain?

## Answer

Sessions server-side user data store karne ka tarika hai. Client ko sirf session ID milti hai cookie mein.

### Basic Session Setup:

```javascript
const express = require('express');
const session = require('express-session');

const app = express();

app.use(session({
    secret: 'your-secret-key',
    resave: false,
    saveUninitialized: false,
    cookie: {
        secure: process.env.NODE_ENV === 'production',
        httpOnly: true,
        maxAge: 24 * 60 * 60 * 1000 // 24 hours
    }
}));

// Using session
app.post('/login', (req, res) => {
    // After authentication
    req.session.userId = user.id;
    req.session.username = user.username;
    res.json({ message: 'Logged in' });
});

app.get('/profile', (req, res) => {
    if (!req.session.userId) {
        return res.status(401).json({ error: 'Not logged in' });
    }
    res.json({ userId: req.session.userId });
});

app.post('/logout', (req, res) => {
    req.session.destroy((err) => {
        if (err) {
            return res.status(500).json({ error: 'Logout failed' });
        }
        res.clearCookie('connect.sid');
        res.json({ message: 'Logged out' });
    });
});
```

### Redis Session Store:

```javascript
const session = require('express-session');
const RedisStore = require('connect-redis').default;
const { createClient } = require('redis');

// Create Redis client
const redisClient = createClient({
    url: process.env.REDIS_URL || 'redis://localhost:6379'
});
redisClient.connect().catch(console.error);

// Configure session with Redis
app.use(session({
    store: new RedisStore({ client: redisClient }),
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
        secure: process.env.NODE_ENV === 'production',
        httpOnly: true,
        maxAge: 1000 * 60 * 60 * 24 // 24 hours
    }
}));
```

### MongoDB Session Store:

```javascript
const session = require('express-session');
const MongoStore = require('connect-mongo');

app.use(session({
    store: MongoStore.create({
        mongoUrl: process.env.MONGODB_URI,
        ttl: 24 * 60 * 60, // 1 day
        autoRemove: 'native'
    }),
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
        secure: process.env.NODE_ENV === 'production',
        httpOnly: true,
        maxAge: 1000 * 60 * 60 * 24
    }
}));
```

### Session Options:

```javascript
app.use(session({
    name: 'sessionId',           // Cookie name (default: connect.sid)
    secret: 'your-secret',       // Required - for signing
    resave: false,               // Don't save if unmodified
    saveUninitialized: false,    // Don't create until modified
    rolling: true,               // Reset maxAge on each request
    cookie: {
        secure: true,            // HTTPS only
        httpOnly: true,          // No JS access
        maxAge: 86400000,        // 24 hours
        sameSite: 'strict',      // CSRF protection
        domain: '.example.com',  // Cookie domain
        path: '/'                // Cookie path
    }
}));
```

### Session Methods:

```javascript
app.get('/example', (req, res) => {
    // Read session
    const userId = req.session.userId;
    
    // Write to session
    req.session.views = (req.session.views || 0) + 1;
    
    // Regenerate session ID (after login)
    req.session.regenerate((err) => {
        if (err) console.error(err);
    });
    
    // Save session
    req.session.save((err) => {
        if (err) console.error(err);
    });
    
    // Reload session
    req.session.reload((err) => {
        if (err) console.error(err);
    });
    
    // Destroy session
    req.session.destroy((err) => {
        if (err) console.error(err);
    });
    
    // Touch session (reset maxAge)
    req.session.touch();
});
```

### Session vs JWT:

| Feature | Session | JWT |
|---------|---------|-----|
| Storage | Server-side | Client-side |
| Scalability | Needs shared store | Stateless |
| Revocation | Easy | Hard |
| Size | Small cookie | Larger token |
| Security | Session hijacking | Token theft |

### Best Practices:
- ✅ Use secure store (Redis) in production
- ✅ Regenerate session after login
- ✅ Set appropriate cookie options
- ✅ Implement session timeout
- ❌ Don't store sensitive data in session
- ❌ Don't use MemoryStore in production

> 💡 **Tip**: Redis use karo for clustered environments!

---

**[← Previous](./02-jwt-authentication.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./04-cookies.md)**
