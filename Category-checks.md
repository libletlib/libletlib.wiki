LibLetLib provides some categorical checks for the underlying type for convenience.

* is_boolean
* is_character
* is_curried
* is_empty
* is_floating_point
* is_integral
* is_invokable
* is_list
* is_null
* is_object
* is_signed
* is_string
* is_unsigned

## `is_boolean(value)`

* value - _var to inspect._

Check if value is boolean. Return `var(true)` if underlying type is `bool` otherwise `var(false)`.

## `is_character(value)`

* value - _var to inspect._

Check if value is boolean. Return `var(true)` if underlying type is one of:
* `char`
* `unsigned char`
* `signed char`
* `wchar_t`
* `char8_t`
* `char16_t`
* `char32_t`,

otherwise return `var(false)`.

## `is_curried(value)`

* value - _var to inspect._

Return true if `value` is invokable and has been curried with at least one argument, otherwise return `var(false)`.

## `is_empty(value)`

* value - _var to inspect._

Empty is null, a string with nothing, but a null terminator, or a list of zero length.

Return true if `value` is empty, otherwise return `var(false)`.

## `is_floating_point(value)`

* value - _var to inspect._

Check if value is a floating point number. Return `var(true)` if underlying type is one of:
* `float`
* `double`
* `long double`,

otherwise return `var(false)`.

## `is_integral(value)`

* value - _var to inspect._

Check if value is an integer number. Return `var(true)` if underlying type is one of:
* `short`
* `unsigned short`
* `int`
* `unsigned int`
* `long`
* `unsigned long`
* `long long`
* `unsigned long long`,

otherwise return `var(false)`.

## `is_invokable(value)`

* value - _var to inspect._

Check if value is invokable, i.e. has an applicable () operator. Return `var(true)` if underlying type is one of:
* `subroutine`
* `function`
* `object` which has an overridden () operator.,

otherwise return `var(false)`.

## `is_list(value)`

* value - _var to inspect._

Check if value is a list. Return `var(true)` if underlying type is `var*` otherwise `var(false)`.

## `is_null(value)`

* value - _var to inspect._

Check if value is a list. Return `var(true)` if underlying type is `std::nullptr_t` or has value of `NULL` otherwise `var(false)`.

## `is_object(value)`

* value - _var to inspect._

Check if value is a list. Return `var(true)` if underlying type is derived of `MetaRoot` otherwise `var(false)`.

## `is_signed(value)`

* value - _var to inspect._

Check if value is a signed integer number. Return `var(true)` if underlying type is one of:
* `short`
* `int`
* `long`
* `long long`,

otherwise return `var(false)`.

## `is_string(value)`

* value - _var to inspect._

Check if value is a string. Return `var(true)` if underlying type is one of:
* `char*`
* `wchar_t*`
* `char8_t*`
* `char16_t*`
* `char32_t*`,

otherwise return `var(false)`.

## `is_unsigned(value)`

* value - _var to inspect._

Check if value is an unsigned integer number. Return `var(true)` if underlying type is one of:
* `unsigned short`
* `unsigned int`
* `unsigned long`
* `unsigned long long`,

otherwise return `var(false)`.