Find the arithmetic mean of bigints (µ).

> Similar: [arithmethicMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].<br>
> Similar: [arithmethicMean], [median], [modes], [variance], [range].

<br>

```javascript
function arithmeticMean(...xs)
// xs: bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.arithmethicMean(1n, 2n);
// → 1n

xbigint.arithmethicMean(1n, 2n, 3n);
// → 2n

xbigint.arithmethicMean(1n, 2n, 3n, 4n);
// → 2n
```

<br>
<br>


## References

- [Arithmetic mean: Wikipedia](https://en.wikipedia.org/wiki/Arithmetic_mean)


[arithmethicMean]: https://github.com/nodef/extra-math/wiki/arithmethicMean
[median]: https://github.com/nodef/extra-bigint/wiki/median
[modes]: https://github.com/nodef/extra-bigint/wiki/modes
[variance]: https://github.com/nodef/extra-bigint/wiki/variance
[range]: https://github.com/nodef/extra-bigint/wiki/range
[geometricMean]: https://github.com/nodef/extra-bigint/wiki/geometricMean
[harmonicMean]: https://github.com/nodef/extra-bigint/wiki/harmonicMean
[quadriaticMean]: https://github.com/nodef/extra-bigint/wiki/quadriaticMean
[cubicMean]: https://github.com/nodef/extra-bigint/wiki/cubicMean
