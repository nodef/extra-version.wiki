Converts string to version. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [from], [parse], [stringify].

```javascript
version.parse(s, [i], [lvl]);
// s:   a string
// i:   start index (0)
// lvl: permissive level, 0-4/-1 (0 => none)
// --> [end index, version], or [-1, null]
```

```javascript
const version = require('extra-version');

version.parse('1.2');
// [-1, null] (not a semver)

version.parse('1.2.0');
// [
//   5,             ^ end index
//   Version {
//     major: 1,
//     minor: 2,
//     patch: 0,
//     prerelease: [],
//     buildmetadata: []
//   }
// ]

version.parse('lagaan@1.2.3.4', 7);
// [                  ^ start here
//   12,                   ^ end index
//   Version {
//     major: 1,
//     minor: 2,
//     patch: 3,
//     prerelease: [],
//     buildmetadata: []
//   }
// ]

version.parse('lagaan@1.2.3.4', 7, -1);
// [                  ^ start here  ^ permit any error
//   14,                     ^ end index
//   Version {
//     major: 1,
//     minor: 2,
//     patch: 3,
//     prerelease: [],
//     buildmetadata: [ '4' ]
//   }
// ]
```

### references

- [Semantic versioning](https://semver.org)
- [semver: @isaacs](https://www.npmjs.com/package/semver)
- [semver-utils : @coolaj86](https://www.npmjs.com/package/semver-utils)
- [semver-parser: @asamuzaK](https://www.npmjs.com/package/semver-parser)
- [parse-semver: @tunnckocore](https://www.npmjs.com/package/parse-semver)
- [JSON.parse: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)
- [What do the numbers in a version typically represent (i.e. v1.9.0.1)?: @Dillie-O](https://stackoverflow.com/a/65750/1413259)

[:running:]: https://npm.runkit.com/@extra-version/parse
[:package:]: https://www.npmjs.com/package/@extra-version/parse
[:moon:]: https://www.npmjs.com/package/@extra-version/parse.min
[:ledger:]: https://unpkg.com/@extra-version/parse/
[from]: https://github.com/nodef/extra-version/wiki/from
[parse]: https://github.com/nodef/extra-version/wiki/parse
[stringify]: https://github.com/nodef/extra-version/wiki/stringify
[:vhs:]: https://asciinema.org/a/335551
