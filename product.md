Find the product of bigints (∏).

> Similar: [sum], [product].

<br>

```javascript
function product(...xs)
// xs: bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.product(1n, 2n);
// → 2n

xbigint.product(1n, 2n, 3n);
// → 6n

xbigint.product(1n, 2n, 3n, 4n);
// → 24n
```


[sum]: https://github.com/nodef/extra-bigint/wiki/sum
[product]: https://github.com/nodef/extra-bigint/wiki/product
