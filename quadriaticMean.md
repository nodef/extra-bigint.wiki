Find the quadriatic mean of bigints.

> Similar: [arithmethicMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].

<br>

```javascript
function quadriaticMean(...xs)
// xs: bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.quadriaticMean(1n, 2n);
// → 1n  (Math.sqrt(5/2))

xbigint.quadriaticMean(1n, 2n, 3n);
// → 2n  (Math.sqrt(14/3))

xbigint.quadriaticMean(1n, 2n, 3n, 4n);
// → 2n  (Math.sqrt(30/4))
```

<br>
<br>


## References

- [Root mean square: Wikipedia](https://en.wikipedia.org/wiki/Root_mean_square)


[arithmethicMean]: https://github.com/nodef/extra-math/wiki/arithmethicMean
[quadriaticMean]: https://github.com/nodef/extra-bigint/wiki/quadriaticMean
[geometricMean]: https://github.com/nodef/extra-bigint/wiki/geometricMean
[harmonicMean]: https://github.com/nodef/extra-bigint/wiki/harmonicMean
[cubicMean]: https://github.com/nodef/extra-bigint/wiki/cubicMean
