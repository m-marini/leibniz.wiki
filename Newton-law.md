### Orbits

Let's have two corpses P1 and P2 with `m1` and `m2` mass. Let `R1` and `R2` be the vectors rappresenting the locations
 and `V1`, `V2` the vectors of velocities of the corpses.

The motions of the corpses are defined by Newton's gravity law as

    <function id="R12">R2 - R1</function>
    <function id="A1">n(R12) * K * m2 / (R12 * R12)</function>
    <function id="A2">-n(R12) * K * m1 / (R12 * R12)</function>

where A1, A2 are the acceleration vectors of corpses, R12 is the vector (R2 - R1), K is a constant (gravity constant).

To define the initial conditions let's impose some constratints.

The initial `R1` position of P1, is at `r` distance from the center directed along vector `R`.

    <function id="r">1</function>
    <function id="R">e0 + 0 * e2</function>
    <variable id="R1">r * n(R)</variable>

The initial velocity of P1 be `v` directed along the `V` vector orthogonal to `R`. 

    <function id="v">1</function>
    <function id="V">e2</function>
    <variable id="V1">v * n(V)</variable>

The center of mass should stay in center of axes (0, 0, 0). That means the linear momentum are null.

R1 * m1 + R2 * m2 = 0  ==>  R2 = -R1 * m1 / m2

Q1 + Q2 = 0  ==>  Q2 = -Q1
 
    <variable id="R2">-R1 * m1 / m2</variable>

    <function id="Q1">m1 * V1</function>
    <function id="Q2">-Q1</function> =
    <variable id="V2">Q2 /m2</variable>

We must define the constants values

    <function id="m1">100</function>
    <function id="m2">300</function>
    <function id="K">10e-3</function>

Then we have to define the behaviour of the sistem in the timeline.
`dt` is the minimum interval of time to compute the changes.

    <function id="dt">0.01</function>

    <update id="V1">V1 + A1 * dt</update>
    <update id="V2">V2 + A2 * dt</update>
    <update id="R1">R1 + V1 * dt</update>
    <update id="R2">R2 + V2 * dt</update>

Finally we have to bind then values to the corpses

    <corpe location="R1" />
    <corpe location="R2" />

See the file https://github.com/m-marini/leibnitz/blob/master/leibnitz/leibnitz-3d/src/samples/newton.xml
