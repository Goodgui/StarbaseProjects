r="Fuel Rods" p="Propellant" m=60 s=m*m rs=600 rodTier=2
a=1000 s=3600 m=60 rr=(135-(rodTier-1)*75)/100
frr=(:FuelChamberFuel/:FuelChamberUnitRate/rr)-rs frh=frr/s/a*a
p5=(g-:GasNetworkStoredResource)*8*0.1 g=:GasNetworkStoredResource
p4=p5 p3=p4 p2=p3 p1=p2 p0=(p1+p2+p3+p4+p5)/5
prr=(:GasNetworkStoredResource/p0) prm=(prr%hs)/m/a*a
frm=(frr%s)/m/a*a frs=(frr%m)/a*a prh=prr/s/a*a prs=(prr%m)/a*a
if frr>0 then frt=frh+"h "+frm+"m "+frs+"s" else frt="infinite" end
if prr>0 then prt=prh+"h "+prm+"m "+prs+"s" else prt="infinite" end
::FuelTimer="\n"+r+"\n"+frt+"\n"+p+"\n"+prt goto3

// frs = total fuel time in seconds | prs = total prop time in seconds
// frh = fuel hours left | frm = minutes left | frs = seconds left
// prh = prop hours left | prm = minutes left | prs = seconds left
// pUse = propellant used per second | g = gas stored last tick
// :FuelTimer = output string



//Created by Goodgu 05/05/2024


// ----------------------------------------------

n="\n" h="h " m="m " s="s" r="Fuel Rods" p="Propellant" rodTier=2
a=1000 hs=3600*a hm=60*a reserve=600 rodRate=135-(rodTier-1)*75
frsec=(:FuelRod/:GeneratorUnitRate/rodRate)-reserve*(frsec>reserve)
prsec=(:GasNetworkStoredResource/:FlowId)-reserve*(prsec>reserve)

frh=frsec/hs*a frm=(frsec%hs)/hm*a frs=frsec%hm*a
frsm=frmm%1 frss=frmm-frsm prhm=prsec%hs prh=(prsec-prhm)/hs
prmm=prhm%hm prm=(prhm-prmm)/hm prsm=prmm%1 prss=prmm-prsm
if frs>0 then frt=frh+h+frm+m+frss+s end
if prs>0 then IF prt>0 then prt=prh+h END prt+=prm+m+prss+s end
:Fuel_Time=n+r+n+frt+n+p+n+prt goto2

// ----------------------------------------------

n="\n" h="h " m="m " s="s" hs=3600 hm=60 r="Fuel Rods" p="Propellant"
frt="-" prt="-"
frsec=:FuelRod/:FuelChamberUnitRate/60*100 prsec=:Propellant/:FlowId
frhm=frsec%hs frh=(frsec-frhm)/hs frmm=frhm%hm frm=(frhm-frmm)/hm
frsm=frmm%1 frss=frmm-frsm prhm=prsec%hs prh=(prsec-prhm)/hs
prmm=prhm%hm prm=(prhm-prmm)/hm prsm=prmm%1 prss=prmm-prsm
if frs>0 then frt=frh+h+frm+m+frss+s end
if prs>0 then prt=prh+h+prm+m+prss+s end
:Fuel_Time=n+r+n+frt+n+n+p+n+prt :FPS=frs :PPS=prs goto2




a=60000 b=1000
P1=(:MainPropellant) F1=(:RodFuel)
P2=(:MainPropellant) F2=(:RodFuel)
if(P1-P2)==0 thenMainPropTime="inf" goto5end
DeltaP=(P1-P2)*2.5 MainPropTime=(P2/DeltaP)/60000*1000
if(F1-F2)==0 thenFTime="inf" goto7end
DeltaF=(F1-F2)*2.5 FTime=(F2/DeltaF)/60000*1000
RodTime="\n Rods:\n "+FTime PTime="\n MainProp:\n "+MainPropTime
Min="\Min" :FuelTimes=RodTime+Min+PTime+Min+RPTime+Min goto1

//Name Text Panel "RunTimes" Change the value of P1,P2, on lines 1 and
//":MainPropellant" to match your GasNetworkStoredResource 
//in the gas tank support recommend you name it propellent, etc...
//Change the value of F1,F2 on lines 2 and 4 ":FCUFuelX" to match
//your FuelChamberFuel in the Fuel Combustion Chamber recommend you
//name it fuelrod, etc, etc...
//The names you use in here must match what your ship parts are called




// improved version 1
hs=3600 ms=60 a=1000 b=2.5

P1=(:GasNetworkStoredResource) F1=(:FuelChamberFuel)
P2=(:GasNetworkStoredResource) F2=(:FuelChamberFuel)

pRate=(P1-P2)*b pSec=(P2/pRate) phour=pSec/hs/a*a pMin=pSec%hs/ms/a*a
if(P1-P2)==0 then pTime="--:--" else pTime= phour+"h "+pMin+"m" end

fRate=(F1-F2)*b fSec=(F2/fRate) fhour=fSec/hs/a*a fMin=fSec%hs/ms/a*a
if(F1-F2)==0 then fTime="--:--" else fTime=fhour+"h "+fMin+"m" end

::FuelTimes="\n Fuel:\n "+pTime + "\n Prop:\n "+fTime goto2


// improved version 2
hs=3600 ms=60 a=1000 b=2.5 z="--:--"
P1=(:GasNetworkStoredResource) F1=(:FuelChamberFuel)
P2=(:GasNetworkStoredResource) F2=(:FuelChamberFuel)
P3=(:GasNetworkStoredResource) F3=(:FuelChamberFuel)
P4=(:GasNetworkStoredResource) F4=(:FuelChamberFuel)
P5=(:GasNetworkStoredResource) F5=(:FuelChamberFuel)
P6=(:GasNetworkStoredResource) F6=(:FuelChamberFuel)

pd1=(P1-P2) pd2=(P2-P3) pd3=(P3-P4) pd4=(P4-P5) pd5=(P5-P6)
fd1=(F1-F2) fd2=(F2-F3) fd3=(F3-F4) fd4=(F4-F5) fd5=(F5-F6)

pa6=pa5 pa5=pa4 pa4=pa3 pa3=pa2 pa2=pa1
fa6=fa5 fa5=fa4 fa4=fa3 fa3=fa2 fa2=fa1

pa1=(pd1+pd2+pd3+pd4+pd5)/5 fa1=(fd1+fd2+fd3+fd4+fd5)/5

pRate=(pa6+pa5+pa4+pa3+pa2+pa1)/6*b pSec=(P6/pRate)
fRate=(fa6+fa5+fa4+fa3+fa2+fa1)/6*b fSec=(F6/fRate)

phour=pSec/hs/a*a pMin=pSec%hs/ms/a*a
if(pSec)==0 then pTime=z else pTime= phour+"h "+pMin+"m" end

fhour=fSec/hs/a*a fMin=fSec%hs/ms/a*a
if(fSec)==0 then fTime=z else fTime=fhour+"h "+fMin+"m" end

::direction = pRate + " \n " + fRate

::FuelTimes="\n Fuel:\n "+pTime + "\n Prop:\n "+fTime goto2





// improved version 3 (long average)
hs=3600 ms=60 a=1000 b=4.9 z="--:--"
P1=(:GasNetworkStoredResource) F1=(:FuelChamberFuel) pa5=pa4 fa5=fa4
P2=(:GasNetworkStoredResource) F2=(:FuelChamberFuel) pa4=pa3 fa4=fa3
P3=(:GasNetworkStoredResource) F3=(:FuelChamberFuel) pa3=pa2 fa3=fa2
P4=(:GasNetworkStoredResource) F4=(:FuelChamberFuel) pa2=pa1 fa2=fa1
P5=(:GasNetworkStoredResource) F5=(:FuelChamberFuel)
pd1=(P1-P2) pd2=(P2-P3) pd3=(P3-P4) pd4=(P4-P5) pt=(p1+p2+p3+p4+p5)/5
fd1=(F1-F2) fd2=(F2-F3) fd3=(F3-F4) fd4=(F4-F5) ft=(f1+f2+f3+f4+f5)/5
pa1=(pd1+pd2+pd3+pd4)/4 fa1=(fd1+fd2+fd3+fd4)/4
pRate=(pa5+pa4+pa3+pa2+pa1)/5*b pSec=(pt/pRate) pMin=pSec%hs/ms/a*a
fRate=(fa5+fa4+fa3+fa2+fa1)/5*b fSec=(ft/fRate) fMin=fSec%hs/ms/a*a
if(pSec)==0 then pTime=z else pTime=(pSec/hs/a*a)+"h "+pMin+"m" end
if(fSec)==0 then fTime=z else fTime=(fSec/hs/a*a)+"h "+fMin+"m" end
::FuelTimes="\n Fuel:\n "+pTime + "\n Prop:\n "+fTime goto2

// Long average fuel time script
//Created by Goodgu 06/14/2024
