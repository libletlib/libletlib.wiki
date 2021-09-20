## `var& var.message(property)`
## `let& var.message(property)`

* property - _property of this to access._

Access a property of an object wrapped into this.

## Example
```
type(Foo) 
    contains(
        member(hello) = "Hello!"
    )

let foo = new Foo;
std::cout << foo.message("hello") << std::endl; // print "Hello!".
```

