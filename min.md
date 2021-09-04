Gives smallest value.<br>
📦 [NPM](https://www.npmjs.com/package/@extra-bigint/min),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-bigint),
🏃 [RunKit](https://npm.runkit.com/@extra-bigint/min),
🌔 [Minified](https://www.npmjs.com/package/@extra-bigint/min.min),
📜 [Files](https://unpkg.com/@extra-bigint/min/),
📰 [JSDoc](https://nodef.github.io/extra-bigint/),
📘 [Wiki](https://github.com/nodef/extra-bigint/wiki/).

<br>

```javascript
bigint.min(...xs);
// xs: bigints
```

```javascript
const bigint = require('extra-bigint');

bigint.min(5n, 3n, 8n);
// 3n

bigint.min(5n, 3n, -8n);
// -8n

bigint.min();
// null
```

<br>
<br>


## References

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
