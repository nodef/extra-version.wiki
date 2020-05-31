Checks if two versions are equal. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
version.isEqual(x, y, [fc], [fm]);
// x:  an version
// y:  another version
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const version = require('extra-version');

var x = version.from('1.2');
var y = version.from('1.2.3');
version.isEqual(x, y);
// false

var y = version.from('1.2.0');
version.isEqual(x, y);
// true

var x = version.from('1.2-alpha');
var y = version.from('1.2-1');
version.isEqual(x, y, null, v => v==='alpha'? '1':v);
// true  (mapped alpha=1)
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)
- [semver-compare: @substack](https://www.npmjs.com/package/semver-compare)
- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)

[:running:]: https://npm.runkit.com/@extra-version/is-equal
[:package:]: https://www.npmjs.com/package/@extra-version/is-equal
[:moon:]: https://www.npmjs.com/package/@extra-version/is-equal.min
[:ledger:]: https://unpkg.com/@extra-version/is-equal/
[:vhs:]: https://asciinema.org/a/335548
