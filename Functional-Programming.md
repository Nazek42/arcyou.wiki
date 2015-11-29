Arcyóu includes many powerful functional programming constructs.

#### `%` (map)

Definition: `F (func list)`

Applies `func` to every element of `list` in turn, and returns the resulting list. Suppose you wanted to add 3 to every element of a list:

    (% (F(x)(+ x 3)) (' 1 2 3 4 5))

The `%` function will return `[4, 5, 6, 7, 8]`.

#### `/` (filter)

Definition: `F (func list)`

Returns `list` with the elements for which `(func element)` does not return a falsy value. Suppose you wanted to remove all `1`s from a list:

    (/ [ (' 1 5 7 20 1 1 4))

The `/` function will return `[5, 7, 20, 4]`.

#### `r` (reduce)

Definition: `F (