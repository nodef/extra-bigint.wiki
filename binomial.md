Find the number of ways to choose k elements from a set of n elements.

> Similar: [factorial], [binomial], [multinomial].

<br>

```javascript
function binomial(n, k)
// n: elements in source set
// k: elements in choose set
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.binomial(4n, 1n);
// → 4n

xbigint.binomial(4n, 2n);
// → 6n

xbigint.binomial(4n, 3n);
// → 4n
```

<br>
<br>


## References

- [alawatthe/MathLib binomial.ts](https://github.com/alawatthe/MathLib/blob/master/src/Functn/functions/binomial.ts)
- [Binomial coefficient: Wikipedia](https://en.wikipedia.org/wiki/Binomial_coefficient)


[binomial]: https://github.com/nodef/extra-bigint/wiki/binomial
[multinomial]: https://github.com/nodef/extra-bigint/wiki/multinomial
[factorial]: https://github.com/nodef/extra-bigint/wiki/factorial
