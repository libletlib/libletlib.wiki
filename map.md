## `map(mapper, mappable)`

* mapper - _function to be applied to each element._
* mappable - _iterable var, usually a list._

Map over an iterable `var` value, usually a list.

Map is just a right fold with initial of a empty list.
```
let iterable = {1, 2, 3};
let mapped = foldr([]lambda(st+=nd+1), iterable, list()); // [2, 3, 4]
```

### Examples

```
let iterable = {1, 2, 3};
let mapped = map([]lambda(st+1), iterable); // [2, 3, 4]
```