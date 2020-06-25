Gives base-10 logarithm of value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
bigint.log10(x);
// x: a bigint
```

```javascript
const bigint = require('extra-bigint');

bigint.log10(100n);
// 2n

bigint.log10(99n);
// 1n

bigint.log10(0n);
// null
```

### references

- [Math.log10: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/log10)

[:running:]: https://npm.runkit.com/@extra-bigint/log10
[:vhs:]: https://asciinema.org/a/343032
[:package:]: https://www.npmjs.com/package/@extra-bigint/log10
[:moon:]: https://www.npmjs.com/package/@extra-bigint/log10.min
[:ledger:]: https://unpkg.com/@extra-bigint/log10/
