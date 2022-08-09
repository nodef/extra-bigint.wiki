Find the sum of bigints (Σ).

> Similar: [sum], [product].

<br>

```javascript
function sum(...xs)
// xs: bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.sum(1n, 2n);
// → 3n

xbigint.sum(1n, 2n, 3n);
// → 6n

xbigint.sum(1n, 2n, 3n, 4n);
// → 10n
```


[sum]: https://github.com/nodef/extra-bigint/wiki/sum
[product]: https://github.com/nodef/extra-bigint/wiki/product
