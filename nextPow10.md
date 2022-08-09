Find smallest power-of-10 greater than or equal to given bigint.

> Similar: [nextPow2], [nextPow10].<br>
> Similar: [isPow10], [prevPow10], [nextPow10].

<br>

```javascript
function nextPow10(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.nextPow10(10n);
// → 10n

xbigint.nextPow10(999n);
// → 1000n
```

<br>
<br>


## References

- [nextpow(2, x) is incorrect for large numbers](https://github.com/JuliaLang/julia/issues/45880)


[nextPow10]: https://github.com/nodef/extra-bigint/wiki/nextPow10
[nextPow2]: https://github.com/nodef/extra-bigint/wiki/nextPow2
[isPow10]: https://github.com/nodef/extra-bigint/wiki/isPow10
[prevPow10]: https://github.com/nodef/extra-bigint/wiki/prevPow10
