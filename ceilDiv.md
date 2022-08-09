Perform ceiling-divison of two bigints.

> Similar: [floorDiv], [ceilDiv], [roundDiv].

<br>

```javascript
function ceilDiv(x, y)
// x: dividend
// y: divisor
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.ceilDiv(15n, 4n);
// → 4n

xbigint.ceilDiv(2n, 2n);
// → 1n

xbigint.ceilDiv(-15n, 4n);
// → -3n
```

<br>
<br>


## References

- [Fast ceiling of an integer division in C / C++](https://stackoverflow.com/questions/2745074/fast-ceiling-of-an-integer-division-in-c-c)


[ceilDiv]: https://github.com/nodef/extra-bigint/wiki/ceilDiv
[floorDiv]: https://github.com/nodef/extra-bigint/wiki/floorDiv
[roundDiv]: https://github.com/nodef/extra-bigint/wiki/roundDiv
