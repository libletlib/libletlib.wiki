## `type_id(value)`

* filterer - _value to get type id of._

Get a single character "id" of the wrapped type according to the following list:

* `'b'` `bool`
* `'c'` `char`
* `'x'` `signed char`
* `'X'` `unsigned char`
* `'w'` `wchar_t`
* `'8'` `char8_t`
* `'u'` `char16_t`
* `'U'` `char32_t`
* `'s'` `short`
* `'S'` `unsigned short`
* `'i'` `int`
* `'I'` `unsigned int`
* `'l'` `long`
* `'L'` `unsigned long`
* `'q'` `long long`
* `'Q'` `unsigned long long`
* `'f'` `float`
* `'d'` `double`
* `'D'` `long double`
* `'.'` `char*`
* `','` `wchar_t*`
* `'-'` `char8_t*`
* `':'` `char16_t*`
* `';'` `char32_t*`
* `'!'` `subroutine*`
* `'='` `function`
* `'#'` `list`
* `'@'` `void*/object`
* `'n'` `char32_t*`

### Examples

```
std::cout << type_id(3ull) << std::endl; // Q
```