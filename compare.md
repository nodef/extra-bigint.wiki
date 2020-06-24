Compares two values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
bigint.compare(x, y);
// x: a bigint
// y: another bigint
// --> x<y: -1, x=y: 0, x>y: 1
```

```javascript
const bigint = require('extra-bigint');

bigint.compare(-5n, 2n);
// -1n

bigint.compare(2n, 2n);
// 0n

bigint.compare(5n, 2n);
// 1n
```

### references

- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)

[:running:]: https://npm.runkit.com/@extra-bigint/compare
[:package:]: https://www.npmjs.com/package/@extra-bigint/compare
[:moon:]: https://www.npmjs.com/package/@extra-bigint/compare.min
[:ledger:]: https://unpkg.com/@extra-bigint/compare/
[:vhs:]: https://asciinema.org/a/342773
