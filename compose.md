## `var compose(arguments...)`

* arguments... - _functions to compose._

This macro acts like a function. The arguments are inserted to a function call of:
```
template<typename UniqueDummy, typename... Arguments>
libletlib::detail::compose_(UniqueDummy&&, Arguments const&... arguments)
```
which forces unique instantiations of the template because the C++ standard guarantees all lambdas are unique types.

## Example
```
let f = lambda(st + 1);
let g = lambda(st + 2);
let h = lambda(st + 3);
let composed = compose(f, g, h);
std::cout << composed(1) << std::endl; // print "7"
```