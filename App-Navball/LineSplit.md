// goal: create a line in 3 parts. a b and c
// a is either spaces or hashes
// b is the opposite of a (spaces or hashes)
// c is the same as a
// maximum of 25 characters
// need to find the length of each section and write the correct characters

:a // left part global
:b // muddle part global
:c // right right global
:l // line output global
lineNumPreset = 0 // number of characters in the line local

// layer 1 from a to b
// layer 2 before a and after b
// if a = b and line is middle then solid line

if a=b then :l = ""

// conver to base 10 max 10 characters
n=23 a=n%13 b=n-a w=1000 // n = 0 to 25
:i=(10^(a/w*w))-"1"+(10^(b/w*w))-"1"+"                    "
a=:na%v
b=(:na/v)%v
x=(10^(a/w*w))-"1" 
y=(10^(b/w*w))-"1" y=y+y+y+y y=y+y+y+y
:Oa = z+x+y

w=1000 v=10 u=100 t=10 q="1" s=1024
n=(s-:Na) y=t^((n/v)%v/w*w)-q y+=y+y+y+y :Ya=y+y+t^(n%v/w*w)-q goto2

:C=1 a=:Za+:Ya b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto1


// ---------------------------------------------- V2

w=1000 q="1" m=::5+::5+::5+::5+::5 m+=m
a=:n1%13 i1=(10^(a/w*w))-q+(10^((:n1-a)/w*w))-q
b=25-(a/w*w) i2=(10^(b/w*w))-q+(10^((:n1-b)/w*w))-q
:l=1 :i=i1 :l=2 :i=i2 :l=1 goto2 

a=:na%v
b=(:na/v)%v
x=(10^(a/w*w))-"1" 
y=(10^(b/w*w))-"1" y=y+y+y+y y=y+y+y+y
:Oa = z+x+y

w=1000 v=10 u=100 t=10 q="1" s=1024
n=(s-:Na) y=t^((n/v)%v/w*w)-q y+=y+y+y+y :Ya=y+y+t^(n%v/w*w)-q goto2

:C=1 a=:Za+:Ya b=a+" " :Oa=(b+:I-b)+:Ea+(:I-(a+:I-a)) goto1

// ---------------------------------------------- V3

w=1000 q="1" m=::5+::5+::5+::5+::5 m+=m
a=:n1%13 b=:n1-a    i1=(10^(a/w*w))-q   +   (10^(b/w*w))-q



a=:n1%13 i1=(10^(a/w*w))-q+(10^((:n1-a)/w*w))-q ialpha=m-(i1+m-i1)
b=25-(a/w*w) i2=ialpha+(10^(b/w*w))-q+(10^((:n1-b)/w*w))-q
ibeta=m-(i2+m-i2)
:l=1 :i=i1 :l=2 :i=i2 :l=1 goto2


:l=1 :i=i1 :l=2 :i=i2 :l=1 goto2


// cutterString = fillerString + maxLength - fillerString
// finalString = maxLength - cutterString
//
// finalString = maxLength - (fillerString + maxLength - fillerString)
:i=m-(i+m-i)

// ----------------------------------------------

f1 = // 125 chars first character type, maxxed out to 1024
f2 = // 125 chars second character type, maxxed out to 1024
w=1000 q="1" f1 f2
