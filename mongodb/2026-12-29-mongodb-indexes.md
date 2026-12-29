# MongoDB Indexes

> _2026-12-29_ | Category: **mongodb**

Speed up queries with proper indexing.

```javascript
// Single field index
db.users.createIndex({ email: 1 }, { unique: true });

// Compound index (order matters!)
db.orders.createIndex({ status: 1, createdAt: -1 });

// Text index for search
db.articles.createIndex({ title: "text", content: "text" });
db.articles.find({ $text: { $search: "mongodb tutorial" } });

// TTL index (auto-delete expired docs)
db.sessions.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 });

// Partial index (index only matching docs)
db.orders.createIndex({ status: 1 }, { partialFilterExpression: { status: "pending" } });

// Check index usage
db.users.find({ email: "test@mail.com" }).explain("executionStats");
// Look for: IXSCAN (good) vs COLLSCAN (bad)
```

**Key Takeaway**: Index fields you filter, sort, and group by. But don't over-index — each index slows down writes and uses memory.
