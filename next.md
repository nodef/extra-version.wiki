Gives the next version. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
version.next(x, [s], [fn]);
// x:  a version
// s:  version step (0.0.1)
// fn: next function (xv, sv)
```

```javascript
const version = require('extra-version');

var x = version.from('1.2');
var y = version.next(x, version.PATCH);
y.toString();
// '1.2.1'

var y = version.next(x, version.MAJOR);
y.toString();
// '2.0.0'

var x = version.from('1.2-1.1');
var s = version.from('0.0-1.0');
var y = version.next(x, s);
y.toString();
// '1.2.0-2.0'

var s = version.from('2.0-0.0');
var y = version.next(x, s);
y.toString();
// '3.0.0-0.0'
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)

[:running:]: https://npm.runkit.com/@extra-version/next
[:package:]: https://www.npmjs.com/package/@extra-version/next
[:moon:]: https://www.npmjs.com/package/@extra-version/next.min
[:ledger:]: https://unpkg.com/@extra-version/next/
[:vhs:]: https://asciinema.org/a/335550
