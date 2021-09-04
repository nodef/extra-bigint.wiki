Gives nth root of value.<br>
📦 [NPM](https://www.npmjs.com/package/@extra-bigint/root),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-bigint),
🏃 [RunKit](https://npm.runkit.com/@extra-bigint/root),
🌔 [Minified](https://www.npmjs.com/package/@extra-bigint/root.min),
📜 [Files](https://unpkg.com/@extra-bigint/root/),
📰 [JSDoc](https://nodef.github.io/extra-bigint/),
📘 [Wiki](https://github.com/nodef/extra-bigint/wiki/).

<br>


```javascript
bigint.root(x, [n]);
// x: a bigint
// n: nth root (1n)
```

```javascript
const bigint = require('extra-bigint');

bigint.root(8n, 3n);
// 2n

bigint.root(7n, 3n);
// 1n

bigint.root(-27n, 3n);
// -3n

bigint.root(16n, 2n);
// 4n

bigint.root(-16n, 2n);
// null
```

<br>
<br>


## References

- [Math.pow: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/pow)
- [Newton's method](https://en.wikipedia.org/wiki/Newton%27s_method)
