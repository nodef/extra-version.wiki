Converts version to string. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [from], [parse], [stringify].

```javascript
version.stringify(x);
// x: a version
```

```javascript
const version = require('extra-version');

var x = version.from('1.2');
version.stringify(x);
// '1.2.0'

var x = version.from(1.2);
version.stringify(x);
// '1.2.0'

var x = version.from('v1.2.3.4');
version.stringify(x);
// '1.2.3+4'
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)
- [semver-utils : @coolaj86](https://www.npmjs.com/package/semver-utils)
- [JSON.stringify: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)

[:running:]: https://npm.runkit.com/@extra-version/stringify
[:package:]: https://www.npmjs.com/package/@extra-version/stringify
[:moon:]: https://www.npmjs.com/package/@extra-version/stringify.min
[:ledger:]: https://unpkg.com/@extra-version/stringify/
[from]: https://github.com/nodef/extra-version/wiki/from
[parse]: https://github.com/nodef/extra-version/wiki/parse
[stringify]: https://github.com/nodef/extra-version/wiki/stringify
[:vhs:]: https://asciinema.org/a/335552
