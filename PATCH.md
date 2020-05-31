Defines first patch version. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
version.PATCH;
```

```javascript
const version = require('extra-version');

var x = version.from('1.2');
var y = version.next(x, version.PATCH);
y.toString();
// '1.2.1'
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)

[:running:]: https://npm.runkit.com/@extra-version/patch
[:package:]: https://www.npmjs.com/package/@extra-version/patch
[:moon:]: https://www.npmjs.com/package/@extra-version/patch.min
[:ledger:]: https://unpkg.com/@extra-version/patch/
[:vhs:]: https://asciinema.org/a/335542
