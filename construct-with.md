## `type/contains/constructor/member`

Call the default constructing method for the object.

## Example

```
type(Vector)
    contains(
        constructor(
            message(x) = st;
            message(y) = nd;
            message(z) = rd;
        )
    )

int main(void) {
    let vector = construct(Vector) with (1.5, 2.3, 3.1);
}
```