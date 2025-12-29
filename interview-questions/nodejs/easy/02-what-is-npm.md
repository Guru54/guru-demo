# Question 2: NPM kya hai aur yeh kaise kaam karta hai?

## Answer

NPM (Node Package Manager) duniya ka sabse bada software registry hai. Yeh Node.js ke saath automatically install hota hai aur packages manage karne mein help karta hai.

### NPM ke Main Features:

1. **Package Installation**: Third-party libraries install karna
2. **Dependency Management**: Project dependencies track karna
3. **Scripts Running**: Custom scripts define aur run karna
4. **Version Control**: Package versions manage karna

### Code Examples:

```bash
# NPM Commands

# Package install karna
npm install express

# Dev dependency install karna
npm install nodemon --save-dev

# Global package install karna
npm install -g nodemon

# Package.json create karna
npm init

# All dependencies install karna
npm install

# Scripts run karna
npm run start
npm run dev
```

### package.json Example:

```json
{
    "name": "my-app",
    "version": "1.0.0",
    "description": "My awesome app",
    "main": "index.js",
    "scripts": {
        "start": "node index.js",
        "dev": "nodemon index.js",
        "test": "jest"
    },
    "dependencies": {
        "express": "^4.18.2"
    },
    "devDependencies": {
        "nodemon": "^3.0.1"
    }
}
```

### Common Pitfalls to Avoid:
- ❌ `node_modules` folder ko git mein commit mat karo
- ❌ Outdated packages use mat karo
- ✅ `package-lock.json` ko commit karo
- ✅ Regularly `npm audit` run karo

> 💡 **Tip**: `npm audit fix` command security vulnerabilities automatically fix kar sakta hai!

---

**[← Previous](./01-what-is-nodejs.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./03-package-json-vs-lock.md)**
