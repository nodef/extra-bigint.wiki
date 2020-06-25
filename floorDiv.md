Gives value ≤ x/y. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [ceilDiv], [floorDiv].

```javascript
bigint.floorDiv(x, y);
// x: dividend
// y: divisor
```

```javascript
const bigint = require('extra-bigint');

bigint.floorDiv(1n, 10n);
// 0n

bigint.floorDiv(-1n, 10n);
// -1n

bigint.floorDiv(1n, -10n);
// -1n

bigint.floorDiv(-1n, -10n);
// 0n
```

### references

- [Math.floor: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/floor)

[ceilDiv]: https://github.com/nodef/extra-bigint/wiki/ceilDiv
[floorDiv]: https://github.com/nodef/extra-bigint/wiki/floorDiv
[:running:]: https://npm.runkit.com/@extra-bigint/floor-div
[:vhs:]: https://asciinema.org/a/343058
[:package:]: https://www.npmjs.com/package/@extra-bigint/floor-div
[:moon:]: https://www.npmjs.com/package/@extra-bigint/floor-div.min
[:ledger:]: https://unpkg.com/@extra-bigint/floor-div/
