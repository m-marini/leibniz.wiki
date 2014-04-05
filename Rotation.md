P is a corps that rotate around an axis. The location of P is fixed at vector `R`. 

    <l:function id="R">9 * e1 + 0.5 * e2</l:function>

The initial rotation is `q0` equal to 0 radians along axis `e1` (y).

    <l:function id="q0">qrot(0 * n(e1 + 0*e2))</l:function>

The angular speed `w` is 2 * P per second along the axis `1 * e0 + 0 * e1 - 1 * e2`

    <l:function id="omega">2 * PI</l:function>
    <l:function id="axis">1 * e0 + 0 * e1 - 1 * e2</l:function>
    <l:function id="w">omega * n(axis)</l:function>

The instant rotation `qr` is defined as, note the use of product between quaternions to apply the rotation.

    <l:variable id="qr">q0</l:variable>
    <l:update id="qr">qr * qrot(w * dt)</l:update>

Then let's define the time interval to update the variables

    <l:function id="dt">0.01</l:unction>

And finally the properties of the corps

    <l:corpe location="R" rotation="qr"/>

You can see the sample file in https://github.com/m-marini/leibnitz/blob/master/leibnitz/leibnitz-3d/src/samples/rotation.xml
