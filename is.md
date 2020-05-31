Checks if value is version. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
version.is(v);
// v: value
```

```javascript
const version = require('extra-version');

var x = version.from('1.2');
version.is(x);
// true

version.is(null);
// false
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)

[:running:]: https://npm.runkit.com/@extra-version/is
[:package:]: https://www.npmjs.com/package/@extra-version/is
[:moon:]: https://www.npmjs.com/package/@extra-version/is.min
[:ledger:]: https://unpkg.com/@extra-version/is/
[:vhs:]: https://asciinema.org/a/335547
