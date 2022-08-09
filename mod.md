Find the remainder of x/y with sign of y (floored division).

> Similar: [rem], [mod], [modp].

<br>

```javascript
function mod(x, y)
// x: dividend
// y: divisor
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.mod(1n, 10n);
// → 1n

xbigint.mod(-1n, 10n);
// → 9n

xbigint.mod(1n, -10n);
// → -9n
```

<br>
<br>


## References

- [Modulo operation: Wikipedia](https://en.wikipedia.org/wiki/Modulo_operation)


[rem]: https://github.com/nodef/extra-bigint/wiki/rem
[mod]: https://github.com/nodef/extra-bigint/wiki/mod
[modp]: https://github.com/nodef/extra-bigint/wiki/modp
