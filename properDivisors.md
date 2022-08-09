List all divisors of a bigint, except itself.

> Similar: [properDivisors], [aliquotSum].<br>
> Similar: [properDivisors], [primeFactors], [primeExponentials], [isPrime].

<br>

```javascript
function properDivisors(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.properDivisors(6n);
// → [1n, 2n, 3n]

xbigint.properDivisors(1n);
// → []

xbigint.properDivisors(0n);
// → []

xbigint.properDivisors(-24n);
// → [1n, 2n, 3n, 4n, 6n, 8n, 12n]
```

<br>
<br>


## References

- [Proper Divisor: Wolfram Mathworld](http://mathworld.wolfram.com/ProperDivisor.html)


[properDivisors]: https://github.com/nodef/extra-bigint/wiki/properDivisors
[aliquotSum]: https://github.com/nodef/extra-bigint/wiki/aliquotSum
[isPrime]: https://github.com/nodef/extra-bigint/wiki/isPrime
[primeFactors]: https://github.com/nodef/extra-bigint/wiki/primeFactors
[primeExponentials]: https://github.com/nodef/extra-bigint/wiki/primeExponentials
