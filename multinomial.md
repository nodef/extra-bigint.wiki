Find the number of ways to put n objects in m bins (n=sum(kᵢ)).

> Similar: [factorial], [binomial], [multinomial].

<br>

```javascript
function multinomial(...ks)
// ks: objects per bin (kᵢ)
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.multinomial(1n, 2n);
// → 3n

xbigint.multinomial(1n, 2n, 3n);
// → 60n

xbigint.multinomial(1n, 2n, 3n, 4n);
// → 12600n
```

<br>
<br>


## References

- [Multinomial distribution: Wikipedia](https://en.wikipedia.org/wiki/Multinomial_distribution)


[binomial]: https://github.com/nodef/extra-bigint/wiki/binomial
[multinomial]: https://github.com/nodef/extra-bigint/wiki/multinomial
[factorial]: https://github.com/nodef/extra-bigint/wiki/factorial
