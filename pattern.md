## `pattern(value)`

* value - _value to patternise._

Create a pattern string out of the structure of `value`. Pattern uses values returned by `type_id`, with following changes:
* Lists are denoted `#[...]` with their content types.
* Objects are denoted `@{...}` with their content types.

### Examples

```
let iterable = {1, 2, 3};
std::cout << pattern(iterable) << std::endl; // #[i, i, i]
```