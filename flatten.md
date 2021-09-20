## `flatten(iterable)`

* flatten - _nested iterable to be flattened._

Flatten an iterable `var` value, usually a list.

### Examples

```
let iterable = {1, {2, {3, 4}}};
let flattened = flatten(iterable); // [1, 2, 3, 4]
```