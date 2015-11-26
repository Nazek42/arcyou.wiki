In Arcyóu, nearly everything is a function. Where most languages would have operators for something like `2+2`, Arcyóu has the `+` function, like so: `(+ 2 2)`. What follows is moderately detailed documentation for every built-in function in Arcyóu.

#### `+` (addition)

Add all arguments, or sum a single list.

E.g.:

    (+ 1 2 3 4 5) -> 15
    (+ (' 1 2.7 3.2 4) -> 10.9

#### `-` (subtraction)

Subtract two numbers.

E.g.:

    (- 7 5) -> 2
    (- 8 99.6) -> -91.6

#### `*` (multiplication)

Multiply two objects. If one argument is a list or string and the other is a number, `*` applies sequence multiplication.

E.g.:

    (* 3 7) -> 21
    (* "foo" 2) -> "foofoo"
    (* 4 (' 1 3)) -> [1, 3, 1, 3, 1, 3, 1, 3]

#### `/` (division/filter)

If both arguments are numeric: applies floating point division.

If the first argument is a function and the second a list: applies a standard filter function, that is, for the example code below:

    (/ my-function (' 1 3 7 2 9))

Each list element in turn is passed to `my-function`. If it returns a truthy value, the element is included in the final list. If the return value is falsy, it is not.

#### `%` (modulo/map)

If both arguments are numeric: applies a modulo operation.

If the first argument is a function and the second a list: applies a standard map function, that is, for the example code below:

    (% (F(x)(+ x 3)) (' 1 2 3 4 5))

The `%` function will return `[4, 5, 6, 7, 8]`. It applies its first argument to each of the elements of the list in turn, and compiles the result.

#### `‰` (divisibility)

Returns `t` if its first argument is divisible by its second argument, otherwise `f`. Equivalent to the anonymous function `(F(x y)(? (% x y) f t))`.