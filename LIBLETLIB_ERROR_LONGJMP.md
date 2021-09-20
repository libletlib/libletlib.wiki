## `LIBLETLIB_ERROR_LONGJMP`

Enables error handling via `std::longjmp()`. Undefines other `LIBLETLIB_ERROR_...` macros.

Longjmp must be initialised before using LibLetLib with the ```LIBLETLIB_INIT(callback)``` macro where
```callback``` must be a LibLetLib subroutine or ```var()```. The subroutine will be provided with an
error number out of:

* ```LIBLETLIB_EDOM``` (Domain Error) _Divide by zero, other logical errors, and forbidden casts._
* ```LIBLETLIB_ERANGE``` (Erraneous Range) _Out of bounds access._
* ```LIBLETLIB_ENOTSUP``` (Not Supported, indicates possible future support.)

which assume any predefined value for ```<cerrno>``` macros ```EDOM```, ```ERANGE```, and ```ENOTSUP```, but define
their own if they are undefined. The default handler attempts to print the error into ```stderr``` and then
attempts a graceful ```std::exit()``` with exit code corresponding to the error code.