# Json Inline-Math Expressions

Still under construction

## Variables

- Names may **not** start with digits (`0-9`)
- Names may contain letters (`A-Z` and `a-z`), digits (`0-9`) and underscores (`_`)

## Types

`int` integers, eg. `0`, `7`, `-87`.
`double` floating point numbers, eg. `0.0`, `1.7`, `-43.467`, `2`.
`vec3` 3-dimensional vector made of 3 `double` elements representing any position or motion in a world.
`block_pos` 3-dimensional vector made of 3 `int` elements representing a block position in a world.

## Type Conversions

| *left to top*   | `int` | `double` | `vec3` | `block_pos` | `boolean` |
|-----------------|-------|----------|--------|-------------|---------- |
| **`int`**       |       | YES      | NO     | NO          | NO        |
| **`double`**    | NO    |          | NO     | NO          | NO        |
| **`vec3`**      | NO    | NO       |        | YES*        | NO        |
| **`block_pos`** | NO    | NO       | YES*   |             | NO        |
| **`boolean`**   | NO    | NO       | NO     | NO          |           |

eg. `int` can be converted to `double`, but not the other way around! To convert `double` to `int`, use the `round`, `floor`, or `ceil` function.

### Special Cases (marked by `*`)

- When converting `vec3` to `block_pos`, all elements of the `vec3` are rounded down. Eg. `(1, 6.7, -2.4)` `=>` `(1, 6, -3)`. The result is always the block position the original coordinate would be inside of.
- When converting `block_pos` to `vec3`, `0.5` is added to all elements. Eg. `(-5, 0, 11)` `=>` `(-4.5)`. The result is always the center of the original block position.

## Constructors

This is how you can construct types (these are functions, more on that below):

```js
vec3: "vec3(" double "," double "," double ")"
block_pos: "block_pos(" int "," int "," int ")"
```

## Operations

These tables represent all binary operations defined by types. If two operants have different types the resulting type is looked up and the non-matching operant is converted according to the type conversions definition. Eg. Adding a `vec3` and a `block_pos` together will convert the later into a `vec3` first (according to type conversion: `0.5` is added to each coordinate) and then add these two vectors together.

Any operation between 2 types not being defined here means that it is also not defined in the system. Attempting such an operation will yield no result.

### Addition (`+`) / Subtraction (`-`)

| `+` / `-`    | `int`    | `double` |
|--------------|----------|----------|
| **`int`**    | `int`    | `double` |
| **`double`** | `double` | `double` |

| `+` / `-`       | `vec3` | `block_pos` |
|-----------------|--------|-------------|
| **`vec3`**      | `vec3` | `vec3`      |
| **`block_pos`** | `vec3` |             |

Never add 2 `block_pos` together! They will be converted to `vec3` and then added together resulting in a `vec3` that has `+1` in every single coordinate compared to adding every single coordinate of both `block_pos` together seperately. Instead, use the `move_` functions mentioned below!

### Multiplication (`*`) / Division (`/`)

| `*` / `/`    | `int`    | `double` | `vec3` |
|--------------|----------|----------|--------|
| **`int`**    | `int`    | `double` | `vec3` |
| **`double`** | `double` | `double` | `vec3` |
| **`vec3`**   | `vec3`   | `vec3`   |        |

Dividing by `0` yields no result.

### Remainder (`%`)

| `%`       | `int` |
|-----------|-------|
| **`int`** | `int` |

Remainder by `0` yields no result.

## Functions

All functions are explained here. This is to be read as `function_name(argument_types) -> result_type`:
- `function_name`: Name of the function
- `argument_types`: The amount of arguments and their types
- `result_type`: Every function yields a single result with a defined type

### Supplier Functions (no arguments)

- `pi() -> double`: The value of PI.
  - `pie() -> 3.14159265359...`

### Unary Functions (1 argument)

- `round(double) -> int`: Rounds the `double` number towards the closest `int` number with `.5` being rounded up.
  - `round(1.2) -> 1`
  - `round(2.5) -> 2`
  - `round(3.7) -> 4`
  - `round(-5.5) -> -5`
  - `round(-1.9) -> -2`
  - `round(6.0) -> 6`
- `floor(double) -> int`: Rounds down the `double` number to an `int` number.
  - `floor(1.2) -> 1`
  - `floor(2.5) -> 2`
  - `floor(3.7) -> 3`
  - `floor(-5.5) -> -6`
  - `floor(-1.9) -> -2`
  - `floor(6.0) -> 6`
- `ceil(double) -> int`: Rounds up the `double` number to an `int` number.
  - `ceil(1.2) -> 2`
  - `ceil(2.5) -> 3`
  - `ceil(3.7) -> 4`
  - `ceil(-5.5) -> -5`
  - `ceil(-1.9) -> -1`
  - `ceil(6.0) -> 6`
- `sqrt(double) -> double`: Calculates the square root of a `double` number. This number must be positive.
  - `sqrt(9.0) -> 3.0`
  - `sqrt(2) -> 1.41421356237...`
- `get_x(vec3) -> double` / `int get_x(block_pos)`: The x-coordinate of the `vec3`/`block_pos` vector/position.
- `get_y(vec3) -> double` / `int get_y(block_pos)`: The y-coordinate of the `vec3`/`block_pos` vector/position.
- `get_z(vec3) -> double` / `int get_z(block_pos)`: The z-coordinate of the `vec3`/`block_pos` vector/position.
- `length(vec3) -> double`: Calculates the length of the `vec3` vector.
- `normalize(vec3) -> vec3`: Normalizes the `vec3` vector (yields the argument `vector` divided by its length).
- `move_x(block_pos, int) -> block_pos`: Calculates a new `block_pos` by moving the `block_pos` argument along the x-axis (east, west) by the amount of the `int` argument.
- `move_y(block_pos, int) -> block_pos`: Calculates a new `block_pos` by moving the `block_pos` argument along the y-axis (up, down) by the amount of the `int` argument.
- `move_z(block_pos, int) -> block_pos`: Calculates a new `block_pos` by moving the `block_pos` argument along the z-axis (south, north) by the amount of the `int` argument.
- `sin(double) -> double`: Calculates the sinus of the `double` angle, in radians.
- `cos(double) -> double`: Calculates the cosinus of the `double` angle, in radians.
- `asin(double) -> double`: Calculates the asinus (inverse sinus, or sin-1) of the `double` angle, in radians.
- `acos(double) -> double`: Calculates the acosinus (inverse cosinus, or cos-1) of the `double` angle, in radians.
- `to_radians(double) -> double`: Converts the `double` angle from radians to degrees.
- `to_degrees(double) -> double`: Converts the `double` angle from degrees to radians.

### Binary Functions (2 arguments)

- `min(int, int) -> int` / `min(double, double) -> double`: Gives you the lower value of the 2 arguments.
  - `min(1, 2) -> 1`
  - `min(2, 1) -> 1`
  - `min(-5, -2) -> -5`
  - `min(-7, -7) -> -7`
- `max(int, int) -> int` / `max(double, double) -> double`: Gives you the higher value of the 2 arguments.
  - `max(1, 2) -> 2`
  - `max(2, 1) -> 2`
  - `max(-5, -2) -> -2`
  - `max(-7, -7) -> -7`

### Ternary Functions (3 arguments)

- `vec3(double, double, double) -> vec3`: Constructs a `vec3` made of the 3 `double` arguments, with the first `double` becoming the x-coordinate, the second `double` becoming the y-coordinate, and the third `double` becoming the z-coordinate.
- `block_pos(int, int, int) -> block_pos`: Constructs a `block_pos` made of the 3 `int` arguments, with the first `int` becoming the x-coordinate, the second `int` becoming the y-coordinate, and the third `int` becoming the z-coordinate.

## Compiler Grammar

This is the exact definition of the compiler, for those interested in it.

```js
variable      := ( letter | "_" ) { letter | digit | "_" } .
value         := digit { digit } [ "." { digit } ] .
function_call := letter { letter | digit | "_" } "(" [ expression { "," expression } ] ")" .

expression    := conditional .

conditional   := disjunction [ "?" disjunction ":" disjunction ] .

disjunction   := conjunction { "||" conjunction } .
conjunction   := comparison { "&&" comparison } .

comparison    := relation { ( "==" | "!=" ) relation } .
relation      := sum { ( ">" | ">=" | "<" | "<=" ) sum } .

sum           := product { ( "+" | "-" ) product } .
product       := factor { ( "*" | "/" | "%" ) factor } .

factor        := [ "-" | "!" ] ( variable | value | "(" expression ")" | function_call ) .
```