Compares two versions. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [compare], [isEqual].

```javascript
version.compare(x, y, [fc], [fm]);
// x:  a version
// y:  another version
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> x<y: -ve, x=y: 0, x>y: +ve
```

```javascript
const version = require('extra-version');

var x = version.from('1.2');
var y = version.from('1.2.3');
version.compare(x, y);
// -3

var y = version.from('1.2.0');
version.compare(x, y);
// 0

var y = version.from('1.2.3-alpha');
version.compare(x, y);
// 1 (prereleases are considered lower)

var x = version.from('1.2-alpha');
var y = version.from('1.2-prealpha');
version.compare(x, y);
// -1 (default compare uses string compare)

version.compare(x, y, null, v => v==='alpha'? '1':'0');
// 1  (mapped prealpha=0, alpha=1)
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)
- [semver-compare: @substack](https://www.npmjs.com/package/semver-compare)
- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)

[:running:]: https://npm.runkit.com/@extra-version/compare
[:package:]: https://www.npmjs.com/package/@extra-version/compare
[:moon:]: https://www.npmjs.com/package/@extra-version/compare.min
[:ledger:]: https://unpkg.com/@extra-version/compare/
[compare]: https://github.com/nodef/extra-version/wiki/compare
[isEqual]: https://github.com/nodef/extra-version/wiki/isEqual
[:vhs:]: https://asciinema.org/a/335545
