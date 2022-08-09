Linearly interpolate a bigint between two bigints.

> Similar: [constrain], [normalize], [remap], [lerp].

<br>

```javascript
function lerp(x, y, t)
// x: start bigint
// y: stop bigint
// t: interpolant ∈ [0, 1]
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.lerp(80n, 320n, 0.8);
// → 272n

xbigint.lerp(80n, 320n, 0.20);
// → 128n

xbigint.lerp(80n, 320n, 0.32);
// → 156n
```

<br>
<br>


## References

- [lerp(): Processing reference](https://processing.org/reference/lerp_.html)
- [Vector3.Lerp: Unity documentation](https://docs.unity3d.com/ScriptReference/Vector3.Lerp.html)


[lerp]: https://github.com/nodef/extra-bigint/wiki/lerp
[constrain]: https://github.com/nodef/extra-bigint/wiki/constrain
[normalize]: https://github.com/nodef/extra-bigint/wiki/normalize
[remap]: https://github.com/nodef/extra-bigint/wiki/remap
