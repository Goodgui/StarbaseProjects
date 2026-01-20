3 button groups

1 chip for each button group

if current line = current app check if buttongroup is > 0

IF:ap0>10 OR :ap0<0 OR :brst==0 THEN:ap=0end :ap=:ap0+1 :ap0=0 goto:ap
IF:ap1>10 OR :ap1<0 OR :brst==0 THEN:ap=0end :ap=:ap1+1 :ap1=1 goto:ap
IF:ap2>10 OR :ap2<0 OR :brst==0 THEN:ap=0end :ap=:ap2+1 :ap2=2 goto:ap
IF:ap3>10 OR :ap3<0 OR :brst==0 THEN:ap=0end :ap=:ap3+1 :ap3=3 goto:ap
IF:ap4>10 OR :ap4<0 OR :brst==0 THEN:ap=0end :ap=:ap4+1 :ap4=4 goto:ap
IF:ap5>10 OR :ap5<0 OR :brst==0 THEN:ap=0end :ap=:ap5+1 :ap5=5 goto:ap
IF:ap6>10 OR :ap6<0 OR :brst==0 THEN:ap=0end :ap=:ap6+1 :ap6=6 goto:ap
IF:ap7>10 OR :ap7<0 OR :brst==0 THEN:ap=0end :ap=:ap7+1 :ap7=7 goto:ap
IF:ap8>10 OR :ap8<0 OR :brst==0 THEN:ap=0end :ap=:ap8+1 :ap8=8 goto:ap
IF:ap9>10 OR :ap9<0 OR :brst==0 THEN:ap=0end :ap=:ap9+1 :ap9=9 goto:ap









:ap0=0 :ap=0 goto1


:a1="        " :b1="        " :c1="        " :d1="  SLOT  " //Layer1
:e1="  OPEN  " :f1="        " :g1="        " :h1="        " //Layer1
:a2="        " :b2="        " :c2="        " :d2="        " //Layer2
:e2="        " :f2="        " :g2="        " :h2="        " //Layer2
:a3="/------\" :b3="|      |" :c3="|      |" :d3="|      |" //Layer3
:e3="|      |" :f3="|      |" :g3="|      |" :h3="\------/" //Layer3
:icon=-1 // stop icon load

:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9
:b1a0+=:b2a0*2+:b3a0*3+:b4a0*4+:b5a0*5+:b6a0*6+:b7a0*7+:b8a0*8+:b9a0*9