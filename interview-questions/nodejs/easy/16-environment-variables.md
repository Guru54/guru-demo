# Question 16: Environment variables kaise use karte hain Node.js mein?

## Answer

Environment variables sensitive data aur configuration store karne ka secure tarika hai. Production mein yeh essential practice hai.

### Accessing Environment Variables:

```javascript
// Basic access
console.log(process.env.NODE_ENV);    // 'development' or 'production'
console.log(process.env.PORT);        // '3000'
console.log(process.env.DATABASE_URL); // Connection string

// Default values
const port = process.env.PORT || 3000;
const env = process.env.NODE_ENV || 'development';
```

### Setting Environment Variables:

```bash
# Command line (Linux/Mac)
export PORT=3000
export NODE_ENV=production
node app.js

# Inline
PORT=3000 NODE_ENV=production node app.js

# Windows Command Prompt
set PORT=3000
set NODE_ENV=production
node app.js

# Windows PowerShell
$env:PORT=3000
$env:NODE_ENV="production"
node app.js
```

### Using .env File (dotenv package):

```bash
# Install dotenv
npm install dotenv
```

```
# .env file
PORT=3000
NODE_ENV=development
DATABASE_URL=mongodb://localhost:27017/mydb
JWT_SECRET=your-super-secret-key
API_KEY=abc123xyz
```

```javascript
// app.js - Load at the very beginning
require('dotenv').config();

// Or with ES Modules
import 'dotenv/config';

// Now access variables
console.log(process.env.PORT);        // '3000'
console.log(process.env.DATABASE_URL); // 'mongodb://localhost:27017/mydb'

// Configuration module
const config = {
    port: parseInt(process.env.PORT) || 3000,
    env: process.env.NODE_ENV || 'development',
    db: {
        url: process.env.DATABASE_URL,
    },
    jwt: {
        secret: process.env.JWT_SECRET,
        expiresIn: '1d'
    }
};

module.exports = config;
```

### Environment Variable Validation:

```javascript
// Validate required env vars
const requiredEnvVars = ['DATABASE_URL', 'JWT_SECRET', 'API_KEY'];

requiredEnvVars.forEach(envVar => {
    if (!process.env[envVar]) {
        console.error(`Missing required environment variable: ${envVar}`);
        process.exit(1);
    }
});
```

### .gitignore mein .env:

```
# .gitignore
.env
.env.local
.env.production
```

### Best Practices:
- ✅ Never commit `.env` files
- ✅ Use `.env.example` as template
- ✅ Validate environment variables
- ✅ Use different `.env` files for different environments
- ❌ Hardcode sensitive data in code
- ❌ Log sensitive environment variables

> 💡 **Tip**: CI/CD pipelines mein environment variables securely inject karo!

---

**[← Previous](./15-error-handling.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./17-repl.md)**
