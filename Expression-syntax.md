# Expression syntax

The rule to compute the value of the different entities are defined by expressions.
The engine can manage four type of entities:

* real numbers
* vectors
* quaternions
* matrixes

Let's start with basic syntax.

## Number literals

To express a numeric value you simply type the value as in standard exponential notation

Valid numbers are: `0`, `1`, `1.5` `1e3` `1.25e-3`

## Function or variable reference

You can refer to a function o variable value typing its identifer (`speed`, `v1`).

## Predefined numeric constants

Two reserverd identifiers are used for numeric constants: `PI` is equal to 3.1415... and `e` is equal to 2.71828...

## Basis vectors

To refer a basis vector you have to type `e` followed by the ordinal number of basis.
The ordinal number is an integer with zero based offset so the first basis vactor is `e0`, the second is `e1` and so on ...
Predefined 3D cartesian basis vectors are `ex`, `ey`, `ez`

## Vector composition

Because of linear composition of basis vectors you can express any vector using the addition and product operators.

```
2 * e0 + 3 * e1 + 4 * e2
```
expresses a vector whom components are ( 2, 3, 4 ).

Alternatively you can use the concatenation operator `,`:

```
2, 3, 4
```

The dimension of a vector is the heigher dimensions of basis vectors, so `2 * e0` is a 1-dimension vector, `3 * e2` is 3-dimension vector. Note that `2 * e0 + 0 * e2` is a 3-dimension vector where the second and third component has null value (2, 0, 0), while `2 * e0` is a 1-dimension vector. 

The location of a corps is a 3D vector where the basis component e0, e1, e2 are the [[ Cartesian tern (x, y, z) | http://en.wikipedia.org/wiki/Cartesian_coordinate_system]].
```
    ey = e1 ^
           |
           |
           |
           |
           +---------->
          /           ex = e0
         /
        V
     ez = e2
```

## Matrix composition


You can create matrices using concatenation operator `,`.
The operator concatenates  the right operand with left operand adding new columns.

E.g.
```
(1, 2), (3, 4)
```
results
```
| 1 3 |
| 2 4 |
```

You can concatenate also matrix so
```
(1, 2), (3, 4), (5, 6), (7, 8)
```
results
```
| 1 3 5 7 |
| 2 4 6 8 |
```

## Quaternions

The quaternions are algebraic entities represented by four values (a, b, c, d), the math notation used are Q = a + b i + c j + d k where i, j, k are symbols.

The product of simbols are defined as

* `i * i = j * j = k * k = -1`
* `i * j = -(j * i) = k`
* `j * k = -(k * j) = i`
* `k * i = -(i * k) = j`

The subset of quaternions defined by `| Q | = a^2 + b^2 + c^2 + d^2 = 1` are used to [express rotations](http://en.wikipedia.org/wiki/Quaternions_and_spatial_rotation) in the 3D space . You can define a quaternion using the function `qrot(x)`.
The function converts the 3D vector parameter `x` into a quaternion, the vector parameter rappresents an angle of the length of vector in radians along the axis of vector direction (using the right hand rule to define the rotation verso).

E.g.:
```
qrot(PI * ez)
```
is a quaternion represeting a rotation of `PI` radians along the `ez` axis.

The property of quaternions is that composition of 3D rotations are espressed by the product of the single rotation quaternions.

```
qrot(PI * ex) * qrot(PI * ey)
```
results the quaternion of a rotation of `PI` radians along `ex` axis followed by a rotation of `PI` radians along `ey` axis. 

## Identity Matrix

To refer an identify matrix type `I` followed by the number of dimensions of the matrix.
The number of dimensions is an integer greater then 0.

`I3` refers the matrix
```
| 1 0 0 |
| 0 1 0 |
| 0 0 1 |
```

## Add and subtract expression

The two binary operators `+` and `-` are used to express the sum and difference operations. You can add/subtract real to real, vector to vector, matrices to matrices.
It is not allowed to add/subtract different operator types. In case of vector the final vector has the dimension of the higher dimension operands. In case of matrices the must have the same dimensions both in rows and columns.

Even if it is allowed to add two quaternions it has no particular sense when they are use to express rotations because the result can fails the equation | Q | = 1.

`1 + 2` results 3

`e0 + e2` results ( 1, 0, 1 ) vector

```
((1, 2), (3, 4)) + ((2, 3), (4, 5))
```
results
```
| 1 3 | + | 2 4 | = | 3 7 |
| 2 4 |   | 3 5 |   | 5 9 |
```

## Product expression

The engine recognizes binary product operator`*`. They can apply to most of value type and the results depends on the operand types.


### Product between scalars

If both the operands are reals the result is the product of operands.

`2 * 3` result 6

### Product between scalar and vector or scalar and matrix

If an operand is vector the result is the vector scaled by real factor, if an operand is a matrix the result is a scaled matrix.

`3 * (2, 3 )` results a vector with component ( 6, 3 ).

`3 * ((1, 2), (3, 4))` results
```
3 * | 1 3 | = | 3  9 |
    | 2 4 |   | 6 12 |
```

Even if it is allowed to multiply a quaternion by scalar it has no particular sense when they are use to express rotations because the result can fails the equation `| Q | = 1`.

### Product between vectors (scalar product)

If both operands are vectors the result is the scalar product of the operands.
The operands **must** have the same dimension.

`(2, 3) * (2 , -4)` results `2 * 2 + 3 * (-4) = -8`

### Product between matrix and vector

The product of a matrix by vector result a vector linear composed by matrix components.

`((1, 3, 4), (2, 4, 5)) * (5, 6)` results
```
| 1 2 | * | 5 | = | 1*5+2*6 | = | 17 |
| 3 4 |   | 6 |   | 3*5+4*6 |   | 39 |
| 4 5 |           | 4*5+5*6 |   | 50 |
````

The number columns of matrix **must** be equal to the vector dimension. It is not allows to multiply a vector by matrix.

### Product between matrices

If both operands are matrices the result is the matrices product of the operands.
Left operand  **must** have the same columns number of right operand rows number.

`((1, 3), (2, 4) * ((4, 2), (3, 1)` results
```
| 1 2 | * | 4 3 | = | 1*4+2*2 1*3+2*1 | = |  8  5 |
| 3 4 |   | 2 1 | = | 3*4+4*2 3*3+4*1 |   | 20 13 |
```

### Product between quaternions

If both operands are quaternions the result is the product of operands. It represents the composition of the rotation of left quanterion and then the rotation of right quaternion. The product of quaternions is not commutative so in general `Q1 * Q2` is not equal to `Q2 * Q1`.


## Division expression

You can apply the division operator / to scalar and matrix
If the right operator is a matrix then a product operation is applied to the left operator by the inverse of right operator.

`6 / 3` results 2

`(1, 2) / 0.5` results `(2, 4)` vector

`((1, 3) , (2, 4)) / 2` results

    | 1 2 | / 2 = | 0.5 1.0 |
    | 3 4 |       | 1.5 2.0 |

## Mathematical functions

Some standard mathematical functions are available:


### [Trigonometric functions](http://en.wikipedia.org/wiki/Trigonometric_functions)

Here they are `sin`, `cos`, `tan` and the relative inverse functions `asin`, `acos`, `atan`.

### [Hyperbolic function](http://en.wikipedia.org/wiki/Hyperbolic_function)

They are: `sinh`, `cosh`, `tanh`.

### [Exponential](http://en.wikipedia.org/wiki/Exponential_function) and [logaritmic functions](http://en.wikipedia.org/wiki/Logarithm)

They are: `exp`, `log`.


### [Square root](http://en.wikipedia.org/wiki/Square_root)

It is `sqrt`.

### Inverse expression

You can compute the [[ inverse of a matrix | http://en.wikipedia.org/wiki/Inverse_matrix ]] using the `inv(...)` expression.

`inv(((1, 3), (2, 4)))` results
```
inv | 1 2 | = | -2    1   |
    | 3 4 |   |  1.5 -0.5 |
```

The inverse of scalar `x` is `1 / x`.

### Transpose expression

The [transpose expression](http://en.wikipedia.org/wiki/Transpose) ` T(...) `computes the transpose of a matrix

`T(((1, 3), (2, 4)))` results
```
T | 1 2 | = | 1 3 |
  | 3 4 |   | 2 4 |
```

### Trace expression

The [trace expression](http://en.wikipedia.org/wiki/Trace_(linear_algebra)) `tr(...) `computes the trace of the argument.

`tr(((1, 3), (2, 4)))` results
```
tr | 1 2 | = 1 + 4 = 5
   | 3 4 |
````

### Determinant expression

The [determinant of a matrix](http://en.wikipedia.org/wiki/Determinant) can be express by `det(...)`

`det(((1, 3), (2, 4))) results
```
det | 1 2 | = 1*4 - 2*3 = -2
    | 3 4 |
```

### Normalized vector expression

You can compute the [normalized vector](http://en.wikipedia.org/wiki/Unit_vector) using `n(...)`.

`n((1, 1))` results `(0.707..., 0.707...)`.

### Min, Max

The `min(...)` returns the minimum components value of a vector or matrix.

E.g.
`min(1,2,3)` result `1`

The `max(...)` returns the maximum components value of a vector or matrix.

E.g.
`max(1,2,3)` result `3`

## Absolute expression

You can compute the [absolute value](https://en.wikipedia.org/wiki/Absolute_value) of a number with `abs(...)`.

E.g.
`abs(-3)` results `3`.


## Norm expression

You can compute the [norm of a vector](http://en.wikipedia.org/wiki/Norm_(mathematics) ) or a real using the bar operators.
Let `v` be a real or vector value, `| v |` expresses the norm of `v`.
The result is a real value computed by the square root of the sum  of the squared vector components.
Note that the norm of real value is the positive real value itself.

`| -1 |` results `1`

`| 1, 2, 3 |` results `sqrt(1 + 2 * 2 + 3 * 3) = sqrt(14)`.

## System coordinate transformations

Some common system coordinate transformations are available: `cyl`, `cyl1`, `sphere`, `sphere1`.

### Cylinder coordinates
You can convert a vector in [cylinder coordinates](http://en.wikipedia.org/wiki/Cylinder_coordinates) into Cartesian coordinates using `cyl(...)` expression.
The parameter is a 3D vector `(r, phi, z)`, the result is `(r * cos(phi), r * sin(phi), z).`

`cyl(1, PI/3, 2)` results `(0.5, 0.866..., 2)`.

The function `cyl1(x)` produce the [Jacobian](http://en.wikipedia.org/wiki/Jacobian) of cylinder transformation in point `x`.
The result is
```
| cos(phi), -r * sin(phi), 0 |
| sin(phi),  r * cos(phi), 0 |
|        0.             0, 1 |
```

### Spherical coordinates

You can convert a vector in [spherical coordinates](http://en.wikipedia.org/wiki/Spherical_coordinate_system) into Cartesian coordinates using `sphere(...)` expression.
The parameter is a 3D vector `(r, theta, phi)`, the result is `( r * sin(theta) * cos(phi), r * sin(theta) * sin(phi), r * cos(theta) )`.

`cyl(1, PI/4 , PI/3)` results `(0.353..., 0.612..., 0.707... )`.

The function `sphere1(x)` produce the [Jacobian](http://en.wikipedia.org/wiki/Jacobian) of spherical transformation in point `x`.
The result is
```
| sin(theta) * cos(phi),  r * cos(theta) * cos(phi), -r * sin(theta) * sin(phi) |
| sin(theta) * sin(phi),  r * cos(theta) * sin(phi),  r * sin(theta) * cos(phi) |
| cos(theta)           , -r * sin(theta),             0                         |
```

## Priority expression

As algebraic notation you can change the priority of subexrpession using the brackets operators.

`( 1 + 2 ) * 3` results 9, `1 + (2 * 3)` results 7


## Syntax

```
exp := sum expSuffix

expSuffix := ';' sum expSuffix
expSuffix := EMPTY

sum := factor sumSuffix
sumSuffix := '+' factor sumSuffix
sumSuffix := '-' factor sumSuffix
sumSuffix := EMPTY

factor := unary factorSuffix
factorSuffix := '*' unary factorSuffix
factorSuffix := '/' unary factorSuffix
factorSuffix := EMPTY

unary := '+' unary
unary := '-' unary
unary := 'tr' unary
unary := 'det' unary
unary := 'n' unary
unary := 'T' unary
unary := 'inv' unary
unary := 'exp' unary
unary := 'sinh' unary
unary := 'cosh' unary
unary := 'tanh' unary
unary := 'sin' unary
unary := 'cos' unary
unary := 'tan' unary
unary := 'asin' unary
unary := 'acos' unary
unary := 'atan' unary
unary := 'log' unary
unary := 'sqrt' unary
unary := 'cyl' unary
unary := 'sphere' unary
unary := 'cyl1' unary
unary := 'sphere1' unary
unary := 'qrot' unary
unary := 'min' unary
unary := 'max' unary
unary := 'abs' unary
unary := power

power := term powerSuffix

powerSuffix := '^' term powerSuffix
powerSuffix := EMPTY

term := '(' exp ')'
term := '|' exp '|'
term := 'I' dimension
term := 'e' index
term := 'E'
term := 'PI'
term := id
term := number
 
dimension := digits

index := digits
 
id := identifierChar idSuffix

idSuffix := identifierChar idSuffix
idSuffix := EMPTY
 
number := digits fractOpt exponent
number := fract exponent
 
fract := '.' digits

fractOpt := '.' digitsOpt
fractOpt := EMPTY
 
exponent := 'e' exponentSuffix
exponent := 'E' exponentSuffix
exponent := EMPTY

exponentSuffix := '+' digits
exponentSuffix := '-' digits
exponentSuffix := digits
 
digits := digit digitsOpt
 
digitsOpt := digit digitOpt
digitsOpt := EMPTY

digit := '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9'
```