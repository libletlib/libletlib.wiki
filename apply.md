## ```template<std::size_t Amount> var var.apply(iterable)```

* Amount - _amount of arguments to unroll._
* iterable - _iterable of arguments to apply to this object._

Applying a list onto a function unrolls the list, so instead of a singular list argument, each element of the list is an indiviudal argument.

## Example
```
let procedure = []lambda(st + nd + rd);
std::cout << procedure.apply(list(1, 2, 3)) << std::endl; // prints 6
```