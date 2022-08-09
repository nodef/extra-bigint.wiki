Find the prime factors of a bigint.

> Similar: [minPrimeFactor], [maxPrimeFactor], [primeFactors].<br>
> Similar: [properDivisors], [primeFactors], [primeExponentials], [isPrime].

<br>

```javascript
function primeFactors(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.primeFactors(1n);
// → []

xbigint.primeFactors(3n);
// → [3n]

xbigint.primeFactors(21n);
// → [3n, 7n]

xbigint.primeFactors(55n);
// → [5n, 11n]

xbigint.primeFactors(53n);
// → [53n]
```

<br>
<br>


## References

- [Prime factors of a big number: GeeksforGeeks](https://www.geeksforgeeks.org/prime-factors-big-number/)
- [Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/PrimeFactor.html)


[primeFactors]: https://github.com/nodef/extra-bigint/wiki/primeFactors
[minPrimeFactor]: https://github.com/nodef/extra-bigint/wiki/minPrimeFactor
[maxPrimeFactor]: https://github.com/nodef/extra-bigint/wiki/maxPrimeFactor
[primeExponentials]: https://github.com/nodef/extra-bigint/wiki/primeExponentials
[properDivisors]: https://github.com/nodef/extra-bigint/wiki/properDivisors
[isPrime]: https://github.com/nodef/extra-bigint/wiki/isPrime
