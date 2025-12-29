# Question 6: Microservices Architecture Node.js mein kaise implement karte hain?

## Answer

Microservices ek architectural pattern hai jahan application ko small, independent services mein divide kiya jaata hai.

### Monolith vs Microservices:

```
Monolith:                    Microservices:
┌─────────────────┐         ┌─────────┐ ┌─────────┐
│   All Features  │         │  Auth   │ │  Users  │
│   in One App    │   →     └────┬────┘ └────┬────┘
│                 │              │           │
└─────────────────┘         ┌────┴────┐ ┌────┴────┐
                            │ Orders  │ │ Products│
                            └─────────┘ └─────────┘
```

### Basic Service Structure:

```javascript
// user-service/index.js
const express = require('express');
const app = express();

app.use(express.json());

// Service-specific routes
app.get('/users/:id', async (req, res) => {
    const user = await UserModel.findById(req.params.id);
    res.json(user);
});

app.post('/users', async (req, res) => {
    const user = await UserModel.create(req.body);
    res.status(201).json(user);
});

// Health check
app.get('/health', (req, res) => {
    res.json({ status: 'healthy', service: 'user-service' });
});

app.listen(3001, () => {
    console.log('User service on port 3001');
});
```

### Service Discovery:

```javascript
// Using Consul
const Consul = require('consul');
const consul = new Consul();

// Register service
async function registerService() {
    await consul.agent.service.register({
        name: 'user-service',
        id: 'user-service-1',
        address: 'localhost',
        port: 3001,
        check: {
            http: 'http://localhost:3001/health',
            interval: '10s'
        }
    });
}

// Discover service
async function discoverService(name) {
    const services = await consul.catalog.service.nodes(name);
    return services[0]; // Round-robin, etc.
}
```

### API Gateway:

```javascript
// gateway/index.js
const express = require('express');
const httpProxy = require('http-proxy-middleware');
const rateLimit = require('express-rate-limit');

const app = express();

// Rate limiting
app.use(rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 100
}));

// Auth middleware
app.use(async (req, res, next) => {
    const token = req.headers.authorization;
    if (!token) return res.status(401).json({ error: 'Unauthorized' });
    
    try {
        req.user = await verifyToken(token);
        next();
    } catch (err) {
        res.status(401).json({ error: 'Invalid token' });
    }
});

// Route to services
app.use('/api/users', httpProxy({
    target: 'http://localhost:3001',
    changeOrigin: true,
    pathRewrite: { '^/api/users': '/users' }
}));

app.use('/api/orders', httpProxy({
    target: 'http://localhost:3002',
    changeOrigin: true,
    pathRewrite: { '^/api/orders': '/orders' }
}));

app.listen(3000);
```

### Inter-Service Communication:

```javascript
// HTTP - Simple but coupled
const axios = require('axios');

async function getUserOrders(userId) {
    const user = await axios.get(`http://user-service:3001/users/${userId}`);
    const orders = await axios.get(`http://order-service:3002/orders?userId=${userId}`);
    return { user: user.data, orders: orders.data };
}

// Message Queue - Decoupled
const amqp = require('amqplib');

async function publishEvent(event, data) {
    const connection = await amqp.connect('amqp://rabbitmq');
    const channel = await connection.createChannel();
    
    await channel.assertExchange('events', 'topic', { durable: true });
    channel.publish('events', event, Buffer.from(JSON.stringify(data)));
}

async function subscribeToEvents(pattern, handler) {
    const connection = await amqp.connect('amqp://rabbitmq');
    const channel = await connection.createChannel();
    
    await channel.assertExchange('events', 'topic', { durable: true });
    const q = await channel.assertQueue('', { exclusive: true });
    
    await channel.bindQueue(q.queue, 'events', pattern);
    channel.consume(q.queue, (msg) => {
        handler(JSON.parse(msg.content.toString()));
    });
}

// Usage
publishEvent('user.created', { id: 123, name: 'John' });
subscribeToEvents('user.*', (data) => console.log('User event:', data));
```

### Circuit Breaker:

```javascript
const CircuitBreaker = require('opossum');

const options = {
    timeout: 3000,              // 3 seconds
    errorThresholdPercentage: 50,
    resetTimeout: 30000         // 30 seconds
};

const breaker = new CircuitBreaker(fetchUserData, options);

breaker.on('open', () => console.log('Circuit opened!'));
breaker.on('halfOpen', () => console.log('Circuit half-open'));
breaker.on('close', () => console.log('Circuit closed'));

async function getUserWithFallback(userId) {
    try {
        return await breaker.fire(userId);
    } catch (err) {
        // Fallback response
        return { id: userId, name: 'Unknown', cached: true };
    }
}
```

### Docker Compose Setup:

```yaml
# docker-compose.yml
version: '3.8'
services:
  gateway:
    build: ./gateway
    ports:
      - "3000:3000"
    depends_on:
      - user-service
      - order-service
      
  user-service:
    build: ./user-service
    ports:
      - "3001:3001"
    environment:
      - DATABASE_URL=mongodb://mongo:27017/users
      
  order-service:
    build: ./order-service
    ports:
      - "3002:3002"
    environment:
      - DATABASE_URL=mongodb://mongo:27017/orders
      - RABBITMQ_URL=amqp://rabbitmq
      
  mongo:
    image: mongo:5
    
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "15672:15672"
```

### Best Practices:
- ✅ Single responsibility per service
- ✅ Use message queues for async communication
- ✅ Implement circuit breakers
- ✅ Centralized logging and monitoring
- ✅ Use API gateway for cross-cutting concerns
- ❌ Avoid distributed transactions
- ❌ Don't share databases between services

> 💡 **Tip**: Start with monolith, extract services as needed - premature microservices are dangerous!

---

**[← Previous](./05-performance-optimization.md)** | **[Back to Hard Questions](./README.md)** | **[Next →](./07-security.md)**
