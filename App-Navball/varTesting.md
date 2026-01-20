:h1=0 :h2=150 :h3=240 :s1=25 :s2=25 :s3=25 :t2="" :t3=""
:t1=:v1+:w1+:v2+:w2+:v3+:w3+:v4+:w4+:v5

// version 1
b=4 :a=10^b-"1"
:a-- :c="1" :a-- :c="2" :a-- :c="3" :a-- :c="4" :a-- :c="5" goto4
goto3
goto4

// version 2
t="1" u="2" v="3" w="4" x="5" y="6"
:c="1" :a--:c="2" :a--:c="3" :a--:c="4" :a--:c="5" goto3
:a=10^:b-"10" goto2
goto4

// version 3
d="10" s="1" t="2" u="3" v="4" w="5" x="6" y="7" z="8"
a=10^:b-d :c=s a--:c=t a--:c=u a--:c=v a--:c=w a--:c=x a--:c=y a--:c=z
goto2