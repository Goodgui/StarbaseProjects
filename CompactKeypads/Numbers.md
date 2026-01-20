z=10 y=-1 a=0.001 b=0.002
IF(:1+:2)==yTHEN :Cache=:Cache*z+a*(:1>y)+(:2>y)*bEND :1=y :2=y GOTO2

z=10 y=-1 a=0.003 b=0.004
IF(:3+:4)==yTHEN :Cache=:Cache*z+a*(:3>y)+(:4>y)*bEND :3=y :4=y GOTO2

z=10 y=-1 a=0.005 b=0.006
IF(:5+:6)==yTHEN :Cache=:Cache*z+a*(:5>y)+(:6>y)*bEND :5=y :6=y GOTO2

z=10 y=-1 a=0.007 b=0.008
IF(:7+:8)==yTHEN :Cache=:Cache*z+a*(:7>y)+(:8>y)*bEND :7=y :8=y GOTO2

z=10 y=-1 a=0.009 b=0
IF(:9+:0)==yTHEN :Cache=:Cache*z+a*(:9>y)+(:0>y)*bEND :9=y :0=y GOTO2

z=10 y=-1
IF:del==0THEN :cache/=z :del=y ENDgoto2

z=10 y=-1
IF:ntr==0THEN :input=:cache :cache="" :ntr=y ENDgoto2

z=10 y=-1 a="                " b=0.000
IF:ntr==0THEN :inpt="  "+:cache+a :output=:cache :ntr=y goto3 ENDgoto2
:cache=b goto2

a=:CRY :CRY=1 :inpt="  "+:cache+"                     " :CRY=a goto1

:CRX=3 a="<<PREV>>" B="<<NEXT>>" y=-1
:CRY=3 :inpt=a  :CRY=22 :inpt=b :CRY=4
IF(:SLN+:SLP)==yTHEN :CRY+=(:SLN-:SLP) END :SLN=y :SLP=y GOTO3



