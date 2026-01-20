xx = cos(c)cos(a) - sin(c)sin(a)sin(b)
yx = - cos(c)sin(a) - sin(c)cos(a)sin(b)
zx = - cos(b)sin(c)

xy = cos(c)sin(a)sin(b) + cos(a)sin(c)
yy = cos(c)cos(a)sin(b) - sin(c)sin(a)
zy = cos(c)cos(b)

xz = cos(c)sin(a)cos(b) + sin(c)sin(b)
yz = sin(c)sin(a)cos(b) - cos(c)sin(b)
zz = cos(a)cos(b)


Yaw     R   a
Pitch   S   b
Roll    T   c


jx :A=-sin(yaw)*cos(pitch)-cos(yaw)sin(Roll)*sin(pitch)
jy :B=cos(roll)*sin(pitch)
jz :C=cos(yaw)*cos(pitch)-sin(yaw)sin(Roll)*sin(pitch)

:D=sin(yaw)*sin(pitch)-cos(yaw)sin(Roll)*cos(pitch)
:E=cos(roll)*cos(pitch)
:F=-cos(yaw)*sin(pitch)-sin(yaw)sin(Roll)*cos(pitch)
:G=cos(yaw)*cos(roll)
:H=sin(Roll)
:I=sin(yaw)*cos(roll)



:L=cos :R :M=sin :R :N=cos :S :O=sin :S :P=cos :T :Q=sin :T
:A=-:M*:N-:L*:Q*:O :B=:P*:O :C=:L*:N-:M*:Q*:O
:D=:M*:O-:L*:Q*:N :E=:P*:N :F=-:L*:O-:M*:Q*:N

:G=:L*:P :H=:Q :I=:M*:P

jx :A=-sin(a)*cos(b)-cos(a)sin(c)*sin(b)
jy :B=cos(c)*sin(b)
jz :C=cos(a)*cos(b)-sin(a)sin(c)*sin(b)



// Final equations
xx = cos(c)cos(a) - sin(c)sin(a)sin(b)
yx = - cos(c)sin(a) - sin(c)cos(a)sin(b)
zx = - sin(c)cos(b)

xy = cos(c)sin(a)sin(b) + sin(c)cos(a)
yy = cos(c)cos(a)sin(b) - sin(c)sin(a)
zy = cos(c)cos(b)

xz = - cos(c)sin(a)cos(b) - sin(c)sin(b)
yz = - cos(a)cos(b)
zz = - sin(c)sin(a)cos(b) + cos(c)sin(b)

 p2(x,y,z) = (xx*x + yx*y + zx*z, xy*x + yy*y + zy*z)
p2z(x,y,z) = (-xz*x + yz*y + zz*z)





:L=cos :R :M=sin :R :N=cos :S :O=sin :S :P=cos :T :Q=sin :T goto++:w%m
m=5+1 goto++:w%m // DO NOT USE, INCONSISTENT
:A=-:M*:N-:L*:Q*:O :B=:P*:O :C=:L*:N-:M*:Q*:O goto++:w%m
:D=:M*:O-:L*:Q*:N :E=:P*:N :F=-:L*:O-:M*:Q*:N goto++:w%m
:G=:L*:P :H=:Q :I=:M*:P goto++:w%m















