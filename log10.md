Find the base-10 logarithm of a bigint.

> Similar: [log2], [log10].

<br>

```javascript
function log10(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.log10(81n);
// → 1n

xbigint.log10(999n);
// → 2n
```

<br>
<br>


## References

- [Math.log10(): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/log10)


[log10]: https://github.com/nodef/extra-bigint/wiki/log10
[log2]: https://github.com/nodef/extra-bigint/wiki/log2
