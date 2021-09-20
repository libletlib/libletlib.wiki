## `MetaRoot* var.objectify()`

Returns a MetaRoot pointer that allows manipulation of this object. Not usually required to be used, as `var.message(property)` handles most use-cases.

## Example
```
type(Foo)
    contains(
        member(hello) = "Hello"
    )

let foo = new Foo;
let hello_member = foo.objectify()->get("hello");
```