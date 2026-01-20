// 1/3
IF:bg1>0THEN :aS=:bg1+1 :br1=0ENDgoto:aS
:b1a1=:bg1==1 :b2a1=:bg1==2 :b3a1=:bg1==3 IF:bg1>0THEN:br1=0ENDgoto:aS
:b1a2=:bg1==1 :b2a2=:bg1==2 :b3a2=:bg1==3 IF:bg1>0THEN:br1=0ENDgoto:aS
:b1a3=:bg1==1 :b2a3=:bg1==2 :b3a3=:bg1==3 IF:bg1>0THEN:br1=0ENDgoto:aS
:b1a4=:bg1==1 :b2a4=:bg1==2 :b3a4=:bg1==3 IF:bg1>0THEN:br1=0ENDgoto:aS
:b1a5=:bg1==1 :b2a5=:bg1==2 :b3a5=:bg1==3 IF:bg1>0THEN:br1=0ENDgoto:aS
:b1a6=:bg1==1 :b2a6=:bg1==2 :b3a6=:bg1==3 IF:bg1>0THEN:br1=0ENDgoto:aS
:b1a7=:bg1==1 :b2a7=:bg1==2 :b3a7=:bg1==3 IF:bg1>0THEN:br1=0ENDgoto:aS
:b1a8=:bg1==1 :b2a8=:bg1==2 :b3a8=:bg1==3 IF:bg1>0THEN:br1=0ENDgoto:aS
:b1a9=:bg1==1 :b2a9=:bg1==2 :b3a9=:bg1==3 IF:bg1>0THEN:br1=0ENDgoto:aS

// 2/3
IF:bg2>0THEN :aS=:bg2+1 :br2=0ENDgoto:aS
:b4a1=:bg2==4 :b5a1=:bg2==5 :b6a1=:bg2==6 IF:bg2>0THEN:br2=0ENDgoto:aS
:b4a2=:bg2==4 :b5a2=:bg2==5 :b6a2=:bg2==6 IF:bg2>0THEN:br2=0ENDgoto:aS
:b4a3=:bg2==4 :b5a3=:bg2==5 :b6a3=:bg2==6 IF:bg2>0THEN:br2=0ENDgoto:aS
:b4a4=:bg2==4 :b5a4=:bg2==5 :b6a4=:bg2==6 IF:bg2>0THEN:br2=0ENDgoto:aS
:b4a5=:bg2==4 :b5a5=:bg2==5 :b6a5=:bg2==6 IF:bg2>0THEN:br2=0ENDgoto:aS
:b4a6=:bg2==4 :b5a6=:bg2==5 :b6a6=:bg2==6 IF:bg2>0THEN:br2=0ENDgoto:aS
:b4a7=:bg2==4 :b5a7=:bg2==5 :b6a7=:bg2==6 IF:bg2>0THEN:br2=0ENDgoto:aS
:b4a8=:bg2==4 :b5a8=:bg2==5 :b6a8=:bg2==6 IF:bg2>0THEN:br2=0ENDgoto:aS
:b4a9=:bg2==4 :b5a9=:bg2==5 :b6a9=:bg2==6 IF:bg2>0THEN:br2=0ENDgoto:aS

// 3/3
IF:bg3>0THEN :aS=:bg3+1 :br3=0ENDgoto:aS
:b7a1=:bg3==7 :b8a1=:bg3==8 :b9a1=:bg3==9 IF:bg3>0THEN:br3=0ENDgoto:aS
:b7a2=:bg3==7 :b8a2=:bg3==8 :b9a2=:bg3==9 IF:bg3>0THEN:br3=0ENDgoto:aS
:b7a3=:bg3==7 :b8a3=:bg3==8 :b9a3=:bg3==9 IF:bg3>0THEN:br3=0ENDgoto:aS
:b7a4=:bg3==7 :b8a4=:bg3==8 :b9a4=:bg3==9 IF:bg3>0THEN:br3=0ENDgoto:aS
:b7a5=:bg3==7 :b8a5=:bg3==8 :b9a5=:bg3==9 IF:bg3>0THEN:br3=0ENDgoto:aS
:b7a6=:bg3==7 :b8a6=:bg3==8 :b9a6=:bg3==9 IF:bg3>0THEN:br3=0ENDgoto:aS
:b7a7=:bg3==7 :b8a7=:bg3==8 :b9a7=:bg3==9 IF:bg3>0THEN:br3=0ENDgoto:aS
:b7a8=:bg3==7 :b8a8=:bg3==8 :b9a8=:bg3==9 IF:bg3>0THEN:br3=0ENDgoto:aS
:b7a9=:bg3==7 :b8a9=:bg3==8 :b9a9=:bg3==9 IF:bg3>0THEN:br3=0ENDgoto:aS

IF:ap0>10 OR :ap0<0 THEN:ap=0end goto:ap
IF:ap1>10 OR :ap1<0 THEN:ap=0end :ap=:ap1+1 :ap1=1 goto:ap
IF:ap2>10 OR :ap2<0 THEN:ap=0end :ap=:ap2+1 :ap2=2 goto:ap
IF:ap3>10 OR :ap3<0 THEN:ap=0end :ap=:ap3+1 :ap3=3 goto:ap
IF:ap4>10 OR :ap4<0 THEN:ap=0end :ap=:ap4+1 :ap4=4 goto:ap
IF:ap5>10 OR :ap5<0 THEN:ap=0end :ap=:ap5+1 :ap5=5 goto:ap
IF:ap6>10 OR :ap6<0 THEN:ap=0end :ap=:ap6+1 :ap6=6 goto:ap
IF:ap7>10 OR :ap7<0 THEN:ap=0end :ap=:ap7+1 :ap7=7 goto:ap
IF:ap8>10 OR :ap8<0 THEN:ap=0end :ap=:ap8+1 :ap8=8 goto:ap
IF:ap9>10 OR :ap9<0 THEN:ap=0end :ap=:ap9+1 :ap9=9 goto:ap









:ap0=0 :ap=0 goto1