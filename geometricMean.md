Find the geometric mean of bigints.

> Similar: [arithmethicMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].

<br>

```javascript
function geometricMean(...xs)
// xs: bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.geometricMean(1n, 2n);
// → 1n  (Math.sqrt(2))

xbigint.geometricMean(1n, 2n, 3n);
// → 1n  (Math.cbrt(6))

xbigint.geometricMean(1n, 2n, 3n, 4n);
// → 2n  (Math.pow(24, 1/4))
```

<br>
<br>


## References

- [Geometric mean: Wikipedia](https://en.wikipedia.org/wiki/Geometric_mean)


[arithmethicMean]: https://github.com/nodef/extra-math/wiki/arithmethicMean
[geometricMean]: https://github.com/nodef/extra-bigint/wiki/geometricMean
[harmonicMean]: https://github.com/nodef/extra-bigint/wiki/harmonicMean
[quadriaticMean]: https://github.com/nodef/extra-bigint/wiki/quadriaticMean
[cubicMean]: https://github.com/nodef/extra-bigint/wiki/cubicMean
