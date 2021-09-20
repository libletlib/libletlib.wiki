## `var [capture_list]lambda(expression)`
* capture_list - _captured argument as per normal C++ syntax._
* definition - _code of the lambda._

Oneliner function definition for LibLetLib C++11 and later.

## Example
```
let x = 1;
let f = [&x]lambda(x+st);
```