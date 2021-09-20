## `LIBLETLIB_ARRAY_GROWTH`

Set the amount of elements the underlying array of `list()` grows when it runs out of allocated space or is freshly allocated. Value must be non-zero.

## Example
```
#define LIBLETLIB_ARRAY_GROWTH 8
```