Gives value ≥ x/y.<br>
📦 [NPM](https://www.npmjs.com/package/@extra-bigint/ceil-div),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-bigint),
🏃 [RunKit](https://npm.runkit.com/@extra-bigint/ceil-div),
🌔 [Minified](https://www.npmjs.com/package/@extra-bigint/ceil-div.min),
📜 [Files](https://unpkg.com/@extra-bigint/ceil-div/),
📰 [JSDoc](https://nodef.github.io/extra-bigint/),
📘 [Wiki](https://github.com/nodef/extra-bigint/wiki/).

> Similar: [ceilDiv], [floorDiv].

<br>

```javascript
bigint.ceilDiv(x, y);
// x: dividend
// y: divisor
```

```javascript
const bigint = require('extra-bigint');

bigint.ceilDiv(1n, 10n);
// 1n

bigint.ceilDiv(-1n, 10n);
// 0n

bigint.ceilDiv(1n, -10n);
// 0n

bigint.ceilDiv(-1n, -10n);
// 1n
```

<br>
<br>


## References

- [Math.ceil: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/ceil)

[ceilDiv]: https://github.com/nodef/extra-bigint/wiki/ceilDiv
[floorDiv]: https://github.com/nodef/extra-bigint/wiki/floorDiv
