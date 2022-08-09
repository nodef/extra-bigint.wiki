Find the mean of squared deviation of bigints from its mean.

> Similar: [mean], [median], [modes], [variance], [range].

<br>

```javascript
function variance(...xs)
// xs: a list of bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.variance(1n, 2n);
// → 0n

xbigint.variance(1n, 2n, 3n);
// → 0n

xbigint.variance(1n, 2n, 3n, 4n);
// → 1n
```

<br>
<br>


## References

- [Variance: Wikipedia](https://en.wikipedia.org/wiki/Variance)


[mean]: https://github.com/nodef/extra-bigint/wiki/mean
[median]: https://github.com/nodef/extra-bigint/wiki/median
[modes]: https://github.com/nodef/extra-bigint/wiki/modes
[variance]: https://github.com/nodef/extra-bigint/wiki/variance
[range]: https://github.com/nodef/extra-bigint/wiki/range
