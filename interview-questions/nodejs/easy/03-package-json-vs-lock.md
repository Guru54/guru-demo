# Question 3: package.json aur package-lock.json mein kya difference hai?

## Answer

Yeh dono files Node.js project mein important role play karti hain, lekin unka purpose different hai.

### package.json:
- Project ka metadata contain karta hai
- Dependencies list karta hai
- Scripts define karta hai
- Manually create/edit hota hai
- Semantic versioning use karta hai (^, ~)

### package-lock.json:
- Exact versions lock karta hai
- Automatically generate hota hai
- Dependency tree snapshot rakhta hai
- Reproducible builds ensure karta hai

### Code Example:

```json
// package.json - Flexible versions
{
    "dependencies": {
        "express": "^4.18.0",  // 4.18.x install ho sakta hai
        "mongoose": "~7.0.0"   // 7.0.x install ho sakta hai
    }
}

// package-lock.json - Exact versions
{
    "packages": {
        "node_modules/express": {
            "version": "4.18.2",  // Exactly 4.18.2
            "resolved": "https://registry.npmjs.org/express/-/express-4.18.2.tgz"
        }
    }
}
```

### Version Symbols:

| Symbol | Meaning | Example |
|--------|---------|---------|
| `^` | Minor + Patch updates | ^1.2.3 → 1.x.x |
| `~` | Patch updates only | ~1.2.3 → 1.2.x |
| `*` | Any version | Latest |
| None | Exact version | 1.2.3 only |

### Best Practices:
- ✅ Dono files ko version control mein rakho
- ✅ CI/CD mein `npm ci` use karo (faster, uses lock file)
- ✅ Regularly dependencies update karo

> 💡 **Tip**: `npm ci` command `package-lock.json` use karta hai aur faster installation provide karta hai!

---

**[← Previous](./02-what-is-npm.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./04-callback-functions.md)**
