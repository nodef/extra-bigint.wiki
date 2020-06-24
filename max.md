Gives largest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
bigint.max(...xs);
// xs: bigints
```

```javascript
const bigint = require('extra-bigint');

bigint.max(5n, 3n, 8n);
// 8n

bigint.max(5n, 3n, -8n);
// 5n

bigint.max();
// null
```

### references

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)

[:running:]: https://npm.runkit.com/@extra-bigint/max
[:package:]: https://www.npmjs.com/package/@extra-bigint/max
[:moon:]: https://www.npmjs.com/package/@extra-bigint/max.min
[:ledger:]: https://unpkg.com/@extra-bigint/max/
[:vhs:]: https://asciinema.org/a/342775
