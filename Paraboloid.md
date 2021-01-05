The body P is constrained to move in a [paraboloid](http://en.wikipedia.org/wiki/Paraboloid)
surface a * x^2 + y + a * z^2 = 0 and is subjected to a gravity field F = (0, -g * m, 0).

The system has two degrees of freedoms and we can use as indipendent coordinates `r` and `phi`.
The transformation of coordinates are

x = r * cos(phi)
y = -a * r^2
z = r * sin(phi)

Kinetic energy is given by 

T = 1 / 2 * m (v . v)

where v = d (x, y, z) / dt

T = m / 2 * ( (4 * a^2 * r^2 + 1) * (dr / dt)^2 + r^2 (d phi / dt)^2 )

Lagrange equation allows to compute the second derivative of indipended coordinates

d/dt (d T / d qv) -d T / dq = Q

or introducing the `w` angular speed and `v` the radial speed

v = d/dt r
w = d/dt phi

d/dt w = - r * (4 * a^2 * v^2 - w^2 - 2 * a * g) / (4 * a^2 * r^2 + 1)
d/dt w =  - 2 * w  * v / r

dv = - r * (4 * a^2 * v^2 - w^2 - 2 * a * g) / (4 * a^2 * r^2 + 1) * dt
dw = - 2 * w  * v / r * dt

dr = dv * dt
dphi = dw * dt

Therefore

```json
{
  "version": "0.1",
  "initialStatus":{
    "r": "1",
    "psi": "0",
    "v": "0",
    "w": "PI/0.5"
  },
  "funcs": {
    "a": "-1",
    "g": "9.81",
    "x": "r * cos(phi)",
    "y": "-a * r^2",
    "z": "r * sin(phi)",
    "R": "x, y, z",
    "dv": "- r * (4 * a^2 * v^2 - w^2 - 2 * a * g) / (4 * a^2 * r^2 + 1) * dt",
    "dw": "- 2 * w  * v / r * dt",
    "dr": "v * dt",
    "dphi": "w * dt"
  },
  "transition": {
    "r": "r + dr",
    "psi": "psi + dpsi",
    "v": "v + dv",
    "w": "w + dw"
  },
  "bodies": {
    "position": "R"
  }
```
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