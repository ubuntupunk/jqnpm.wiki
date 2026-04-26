# Welcome to the [`jqpm`](https://github.com/ubuntupunk/jqpm) wiki!

> **Note:** The original maintainer of "jqnpm" [Joel Purra](https://joelpurra.com/) has archived his jq module repositories. They can still be cloned and used — or you can fork them and take over maintenance. We believe jq modules are an excellent way to extend jq with additional functionality for working with JSON.

Please edit as you see fit - open source is a collaborative effort.

- [Introduction to `jqpm`](https://github.com/ubuntupunk/jqpm)
- [How to contribute to `jqpm`](https://github.com/ubuntupunk/jqnpm/blob/master/CONTRIBUTING.md)

## List of `jqpm` compatible packages

- https://github.com/joelpurra/jq-fallbacks
- https://github.com/joelpurra/jq-object-sorting
- https://github.com/joelpurra/jq-key-counter
- https://github.com/joelpurra/jq-zeros
- https://github.com/joelpurra/jq-stress
- https://github.com/joelpurra/jq-dry
- https://github.com/joelpurra/jq-disarray
- https://github.com/joelpurra/jq-counter-buckets
- https://github.com/joelpurra/jq-ratio-buckets
- https://github.com/joelpurra/jq-interval-buckets
- https://github.com/joelpurra/jq-math
- https://github.com/joelpurra/jq-bigint
- https://github.com/joelpurra/jq-random-prng-bsd
- https://github.com/joelpurra/jq-random-prng-microsoft
- https://github.com/joelpurra/jq-random-prng-vdc
- https://github.com/joelpurra/jq-bugfix-jq-552 (detection/workaround for [`jq` issue #552](https://github.com/stedolan/jq/issues/552))
- [*Your package here!*](https://github.com/joelpurra/jqnpm/wiki/Home/_edit)

See the listed packages for inspiration, as well as the `jqnpm generate` template.

### Example usage

- Run `jqpm generate` and `cd <package name>`
- `jqpm install joelpurra/jq-object-sorting`.
- In `<package name>/jq/main.jq` add `import "joelpurra/jq-object-sorting" as ObjectSorting;`
- Use with `{ "b": 50, "a": 100} | ObjectSorting::byValueDesc` to get `{ "a": 100, "b": 50 }`.