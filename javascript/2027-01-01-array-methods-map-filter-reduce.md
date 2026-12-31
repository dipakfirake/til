# Array Methods - map filter reduce

> _2027-01-01_ | Category: **javascript**

Functional array transformations.

```javascript
const products = [
  { name: 'Laptop', price: 999, inStock: true },
  { name: 'Phone', price: 699, inStock: false },
  { name: 'Tablet', price: 499, inStock: true },
];

// filter: keep matching items
const available = products.filter(p => p.inStock);

// map: transform each item
const names = products.map(p => p.name);
const discounted = products.map(p => ({ ...p, price: p.price * 0.9 }));

// reduce: accumulate to single value
const total = products.reduce((sum, p) => sum + p.price, 0); // 2197

// Chaining
const result = products
  .filter(p => p.inStock)
  .map(p => p.price)
  .reduce((sum, price) => sum + price, 0); // 1498

// find, some, every
const laptop = products.find(p => p.name === 'Laptop');
const anyExpensive = products.some(p => p.price > 500);     // true
const allInStock = products.every(p => p.inStock);           // false
```
