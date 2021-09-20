## `LIBLETLIB_ERROR_ERRNO`

Enables error handling via `<cerrno>` error numbers, undefines other `LIBLETLIB_ERROR_...` macros.

The ```errno``` macro defined by ```<cerrno>``` will be set to one of the corresponding values defined in 
```<cerrno>```:
* ```EDOM``` _Divide by zero, other logical errors, and forbidden casts._
* ```ERANGE``` _Out of bounds access._
* ```ENOTSUP``` _(C++11 or later, indicates possible future support.)_

The LibLetLib error code macros also resolve to the corresponding ```<cerrno>``` macro while
```LIBLETLIB_ERROR_ERRNO``` is enabled.