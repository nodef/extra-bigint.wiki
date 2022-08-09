Find the greatest common divisor of bigints.

> Similar: [gcd], [lcm].

<br>

```javascript
function gcd(...xs)
// xs: a list of bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.gcd(6n, 15n);
// → 3n

xbigint.gcd(6n, 15n, 21n);
// → 3n

xbigint.gcd(6n, 15n, 20n);
// → 1n
```

<br>
<br>


## References

- [Fastest way to compute the greatest common divisor](https://lemire.me/blog/2013/12/26/fastest-way-to-compute-the-greatest-common-divisor/)
- [Euclidean algorithm: Wikipedia](https://en.wikipedia.org/wiki/Euclidean_algorithm)


[gcd]: https://github.com/nodef/extra-bigint/wiki/gcd
[lcm]: https://github.com/nodef/extra-bigint/wiki/lcm
