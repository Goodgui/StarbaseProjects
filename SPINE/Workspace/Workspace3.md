:Text<#>
:Layer<#>
:LayerHue<#>
:LayerScale<#>


:Td | Text
:Ld | Layer
:Hd | LayerHue
:Sd | LayerScale
:Rd | ButtonReset


:Td<#>
:Ld<#>
:Hd<#>
:Sd<#>
:Rd<#>

build icons slower. They don't need to be built every frame.
icons only need to be built once on ship initial load for V1.
V2 can use dynamic icons, but they will need to be built every frame.

Also 8x8 Icons don't need to be built ingame. Use the external
display editor to build them and auto gen the slow-load code. Icons
can be assumbled in 6 lines or 1.2 seconds. Use placeholders for
icons as they are being built.
// i<app#><part><layer>
// separates icon into parts
// iL# = icon layer #, i## = split icon #, y =max string-8chars
z=10 m="        " y=m+m y+=y+y+y y+=y+y+y y+=y+y+y y-=m goto++:.%z+1
//layer1 
:i1a1=y+:iL1+y-y :iL1-=:i1a1 :i1b1=y+:iL1+y-y :iL1-=:i1b1 goto++:.%z+1
:i1c1=y+:iL1+y-y :iL1-=:i1c1 :i1d1=y+:iL1+y-y :iL1-=:i1d1 goto++:.%z+1
:i1e1=y+:iL1+y-y :iL1-=:i1e1 :i1f1=y+:iL1+y-y :iL1-=:i1f1 goto++:.%z+1
:i1g1=y+:iL1+y-y :iL1-=:i1g1 :i1h1=y+:iL1+y-y :iL1-=:i1h1 goto++:.%z+1
//layer2
:i1a2=y+:iL2+y-y :iL2-=:i1a2 :i1b2=y+:iL2+y-y :iL2-=:i1b2 goto++:.%z+1
:i1c2=y+:iL2+y-y :iL2-=:i1c2 :i1d2=y+:iL2+y-y :iL2-=:i1d2 goto++:.%z+1
:i1e2=y+:iL2+y-y :iL2-=:i1e2 :i1f2=y+:iL2+y-y :iL2-=:i1f2 goto++:.%z+1
:i1g2=y+:iL2+y-y :iL2-=:i1g2 :i1h2=y+:iL2+y-y :iL2-=:i1h2 goto++:.%z+1
//layer3
:i1a3=y+:iL3+y-y :iL3-=:i1a3 :i1b3=y+:iL3+y-y :iL3-=:i1b3 goto++:.%z+1
:i1c3=y+:iL3+y-y :iL3-=:i1c3 :i1d3=y+:iL3+y-y :iL3-=:i1d3 goto++:.%z+1
:i1e3=y+:iL3+y-y :iL3-=:i1e3 :i1f3=y+:iL3+y-y :iL3-=:i1f3 goto++:.%z+1
:i1g3=y+:iL3+y-y :iL3-=:i1g3 :i1h3=y+:iL3+y-y :iL3-=:i1h3 goto++:.%z+1


// outdated
:o1=:i11+:i21+:i31+:i12+:i22+:i32+:i13+:i23+:i33+:i14+:i24+:i34
:o2=:i15+:i25+:i35+:i16+:i26+:i36+:i17+:i27+:i37+:i18+:i28+:i38
:o3=:i41+:i51+:i61+:i42+:i52+:i62+:i43+:i53+:i63+:i44+:i54+:i64
:o4=:i45+:i55+:i65+:i46+:i56+:i66+:i47+:i57+:i67+:i48+:i58+:i68