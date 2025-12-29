# Question 3: Async/Await best practices explain karo.

## Answer

Async/Await syntactic sugar hai Promises ke upar. Yeh asynchronous code ko synchronous jaisa dikhata hai.

### Basic Syntax:

```javascript
// Async function declaration
async function fetchData() {
    const response = await fetch('/api/data');
    const data = await response.json();
    return data;
}

// Arrow function
const fetchData = async () => {
    const data = await getData();
    return data;
};

// Method in class
class UserService {
    async getUser(id) {
        return await User.findById(id);
    }
}
```

### Error Handling:

```javascript
// Try-Catch Pattern
async function fetchUser(id) {
    try {
        const user = await User.findById(id);
        if (!user) {
            throw new Error('User not found');
        }
        return user;
    } catch (error) {
        console.error('Error:', error.message);
        throw error; // Re-throw for caller
    }
}

// Wrapper Function (Reusable)
const asyncHandler = (fn) => {
    return (req, res, next) => {
        Promise.resolve(fn(req, res, next))
            .catch(next);
    };
};

// Usage with Express
app.get('/users/:id', asyncHandler(async (req, res) => {
    const user = await User.findById(req.params.id);
    res.json(user);
}));
```

### Parallel Execution:

```javascript
// ❌ Sequential (Slow)
async function getAll() {
    const users = await getUsers();      // 1 second
    const products = await getProducts(); // 1 second
    const orders = await getOrders();     // 1 second
    // Total: 3 seconds
}

// ✅ Parallel (Fast)
async function getAll() {
    const [users, products, orders] = await Promise.all([
        getUsers(),      // 1 second
        getProducts(),   // 1 second (parallel)
        getOrders()      // 1 second (parallel)
    ]);
    // Total: 1 second
}

// Parallel with error handling
async function getAll() {
    const results = await Promise.allSettled([
        getUsers(),
        getProducts(),
        getOrders()
    ]);
    
    return results.map(result => 
        result.status === 'fulfilled' ? result.value : null
    );
}
```

### Loop Patterns:

```javascript
// ❌ forEach with async (Doesn't wait)
async function processAll(items) {
    items.forEach(async (item) => {
        await processItem(item); // Won't wait!
    });
    console.log('Done'); // Runs immediately
}

// ✅ for...of (Sequential)
async function processAll(items) {
    for (const item of items) {
        await processItem(item);
    }
    console.log('Done'); // Runs after all complete
}

// ✅ map + Promise.all (Parallel)
async function processAll(items) {
    await Promise.all(items.map(item => processItem(item)));
    console.log('Done');
}

// Rate limiting (chunks)
async function processInBatches(items, batchSize = 5) {
    for (let i = 0; i < items.length; i += batchSize) {
        const batch = items.slice(i, i + batchSize);
        await Promise.all(batch.map(processItem));
    }
}
```

### Common Mistakes:

```javascript
// ❌ Forgetting await
async function getData() {
    const data = fetchData(); // Returns Promise, not data!
    console.log(data); // Promise { <pending> }
}

// ❌ Unnecessary await
async function getData() {
    return await fetchData(); // await not needed
}

// ✅ Correct
async function getData() {
    return fetchData(); // Return Promise directly
}

// ❌ Not handling errors
async function riskyOperation() {
    const data = await mightFail(); // Unhandled if fails
}

// ✅ Handle errors
async function safeOperation() {
    try {
        const data = await mightFail();
        return data;
    } catch (error) {
        return defaultValue;
    }
}
```

### Best Practices:
- ✅ Always use try-catch for error handling
- ✅ Use Promise.all for parallel operations
- ✅ Avoid forEach with async functions
- ✅ Don't await unnecessarily
- ❌ Don't forget await keyword

> 💡 **Tip**: ESLint rules enable karo for async/await best practices!

---

**[← Previous](./02-promises-vs-callbacks.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./04-child-processes.md)**
