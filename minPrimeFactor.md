Find the least prime number which divides a bigint.

> Similar: [minPrimeFactor], [maxPrimeFactor], [primeFactors].

<br>

```javascript
function minPrimeFactor(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.minPrimeFactor(1n);
// → 0n

xbigint.minPrimeFactor(3n);
// → 3n

xbigint.minPrimeFactor(21n);
// → 3n

xbigint.minPrimeFactor(55n);
// → 5n

xbigint.minPrimeFactor(53n);
// → 53n
```

<br>
<br>


## References

- [Least Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/LeastPrimeFactor.html)


[minPrimeFactor]: https://github.com/nodef/extra-bigint/wiki/minPrimeFactor
[maxPrimeFactor]: https://github.com/nodef/extra-bigint/wiki/maxPrimeFactor
[primeFactors]: https://github.com/nodef/extra-bigint/wiki/primeFactors
[primeExponentials]: https://github.com/nodef/extra-bigint/wiki/primeExponentials
