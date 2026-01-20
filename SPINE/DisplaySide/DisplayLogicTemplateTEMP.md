// display specific variables
:brst
:ap
:bg1
:bg2
:bg3

// MUX buttons1/3
IF:bg1>0THEN :aS=:bg1+1 :br1=0ENDgoto:aS
IF:bg1>0THEN:b1a1=:bg1==1 :b2a1=:bg1==2 :b3a1=:bg1==3 :br1=0ENDgoto:aS
IF:bg1>0THEN:b1a2=:bg1==1 :b2a2=:bg1==2 :b3a2=:bg1==3 :br1=0ENDgoto:aS
IF:bg1>0THEN:b1a3=:bg1==1 :b2a3=:bg1==2 :b3a3=:bg1==3 :br1=0ENDgoto:aS
IF:bg1>0THEN:b1a4=:bg1==1 :b2a4=:bg1==2 :b3a4=:bg1==3 :br1=0ENDgoto:aS
IF:bg1>0THEN:b1a5=:bg1==1 :b2a5=:bg1==2 :b3a5=:bg1==3 :br1=0ENDgoto:aS
IF:bg1>0THEN:b1a6=:bg1==1 :b2a6=:bg1==2 :b3a6=:bg1==3 :br1=0ENDgoto:aS
IF:bg1>0THEN:b1a7=:bg1==1 :b2a7=:bg1==2 :b3a7=:bg1==3 :br1=0ENDgoto:aS
IF:bg1>0THEN:b1a8=:bg1==1 :b2a8=:bg1==2 :b3a8=:bg1==3 :br1=0ENDgoto:aS
IF:bg1>0THEN:b1a9=:bg1==1 :b2a9=:bg1==2 :b3a9=:bg1==3 :br1=0ENDgoto:aS

// MUX buttons2/3
IF:bg2>0THEN :aS=:bg2+1 :br2=0ENDgoto:aS
IF:bg2>0THEN:b4a1=:bg2==4 :b5a1=:bg2==5 :b6a1=:bg2==6 :br2=0ENDgoto:aS
IF:bg2>0THEN:b4a2=:bg2==4 :b5a2=:bg2==5 :b6a2=:bg2==6 :br2=0ENDgoto:aS
IF:bg2>0THEN:b4a3=:bg2==4 :b5a3=:bg2==5 :b6a3=:bg2==6 :br2=0ENDgoto:aS
IF:bg2>0THEN:b4a4=:bg2==4 :b5a4=:bg2==5 :b6a4=:bg2==6 :br2=0ENDgoto:aS
IF:bg2>0THEN:b4a5=:bg2==4 :b5a5=:bg2==5 :b6a5=:bg2==6 :br2=0ENDgoto:aS
IF:bg2>0THEN:b4a6=:bg2==4 :b5a6=:bg2==5 :b6a6=:bg2==6 :br2=0ENDgoto:aS
IF:bg2>0THEN:b4a7=:bg2==4 :b5a7=:bg2==5 :b6a7=:bg2==6 :br2=0ENDgoto:aS
IF:bg2>0THEN:b4a8=:bg2==4 :b5a8=:bg2==5 :b6a8=:bg2==6 :br2=0ENDgoto:aS
IF:bg2>0THEN:b4a9=:bg2==4 :b5a9=:bg2==5 :b6a9=:bg2==6 :br2=0ENDgoto:aS

// MUX buttons3/3
IF:bg3>0THEN :aS=:bg3+1 :br3=0ENDgoto:aS
IF:bg3>0THEN:b7a1=:bg3==7 :b8a1=:bg3==8 :b9a1=:bg3==9 :br3=0ENDgoto:aS
IF:bg3>0THEN:b7a2=:bg3==7 :b8a2=:bg3==8 :b9a2=:bg3==9 :br3=0ENDgoto:aS
IF:bg3>0THEN:b7a3=:bg3==7 :b8a3=:bg3==8 :b9a3=:bg3==9 :br3=0ENDgoto:aS
IF:bg3>0THEN:b7a4=:bg3==7 :b8a4=:bg3==8 :b9a4=:bg3==9 :br3=0ENDgoto:aS
IF:bg3>0THEN:b7a5=:bg3==7 :b8a5=:bg3==8 :b9a5=:bg3==9 :br3=0ENDgoto:aS
IF:bg3>0THEN:b7a6=:bg3==7 :b8a6=:bg3==8 :b9a6=:bg3==9 :br3=0ENDgoto:aS
IF:bg3>0THEN:b7a7=:bg3==7 :b8a7=:bg3==8 :b9a7=:bg3==9 :br3=0ENDgoto:aS
IF:bg3>0THEN:b7a8=:bg3==7 :b8a8=:bg3==8 :b9a8=:bg3==9 :br3=0ENDgoto:aS
IF:bg3>0THEN:b7a9=:bg3==7 :b8a9=:bg3==8 :b9a9=:bg3==9 :br3=0ENDgoto:aS

//Appswitch MUX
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

// MUX printer1/3
:L=1 :S=:b0 :H=:a0 :T=:c0 :L=2 :S=:e0 :H=:d0 :T=:f0 goto:ap
:L=1 :S=:b1 :H=:a1 :T=:c1 :L=2 :S=:e1 :H=:d1 :T=:f1 goto:ap
:L=1 :S=:b2 :H=:a2 :T=:c2 :L=2 :S=:e2 :H=:d2 :T=:f2 goto:ap
:L=1 :S=:b3 :H=:a3 :T=:c3 :L=2 :S=:e3 :H=:d3 :T=:f3 goto:ap
:L=1 :S=:b4 :H=:a4 :T=:c4 :L=2 :S=:e4 :H=:d4 :T=:f4 goto:ap
:L=1 :S=:b5 :H=:a5 :T=:c5 :L=2 :S=:e5 :H=:d5 :T=:f5 goto:ap
:L=1 :S=:b6 :H=:a6 :T=:c6 :L=2 :S=:e6 :H=:d6 :T=:f6 goto:ap
:L=1 :S=:b7 :H=:a7 :T=:c7 :L=2 :S=:e7 :H=:d7 :T=:f7 goto:ap
:L=1 :S=:b8 :H=:a8 :T=:c8 :L=2 :S=:e8 :H=:d8 :T=:f8 goto:ap
:L=1 :S=:b9 :H=:a9 :T=:c9 :L=2 :S=:e9 :H=:d9 :T=:f9 goto:ap

// MUX printer2/3
:L=2 :S=:e0 :H=:d0 :T=:f0 :L=3 :S=:i0 :H=:g0 :T=:j0 goto:ap
:L=2 :S=:e1 :H=:d1 :T=:f1 :L=3 :S=:i1 :H=:g1 :T=:j1 goto:ap
:L=2 :S=:e2 :H=:d2 :T=:f2 :L=3 :S=:i2 :H=:g2 :T=:j2 goto:ap
:L=2 :S=:e3 :H=:d3 :T=:f3 :L=3 :S=:i3 :H=:g3 :T=:j3 goto:ap
:L=2 :S=:e4 :H=:d4 :T=:f4 :L=3 :S=:i4 :H=:g4 :T=:j4 goto:ap
:L=2 :S=:e5 :H=:d5 :T=:f5 :L=3 :S=:i5 :H=:g5 :T=:j5 goto:ap
:L=2 :S=:e6 :H=:d6 :T=:f6 :L=3 :S=:i6 :H=:g6 :T=:j6 goto:ap
:L=2 :S=:e7 :H=:d7 :T=:f7 :L=3 :S=:i7 :H=:g7 :T=:j7 goto:ap
:L=2 :S=:e8 :H=:d8 :T=:f8 :L=3 :S=:i8 :H=:g8 :T=:j8 goto:ap
:L=2 :S=:e9 :H=:d9 :T=:f9 :L=3 :S=:i9 :H=:g9 :T=:j9 goto:ap

// MUX printer3/3
:L=3 :S=:i0 :H=:g0 :T=:j0 :L=1 :S=:b0 :H=:a0 :T=:c0 goto:ap
:L=3 :S=:i1 :H=:g1 :T=:j1 :L=1 :S=:b1 :H=:a1 :T=:c1 goto:ap
:L=3 :S=:i2 :H=:g2 :T=:j2 :L=1 :S=:b2 :H=:a2 :T=:c2 goto:ap
:L=3 :S=:i3 :H=:g3 :T=:j3 :L=1 :S=:b3 :H=:a3 :T=:c3 goto:ap
:L=3 :S=:i4 :H=:g4 :T=:j4 :L=1 :S=:b4 :H=:a4 :T=:c4 goto:ap
:L=3 :S=:i5 :H=:g5 :T=:j5 :L=1 :S=:b5 :H=:a5 :T=:c5 goto:ap
:L=3 :S=:i6 :H=:g6 :T=:j6 :L=1 :S=:b6 :H=:a6 :T=:c6 goto:ap
:L=3 :S=:i7 :H=:g7 :T=:j7 :L=1 :S=:b7 :H=:a7 :T=:c7 goto:ap
:L=3 :S=:i8 :H=:g8 :T=:j8 :L=1 :S=:b8 :H=:a8 :T=:c8 goto:ap
:L=3 :S=:i9 :H=:g9 :T=:j9 :L=1 :S=:b9 :H=:a9 :T=:c9 goto:ap