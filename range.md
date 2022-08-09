Find the minimum and maximum bigint.

> Similar: [min], [max], [range].<br>
> Similar: [mean], [median], [modes], [variance], [range].

<br>

```javascript
function range(...xs)
// xs: bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.range(1n, 7n);
// → [1n, 7n]

xbigint.range(1n, 7n, 6n);
// → [1n, 7n]

xbigint.range(1n, 7n, 8n, 6n);
// → [1n, 8n]
```

<br>
<br>


## References

- [Range (statistics): Wikipedia](https://en.wikipedia.org/wiki/Range_(statistics))


[mean]: https://github.com/nodef/extra-bigint/wiki/mean
[median]: https://github.com/nodef/extra-bigint/wiki/median
[modes]: https://github.com/nodef/extra-bigint/wiki/modes
[variance]: https://github.com/nodef/extra-bigint/wiki/variance
[range]: https://github.com/nodef/extra-bigint/wiki/range
[min]: https://github.com/nodef/extra-bigint/wiki/min
[max]: https://github.com/nodef/extra-bigint/wiki/max
