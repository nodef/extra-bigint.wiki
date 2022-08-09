Check if bigint is a power-of-2.

> Similar: [isPow2], [isPow10].<br>
> Similar: [isPow2], [prevPow2], [nextPow2].

<br>

```javascript
function isPow2(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.isPow2(32n);
// → true

xbigint.isPow2(1023n);
// → false
```

<br>
<br>


## References

- [How to check if a number is a power of 2](https://stackoverflow.com/q/600293/1413259)


[isPow2]: https://github.com/nodef/extra-bigint/wiki/isPow2
[isPow10]: https://github.com/nodef/extra-bigint/wiki/isPow10
[prevPow2]: https://github.com/nodef/extra-bigint/wiki/prevPow2
[nextPow2]: https://github.com/nodef/extra-bigint/wiki/nextPow2
