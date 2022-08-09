Find the cubic mean of bigints.

> Similar: [arithmethicMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].

<br>

```javascript
function cubicMean(...xs)
// xs: bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.cubicMean(1n, 2n);
// → 1n  (Math.cbrt(9/2))

xbigint.cubicMean(1n, 2n, 3n);
// → 2n  (Math.cbrt(36/3))

xbigint.cubicMean(1n, 2n, 3n, 4n);
// → 2n  (Math.cbrt(100/4))
```

<br>
<br>


## References

- [Cubic mean: Wikipedia](https://en.wikipedia.org/wiki/Cubic_mean)


[arithmethicMean]: https://github.com/nodef/extra-math/wiki/arithmethicMean
[cubicMean]: https://github.com/nodef/extra-bigint/wiki/cubicMean
[geometricMean]: https://github.com/nodef/extra-bigint/wiki/geometricMean
[harmonicMean]: https://github.com/nodef/extra-bigint/wiki/harmonicMean
[quadriaticMean]: https://github.com/nodef/extra-bigint/wiki/quadriaticMean
