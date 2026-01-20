// display specific variables
:rst#
:p#
:b1#
:b2#
:b3#

//Appswitch MUX
IF:ap0>10 OR :ap0<0 OR :rst#==0 THEN:p#=0end :p#=:ap0+1 :ap0=0 goto:p#
IF:ap1>10 OR :ap1<0 OR :rst#==0 THEN:p#=0end :p#=:ap1+1 :ap1=1 goto:p#
IF:ap2>10 OR :ap2<0 OR :rst#==0 THEN:p#=0end :p#=:ap2+1 :ap2=2 goto:p#
IF:ap3>10 OR :ap3<0 OR :rst#==0 THEN:p#=0end :p#=:ap3+1 :ap3=3 goto:p#
IF:ap4>10 OR :ap4<0 OR :rst#==0 THEN:p#=0end :p#=:ap4+1 :ap4=4 goto:p#
IF:ap5>10 OR :ap5<0 OR :rst#==0 THEN:p#=0end :p#=:ap5+1 :ap5=5 goto:p#
IF:ap6>10 OR :ap6<0 OR :rst#==0 THEN:p#=0end :p#=:ap6+1 :ap6=6 goto:p#
IF:ap7>10 OR :ap7<0 OR :rst#==0 THEN:p#=0end :p#=:ap7+1 :ap7=7 goto:p#
IF:ap8>10 OR :ap8<0 OR :rst#==0 THEN:p#=0end :p#=:ap8+1 :ap8=8 goto:p#
IF:ap9>10 OR :ap9<0 OR :rst#==0 THEN:p#=0end :p#=:ap9+1 :ap9=9 goto:p#









:ap0=0 :p#=0 goto1

// MUX buttons1/3
:b1a0=:b1#==1 :b2a0=:b1#==2 :b3a0=:b1#==3 IF:b1#>0THEN:br1=0ENDgoto:p#
:b1a1=:b1#==1 :b2a1=:b1#==2 :b3a1=:b1#==3 IF:b1#>0THEN:br1=0ENDgoto:p#
:b1a2=:b1#==1 :b2a2=:b1#==2 :b3a2=:b1#==3 IF:b1#>0THEN:br1=0ENDgoto:p#
:b1a3=:b1#==1 :b2a3=:b1#==2 :b3a3=:b1#==3 IF:b1#>0THEN:br1=0ENDgoto:p#
:b1a4=:b1#==1 :b2a4=:b1#==2 :b3a4=:b1#==3 IF:b1#>0THEN:br1=0ENDgoto:p#
:b1a5=:b1#==1 :b2a5=:b1#==2 :b3a5=:b1#==3 IF:b1#>0THEN:br1=0ENDgoto:p#
:b1a6=:b1#==1 :b2a6=:b1#==2 :b3a6=:b1#==3 IF:b1#>0THEN:br1=0ENDgoto:p#
:b1a7=:b1#==1 :b2a7=:b1#==2 :b3a7=:b1#==3 IF:b1#>0THEN:br1=0ENDgoto:p#
:b1a8=:b1#==1 :b2a8=:b1#==2 :b3a8=:b1#==3 IF:b1#>0THEN:br1=0ENDgoto:p#
:b1a9=:b1#==1 :b2a9=:b1#==2 :b3a9=:b1#==3 IF:b1#>0THEN:br1=0ENDgoto:p#

// MUX buttons2/3
:b4a0=:b2#==4 :b5a0=:b2#==5 :b6a0=:b2#==6 IF:b2#>0THEN:br2=0ENDgoto:p#
:b4a1=:b2#==4 :b5a1=:b2#==5 :b6a1=:b2#==6 IF:b2#>0THEN:br2=0ENDgoto:p#
:b4a2=:b2#==4 :b5a2=:b2#==5 :b6a2=:b2#==6 IF:b2#>0THEN:br2=0ENDgoto:p#
:b4a3=:b2#==4 :b5a3=:b2#==5 :b6a3=:b2#==6 IF:b2#>0THEN:br2=0ENDgoto:p#
:b4a4=:b2#==4 :b5a4=:b2#==5 :b6a4=:b2#==6 IF:b2#>0THEN:br2=0ENDgoto:p#
:b4a5=:b2#==4 :b5a5=:b2#==5 :b6a5=:b2#==6 IF:b2#>0THEN:br2=0ENDgoto:p#
:b4a6=:b2#==4 :b5a6=:b2#==5 :b6a6=:b2#==6 IF:b2#>0THEN:br2=0ENDgoto:p#
:b4a7=:b2#==4 :b5a7=:b2#==5 :b6a7=:b2#==6 IF:b2#>0THEN:br2=0ENDgoto:p#
:b4a8=:b2#==4 :b5a8=:b2#==5 :b6a8=:b2#==6 IF:b2#>0THEN:br2=0ENDgoto:p#
:b4a9=:b2#==4 :b5a9=:b2#==5 :b6a9=:b2#==6 IF:b2#>0THEN:br2=0ENDgoto:p#

// MUX buttons3/3
:b7a0=:b3#==7 :b8a0=:b3#==8 :b9a0=:b3#==9 IF:b3#>0THEN:br3=0ENDgoto:p#
:b7a1=:b3#==7 :b8a1=:b3#==8 :b9a1=:b3#==9 IF:b3#>0THEN:br3=0ENDgoto:p#
:b7a2=:b3#==7 :b8a2=:b3#==8 :b9a2=:b3#==9 IF:b3#>0THEN:br3=0ENDgoto:p#
:b7a3=:b3#==7 :b8a3=:b3#==8 :b9a3=:b3#==9 IF:b3#>0THEN:br3=0ENDgoto:p#
:b7a4=:b3#==7 :b8a4=:b3#==8 :b9a4=:b3#==9 IF:b3#>0THEN:br3=0ENDgoto:p#
:b7a5=:b3#==7 :b8a5=:b3#==8 :b9a5=:b3#==9 IF:b3#>0THEN:br3=0ENDgoto:p#
:b7a6=:b3#==7 :b8a6=:b3#==8 :b9a6=:b3#==9 IF:b3#>0THEN:br3=0ENDgoto:p#
:b7a7=:b3#==7 :b8a7=:b3#==8 :b9a7=:b3#==9 IF:b3#>0THEN:br3=0ENDgoto:p#
:b7a8=:b3#==7 :b8a8=:b3#==8 :b9a8=:b3#==9 IF:b3#>0THEN:br3=0ENDgoto:p#
:b7a9=:b3#==7 :b8a9=:b3#==8 :b9a9=:b3#==9 IF:b3#>0THEN:br3=0ENDgoto:p#

// MUX printer1/3
:L=1 :S=:b0 :H=:a0 :T=:c0 :L=2 :S=:e0 :H=:d0 :T=:f0 goto:p#
:L=1 :S=:b1 :H=:a1 :T=:c1 :L=2 :S=:e1 :H=:d1 :T=:f1 goto:p#
:L=1 :S=:b2 :H=:a2 :T=:c2 :L=2 :S=:e2 :H=:d2 :T=:f2 goto:p#
:L=1 :S=:b3 :H=:a3 :T=:c3 :L=2 :S=:e3 :H=:d3 :T=:f3 goto:p#
:L=1 :S=:b4 :H=:a4 :T=:c4 :L=2 :S=:e4 :H=:d4 :T=:f4 goto:p#
:L=1 :S=:b5 :H=:a5 :T=:c5 :L=2 :S=:e5 :H=:d5 :T=:f5 goto:p#
:L=1 :S=:b6 :H=:a6 :T=:c6 :L=2 :S=:e6 :H=:d6 :T=:f6 goto:p#
:L=1 :S=:b7 :H=:a7 :T=:c7 :L=2 :S=:e7 :H=:d7 :T=:f7 goto:p#
:L=1 :S=:b8 :H=:a8 :T=:c8 :L=2 :S=:e8 :H=:d8 :T=:f8 goto:p#
:L=1 :S=:b9 :H=:a9 :T=:c9 :L=2 :S=:e9 :H=:d9 :T=:f9 goto:p#

// MUX printer2/3
:L=2 :S=:e0 :H=:d0 :T=:f0 :L=3 :S=:i0 :H=:g0 :T=:j0 goto:p#
:L=2 :S=:e1 :H=:d1 :T=:f1 :L=3 :S=:i1 :H=:g1 :T=:j1 goto:p#
:L=2 :S=:e2 :H=:d2 :T=:f2 :L=3 :S=:i2 :H=:g2 :T=:j2 goto:p#
:L=2 :S=:e3 :H=:d3 :T=:f3 :L=3 :S=:i3 :H=:g3 :T=:j3 goto:p#
:L=2 :S=:e4 :H=:d4 :T=:f4 :L=3 :S=:i4 :H=:g4 :T=:j4 goto:p#
:L=2 :S=:e5 :H=:d5 :T=:f5 :L=3 :S=:i5 :H=:g5 :T=:j5 goto:p#
:L=2 :S=:e6 :H=:d6 :T=:f6 :L=3 :S=:i6 :H=:g6 :T=:j6 goto:p#
:L=2 :S=:e7 :H=:d7 :T=:f7 :L=3 :S=:i7 :H=:g7 :T=:j7 goto:p#
:L=2 :S=:e8 :H=:d8 :T=:f8 :L=3 :S=:i8 :H=:g8 :T=:j8 goto:p#
:L=2 :S=:e9 :H=:d9 :T=:f9 :L=3 :S=:i9 :H=:g9 :T=:j9 goto:p#

// MUX printer3/3
:L=3 :S=:i0 :H=:g0 :T=:j0 :L=1 :S=:b0 :H=:a0 :T=:c0 goto:p#
:L=3 :S=:i1 :H=:g1 :T=:j1 :L=1 :S=:b1 :H=:a1 :T=:c1 goto:p#
:L=3 :S=:i2 :H=:g2 :T=:j2 :L=1 :S=:b2 :H=:a2 :T=:c2 goto:p#
:L=3 :S=:i3 :H=:g3 :T=:j3 :L=1 :S=:b3 :H=:a3 :T=:c3 goto:p#
:L=3 :S=:i4 :H=:g4 :T=:j4 :L=1 :S=:b4 :H=:a4 :T=:c4 goto:p#
:L=3 :S=:i5 :H=:g5 :T=:j5 :L=1 :S=:b5 :H=:a5 :T=:c5 goto:p#
:L=3 :S=:i6 :H=:g6 :T=:j6 :L=1 :S=:b6 :H=:a6 :T=:c6 goto:p#
:L=3 :S=:i7 :H=:g7 :T=:j7 :L=1 :S=:b7 :H=:a7 :T=:c7 goto:p#
:L=3 :S=:i8 :H=:g8 :T=:j8 :L=1 :S=:b8 :H=:a8 :T=:c8 goto:p#
:L=3 :S=:i9 :H=:g9 :T=:j9 :L=1 :S=:b9 :H=:a9 :T=:c9 goto:p#