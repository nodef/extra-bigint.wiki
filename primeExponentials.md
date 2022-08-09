Find the prime factors and respective exponents of a bigint.

> Similar: [properDivisors], [primeFactors], [primeExponentials], [isPrime].

<br>

```javascript
function primeExponentials(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.primeExponentials(1n);
// → []

xbigint.primeExponentials(9n);
// → [[3n, 2n]]

xbigint.primeExponentials(63n);
// → [[3n, 2n], [7n, 1n]]

xbigint.primeExponentials(605n);
// → [[5n, 1n], [11n, 2n]]

xbigint.primeExponentials(53n);
// → [[53n, 1n]]
```

<br>
<br>


## References

- [Prime factors of a big number: GeeksforGeeks](https://www.geeksforgeeks.org/prime-factors-big-number/)
- [FactorInteger: Wolfram Language & System Documentation Center](https://reference.wolfram.com/language/ref/FactorInteger.html)
- [Prime Factorization: Wolfram MathWorld](https://mathworld.wolfram.com/PrimeFactorization.html)
- [Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/PrimeFactor.html)


[primeExponentials]: https://github.com/nodef/extra-bigint/wiki/primeExponentials
[minPrimeFactor]: https://github.com/nodef/extra-bigint/wiki/minPrimeFactor
[maxPrimeFactor]: https://github.com/nodef/extra-bigint/wiki/maxPrimeFactor
[primeFactors]: https://github.com/nodef/extra-bigint/wiki/primeFactors
[properDivisors]: https://github.com/nodef/extra-bigint/wiki/properDivisors
[isPrime]: https://github.com/nodef/extra-bigint/wiki/isPrime
