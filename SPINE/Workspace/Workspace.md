    Layer
  1    2    3
| h1 | h2 | h3 - Hue
| s1 | s2 | s3 - Scale
| t1 | t2 | t3 - Text

// padding example
m="        " m+=m+m+m m+=m m+=m+m+m m+=m+m+m :m=m+m+m+m
m=:m-"      "
:out="|"+m+:spd+m-m+"|" goto3


// ---------------------------
         Layers
    1       2       3   - # is app page number
| :h1i# | :h2i# | :h3i# - Hue Input
| :s1i# | :s2i# | :s3i# - Scale Input
| :t1i# | :t2i# | :t3i# - Text Input

// Variables to store cached data /\
// variables to store currently printing data \/

| :h1   | :h2   | :h3   - Hue Output
| :s1   | :s2   | :s3   - Scale Output
| :t1   | :t2   | :t3   - Text Output

      buttons
| :B1 | :B2 | :B3 |
| :B4 | :B5 | :B6 |
| :B7 | :B8 | :B9 |


:P // print
:L // layer out
:S // Scale Out
:H // hue

:S=:s3 :L=3 :H=:h3 :P=:t3 :L=1 :S=:s1 :H=:h1 :P=:t1 goto++::%z+1
:L=2 :S=:s2 :H=:h2 :P=:t2 :L=3 :S=:s3 :H=:h3 goto++::%z+1

// relay ":in | :out"
:h1i# | :h1
:h2i# | :h2
:h3i# | :h3
:s1i# | :s1
:s2i# | :s2
:s3i# | :s3
:t1i# | :t1
:t2i# | :t2
:t3i# | :t3

