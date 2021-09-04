Gets remainder of x/y with sign of y (floored division).<br>
📦 [NPM](https://www.npmjs.com/package/@extra-bigint/mod),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-bigint),
🏃 [RunKit](https://npm.runkit.com/@extra-bigint/mod),
🌔 [Minified](https://www.npmjs.com/package/@extra-bigint/mod.min),
📜 [Files](https://unpkg.com/@extra-bigint/mod/),
📰 [JSDoc](https://nodef.github.io/extra-bigint/),
📘 [Wiki](https://github.com/nodef/extra-bigint/wiki/).

> Similar: [rem], [mod], [modp].

<br>

```javascript
bigint.mod(x, y);
// x: dividend
// y: divisor
```

```javascript
const bigint = require('extra-bigint');

bigint.mod(1n, 10n);
// 1n

bigint.mod(-1n, 10n);
// 9n

bigint.mod(1n, -10n);
// -9n
```

<br>
<br>


## References

- [Modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)

[rem]: https://github.com/nodef/extra-bigint/wiki/rem
[mod]: https://github.com/nodef/extra-bigint/wiki/mod
[modp]: https://github.com/nodef/extra-bigint/wiki/modp
