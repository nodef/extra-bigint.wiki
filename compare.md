Compares two values.<br>
📦 [NPM](https://www.npmjs.com/package/@extra-bigint/compare),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-bigint),
🏃 [RunKit](https://npm.runkit.com/@extra-bigint/compare),
🌔 [Minified](https://www.npmjs.com/package/@extra-bigint/compare.min),
📜 [Files](https://unpkg.com/@extra-bigint/compare/),
📰 [JSDoc](https://nodef.github.io/extra-bigint/),
📘 [Wiki](https://github.com/nodef/extra-bigint/wiki/).

<br>

```javascript
bigint.compare(x, y);
// x: a bigint
// y: another bigint
// --> x<y: -1, x=y: 0, x>y: 1
```

```javascript
const bigint = require('extra-bigint');

bigint.compare(-5n, 2n);
// -1n

bigint.compare(2n, 2n);
// 0n

bigint.compare(5n, 2n);
// 1n
```

<br>
<br>


## References

- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
