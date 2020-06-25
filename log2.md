Gives base-2 logarithm of value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
bigint.log2(x);
// x: a bigint
```

```javascript
const bigint = require('extra-bigint');

bigint.log2(16n);
// 4n

bigint.log2(15n);
// 3n

bigint.log2(0n);
// null
```

### references

- [Math.log2: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/log2)

[:running:]: https://npm.runkit.com/@extra-bigint/log2
[:vhs:]: https://asciinema.org/a/343034
[:package:]: https://www.npmjs.com/package/@extra-bigint/log2
[:moon:]: https://www.npmjs.com/package/@extra-bigint/log2.min
[:ledger:]: https://unpkg.com/@extra-bigint/log2/
