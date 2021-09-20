LibLetLib offers two models of floating point equality:
* Essentially equal (stricter, default)
* Approximately equal (looser)

Both are implemented as described in Art of Computer Programming by Knuth.

Either setting can be enabled by defining a corresponding macro:
* `LIBLETLIB_ESSENTIALLY_FLOAT_EQUAL`
* `LIBLETLIB_APPROXIMATELY_FLOAT_EQUAL`
