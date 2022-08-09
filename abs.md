Get the absolute of a bigint.

> Similar: [abs], [sign].

<br>

```javascript
function abs(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.abs(-2n);
// → 2n

xbigint.abs(0n);
// → 0n

xbigint.abs(5n);
// → 5n
```

<br>
<br>


## References

- [Math.abs(): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/abs)


[abs]: https://github.com/nodef/extra-bigint/wiki/abs
[sign]: https://github.com/nodef/extra-bigint/wiki/sign
