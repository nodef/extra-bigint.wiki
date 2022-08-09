Compare two bigints.

<br>

```javascript
function compare(x, y)
// x: a bigint
// y: another bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.compare(10n, 12n);
// → -2  (-ve)

xbigint.compare(12n, 12n);
// → 0

xbigint.compare(17n, 12n);
// → 5  (+ve)
```

<br>
<br>


## References

- [String.prototype.localeCompare(): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
