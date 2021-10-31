## `match/against/otherwise`

Pattern matching macros.

```
let foo = list(1, 2, 3);
let bar = list(3, 2, 1, 4);

let xxx = match(foo, bar) against
| []lambda(st != nd) ->* []lambda(st)
| otherwise ->* []lambda(nd);
```