Gets remainder of x/y with sign of y (floored division). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [ceilDiv], [floorDiv].

```javascript
bigint.mod(x, y);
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

