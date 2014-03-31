The rules to compute the trajectories is coded in a XML file definition.

The root element of file definition is `definitions`.
It containes a list of `function` and/or 'variable' elements.

The `variable` element deeclare variable that holds a value changeing during the itreations of computation.
The `id` attribute defines the name of variable while its content declares an expression for the initial value of variable.

The schema of file definition is in [[schema file|https://raw.githubusercontent.com/m-marini/leibnitz/master/leibnitz/leibnitz-lib/src/main/resources/leibnitz-2-0-0.xsd]].
