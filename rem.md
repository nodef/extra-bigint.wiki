Gets remainder of x/y with sign of x (truncated division). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [rem], [mod], [modp].

```javascript
math.rem(x, y);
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

