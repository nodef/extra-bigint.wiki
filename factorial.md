Find the factorial of a bigint.

> Similar: [factorial], [binomial], [multinomial].

<br>

```javascript
function factorial(n, k)
// n: a bigint
// k: denominator factorial [0]
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.factorial(5n);
// → 120n

xbigint.factorial(6n);
// → 720n

xbigint.factorial(7n);
// → 5040n
```

<br>
<br>


## References

- [alawatthe/MathLib factorial.ts](https://github.com/alawatthe/MathLib/blob/master/src/Functn/functions/factorial.ts)
- [Permutation: Wikipedia](https://en.wikipedia.org/wiki/Permutation)


[factorial]: https://github.com/nodef/extra-bigint/wiki/factorial
[binomial]: https://github.com/nodef/extra-bigint/wiki/binomial
[multinomial]: https://github.com/nodef/extra-bigint/wiki/multinomial
