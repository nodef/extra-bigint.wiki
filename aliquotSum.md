Sum all proper divisors of a bigint.

> Similar: [properDivisors], [aliquotSum].

<br>

```javascript
function aliquotSum(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.aliquotSum(6n);
// → 6n (1+2+3)

xbigint.aliquotSum(1n);
// → 0n

xbigint.aliquotSum(0n);
// → 0n

xbigint.aliquotSum(-24n);
// → 36n (1+2+3+4+6+8+12)
```

<br>
<br>


## References

- [Proper Divisor: Wolfram Mathworld](https://mathworld.wolfram.com/ProperDivisor.html)
- [Aliquot sum: Wikipedia](https://en.wikipedia.org/wiki/Aliquot_sum)


[properDivisors]: https://github.com/nodef/extra-bigint/wiki/properDivisors
[aliquotSum]: https://github.com/nodef/extra-bigint/wiki/aliquotSum
[isPrime]: https://github.com/nodef/extra-bigint/wiki/isPrime
