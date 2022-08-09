Find the remainder of x/y with +ve sign (euclidean division).

> Similar: [rem], [mod], [modp].

<br>

```javascript
function modp(x, y)
// x: dividend
// y: divisor
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.modp(1n, 10n);
// → 1n

xbigint.modp(-1n, 10n);
// → 9n

xbigint.modp(1n, -10n);
// → 1n
```

<br>
<br>


## References

- [Modulo operation: Wikipedia](https://en.wikipedia.org/wiki/Modulo_operation)


[rem]: https://github.com/nodef/extra-bigint/wiki/rem
[mod]: https://github.com/nodef/extra-bigint/wiki/mod
[modp]: https://github.com/nodef/extra-bigint/wiki/modp
