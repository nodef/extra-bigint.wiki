Find the nth root of a bigint.

> Similar: [sqrt], [cbrt], [root].

<br>

```javascript
function root(x, n)
// x: a bigint
// n: nth root (1n)
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.root(25n, 2n);
// → 5n

xbigint.root(-8n, 3n);
// → -2n

xbigint.root(81n, 4n);
// → 3n

xbigint.root(99n, 4n);
// → 3n
```

<br>
<br>


## References

- [alawatthe/MathLib root.ts](https://github.com/alawatthe/MathLib/blob/master/src/Functn/functions/root.ts)


[sqrt]: https://github.com/nodef/extra-bigint/wiki/sqrt
[cbrt]: https://github.com/nodef/extra-bigint/wiki/cbrt
[root]: https://github.com/nodef/extra-bigint/wiki/root
