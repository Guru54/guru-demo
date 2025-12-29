# Question 13: Crypto module kaise use karte hain?

## Answer

Crypto module Node.js ka built-in module hai jo cryptographic operations provide karta hai - hashing, encryption, decryption, etc.

### Hashing (One-way):

```javascript
const crypto = require('crypto');

// Simple hash
const hash = crypto.createHash('sha256')
    .update('Hello World')
    .digest('hex');
console.log(hash);

// Multiple updates
const hash2 = crypto.createHash('sha256');
hash2.update('Hello');
hash2.update(' World');
console.log(hash2.digest('hex')); // Same result

// Different output formats
const md5 = crypto.createHash('md5').update('password').digest('hex');
const sha256 = crypto.createHash('sha256').update('password').digest('base64');
```

### Password Hashing (with salt):

```javascript
const crypto = require('crypto');

// Generate salt
const salt = crypto.randomBytes(16).toString('hex');

// Hash password with salt
function hashPassword(password, salt) {
    return crypto.pbkdf2Sync(password, salt, 100000, 64, 'sha512').toString('hex');
}

const hashedPassword = hashPassword('myPassword123', salt);
console.log('Salt:', salt);
console.log('Hash:', hashedPassword);

// Verify password
function verifyPassword(password, salt, hash) {
    const newHash = hashPassword(password, salt);
    return newHash === hash;
}

console.log(verifyPassword('myPassword123', salt, hashedPassword)); // true
console.log(verifyPassword('wrongPassword', salt, hashedPassword)); // false
```

### Async Password Hashing:

```javascript
const crypto = require('crypto');
const util = require('util');

const pbkdf2 = util.promisify(crypto.pbkdf2);
const randomBytes = util.promisify(crypto.randomBytes);

async function hashPasswordAsync(password) {
    const salt = (await randomBytes(16)).toString('hex');
    const hash = (await pbkdf2(password, salt, 100000, 64, 'sha512')).toString('hex');
    return { salt, hash };
}

async function verifyPasswordAsync(password, salt, hash) {
    const newHash = (await pbkdf2(password, salt, 100000, 64, 'sha512')).toString('hex');
    return crypto.timingSafeEqual(Buffer.from(hash), Buffer.from(newHash));
}
```

### Symmetric Encryption (AES):

```javascript
const crypto = require('crypto');

const algorithm = 'aes-256-gcm';
const key = crypto.randomBytes(32); // 256 bits
const iv = crypto.randomBytes(16);  // Initialization vector

// Encrypt
function encrypt(text) {
    const cipher = crypto.createCipheriv(algorithm, key, iv);
    let encrypted = cipher.update(text, 'utf8', 'hex');
    encrypted += cipher.final('hex');
    const authTag = cipher.getAuthTag();
    return { encrypted, authTag: authTag.toString('hex'), iv: iv.toString('hex') };
}

// Decrypt
function decrypt(encrypted, authTagHex, ivHex) {
    const decipher = crypto.createDecipheriv(algorithm, key, Buffer.from(ivHex, 'hex'));
    decipher.setAuthTag(Buffer.from(authTagHex, 'hex'));
    let decrypted = decipher.update(encrypted, 'hex', 'utf8');
    decrypted += decipher.final('utf8');
    return decrypted;
}

const { encrypted, authTag, iv: usedIv } = encrypt('Secret message');
console.log('Encrypted:', encrypted);

const decrypted = decrypt(encrypted, authTag, usedIv);
console.log('Decrypted:', decrypted);
```

### HMAC (Message Authentication):

```javascript
const crypto = require('crypto');

const secret = 'my-secret-key';
const message = 'Important data';

// Create HMAC
const hmac = crypto.createHmac('sha256', secret)
    .update(message)
    .digest('hex');

console.log('HMAC:', hmac);

// Verify HMAC
function verifyHmac(message, hmac, secret) {
    const computed = crypto.createHmac('sha256', secret)
        .update(message)
        .digest('hex');
    return crypto.timingSafeEqual(Buffer.from(hmac), Buffer.from(computed));
}
```

### Random Data Generation:

```javascript
const crypto = require('crypto');

// Random bytes
const randomBytes = crypto.randomBytes(32);
console.log('Random hex:', randomBytes.toString('hex'));
console.log('Random base64:', randomBytes.toString('base64'));

// Random UUID
const uuid = crypto.randomUUID();
console.log('UUID:', uuid);

// Random integer
const randomInt = crypto.randomInt(1, 100);
console.log('Random int:', randomInt);
```

### Best Practices:
- ✅ bcrypt/argon2 use karo passwords ke liye
- ✅ Timing-safe comparison use karo
- ✅ Strong algorithms use karo (SHA-256+, AES-256)
- ❌ MD5/SHA1 use mat karo passwords ke liye
- ❌ Keys hardcode mat karo

> 💡 **Tip**: Production mein bcrypt ya argon2 libraries prefer karo password hashing ke liye!

---

**[← Previous](./12-url-parsing.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./14-file-watching.md)**
