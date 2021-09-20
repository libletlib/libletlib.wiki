## `void var.reserve(amount)`

* amount - _the amount of var elements to reserve space for._

Reserve space in a list for large inserts.

## Example
```
let iterable = list();
let hundred = range(0, 100);
iterable.reserve(100); // Reserve space for 100 elements.
for(auto a : hundred)
    iterable << a; // All inserts happen without reallocating more memory.
```