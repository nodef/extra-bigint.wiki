Check if bigint is prime.

> Similar: [properDivisors], [primeFactors], [primeExponentials], [isPrime].

<br>

```javascript
function isPrime(x)
// x: a bigint
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.isPrime(7n);
// → true

xbigint.isPrime(53n);
// → true

xbigint.isPrime(4n);
// → false

xbigint.isPrime(1n);
// → false

xbigint.isPrime(0n);
// → false
```

<br>
<br>


## References

- [Prime number: Wikipedia](https://en.wikipedia.org/wiki/Prime_number)


[properDivisors]: https://github.com/nodef/extra-bigint/wiki/properDivisors
[isPrime]: https://github.com/nodef/extra-bigint/wiki/isPrime
[primeFactors]: https://github.com/nodef/extra-bigint/wiki/primeFactors
[primeExponentials]: https://github.com/nodef/extra-bigint/wiki/primeExponentials
