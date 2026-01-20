x1="part1 -       -       - PAGE2" x2=000 x3=25 
y1="      - part2 -       - PAGE2" y2=100 y3=25
z1="      -       - part3 - PAGE2" z2=200 z3=25

x4="part1 -       -       - PAGE2" x5=050 x6=20 
y4="      - part2 -       - PAGE2" y5=150 y6=20
z4="      -       - part3 - PAGE2" z5=250 z6=20

:a=x2 :b=x3 :c=x1 :d=y2 :e=y3 f=:y1 :g=z2 :i=z3 :j=z1  goto:pageNum+8
:a=x5 :b=x6 :c=x4 :d=y5 :e=y6 f=:y4 :g=z5 :i=z6 :j=z4  goto:pageNum+8

// 125 spaces
:spaces="                                                                                                                             "