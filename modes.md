Find the values that appear most often.

> Similar: [mean], [median], [modes], [variance], [range].

<br>

```javascript
function modes(...xs)
// xs: a list of bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.modes(1n, 2n);
// → [1n, 2n]

xbigint.modes(1n, 2n, 2n);
// → [2n]

xbigint.modes(1n, 2n, 2n, 3n, 3n);
// → [2n, 3n]
```

<br>
<br>


## References

- [Mode (statistics): Wikipedia](https://en.wikipedia.org/wiki/Mode_(statistics))


[mean]: https://github.com/nodef/extra-bigint/wiki/mean
[median]: https://github.com/nodef/extra-bigint/wiki/median
[modes]: https://github.com/nodef/extra-bigint/wiki/modes
[variance]: https://github.com/nodef/extra-bigint/wiki/variance
[range]: https://github.com/nodef/extra-bigint/wiki/range
