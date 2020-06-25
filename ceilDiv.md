Gives value ≥ x/y. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [ceilDiv], [floorDiv].

```javascript
bigint.ceilDiv(x, y);
// x: dividend
// y: divisor
```

```javascript
const bigint = require('extra-bigint');

bigint.ceilDiv(1n, 10n);
// 1n

bigint.ceilDiv(-1n, 10n);
// 0n

bigint.ceilDiv(1n, -10n);
// 0n

bigint.ceilDiv(-1n, -10n);
// 1n
```

### references

- [Math.ceil: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/ceil)

[ceilDiv]: https://github.com/nodef/extra-bigint/wiki/ceilDiv
[floorDiv]: https://github.com/nodef/extra-bigint/wiki/floorDiv
[:running:]: https://npm.runkit.com/@extra-bigint/ceil-div
[:vhs:]: https://asciinema.org/a/343057
[:package:]: https://www.npmjs.com/package/@extra-bigint/ceil-div
[:moon:]: https://www.npmjs.com/package/@extra-bigint/ceil-div.min
[:ledger:]: https://unpkg.com/@extra-bigint/ceil-div/
