Gets remainder of x/y with sign of x (truncated division). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [rem], [mod], [modp].

```javascript
bigint.rem(x, y);
// x: dividend
// y: divisor
```

```javascript
const bigint = require('extra-bigint');

bigint.rem(1n, 10n);
// 1n

bigint.rem(-1n, 10n);
// -1n

bigint.rem(1n, -10n);
// 1n
```

### references

- [Modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)

[rem]: https://github.com/nodef/extra-bigint/wiki/rem
[mod]: https://github.com/nodef/extra-bigint/wiki/mod
[modp]: https://github.com/nodef/extra-bigint/wiki/modp
[:running:]: https://npm.runkit.com/@extra-bigint/rem
[:vhs:]: https://asciinema.org/a/343053
[:package:]: https://www.npmjs.com/package/@extra-bigint/rem
[:moon:]: https://www.npmjs.com/package/@extra-bigint/rem.min
[:ledger:]: https://unpkg.com/@extra-bigint/rem/
