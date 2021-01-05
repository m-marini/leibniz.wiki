The rules to compute the trajectories is coded in a JSON file definition.

The JSON file contains an object with the following properties

## `funcs`

It defines the functions used in the definitions.
It is dictionary of variables with the expression of the values.
In each expression you can refers to other function definitions or status variables, but there must not be cycle references.

E.g.
```json
"function" : {
    "p0": "ex + v * dt",
    "v": "0.5, 0.2, 0.3"
}
```

## `initialStatus`

It defines the status variables of the system with their initial values.
It is dictionary of variables with the expression of the values.
In each expression you can refers to function definitions or other status variables, but there must not be cycle references.

E.g.
```json
"initialStatus" : {
    "t": "0",
    "v": "ex"
}
```

## `transition`

It defines the functions to change the status when time elapses.
It is dictionary of variables with the expression of the new values.
Each definitions **must** be defined in the `initialStatus` properties and the expression **must** produce a value of the same type of `initialStatus` definition. The expression can referes to functions or status variable.
A reference to a status variable produces always the current status value of the variable, so it does not produce cycle references.

E.g.
```json
"transition": {
  "t": "t + dt",
  "p": "p + v * dt"
}
```

## `bodies`

Finally a list of body objects bind each corpe to the value of its state (position/rotation).

It is an array of body definitions
Each object **must** declares a `position` property with a vector 3D expression value
and optionally a `rotation` property with a quaternion expression value for the rotation.
The rotation value must be a quaternion with the rotation of corpse.
If only the position property is declared a sphere is rendered for the body.
If both the position and rotation properties are declared a octahedron is rendered for the body.
  
E.g.
```json
"bodies":[
  {
    "position": "V0",
    "rotation": "rot"
  },
  {
    "position": "ex",
  }
]
```

## Example
A system with a body fixed at the origin rotate by 90 degree around the z axis and a body in a circular trajectory of radius `r` on the plane x,y at angular speed of `rpm` root per minutes.

```
{
  "initialStatus": {
    angle: "0"
  },
  "transition": {
    "angle": "angle + da"
  },
  "funcs": {
    "r": "1",
    "rpm": "60", 
    "w": "rpm * 2 * PI / 60",
    "da": "w * dt",
    "x": "r * sin(angle)",
    "y": "r * cos(angle)",
    "A": "x, y, 0"
  },
  "bodies": [{
    position: "0, 0, 0",
    rotation: "qrot:(ez*PI/2)"
  },{
    position: "A",
  }
}
```
Here are the list of predefined system definitions:
- [Sample definition](https://github.com/m-marini/leibniz/blob/master/public/sample1.json): 3 fixed bodies, 1 circular bodies, 1 rotating body,
- [3 Bodies](https://github.com/m-marini/leibniz/blob/master/public/bodies3.json): 3 bodies interecting with gravity law.
- [Solaris](https://github.com/m-marini/leibniz/blob/master/public/bodies3.json): Earth - Sun trajectories under gravity law with time accelerated to 1 second per month.
- [Selene](https://github.com/m-marini/leibniz/blob/master/public/bodies3.json): Moon - Earth trajectories  under gravity law with time accelerated to 1 second per days.
