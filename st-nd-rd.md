## `st/nd/rd`

Convenience macros to access function/subroutine first three function/subroutine arguments.

Definition:
```
#define st (length(args) > 0 ? args[0] : var())

#define nd (length(args) > 1 ? args[1] : var())

#define rd (length(args) > 2 ? args[2] : var())
```