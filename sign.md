Gives sign of value.<br>
📦 [NPM](https://www.npmjs.com/package/@extra-bigint/sign),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-bigint),
🏃 [RunKit](https://npm.runkit.com/@extra-bigint/sign),
🌔 [Minified](https://www.npmjs.com/package/@extra-bigint/sign.min),
📜 [Files](https://unpkg.com/@extra-bigint/sign/),
📰 [JSDoc](https://nodef.github.io/extra-bigint/),
📘 [Wiki](https://github.com/nodef/extra-bigint/wiki/).

<br>

```javascript
bigint.sign(x);
// x: a bigint
// --> +ve: 1n, -ve: -1n, 0: 0n
```

```javascript
const bigint = require('extra-bigint');

bigint.sign(-5n);
// -1n

bigint.sign(5n);
// 1n

bigint.sign(0n);
// 0n
```

<br>
<br>


## References

- [Math.abs: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/abs)
