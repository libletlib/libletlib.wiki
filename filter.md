## `filter(filterer, filterable)`

* filterer - _predicate function that returns a boolean value._
* filterable - _iterable var, usually a list._

Filter an iterable based on a predicate condition.

### Examples

```
let iterable = {1, 2, 3};
let filtered = filter([]lambda(st > 1), iterable) // [2, 3].
```