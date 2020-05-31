Defines first minor version. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
version.MINOR;
```

```javascript
const version = require('extra-version');

var x = version.from('1.2');
var y = version.next(x, version.MINOR);
y.toString();
// '1.3.0'
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)

[:running:]: https://npm.runkit.com/@extra-version/minor
[:package:]: https://www.npmjs.com/package/@extra-version/minor
[:moon:]: https://www.npmjs.com/package/@extra-version/minor.min
[:ledger:]: https://unpkg.com/@extra-version/minor/
[:vhs:]: https://asciinema.org/a/335541
