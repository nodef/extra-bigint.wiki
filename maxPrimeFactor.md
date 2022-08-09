Find the greatest prime number which divides a bigint.

> Similar: [minPrimeFactor], [maxPrimeFactor], [primeFactors].

<br>

```javascript
function maxPrimeFactor(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.maxPrimeFactor(1n);
// → 0n

xbigint.maxPrimeFactor(3n);
// → 3n

xbigint.maxPrimeFactor(21n);
// → 7n

xbigint.maxPrimeFactor(55n);
// → 11n

xbigint.maxPrimeFactor(53n);
// → 53n
```

<br>
<br>


## References

- [Greatest Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/GreatestPrimeFactor.html)
- [Find largest prime factor of a number: GeeksforGeeks](https://www.geeksforgeeks.org/find-largest-prime-factor-number/)


[maxPrimeFactor]: https://github.com/nodef/extra-bigint/wiki/maxPrimeFactor
[minPrimeFactor]: https://github.com/nodef/extra-bigint/wiki/minPrimeFactor
[primeFactors]: https://github.com/nodef/extra-bigint/wiki/primeFactors
[primeExponentials]: https://github.com/nodef/extra-bigint/wiki/primeExponentials
