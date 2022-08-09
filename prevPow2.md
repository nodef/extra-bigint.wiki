Find largest power-of-2 less than or equal to given bigint.

> Similar: [prevPow2], [prevPow10].<br>
> Similar: [isPow2], [prevPow2], [nextPow2].

<br>

```javascript
function prevPow2(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.prevPow2(32n);
// → 32n

xbigint.prevPow2(1023n);
// → 512n
```

<br>
<br>


## References

- [prevpow2(): jlHub](http://www.jlhub.com/julia/manual/en/function/prevpow2)


[prevPow2]: https://github.com/nodef/extra-bigint/wiki/prevPow2
[prevPow10]: https://github.com/nodef/extra-bigint/wiki/prevPow10
[isPow2]: https://github.com/nodef/extra-bigint/wiki/isPow2
[nextPow2]: https://github.com/nodef/extra-bigint/wiki/nextPow2
