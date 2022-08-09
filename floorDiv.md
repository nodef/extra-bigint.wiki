Perform floor-divison of two bigints (\\).

> Similar: [floorDiv], [ceilDiv], [roundDiv].

<br>

```javascript
function floorDiv(x, y)
// x: dividend
// y: divisor
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.floorDiv(15n, 4n);
// → 3n

xbigint.floorDiv(2n, 2n);
// → 1n

xbigint.floorDiv(-15n, 4n);
// → -4n
```

<br>
<br>


## References

- [Fast floor of a signed integer division in C / C++](https://stackoverflow.com/questions/46265403/fast-floor-of-a-signed-integer-division-in-c-c)


[floorDiv]: https://github.com/nodef/extra-bigint/wiki/floorDiv
[ceilDiv]: https://github.com/nodef/extra-bigint/wiki/ceilDiv
[roundDiv]: https://github.com/nodef/extra-bigint/wiki/roundDiv
