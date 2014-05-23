The rules to compute the trajectories can be coded in a JSON file definition.

The JSON file contains an object with the following attributes

`defs`
------

It containes a list of function or variable objects:

* `id` defines the id of the function or variable
* `type` can be `var` for variable definition or `func` for function definition
* `exp` contains the expression

E.g.

    {
      "defs" : [ {
        "id" : "t",
        "type" : "var",
        "exp" : "3"
      }, {
        "id" : "dt",
        "type" : "func",
        "exp" : "0.1"
      } ],
      ...
    }


`update`
--------

After the function and varible declarations there are the `update` attribute.
It is a list of definitions that updates the variables on each iteraction.
The `id` attribute defines the name of variable and **must** match a previously declared variable while the `exp` attribute declares the expression for the new value of variable.


E.g.

    {
      ...
      "update" : [ {
        "id" : "t",
        "exp" : "t + dt"
      ],
      ......
    }


`corpe`
-------

Finally a list of corpe objects bind each corpe to the value of its state (position/rotation).
Each object **must** declare a `location` attribute with the name of function or variable.
The location value must be a 3D vector with the x,y,z cartesian coordinate of the location of corpse.

Optionally you can declare a `rotation` attribute with a the name of function or variable.
The rotation value must be a quaternion with the rotation of corpse.

If only the location attribute is declared a sphere renders the corpe location.

If both the location and rotation attributes are delcared a octahedron renders the corpse.
  
E.g.

    {
      ...
      "corpe" : [ {
        "location" : "r",
        "rotation" : "q"
      ]
    }


Order of functions and variables
================================

You must care about the order of objects.
To avoid recursive references the expression evaluator requires each identifier be declared before referencing it. So only backward references are permitted.

E.g.

**Wrong** order

    {
      "defs": [{
        "id" : "a",
        "type" : "func",
        "exp" : "b + 1"
      }, {
        "id" : "b",
        "type" : "func",
        "exp" : "2"
      }],
      ...
    }

**Right** order

    {
      "defs": [{
        "id" : "b",
        "type" : "func",
        "exp" : "2"
      }, {
        "id" : "a",
        "type" : "func",
        "exp" : "b + 1"
      }],
      ...
    }


Here is an example of a file definition: https://github.com/m-marini/leibnitz/blob/master/leibnitz-3d/src/samples/newton.json
