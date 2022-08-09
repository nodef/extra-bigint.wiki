Find the harmonic mean of bigints.

> Similar: [arithmethicMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].

<br>

```javascript
function harmonicMean(...xs)
// xs: bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.harmonicMean(1n, 2n);
// → 1n  (4/3)

xbigint.harmonicMean(1n, 2n, 3n);
// → 1n  (18/11)

xbigint.harmonicMean(1n, 2n, 3n, 4n);
// → 1n  (48/25)
```

<br>
<br>


## References

- [Harmonic mean: Wikipedia](https://en.wikipedia.org/wiki/Harmonic_mean)


[arithmethicMean]: https://github.com/nodef/extra-math/wiki/arithmethicMean
[harmonicMean]: https://github.com/nodef/extra-bigint/wiki/harmonicMean
[geometricMean]: https://github.com/nodef/extra-bigint/wiki/geometricMean
[quadriaticMean]: https://github.com/nodef/extra-bigint/wiki/quadriaticMean
[cubicMean]: https://github.com/nodef/extra-bigint/wiki/cubicMean
