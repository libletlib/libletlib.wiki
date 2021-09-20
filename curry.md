## `var curry(arguments...)`

* arguments... - _variables to apply as curried arguments to the invokable._

This macro acts like a function. It inserts an empty lambda as a first argument for a call to:
```
template<typename UniqueDummy, typename... Arguments>
libletlib::detail::curry_(UniqueDummy&&, var const& invokable, Arguments const&... arguments)
```
which forces unique instantiations of the template because the C++ standard guarantees all lambdas are unique types.

## Example
```
let invokable = []lambda(st + nd);
let curried = curry(invokable, 2);
std::cout << curried(2) << std::endl; // print "4"
```