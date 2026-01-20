//     Layer
//   1   2   3
// | a | d | g - Hue
// | b | e | i - Scale
// | c | f | j - Text

:b#=17 :e#=24 :i#=24 :a#=182

//app1 values: a1, b1, c1, d1, e1, f1, g1, i1, j1, ap1, b8a1
a=::5 b=a+a+a :c1=::4+:nf+b+a :f1=b+::4+:rh+a :j1=b+b x=:c1 y=:f1
:b1=17 :e1=24 :i1=24 :a1=182
IF :c1==x AND :f1==y AND :b8a1>0 THEN :ap1=0 goto4 end goto3
:ap1=1 goto3

//app2 values: a2, b2, c2, d2, e2, f2, g2, i2, j2, ap2, b8a2
a=::5 b=a+a+a :c2=::4+:nf+b+a :f2=b+::4+:rh+a :j2=b+b x=:c2 y=:f2
:b2=17 :e2=24 :i2=24 :a2=182
IF :c2==x AND :f2==y AND :b8a2>0 THEN :ap2=0 goto4 end goto3
:ap2=2 goto3

//app3 values: a3, b3, c3, d3, e3, f3, g3, i3, j3, ap3, b8a3
a=::5 b=a+a+a :c3=::4+:nf+b+a :f3=b+::4+:rh+a :j3=b+b x=:c3 y=:f3
:b3=17 :e3=24 :i3=24 :a3=182
IF :c3==x AND :f3==y AND :b8a3>0 THEN :ap3=0 goto4 end goto3
:ap3=3 goto3

//app4 values: a4, b4, c4, d4, e4, f4, g4, i4, j4, ap4, b8a4
a=::5 b=a+a+a :c4=::4+:nf+b+a :f4=b+::4+:rh+a :j4=b+b x=:c4 y=:f4
:b4=17 :e4=24 :i4=24 :a4=182
IF :c4==x AND :f4==y AND :b8a4>0 THEN :ap4=0 goto4 end goto3
:ap4=4 goto3

//app5 values: a5, b5, c5, d5, e5, f5, g5, i5, j5, ap5, b8a5
a=::5 b=a+a+a :c5=::4+:nf+b+a :f5=b+::4+:rh+a :j5=b+b x=:c5 y=:f5
:b5=17 :e5=24 :i5=24 :a5=182
IF :c5==x AND :f5==y AND :b8a5>0 THEN :ap5=0 goto4 end goto3
:ap5=5 goto3

//app6 values: a6, b6, c6, d6, e6, f6, g6, i6, j6, ap6, b8a6
a=::5 b=a+a+a :c6=::4+:nf+b+a :f6=b+::4+:rh+a :j6=b+b x=:c6 y=:f6
:b6=17 :e6=24 :i6=24 :a6=182
IF :c6==x AND :f6==y AND :b8a6>0 THEN :ap6=0 goto4 end goto3
:ap6=6 goto3

//app7 values: a7, b7, c7, d7, e7, f7, g7, i7, j7, ap7, b8a7
a=::5 b=a+a+a :c7=::4+:nf+b+a :f7=b+::4+:rh+a :j7=b+b x=:c7 y=:f7
:b7=17 :e7=24 :i7=24 :a7=182
IF :c7==x AND :f7==y AND :b8a7>0 THEN :ap7=0 goto4 end goto3
:ap7=7 goto3

//app8 values: a8, b8, c8, d8, e8, f8, g8, i8, j8, ap8, b8a8
a=::5 b=a+a+a :c8=::4+:nf+b+a :f8=b+::4+:rh+a :j8=b+b x=:c8 y=:f8
:b8=17 :e8=24 :i8=24 :a8=182
IF :c8==x AND :f8==y AND :b8a8>0 THEN :ap8=0 goto4 end goto3
:ap8=8 goto3

//app9 values: a9, b9, c9, d9, e9, f9, g9, i9, j9, ap9, b8a9
a=::5 b=a+a+a :c9=::4+:nf+b+a :f9=b+::4+:rh+a :j9=b+b x=:c9 y=:f9
:b9=17 :e9=24 :i9=24 :a9=182
IF :c9==x AND :f9==y AND :b8a9>0 THEN :ap9=0 goto4 end goto3
:ap9=9 goto3

