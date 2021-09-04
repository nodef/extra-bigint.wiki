Gets remainder of x/y with +ve sign (euclidean division).<br>
📦 [NPM](https://www.npmjs.com/package/@extra-bigint/modp),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-bigint),
🏃 [RunKit](https://npm.runkit.com/@extra-bigint/modp),
🌔 [Minified](https://www.npmjs.com/package/@extra-bigint/modp.min),
📜 [Files](https://unpkg.com/@extra-bigint/modp/),
📰 [JSDoc](https://nodef.github.io/extra-bigint/),
📘 [Wiki](https://github.com/nodef/extra-bigint/wiki/).

> Similar: [rem], [mod], [modp].

<br>

```javascript
bigint.modp(x, y);
// x: dividend
// y: divisor
```

```javascript
const bigint = require('extra-bigint');

bigint.modp(1n, 10n);
// 1n

bigint.modp(-1n, 10n);
// 9n

bigint.modp(1n, -10n);
// 1n
```

<br>
<br>


## References

- [Modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)

[rem]: https://github.com/nodef/extra-bigint/wiki/rem
[mod]: https://github.com/nodef/extra-bigint/wiki/mod
[modp]: https://github.com/nodef/extra-bigint/wiki/modp
