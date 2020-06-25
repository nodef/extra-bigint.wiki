Gets remainder of x/y with sign of y (floored division). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [rem], [mod], [modp].

```javascript
bigint.mod(x, y);
// x: dividend
// y: divisor
```

```javascript
const bigint = require('extra-bigint');

bigint.mod(1n, 10n);
// 1n

bigint.mod(-1n, 10n);
// 9n

bigint.mod(1n, -10n);
// -9n
```

### references

- [Modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)

[rem]: https://github.com/nodef/extra-bigint/wiki/rem
[mod]: https://github.com/nodef/extra-bigint/wiki/mod
[modp]: https://github.com/nodef/extra-bigint/wiki/modp
[:running:]: https://npm.runkit.com/@extra-bigint/mod
[:vhs:]: https://asciinema.org/a/343052
[:package:]: https://www.npmjs.com/package/@extra-bigint/mod
[:moon:]: https://www.npmjs.com/package/@extra-bigint/mod.min
[:ledger:]: https://unpkg.com/@extra-bigint/mod/
