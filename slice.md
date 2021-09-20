## `var var.slice(low, high)`

* low - _lower bound of the slice, inclusive._
* high - _upper bound of the slice, exclusive._

Grab a slice of an array or iterable var, such as a string. Indexing works as with index-of operator.

## Example
```
let iterable = list(0, 1, 2, 3, 4, 5, 6, 7, 8, 9);
iterable.slice(-2, 11); // [8, 9, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 9]
```