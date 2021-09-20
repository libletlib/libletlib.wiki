## `type_string(value)`

* filterer - _value to get type id of._

Get a human readable string value of the wrapped type according to the following list:

* `"bool"` `bool`
* `"char"` `char`
* `"signed char"` `signed char`
* `"unsigned char"` `unsigned char`
* `"wchar_t"` `wchar_t`
* `"char8_t"` `char8_t`
* `"char16_t"` `char16_t`
* `"char32_t"` `char32_t`
* `"short"` `short`
* `"unsigned short"` `unsigned short`
* `"int"` `int`
* `"unsigned int"` `unsigned int`
* `"long"` `long`
* `"unsigned long"` `unsigned long`
* `"long long"` `long long`
* `"unsigned long long"` `unsigned long long`
* `"float"` `float`
* `"double"` `double`
* `"long double"` `long double`
* `"char*"` `char*`
* `"wchar_t*"` `wchar_t*`
* `"char8_t*"` `char8_t*`
* `"char16_t*"` `char16_t*`
* `"char32_t*"` `char32_t*`
* `"subroutine"` `subroutine*`
* `"function"` `function`
* `"list"` `list`
* `"void*"` `void*/object`
* `"nullptr_t"` `char32_t*`

### Examples

```
std::cout << type_id(3ull) << std::endl; // "unsigned long long"
```