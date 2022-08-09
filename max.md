Find the largest bigint.

> Similar: [min], [max], [range].

<br>

```javascript
function max(...xs)
// xs: bigints
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.max(1n, 7n);
// → 7n

xbigint.max(8n, 7n, 6n);
// → 8n

xbigint.max(7n, 8n, 6n);
// → 8n
```

<br>
<br>


## References

- [Math.max(): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)


[max]: https://github.com/nodef/extra-bigint/wiki/max
[min]: https://github.com/nodef/extra-bigint/wiki/min
[range]: https://github.com/nodef/extra-bigint/wiki/range
