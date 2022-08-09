Find largest power-of-10 less than or equal to given bigint.

> Similar: [prevPow2], [prevPow10].<br>
> Similar: [isPow10], [prevPow10], [nextPow10].

<br>

```javascript
function prevPow10(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.prevPow10(10n);
// → 10n

xbigint.prevPow10(999n);
// → 100n
```

<br>
<br>


## References

- [prevpow(): jlHub](http://www.jlhub.com/julia/manual/en/function/prevpow)


[prevPow10]: https://github.com/nodef/extra-bigint/wiki/prevPow10
[prevPow2]: https://github.com/nodef/extra-bigint/wiki/prevPow2
[isPow10]: https://github.com/nodef/extra-bigint/wiki/isPow10
[nextPow10]: https://github.com/nodef/extra-bigint/wiki/nextPow10
