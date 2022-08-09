Get the sign of a bigint.

> Similar: [abs], [sign].

<br>

```javascript
function sign(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.sign(-2n);
// → -1n

xbigint.sign(0n);
// → 0n

xbigint.sign(5n);
// → 1n
```

<br>
<br>


## References

- [Math.sign(): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/sign)


[sign]: https://github.com/nodef/extra-bigint/wiki/sign
[abs]: https://github.com/nodef/extra-bigint/wiki/abs
