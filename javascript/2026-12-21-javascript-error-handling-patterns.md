# JavaScript Error Handling Patterns

> _2026-12-21_ | Category: **javascript**

Robust error handling strategies.

```javascript
// Custom error classes
class ApiError extends Error {
  constructor(statusCode, message, data = null) {
    super(message);
    this.name = 'ApiError';
    this.statusCode = statusCode;
    this.data = data;
  }
}

// Async error wrapper
async function tryCatch(promise) {
  try {
    const data = await promise;
    return [null, data];
  } catch (error) {
    return [error, null];
  }
}

// Usage
const [err, user] = await tryCatch(fetchUser(id));
if (err) {
  if (err instanceof ApiError && err.statusCode === 404) handleNotFound();
  else throw err;
}

// Global error handlers
window.addEventListener('unhandledrejection', (e) => {
  console.error('Unhandled promise:', e.reason);
  reportToSentry(e.reason);
});

process.on('uncaughtException', (err) => {
  console.error('Uncaught:', err);
  process.exit(1);
});
```
