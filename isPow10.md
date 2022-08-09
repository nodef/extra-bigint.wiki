Check if bigint is a power-of-10.

> Similar: [isPow2], [isPow10].<br>
> Similar: [isPow10], [prevPow10], [nextPow10].

<br>

```javascript
function isPow10(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.isPow10(10n);
// → true

xbigint.isPow10(999n);
// → false
```

<br>
<br>


## References

- [Checking whether a number is a power of 10](https://codereview.stackexchange.com/q/117203/103279)


[isPow10]: https://github.com/nodef/extra-bigint/wiki/isPow10
[isPow2]: https://github.com/nodef/extra-bigint/wiki/isPow2
[prevPow10]: https://github.com/nodef/extra-bigint/wiki/prevPow10
[nextPow10]: https://github.com/nodef/extra-bigint/wiki/nextPow10
