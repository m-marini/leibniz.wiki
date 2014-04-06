The corps P is constrained to move a [[parabolid|http://en.wikipedia.org/wiki/Paraboloid]]
surface a * x^2 + a * y^2 + z = 0 and is subjected to a gravity field F = (0, 0, -g * m).

The system has two degrees of freedoms and we can use as indipendent coordinates `r` and `phi`.
The transformation of coordinates are

x = r * cos(phi)

y = r * sin(phi)

z = -a * r^2

Kinetic energy is given by 

T = 1 / 2 * m (v . v)

where v = d (x, y, z) / dt

T = m / 2 * ( (4 * a^2 * r^2 + 1) * (dr / dt)^2 + r^2 (d phi / dt)^2 )

Lagrange equation allows to compute the second derivative of indipended coordinates

d/dt (d T / d qv) -d T / dq = Q

d^2 r / dt^2 = - r * (4 * a^2 * (dr / dt)^2 - w^2 - 2 * a * g) / (4 * a^2 * r^2) + 1)

d^2 phi / dt^2 = - 2 * w  * (dr / dt) / r

Therefore

    <function id="dr2">- r * (4 * a^2 * dr^2 - w^2 - 2 * a * g) / (4 * a^2 * r^2) + 1)</function>
    <function id="dw">-2 * w  * dr / r</function>

    <update id="dr">dr + dr2 * dt</update>
    <update id="w">w + dw * dt</update>
    <update id="r">r + dr * dt</update>
    <update id="phi">phi + w * dt</update>

    <function id="x">r * cos(phi)</function>
    <function id="z">r * sin(phi)</function>
    <function id="y">-a * r^2</function>

    <function id="R">x * e0 + y * e1 + z * e2</function>

    <corps location="R"/>