Perform rounded-divison of two bigints.

> Similar: [floorDiv], [ceilDiv], [roundDiv].

<br>

```javascript
function roundDiv(x, y)
// x: divisor
// y: dividend
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.roundDiv(15n, 4n);
// → 4n

xbigint.roundDiv(2n, 2n);
// → 1n

xbigint.roundDiv(-15n, 4n);
// → -4n
```

<br>
<br>


## References

- [Fast ceiling of an integer division in C / C++](https://stackoverflow.com/questions/2745074/fast-ceiling-of-an-integer-division-in-c-c)


[roundDiv]: https://github.com/nodef/extra-bigint/wiki/roundDiv
[floorDiv]: https://github.com/nodef/extra-bigint/wiki/floorDiv
[ceilDiv]: https://github.com/nodef/extra-bigint/wiki/ceilDiv
