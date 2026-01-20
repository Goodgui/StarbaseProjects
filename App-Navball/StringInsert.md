::m="<1024Spaces>"

// Rules of YOLOL string manipulation
// 1. Strings are up to 1024 characters long. All remaining characters are cut off.
// 2. String operations are extremely limited. You can only concatenate strings, 
// subtract one string from another, and remove the last character from a string.
// 3. Strings are case-sensitive.

// add set string to "something" if bool is true else set string to ""
:s=("something"+"0"-"something"+:bool)-"0"

a="something" z=0 
:s=a+z-(a+:bool)-z

// generate string of spaces up to 32 while :l<=16
y="    " y+=y+y y+=y+y+y y+=y+y+y ::m=y+y+y+y :l=10
a=""+10^:l :s=::m-(a+::m-a)

// generate string of spaces up to 32 while :l1<=16 :l2<=16
y="        " y+=y+y y+=y+y+y y+=y+y+y ::m=y+y+y+y 
a=""+10^:l1+10^:l2 :s=::m-(a+::m-a)                      //:l1-- :l2--

// generate string of spaces up to 600
b=10 a=::1 b=::2 c=::3 d=::4 e=::5 f=e+e g=e+e+e h=e+e+e+e
IF:yy==1  THEN:s+=::1   ENDIF:yy==2  THEN:s+=::2   end goto++::%b+:n/2
IF:yy==3  THEN:s+=::3   ENDIF:yy==4  THEN:s+=::4   end goto++::%b+:n/2
IF:yy==5  THEN:s+=::5   ENDIF:yy==6  THEN:s+=a+::1 end goto++::%b+:n/2
IF:yy==7  THEN:s+=a+::2 ENDIF:yy==8  THEN:s+=a+::3 end goto++::%b+:n/2
IF:yy==9  THEN:s+=a+::4 ENDIF:yy==10 THEN:s+=a+::5 end goto++::%b+:n/2
IF:yy==11 THEN:s+=b+::1 ENDIF:yy==12 THEN:s+=b+::2 end goto++::%b+:n/2
IF:yy==13 THEN:s+=b+::3 ENDIF:yy==14 THEN:s+=b+::4 end goto++::%b+:n/2
IF:yy==15 THEN:s+=b+::5 ENDIF:yy==16 THEN:s+=c+::1 end goto++::%b+:n/2
IF:yy==17 THEN:s+=c+::2 ENDIF:yy==18 THEN:s+=c+::3 end goto++::%b+:n/2
IF:yy==19 THEN:s+=c+::4 ENDIF:yy==20 THEN:s+=c+::5 end goto++::%b+:n/2
IF:yy==21 THEN:s+=d+::1 ENDIF:yy==22 THEN:s+=d+::2 end goto++::%b+:n/2
IF:yy==23 THEN:s+=d+::3 ENDIF:yy==24 THEN:s+=d+::4 end goto++::%b+:n/2
IF:yy==25 THEN:s+=d+::5 ENDIF                          goto++::%b+:n/2

// generate string of spaces up to 600 Version2
y= z=0 a=::1+z b=::2+z c=::3+z d=::4+z e=::5 f=e+e+z g=e+f h=e+g e+=z
:ss+=(a+z-a+:ln==1)-z+(b+z-b+:ln==2)-z+(c+z-c+:ln==3)-z goto++::%y
:ss+=(d+z-d+:ln==4)-z+(e+z-e+:ln==5)-z+(f+z-f+:ln==6)-z goto++::%y

// version 3
w=1000 v=16 u=256 t=10
a=:na%v
b=(:na/v)%v
c=(:na/v)/v
x=(10^(a/1e3*1e3))-"1" 
y=(10^(b/1e3*1e3))-"1" y=y+y+y+y y=y+y+y+y
Z=(10^(c/1e3*1e3))-"1" z=z+z+z+z z=z+z+z+z z=z+z+z+z z=z+z+z+z
:Oa = z+x+y

// ----------------------------------------------
w=1000 v=16 u=256 t=10 q="1" b=3 m=::5+::5+::5+::5+::5 m+=m
z=t^(:n/u/w*w)-q z+=z+z+z z+=z+z+z z+=z+z+z :z=z+z+z+z goto++::%b+2
:x=t^(:n%v/w*w)-q y=t^(:n/v%v/w*w)-q y+=y+y+y :y=y+y+y+y goto++::%b+2
a=:z+:x+:y :spaces=m-(a+m-a) goto++::%b+2


w=1000 v=16 u=256 t=10 q="1" b=3 m=::5+::5+::5+::5+::5 m+=m
z=t^(:n/u/w*w)-q z+=z+z+z z+=z+z+z z+=z+z+z :z=z+z+z+z goto++::%b+2
:x=t^(:n%v/w*w)-q y=t^(:n/v%v/w*w)-q y+=y+y+y :y=y+y+y+y goto++::%b+2
:CL=1 a=:z+:x+:y :txt=m-(a+m-a)+"|" goto++::%b+2

// :n = 1024 - length of string
w=1000 v=16 u=256 t=10 q="1" s=4 m=::5+::5+::5+::5+::5 m+=m
z=t^(:Na/u/w*w)-q z+=z+z+z z+=z+z+z z+=z+z+z :za=z+z+z+z goto++::a%s+2
y=t^(:Na/v%v/w*w)-q y+=y+y+y :Ya=y+y+y+y goto++::a%s+2
:Ca=:Za+t^(:Na%v/w*w)-q+:Ya :Da=:Ca+"_" goto++::a%s+2
:ba=:I-(:Ca+:I-:Ca) :aa=(:Da+:I-:Da) :Oa=:aa+:Ea+:ba goto++::a%s+2


// version 4 broken
w=1000 v=16 u=256 t=10 q="1" s=3
z=t^(:Na/u/w*w)-q z+=z+z+z z+=z+z+z z+=z+z+z :za=z+z+z+z goto++::a%s+2
y=t^(:Na/v%v/w*w)-q y+=y+y+y :Ya=y+y+y+y+t^(:Na%v/w*w)-q goto++::a%s+2
:C=1 a=:Za+:Ya b=a+q :Oa=(b+:I-b)+:Ea+(:I-a+:I-a) goto++::a%s+2

// version 4 broken
w=1000 v=16 u=256 t=10 q="1" s=3
z=t^(:Na/u/w*w)-q z+=z+z+z z+=z+z+z z+=z+z+z :za=z+z+z+z goto++::a%s+2
y=t^(:Na/v%v/w*w)-q y+=y+y+y :Ya=y+y+y+y+t^(:Na%v/w*w)-q goto++::a%s+2
:C=1 :a=:Za+:Ya :b=:a+q :Oa=(:b+:I-:b)+:Ea+:I-(:a+:I-:a) goto++::a%s+2

// ---------------- WORKING ----------------
// version 4
w=1000 v=16 u=256 t=10 q="1" s=3
z=t^(:Na/u/w*w)-q z+=z+z+z z+=z+z+z z+=z+z+z :za=z+z+z+z goto++::a%s+2
y=t^(:Na/v%v/w*w)-q y+=y+y+y :Ya=y+y+y+y+t^(:Na%v/w*w)-q goto++::a%s+2
:C=1 a=:Za+:Ya b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto++::a%s+2

// version 4 no LEQ (no 1024-N)
w=1000 u=256 t=10 q="1" s=1024
z=t^((s-:Na)/u/w*w)-q z+=z+z+z z+=z+z+z z+=z+z+z :za=z+z+z+z goto2

w=1000 v=16 t=10 q="1" s=1024
n=(s-:Na) y=t^((n/v)%v/w*w)-q y+=y+y+y :Ya=y+y+y+y+t^(n%v/w*w)-q goto2

:C=1 a=:Za+:Ya b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto1


// version 5 no LEQ (no 1024-N) re-order test 10x10x10
w=1000 v=10 u=v*v t=10 q="1" s=1024
n=s-:Na :Wa=t^(n/u/w*w)-q :Va=t^(n/v%v/w*w)-q :Ua=t^(n%v)-q goto2

z=:Wa z+=z+z+z+z z+=z+z+z+z y=:Va y+=y+y+y+y :Za=z+z+z+z+y+y+:Ua goto1

:C=1 a=:Za b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto1
// ----------------------------------------------

// not working
:C=1 a=:Za+:Ya b=a+" " :Oa=(b+:I-b)+:Ea+(:I-a+:I-a) goto1
:C=1 a=:Za+:Ya :a=:I-(a+:I-a) :b=a+" "+:I-(a+" ") :Oa=:b+:Ea+:a goto1


// version 5 no LEQ (no 1024-N) re-order test (not working)
t=10 s=100 w=1000 r=0.01 q="1" 
n=(s-:Na)/w :Wa=t^(n/s%t*w)-q :Va=t^(n/t%t*w)-q :Ua=t^(n%r*w)-q goto2

z=:Wa+:Wa z+=z+z+z z+=z+z+z :za=z+z+z+z y+=y+y+y :Ya=y+y+y+y+:Ua

w=1000 v=16 t=10 q="1" s=1024
n=(s-:Na)   goto2

:C=1 a=:Za+:Ya b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto1


// version 5 no LEQ (no 1024-N) 9x9x9
w=1000 v=9 u=v*v t=10 q="1" s=1024
z=t^((s-:Na)/u/w*w)-q z+=z+z z+=z+z z+=z+z :za=z+z+z goto2

w=1000 v=9 u=v*v t=10 q="1" s=1024
n=(s-:Na) y=t^((n/v)%v/w*w)-q y+=y+y :Ya=y+y+y+t^(n%v/w*w)-q goto2

:C=1 a=:Za+:Ya b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto1
// working /\

// Version 5 no LEQ (no 1024-N) 10x10x10
w=1000 v=10 u=v*v t=10 q="1" s=1024
z=t^((s-:Na)/u/w*w)-q z+=z+z+z+z z+=z+z+z+z :za=z+z+z+z goto2

w=1000 v=10 u=v*v t=10 q="1" s=1024
n=(s-:Na) y=t^((n/v)%v/w*w)-q y+=y+y+y+y :Ya=y+y+t^(n%v/w*w)-q goto2

:C=1 a=:Za+:Ya b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto1


// version 5 no LEQ re-order test 10x10x10
w=1000 v=10 u=v*v t=10 q="1" s=1024
n=s-:Na :Wa=t^(n/u/w*w)-q :Va=t^(n/v%v/w*w)-q :Ua=t^(n%v)-q goto2

z=:Wa z+=z+z+z+z z+=z+z+z+z y=:Va y+=y+y+y+y :Za=z+z+z+z+y+y+:Ua goto1

:C=1 a=:Za b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto1



// version 6 no LEQ 10x10x10 
w=1000 v=0.01 u=100 t=10 q="1" s=1.024
n=s-:Na/w :Wa=t^(n/u*w)-q :Va=t^(n/t%v*w)-q :Ua=t^(n%v*w)-q goto2

z=:Wa z+=z+z+z+z z+=z+z+z+:Va+:Va :Za=z+z+z+z+z+:Ua goto1

:C=1 a=:Za b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto1



// version 6 no LEQ (no 1024-N) re-order test 10x10x10
w=1000 v=0.01 u=100 t=10 q="1" s=1.024
n=:Na :Wa=t^(n/u*w)-q :Va=t^(n/t%v*w)-q :Ua=t^(n%v*w)-q goto2

z=:Wa z+=z+z+z+z z+=z+z+z+:Va+:Va :Za=z+z+z+z+z+:Ua goto1

:C=1 a=:Za b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto1



// version 6 LEQ (no 1024-N)  A
w=1000 v=0.01 u=100 t=10 q="1" s=3
n=:Na :Ua=t^(n%v*w)-q :Va=t^(n/t%v*w)-q :Wa=t^(n/u*w)-q goto++::a%s+2
z=:Wa z+=z+z+z+z z+=z+z+z+:Va+:Va :Za=z+z+z+z+z+:Ua goto++::a%s+2
:Ca=1 a=:Za b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto++::a%s+2

// version 6 LEQ (no 1024-N)  B
w=1000 v=0.01 u=100 t=10 q="1" s=3
n=:Nb :Ub=t^(n%v*w)-q :Vb=t^(n/t%v*w)-q :Wb=t^(n/u*w)-q goto++::b%s+2
z=:Wb z+=z+z+z+z z+=z+z+z+:Vb+:Vb :Zb=z+z+z+z+z+:Ub goto++::b%s+2
:Cb=1 a=:Zb b=a+" " :Ob=(b+:I-b)+:Eb+(:I-(a+:I-a)) goto++::b%s+2




// version 6.1 LEQ Variable  A
w=1000 v=0.01 u=100 t=10 q="1" s=3 l=1.024
n=l-:Na/w :Wa=t^(n/u*w) :Va=t^(n/t%v*w)-q :Ua=t^(n%v*w) goto++::a%s+2
z=:Wa-q z+=z+z+z+z z+=z+z+z+:Va+:Va :Za=z+z+z+z+z+:Ua-q goto++::a%s+2
i=:i a=:Za b=a+" " :i=(b+I-b)+:Ea+(I-(a+I-a)) goto++::a%s+2

// version 6.1 LEQ Variable  B
w=1000 v=0.01 u=100 t=10 q="1" s=3 l=1.024
n=l-:Nb/w :Wb=t^(n/u*w) :Vb=t^(n/t%v*w)-q :Ub=t^(n%v*w) goto++::b%s+2
z=:Wb-q z+=z+z+z+z z+=z+z+z+:Vb+:Vb :Zb=z+z+z+z+z+:Ub-q goto++::b%s+2
i=:i a=:Zb b=a+" " :i=(b+I-b)+:Eb+(I-(a+I-a)) goto++::b%s+2



// version 6.1 non-LEQ Variable  A
w=1000 v=0.01 u=100 t=10 q="1" s=3 l=1.024
n=l-:Na/w :Wa=t^(n/u*w) :Va=t^(n/t%v*w)-q :Ua=t^(n%v*w) goto2

w=1000 v=0.01 u=100 t=10 q="1" s=3 l=1.024
z=:Wa-q z+=z+z+z+z z+=z+z+z+:Va+:Va :Za=z+z+z+z+z+:Ua-q goto2

a=:Za b=a+" " :Ob=(b+:Oa-b)+:Ea+(:Oa-(a+:Oa-a)) goto++::_%3+1

// version 6.1 non-LEQ Variable  B
w=1000 v=0.01 u=100 t=10 q="1" s=3 l=1.024
n=l-:Nb/w :Wb=t^(n/u*w) :Vb=t^(n/t%v*w)-q :Ub=t^(n%v*w) goto2

w=1000 v=0.01 u=100 t=10 q="1" s=3 l=1.024
z=:Wb-q z+=z+z+z+z z+=z+z+z+:Vb+:Vb :Zb=z+z+z+z+z+:Ub-q goto2

a=:Zb b=a+" " :Oc=(b+:Ob-b)+:Eb+(:Ob-(a+:Ob-a)) goto++::_%3+1

// version 6.1 non-LEQ Variable  C
w=1000 v=0.01 u=100 t=10 q="1" s=3 l=1.024
n=l-:Nc/w :Wc=t^(n/u*w) :Vc=t^(n/t%v*w)-q :Uc=t^(n%v*w) goto2

w=1000 v=0.01 u=100 t=10 q="1" s=3 l=1.024
z=:Wc-q z+=z+z+z+z z+=z+z+z+:Vc+:Vc :Zc=z+z+z+z+z+:Uc-q goto2

a=:Zc b=a+" " :i=(b+:Oc-b)+:Ec+(:Oc-(a+:Oc-a)) goto++::_%3+1


a=:Za b=a+" " :Ob=(b+:Oa-b)+:Ea+(:Oa-(a+:Oa-a)) goto++::_%3+1
a=:Zb b=a+" " :Oc=(b+:Ob-b)+:Eb+(:Ob-(a+:Ob-a)) goto++::_%3+1
a=:Zc b=a+" " :i=(b+:Oc-b)+:Ec+(:Oc-(a+:Oc-a)) goto++::_%3+1

























