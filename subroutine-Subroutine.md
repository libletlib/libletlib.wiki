## `void [capture_list]subroutine(code)`
* capture_list - _capture list as per standard C++_
* code - _code of the subroutine._

Defines a non-returning function.

## Example
```
let printFirst = []subroutine(std::cout << st << std::endl;);
```