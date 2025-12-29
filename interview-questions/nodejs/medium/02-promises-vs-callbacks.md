# Question 2: Promises vs Callbacks - kaunsa better hai aur kyun?

## Answer

Callbacks aur Promises dono asynchronous operations handle karte hain, lekin Promises better abstraction provide karti hain.

### Callback Pattern:

```javascript
// Callback Hell Example
getUser(userId, (err, user) => {
    if (err) {
        console.error(err);
        return;
    }
    getOrders(user.id, (err, orders) => {
        if (err) {
            console.error(err);
            return;
        }
        getOrderDetails(orders[0].id, (err, details) => {
            if (err) {
                console.error(err);
                return;
            }
            console.log(details);
        });
    });
});
```

### Promise Pattern:

```javascript
// Clean Promise Chain
getUser(userId)
    .then(user => getOrders(user.id))
    .then(orders => getOrderDetails(orders[0].id))
    .then(details => console.log(details))
    .catch(err => console.error(err));
```

### Creating Promises:

```javascript
// Converting callback to Promise
function readFileAsync(path) {
    return new Promise((resolve, reject) => {
        fs.readFile(path, 'utf8', (err, data) => {
            if (err) reject(err);
            else resolve(data);
        });
    });
}

// Usage
readFileAsync('file.txt')
    .then(data => console.log(data))
    .catch(err => console.error(err));

// Using util.promisify (Built-in)
const util = require('util');
const readFile = util.promisify(fs.readFile);

readFile('file.txt', 'utf8')
    .then(data => console.log(data));
```

### Promise Methods:

```javascript
// Promise.all - Parallel execution
const promises = [
    fetch('/api/users'),
    fetch('/api/products'),
    fetch('/api/orders')
];

Promise.all(promises)
    .then(([users, products, orders]) => {
        console.log('All done!');
    })
    .catch(err => console.error('One failed:', err));

// Promise.race - First to complete wins
Promise.race([
    fetchFromServer1(),
    fetchFromServer2()
])
.then(result => console.log('Fastest:', result));

// Promise.allSettled - All complete (success or fail)
Promise.allSettled(promises)
    .then(results => {
        results.forEach(result => {
            if (result.status === 'fulfilled') {
                console.log('Success:', result.value);
            } else {
                console.log('Failed:', result.reason);
            }
        });
    });

// Promise.any - First success wins
Promise.any(promises)
    .then(first => console.log('First success:', first))
    .catch(err => console.log('All failed'));
```

### Comparison:

| Feature | Callbacks | Promises |
|---------|-----------|----------|
| Readability | Poor (nesting) | Good (chaining) |
| Error Handling | Manual each level | Centralized .catch() |
| Composition | Difficult | Easy (Promise.all, etc.) |
| Return Value | None | Promise object |
| Async/Await | Not compatible | Compatible |

### Best Practices:
- ✅ Promises prefer karo over callbacks
- ✅ `util.promisify` use karo conversion ke liye
- ✅ Proper error handling with `.catch()`
- ✅ `Promise.all` use karo parallel operations ke liye
- ❌ Mixing callbacks and promises avoid karo

> 💡 **Tip**: Modern Node.js mein fs.promises use karo directly!

---

**[← Previous](./01-event-loop-phases.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./03-async-await-patterns.md)**
