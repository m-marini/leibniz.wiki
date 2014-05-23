The rules to compute the trajectories is coded in a XML file definition.

`definitions`
-------------

The root element of file definition is `definitions`.
It containes a list of `function` and/or `variable` elements.


`variable`
----------

The `variable` element deeclares variable that holds a value changeing during the itreations of computation.
The `id` attribute defines the name of variable while its content declares the expression for the initial value of variable.

E.g.

      <variable id="t"> 3 </variable>


`function`
----------

The `function` element declares a function that declare a rule to compute a value during the itreations of computation.
The `id` attribute defines the namer of function while its content declares the expression for value of function.

E.g.

      <function id="dt"> 0.1 </function>


`update`
--------

After the function and varible declarations there are the `update` elements.
The `id` attribute defines the name of variable and **must** match a previously declared variable while its content declares the expression for the new value of variable.


E.g.

      <update id="t"> t + dt </update>

`corpe`
-------

Finally a list of corpe elements bind each corpe to the value of it state (position/rotation).
Each element **must** declare a `location` attribute with the name of function or variable.
The location value must be a 3D vector with the x,y,z cartesian coordinate of the location of corpse.

Optionally you can declare a rotation attribute with a the name of function or variable.
The rotation value must be a quaternion with the rotation of corpse.

If only the location attribute is declared a sphere renders the corpe location.

If both the location and rotation attributes are delcared a octahedron renders the corpse.
  
E.g.

    <corpe location="r" rotation="q"/>


Order of functions and variables
================================

You must care about the order of elements.
To avoid recursive references the expression evaluator requires each identifier be declared before referencing it. So only backword references are permitted.

E.g.

**Wrong** order

     <function id="a"> b + 1 </function>
     <function id="b"> 2 </function>

**Right** order

     <function id="b"> 2 </function>
     <function id="a"> b + 1 </function>



References
==========

The schema of file definition is in https://github.com/m-marini/leibnitz/tree/master/leibnitz-3d/src/main/resources/leibnitz-2-0-0.xsd.

Here is an example of a file definition: https://github.com/m-marini/leibnitz/blob/master/leibnitz-3d/src/samples/rotation.xml
