Regular expression to check a semver string. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
version.RVERSION;
```

```javascript
const version = require('extra-version');

version.RVERSION.test('1.2');
// false

version.RVERSION.test('1.2.0');
// true (this regexp only matches exact semver)
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)

[:running:]: https://npm.runkit.com/@extra-version/rversion
[:package:]: https://www.npmjs.com/package/@extra-version/rversion
[:moon:]: https://www.npmjs.com/package/@extra-version/rversion.min
[:ledger:]: https://unpkg.com/@extra-version/rversion/
[:vhs:]: https://asciinema.org/a/335543
