Gives sign of value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
bigint.sign(x);
// x: a bigint
// --> +ve: 1n, -ve: -1n, 0: 0n
```

```javascript
const bigint = require('extra-bigint');

bigint.sign(-5n);
// -1n

bigint.sign(5n);
// 1n

bigint.sign(0n);
// 0n
```

### references

- [Math.abs: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/abs)

[:running:]: https://npm.runkit.com/@extra-bigint/sign
[:package:]: https://www.npmjs.com/package/@extra-bigint/sign
[:moon:]: https://www.npmjs.com/package/@extra-bigint/sign.min
[:ledger:]: https://unpkg.com/@extra-bigint/sign/
[:vhs:]: https://asciinema.org/a/342778
