Defines a semantic version. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
version.Version([major], [minor], [patch], [prerelease], [buildmetadata]);
// major:         major number (0)
// minor:         minor number (0)
// patch:         patch number (0)
// prerelease:    pre-release (null)
// buildmetadata: build metadata (null)
```

```javascript
const version = require('extra-version');

var x = version.Version(1, 2);
x.toString();
// '1.2.0'

var x = version.Version(1, 2, 0);
x.toString();
// '1.2.0'

var x = version.Version(1, 2, 3, null, [4]);
x.toString();
// '1.2.3+4'
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)
- [semver-utils : @coolaj86](https://www.npmjs.com/package/semver-utils)

[:running:]: https://npm.runkit.com/@extra-version/version
[:package:]: https://www.npmjs.com/package/@extra-version/version
[:moon:]: https://www.npmjs.com/package/@extra-version/version.min
[:ledger:]: https://unpkg.com/@extra-version/version/
[:vhs:]: https://asciinema.org/a/335544
