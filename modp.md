Gets remainder of x/y with +ve sign (euclidean division). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [rem], [mod], [modp].

```javascript
bigint.modp(x, y);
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

[:running:]: https://npm.runkit.com/@extra-bigint/modp
[:package:]: https://www.npmjs.com/package/@extra-bigint/modp
[:moon:]: https://www.npmjs.com/package/@extra-bigint/modp.min
[:ledger:]: https://unpkg.com/@extra-bigint/modp/
[rem]: https://github.com/nodef/extra-bigint/wiki/rem
[mod]: https://github.com/nodef/extra-bigint/wiki/mod
[modp]: https://github.com/nodef/extra-bigint/wiki/modp
[:vhs:]: https://asciinema.org/a/343055
