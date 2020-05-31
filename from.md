Converts value to version. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [from], [parse], [stringify].

```javascript
version.from(v);
// v: a value
// --> version, or null
```

```javascript
const version = require('extra-version');

var x = version.from('1.2');
x.toString();
// '1.2.0'

var x = version.from(1.2);
x.toString();
// '1.2.0'

var x = version.from('v1.2.3.4');
x.toString();
// '1.2.3+4'

var x = version.from('v1.2.3-beta.1+sha.5114f85');
x;
// Version {
//   major: 1,
//   minor: 2,
//   patch: 3,
//   prerelease: [ 'beta', '1' ],
//   buildmetadata: [ 'sha', '5114f85' ]
// }
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)
- [semver-utils : @coolaj86](https://www.npmjs.com/package/semver-utils)
- [semver-parser: @asamuzaK](https://www.npmjs.com/package/semver-parser)
- [parse-semver: @tunnckocore](https://www.npmjs.com/package/parse-semver)
- [Array.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)
- [What do the numbers in a version typically represent (i.e. v1.9.0.1)?: @Dillie-O](https://stackoverflow.com/a/65750/1413259)

[:running:]: https://npm.runkit.com/@extra-version/from
[:package:]: https://www.npmjs.com/package/@extra-version/from
[:moon:]: https://www.npmjs.com/package/@extra-version/from.min
[:ledger:]: https://unpkg.com/@extra-version/from/
[from]: https://github.com/nodef/extra-version/wiki/from
[parse]: https://github.com/nodef/extra-version/wiki/parse
[stringify]: https://github.com/nodef/extra-version/wiki/stringify
[:vhs:]: https://asciinema.org/a/335546
