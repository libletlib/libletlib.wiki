## `peek(peeker, peekable)`

* peeker - _consuming function to inspect to each element._
* peekable - _iterable var, usually a list._

"Peek" into an iterable `var` value, usually a list. Useful printing or other side effects.

### Examples

```
let iterable = {1, 2, 3};
peek([]subroutine(std::cout << st << std::endl;), iterable); // prints: [1, 2, 3] (iterable unaffected).
```