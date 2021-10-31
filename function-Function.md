## `var [capture_list]function(definition)`
* capture_list - _captured argument as per normal C++ syntax._
* definition - _code of the function._

Function definition for LibLetLib C++11 and later.

## Example
```
let x = 1;
let f = [&x]function(return x+st;);
```

## `Function(definition)`
* definition - _code of the function._

Function definition for mostly C++98 usage.

## Example
```
Function(foo) {
    return st + nd;
}

int main(void) {
    let f = foo;
}
```