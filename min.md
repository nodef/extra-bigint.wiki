Find the smallest bigint.

> Similar: [min], [max], [range].

<br>

```javascript
function min(...xs)
// xs: bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.min(1n, 7n);
// → 1n

xbigint.min(8n, 7n, 6n);
// → 6n

xbigint.min(7n, 8n, 6n);
// → 6n
```

<br>
<br>


## References

- [Math.min(): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)


[min]: https://github.com/nodef/extra-bigint/wiki/min
[max]: https://github.com/nodef/extra-bigint/wiki/max
[range]: https://github.com/nodef/extra-bigint/wiki/range
