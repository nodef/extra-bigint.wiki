Find the base-2 logarithm of a bigint.

> Similar: [log2], [log10].

<br>

```javascript
function log2(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.log2(32n);
// → 5n

xbigint.log2(127n);
// → 6n
```

<br>
<br>


## References

- [Math.log2(): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/log2)


[log2]: https://github.com/nodef/extra-bigint/wiki/log2
[log10]: https://github.com/nodef/extra-bigint/wiki/log10
