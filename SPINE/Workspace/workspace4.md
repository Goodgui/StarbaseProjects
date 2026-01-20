:i1a1=:a1 :i1b1=:b1 :i1c1=:c1 :i1d1=:d1 :i1e1=:e1 :i1f1=:f1
:i1g1=:g1 :i1h1=:h1 :i1a2=:a2 :i1b2=:b2 :i1c2=:c2 :i1d2=:d2 
:i1e2=:e2 :i1f2=:f2 :i1g2=:g2 :i1h2=:h2 :i1a3=:a3 :i1b3=:b3 
:i1c3=:c3 :i1d3=:d3 :i1e3=:e3 :i1f3=:f3 :i1g3=:g3 :i1h3=:h3


a=:B1d1 b=:B2d1 c=:B3d1 d=:B4d1 e=:B5d1 f=:B6d1 g=:B7d1 h=:B8d1 i=:B9d1


:b1d1=(:bd1=0) goto:p1
:br=0 goto:bd1+1

IF :B11==1 THEN goto2 END goto1
IF :B11==2 THEN goto3 END goto1
IF :B11==3 THEN goto4 END goto1
IF :B21==4 THEN goto5 END goto1
IF :B21==5 THEN goto6 END goto1
IF :B21==6 THEN goto7 END goto1
IF :B31==7 THEN goto8 END goto1
IF :B31==8 THEN goto9 END goto1
IF :B31==9 THEN goto10 END goto1
:p1=0


IF :B11==1 THEN goto4 END
IF :B11==1 THEN goto4 END
IF :B11==1 THEN goto4 END goto1
IF :B11==2 THEN goto7 END
IF :B11==2 THEN goto7 END
IF :B11==2 THEN goto7 END goto1
IF :B11==3 THEN goto10 END
IF :B11==3 THEN goto10 END
IF :B11==3 THEN goto10 END goto1
:ap0=0 :p1=0 :b11=-1 goto1


// instal temporary app socket plug that prevents users from getting
// stuck on a blank screen when the app is not installed