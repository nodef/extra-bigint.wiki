Find the value separating the higher and lower halves of bigints.

> Similar: [mean], [median], [modes], [variance], [range].

<br>

```javascript
function median(...xs)
// xs: a list of bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.median(1n, 7n);
// → 4n

xbigint.median(1n, 7n, 8n);
// → 7n

xbigint.median(1n, 7n, 8n, 10n);
// → 7n
```

<br>
<br>


## References

- [Calculating median - javascript](https://stackoverflow.com/questions/45309447/calculating-median-javascript)
- [Median: Wikipedia](https://en.wikipedia.org/wiki/Median)


[mean]: https://github.com/nodef/extra-bigint/wiki/mean
[median]: https://github.com/nodef/extra-bigint/wiki/median
[modes]: https://github.com/nodef/extra-bigint/wiki/modes
[variance]: https://github.com/nodef/extra-bigint/wiki/variance
[range]: https://github.com/nodef/extra-bigint/wiki/range
