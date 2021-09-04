Gives value ≤ x/y.<br>
📦 [NPM](https://www.npmjs.com/package/@extra-bigint/floor-div),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-bigint),
🏃 [RunKit](https://npm.runkit.com/@extra-bigint/floor-div),
🌔 [Minified](https://www.npmjs.com/package/@extra-bigint/floor-div.min),
📜 [Files](https://unpkg.com/@extra-bigint/floor-div/),
📰 [JSDoc](https://nodef.github.io/extra-bigint/),
📘 [Wiki](https://github.com/nodef/extra-bigint/wiki/).

> Similar: [ceilDiv], [floorDiv].

<br>

```javascript
bigint.floorDiv(x, y);
// x: dividend
// y: divisor
```

```javascript
const bigint = require('extra-bigint');

bigint.floorDiv(1n, 10n);
// 0n

bigint.floorDiv(-1n, 10n);
// -1n

bigint.floorDiv(1n, -10n);
// -1n

bigint.floorDiv(-1n, -10n);
// 0n
```

<br>
<br>


## References

- [Math.floor: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/floor)

[ceilDiv]: https://github.com/nodef/extra-bigint/wiki/ceilDiv
[floorDiv]: https://github.com/nodef/extra-bigint/wiki/floorDiv
