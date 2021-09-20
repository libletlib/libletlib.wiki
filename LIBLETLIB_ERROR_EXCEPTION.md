## `LIBLETLIB_ERROR_EXCEPTION`

Enables error handling via exceptions. Undefines other LIBLETLIB_ERROR_... macros.

Exceptions thrown:
* ```std::domain_error``` _Divide by zero, other logical errors, and forbidden casts._
* ```std::range_error``` _Out of bounds access._
* ```std::runtime_error``` _Indicates possible future support, but no functionality implemented._

Exceptions contain an error message describing the error.