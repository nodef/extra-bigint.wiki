Gets remainder of x/y with sign of y (floored division). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [rem], [mod], [modp].

```javascript
math.mod(x, y);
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

