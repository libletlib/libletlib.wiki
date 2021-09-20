## `length(value)`

* iterable - _value to inspect._

Get the length of a string or array.
For numerics and characters return 0.
For invokables, return the amount of arguments it has been curried with.

### Examples

```
let iterable = {1, 2, 3};
let text = "123";
let size = length(iterable); // 3.
let size2 = length(text); // 3.
```