Gives smallest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
bigint.min(...xs);
// xs: bigints
```

```javascript
const bigint = require('extra-bigint');

bigint.min(5n, 3n, 8n);
// 3n

bigint.min(5n, 3n, -8n);
// -8n

bigint.min();
// null
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)

[:running:]: https://npm.runkit.com/@extra-bigint/min
[:package:]: https://www.npmjs.com/package/@extra-bigint/min
[:moon:]: https://www.npmjs.com/package/@extra-bigint/min.min
[:ledger:]: https://unpkg.com/@extra-bigint/min/
[:vhs:]: https://asciinema.org/a/342776
