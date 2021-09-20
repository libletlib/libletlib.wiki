## `foldr(folder, foldable, ?intial)`

* folder - _bifunction that produces a single result._
* foldable - _iterable var, usually a list._
* ?initial - _initial value for folding, defaults to var()._

Right fold an iterable `var` value, usually a list.

### Examples

```
let iterable = {1, 2, 3};
let folded = foldr([]lambda(st + nd), iterable) // 6.
```