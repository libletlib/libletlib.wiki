## `LIBLETLIB_DISABLE_UCHAR`

If defined, disables the follow types from being wrapped:

* `char8_t`
* `char16_t`
* `char32_t`
* `char8_t*`
* `char16_t*`
* `char32_t*`

This is useful if your platform doesn't support the `<cuchar>` header or these types are not used.

Enabled by default when compiling on Apple Clang.