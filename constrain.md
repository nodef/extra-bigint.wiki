Constrain a bigint within a minimum and a maximum value.

> Similar: [constrain], [normalize], [remap], [lerp].

<br>

```javascript
function constrain(x, minv, maxv)
// x:    a bigint
// minv: minimum value
// maxv: maximum value
```

<br>

```javascript
const xbigint = require('extra-bigint');


xbigint.constrain(20n, 0n, 50n);
// → 20n

xbigint.constrain(-10n, 0n, 100n);
// → 0n

xbigint.constrain(120n, 0n, 100n);
// → 100n
```

<br>
<br>


## References

- [constrain(): Processing reference](https://processing.org/reference/constrain_.html)
- [clamp package by Hugh Kennedy](https://www.npmjs.com/package/clamp)
- [std::clamp: cppreference](https://en.cppreference.com/w/cpp/algorithm/clamp)
- [std.algorithm.comparison.clamp: D-lang documentation](https://dlang.org/library/std/algorithm/comparison/clamp.html)
- [clamp(): raster package by R documentation](https://www.rdocumentation.org/packages/raster/versions/3.0-12/topics/clamp)
- [Math.Clamp: .NET docs](https://docs.microsoft.com/en-us/dotnet/api/system.math.clamp?view=netcore-3.1)
- [clamp: Direct3D HLSL](https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-clamp)
- [clamp: OpenGL Reference pages](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/clamp.xhtml)
- [Mathf.Clamp: Unity documentation](https://docs.unity3d.com/ScriptReference/Mathf.Clamp.html)
- [Clamping (graphics): Wikipedia](https://en.wikipedia.org/wiki/Clamping_(graphics))


[constrain]: https://github.com/nodef/extra-bigint/wiki/constrain
[normalize]: https://github.com/nodef/extra-bigint/wiki/normalize
[remap]: https://github.com/nodef/extra-bigint/wiki/remap
[lerp]: https://github.com/nodef/extra-bigint/wiki/lerp
