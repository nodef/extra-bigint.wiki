Gives nth root of value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
bigint.root(x, [n]);
// x: a bigint
// n: nth root (1n)
```

```javascript
const bigint = require('extra-bigint');

bigint.root(8n, 3n);
// 2n

bigint.root(7n, 3n);
// 1n

bigint.root(-27n, 3n);
// -3n

bigint.root(16n, 2n);
// 4n

bigint.root(-16n, 2n);
// null
```

### references

- [Math.pow: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/pow)
- [Newton's method](https://en.wikipedia.org/wiki/Newton%27s_method)

[:running:]: https://npm.runkit.com/@extra-bigint/root
[:package:]: https://www.npmjs.com/package/@extra-bigint/root
[:moon:]: https://www.npmjs.com/package/@extra-bigint/root.min
[:ledger:]: https://unpkg.com/@extra-bigint/root/
[:vhs:]: https://asciinema.org/a/342777
