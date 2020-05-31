Defines first major version. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
version.MAJOR;
```

```javascript
const version = require('extra-version');

var x = version.from('1.2');
var y = version.next(x, version.MAJOR);
y.toString();
// '2.0.0'
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)

[:running:]: https://npm.runkit.com/@extra-version/major
[:package:]: https://www.npmjs.com/package/@extra-version/major
[:moon:]: https://www.npmjs.com/package/@extra-version/major.min
[:ledger:]: https://unpkg.com/@extra-version/major/
[:vhs:]: https://asciinema.org/a/335540
