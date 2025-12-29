# Question 10: EventEmitter patterns explain karo.

## Answer

EventEmitter Node.js ka core hai - almost sab kuch events pe based hai. Custom event systems banane ke liye yeh pattern use hota hai.

### Basic EventEmitter:

```javascript
const EventEmitter = require('events');

const emitter = new EventEmitter();

// Register listener
emitter.on('greet', (name) => {
    console.log(`Hello, ${name}!`);
});

// Emit event
emitter.emit('greet', 'World');
// Output: Hello, World!
```

### Multiple Listeners:

```javascript
emitter.on('data', (data) => {
    console.log('Listener 1:', data);
});

emitter.on('data', (data) => {
    console.log('Listener 2:', data);
});

emitter.emit('data', 'test');
// Listener 1: test
// Listener 2: test
```

### One-time Listener:

```javascript
emitter.once('connect', () => {
    console.log('Connected - fires only once');
});

emitter.emit('connect'); // Logs
emitter.emit('connect'); // Nothing
```

### Removing Listeners:

```javascript
const callback = (data) => console.log(data);

emitter.on('event', callback);
emitter.removeListener('event', callback);
// OR
emitter.off('event', callback);

// Remove all listeners
emitter.removeAllListeners('event');
emitter.removeAllListeners(); // All events
```

### Error Handling:

```javascript
// Always handle 'error' event
emitter.on('error', (err) => {
    console.error('Error:', err.message);
});

emitter.emit('error', new Error('Something went wrong'));

// Without handler, throws and crashes!
// emitter.emit('error', new Error('Crash!')); // 💥
```

### Creating Custom Event Class:

```javascript
const EventEmitter = require('events');

class UserService extends EventEmitter {
    constructor() {
        super();
        this.users = [];
    }
    
    addUser(user) {
        this.users.push(user);
        this.emit('userAdded', user);
    }
    
    removeUser(userId) {
        const index = this.users.findIndex(u => u.id === userId);
        if (index !== -1) {
            const user = this.users.splice(index, 1)[0];
            this.emit('userRemoved', user);
        }
    }
}

const userService = new UserService();

userService.on('userAdded', (user) => {
    console.log('New user:', user.name);
    // Send welcome email, log, etc.
});

userService.on('userRemoved', (user) => {
    console.log('User left:', user.name);
});

userService.addUser({ id: 1, name: 'John' });
```

### Async Event Handling:

```javascript
const EventEmitter = require('events');

class AsyncEmitter extends EventEmitter {
    async emitAsync(event, ...args) {
        const listeners = this.listeners(event);
        
        for (const listener of listeners) {
            await listener(...args);
        }
    }
}

const asyncEmitter = new AsyncEmitter();

asyncEmitter.on('process', async (data) => {
    await new Promise(r => setTimeout(r, 1000));
    console.log('Processed:', data);
});

// Wait for all listeners
await asyncEmitter.emitAsync('process', 'data');
```

### Event Ordering with prependListener:

```javascript
emitter.on('message', () => console.log('1'));
emitter.on('message', () => console.log('2'));
emitter.prependListener('message', () => console.log('0')); // First!

emitter.emit('message');
// Output: 0, 1, 2
```

### Max Listeners Warning:

```javascript
// Default is 10 listeners per event
emitter.setMaxListeners(20);

// Or unlimited (not recommended)
emitter.setMaxListeners(0);

// Check current max
console.log(emitter.getMaxListeners());

// Get listener count
console.log(emitter.listenerCount('event'));
```

### Best Practices:
- ✅ Always handle 'error' event
- ✅ Remove listeners when done (prevent memory leaks)
- ✅ Use `once` for one-time events
- ✅ Keep listeners lightweight
- ❌ Too many listeners avoid karo
- ❌ Circular event emissions avoid karo

> 💡 **Tip**: TypeScript use karo for type-safe events!

---

**[← Previous](./09-module-caching.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./11-http-module.md)**
