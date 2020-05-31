Checks if version is major 0, or pre-release. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
version.isUnstable(x);
// x: a version
```

```javascript
const version = require('extra-version');

var x = version.from('1.2');
version.isUnstable(x);
// false

var x = version.from('0.2');
version.isUnstable(x);
// true

var x = version.from('1.2-alpha');
version.isUnstable(x);
// true
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)

[:running:]: https://npm.runkit.com/@extra-version/is-unstable
[:package:]: https://www.npmjs.com/package/@extra-version/is-unstable
[:moon:]: https://www.npmjs.com/package/@extra-version/is-unstable.min
[:ledger:]: https://unpkg.com/@extra-version/is-unstable/
[:vhs:]: https://asciinema.org/a/335549
