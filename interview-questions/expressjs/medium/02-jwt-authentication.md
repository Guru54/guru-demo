# Question 2: JWT Authentication Express mein kaise implement karte hain?

## Answer

JWT (JSON Web Token) stateless authentication ke liye popular hai. Token mein user info encoded hoti hai jo server verify karta hai.

### JWT Structure:

```
Header.Payload.Signature

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.  <- Header
eyJ1c2VySWQiOiIxMjMiLCJyb2xlIjoiYWRtaW4ifQ.  <- Payload
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c  <- Signature
```

### Basic Implementation:

```javascript
const express = require('express');
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');

const app = express();
app.use(express.json());

const JWT_SECRET = process.env.JWT_SECRET || 'your-secret-key';
const JWT_EXPIRES_IN = '24h';

// Generate tokens
function generateTokens(user) {
    const accessToken = jwt.sign(
        { userId: user.id, email: user.email, role: user.role },
        JWT_SECRET,
        { expiresIn: '15m' }
    );
    
    const refreshToken = jwt.sign(
        { userId: user.id },
        JWT_SECRET,
        { expiresIn: '7d' }
    );
    
    return { accessToken, refreshToken };
}

// Login route
app.post('/auth/login', async (req, res) => {
    const { email, password } = req.body;
    
    // Find user
    const user = await User.findOne({ email });
    if (!user) {
        return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    // Verify password
    const isValid = await bcrypt.compare(password, user.password);
    if (!isValid) {
        return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    // Generate tokens
    const { accessToken, refreshToken } = generateTokens(user);
    
    // Store refresh token (in DB or Redis)
    await storeRefreshToken(user.id, refreshToken);
    
    res.json({ accessToken, refreshToken });
});
```

### Auth Middleware:

```javascript
const authenticate = (req, res, next) => {
    const authHeader = req.headers.authorization;
    
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
        return res.status(401).json({ error: 'No token provided' });
    }
    
    const token = authHeader.split(' ')[1];
    
    try {
        const decoded = jwt.verify(token, JWT_SECRET);
        req.user = decoded;
        next();
    } catch (err) {
        if (err.name === 'TokenExpiredError') {
            return res.status(401).json({ error: 'Token expired' });
        }
        return res.status(401).json({ error: 'Invalid token' });
    }
};

// Protected route
app.get('/api/profile', authenticate, (req, res) => {
    res.json({ user: req.user });
});
```

### Role-based Authorization:

```javascript
const authorize = (...roles) => {
    return (req, res, next) => {
        if (!req.user) {
            return res.status(401).json({ error: 'Not authenticated' });
        }
        
        if (!roles.includes(req.user.role)) {
            return res.status(403).json({ error: 'Not authorized' });
        }
        
        next();
    };
};

// Admin only route
app.delete('/api/users/:id', 
    authenticate, 
    authorize('admin'), 
    deleteUser
);

// Multiple roles
app.get('/api/reports', 
    authenticate, 
    authorize('admin', 'manager'), 
    getReports
);
```

### Token Refresh:

```javascript
app.post('/auth/refresh', async (req, res) => {
    const { refreshToken } = req.body;
    
    if (!refreshToken) {
        return res.status(401).json({ error: 'Refresh token required' });
    }
    
    try {
        // Verify refresh token
        const decoded = jwt.verify(refreshToken, JWT_SECRET);
        
        // Check if token is in whitelist
        const isValid = await isRefreshTokenValid(decoded.userId, refreshToken);
        if (!isValid) {
            return res.status(401).json({ error: 'Invalid refresh token' });
        }
        
        // Get user
        const user = await User.findById(decoded.userId);
        
        // Generate new tokens
        const tokens = generateTokens(user);
        
        // Rotate refresh token
        await deleteRefreshToken(decoded.userId, refreshToken);
        await storeRefreshToken(decoded.userId, tokens.refreshToken);
        
        res.json(tokens);
    } catch (err) {
        res.status(401).json({ error: 'Invalid refresh token' });
    }
});
```

### Logout:

```javascript
app.post('/auth/logout', authenticate, async (req, res) => {
    const { refreshToken } = req.body;
    
    // Remove refresh token from whitelist
    await deleteRefreshToken(req.user.userId, refreshToken);
    
    // Optionally blacklist access token
    // await blacklistToken(req.headers.authorization.split(' ')[1]);
    
    res.json({ message: 'Logged out successfully' });
});
```

### Best Practices:
- ✅ Use short expiry for access tokens (15-30 min)
- ✅ Store refresh tokens securely (DB/Redis)
- ✅ Rotate refresh tokens on use
- ✅ Use HTTPS only
- ❌ Don't store sensitive data in token
- ❌ Don't use weak secrets

> 💡 **Tip**: Consider using passport.js for complex auth flows!

---

**[← Previous](./01-custom-middleware.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./03-sessions.md)**
