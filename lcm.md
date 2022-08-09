Find the least common multiple of bigints.

> Similar: [gcd], [lcm].

<br>

```javascript
function lcm(...xs)
// xs: a list of bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.lcm(2n, 3n);
// → 6n

xbigint.lcm(2n, 3n, 4n);
// → 12n

xbigint.lcm(2n, 3n, 4n, 5n);
// → 60n
```

<br>
<br>


## References

- [Least common multiple: Wikipedia](https://en.wikipedia.org/wiki/Least_common_multiple)


[gcd]: https://github.com/nodef/extra-bigint/wiki/gcd
[lcm]: https://github.com/nodef/extra-bigint/wiki/lcm
