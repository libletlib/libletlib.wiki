## `var& var.at(index)`
## `let& var.at(index)`

* index - _index of this to examine._

Unlike the [] operator, this method returns a reference. The [] operator may be required to construct a new object in some circumstances and thus cannot return by reference.

## Example

```
let iterable = {1, 2, 3};
std::cout << iterable.at(1) << std::endl; // prints "2".
```