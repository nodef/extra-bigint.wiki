Check if value is a bigint.

<br>

```javascript
function is(x)
// x: a value
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.is(314n);
// → true

xbigint.is(-707n);
// → true

xbigint.is("314n");
// → false

xbigint.is({"value": 314n});
// → false

xbigint.is(null);
// → false
```

<br>
<br>


## References

- [BigInt: MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)
