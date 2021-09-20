## `unzip(zipped)`

* zipped - _data structure of rectangular shape._

Unzip a zipped/rectangular data structure.

### Examples

```
let iterable = {1, 2, 3};
let zipped = zip(iterable, iterable, iterable); // [[1, 1, 1], [2, 2, 2], [3, 3, 3]]
let unzipped = unzip(zipped); // [[1, 2, 3], [1, 2, 3], [1, 2, 3]]
```