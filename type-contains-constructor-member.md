## `type/contains/constructor/member`

Object defining macros

## Example

```
type(Foo)
    contains(
        constructor()
        member(hello) = "Hello World!"
    )

int main(void) {
    let foo = new Foo;
    std::cout << foo.message("hello") << std::endl; // prints "Hello World!"
}
```