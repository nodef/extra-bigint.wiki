Gets remainder of x/y with sign of x (truncated division).<br>
📦 [NPM](https://www.npmjs.com/package/@extra-bigint/rem),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-bigint),
🏃 [RunKit](https://npm.runkit.com/@extra-bigint/rem),
🌔 [Minified](https://www.npmjs.com/package/@extra-bigint/rem.min),
📜 [Files](https://unpkg.com/@extra-bigint/rem/),
📰 [JSDoc](https://nodef.github.io/extra-bigint/),
📘 [Wiki](https://github.com/nodef/extra-bigint/wiki/).

> Similar: [rem], [mod], [modp].

<br>

```javascript
bigint.rem(x, y);
// x: dividend
// y: divisor
```

```javascript
const bigint = require('extra-bigint');

bigint.rem(1n, 10n);
// 1n

bigint.rem(-1n, 10n);
// -1n

bigint.rem(1n, -10n);
// 1n
```

<br>
<br>


## References

- [Modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)

[rem]: https://github.com/nodef/extra-bigint/wiki/rem
[mod]: https://github.com/nodef/extra-bigint/wiki/mod
[modp]: https://github.com/nodef/extra-bigint/wiki/modp
