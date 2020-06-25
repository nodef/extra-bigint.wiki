Gets remainder of x/y with +ve sign (euclidean division). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [rem], [mod], [modp].

```javascript
math.modp(x, y);
// x: dividend
// y: divisor
```

```javascript
const bigint = require('extra-bigint');

bigint.modp(1n, 10n);
// 1n

bigint.modp(-1n, 10n);
// 9n

bigint.modp(1n, -10n);
// 1n
```

### references

- [Modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)

[rem]: https://github.com/nodef/extra-math/wiki/rem
[mod]: https://github.com/nodef/extra-math/wiki/mod
[modp]: https://github.com/nodef/extra-math/wiki/modp
[:running:]: https://npm.runkit.com/@extra-math/modp
[:vhs:]: https://asciinema.org/a/337190
[:package:]: https://www.npmjs.com/package/@extra-math/modp
[:moon:]: https://www.npmjs.com/package/@extra-math/modp.min
[:ledger:]: https://unpkg.com/@extra-math/modp/
