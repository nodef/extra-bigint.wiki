Gives square root of value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
bigint.sqrt(x);
// x: a bigint
```

```javascript
const bigint = require('extra-bigint');

bigint.sqrt(16n, 2n);
// 4n

bigint.sqrt(15n, 2n);
// 3n

bigint.sqrt(-16n, 2n);
// null
```

### references

- [Math.sqrt: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/aqrt)
- [Integer square root](https://en.wikipedia.org/wiki/Integer_square_root)
- [Newton's method](https://en.wikipedia.org/wiki/Newton%27s_method)

[:running:]: https://npm.runkit.com/@extra-bigint/sqrt
[:package:]: https://www.npmjs.com/package/@extra-bigint/sqrt
[:moon:]: https://www.npmjs.com/package/@extra-bigint/sqrt.min
[:ledger:]: https://unpkg.com/@extra-bigint/sqrt/
[:vhs:]: https://asciinema.org/a/342779
