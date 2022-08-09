Re-map a bigint from one range to another.

> Similar: [constrain], [normalize], [remap], [lerp].

<br>

```javascript
function remap(x, r, R, t, T)
// x: a bigint
// r: lower bound of current range
// R: upper bound of current range
// t: lower bound of target range
// T: upper bound of target range
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.remap(25n, 0n, 100n, 0n, 1366n);
// → 341n

xbigint.remap(110n, 0n, 100n, -20n, -10n);
// → -9n
```

<br>
<br>


## References

- [map(): Processing reference](https://processing.org/reference/map_.html)
- [map-number package by Manolin](https://www.npmjs.com/package/map-number)
- [remap-number package by Roger Berg Falk](https://www.npmjs.com/package/remap-number)
- [value-map package by Tommy](https://www.npmjs.com/package/value-map)
- [range-map package by Ashley Fletcher](https://www.npmjs.com/package/range-map)
- [rate-map package by @shinnn](https://www.npmjs.com/package/rate-map)
- [range-fit package by Ben Greenier](https://www.npmjs.com/package/range-fit)
- [map(): Arduino reference](https://www.arduino.cc/reference/en/language/functions/math/map/)
- [map(): Processing  reference](https://processing.org/reference/map_.html)


[remap]: https://github.com/nodef/extra-bigint/wiki/remap
[constrain]: https://github.com/nodef/extra-bigint/wiki/constrain
[normalize]: https://github.com/nodef/extra-bigint/wiki/normalize
[lerp]: https://github.com/nodef/extra-bigint/wiki/lerp
