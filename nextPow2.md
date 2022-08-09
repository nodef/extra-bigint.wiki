Find smallest power-of-2 greater than or equal to given bigint.

> Similar: [nextPow2], [nextPow10].<br>
> Similar: [isPow2], [prevPow2], [nextPow2].

<br>

```javascript
function nextPow2(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.nextPow2(32n);
// → 32n

xbigint.nextPow2(1023n);
// → 1024n
```

<br>
<br>


## References

- [nextpow2(): jlHub](http://www.jlhub.com/julia/manual/en/function/nextpow2)


[nextPow2]: https://github.com/nodef/extra-bigint/wiki/nextPow2
[nextPow10]: https://github.com/nodef/extra-bigint/wiki/nextPow10
[isPow2]: https://github.com/nodef/extra-bigint/wiki/isPow2
[prevPow2]: https://github.com/nodef/extra-bigint/wiki/prevPow2
