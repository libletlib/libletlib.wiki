## `var [capture_list]subroutine(definition)`
* capture_list - _captured argument as per normal C++ syntax._
* definition - _code of the subroutine._

Subroutine definition for LibLetLib C++11 and later.

## Example
```
let x = 1;
let f = [&x]subroutine(x+st);
```

## `Subroutine(definition)`
* definition - _code of the subroutine._

Function definition for mostly C++98 usage.

## Example
```
Subroutine(foo) {
    return st + nd;
}

int main(void) {
    let s = foo;
}
```