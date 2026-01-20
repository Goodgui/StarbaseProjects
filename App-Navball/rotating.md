H="#" O="O"
a=:aL+H+:aR b=:bL+H+:bM+H+:bR c=:cL+H+:LL+H+:cML+O+:cMR+H+:RR+H+:cR
s=::3+a+::2+b+::1+a+::3+c+::3+a+::1+b+::2+a :L=3 :H=218 :txt=s goto19

// part a forward
:aL="            " :aR="            " goto:N
:aL="             " :aR="           " goto:N
:aL="              " :aR="          " goto:N
:aL="               " :aR="         " goto:N
:aL="                " :aR="        " goto:N
:aL="                 " :aR="       " goto:N
:aL="                  " :aR="      " goto:N
:aL="                   " :aR="     " goto:N
:aL="                    " :aR="    " goto:N
:aL="                     " :aR="   " goto:N

:bL="      " :bM="           " :bR="      " goto:N
:bL="        " :bM="         " :bR="      " goto:N
:bL="          " :bM="        " :bR="     " goto:N
:bL="           " :bM="       " :bR="     " goto:N
:bL="             " :bM="      " :bR="    " goto:N
:bL="              " :bM="     " :bR="    " goto:N
:bL="                " :bM="    " :bR="   " goto:N
:bL="                 " :bM="   " :bR="   " goto:N
:bL="                   " :bM="  " :bR="  " goto:N
:bL="                    " :bM="  " :bR=" " goto:N

:cL="   " :LL="    " :cML="   " :cMR="   " :RR="    " :cR="   " goto:N
:cL="     " :LL="   " :cML="    " :cMR="  " :RR="   " :cR="   " goto:N
:cL="       " :LL="  " :cML="   " :cMR="  " :RR="   " :cR="   " goto:N
:cL="         " :LL=" " :cML="   " :cMR="  " :RR="  " :cR="   " goto:N
:cL="            " :LL="" :cML="    " :cMR=" " :RR=" " :cR="  " goto:N
:cL="              " :LL="" :cML="   " :cMR=" " :RR="" :cR="  " goto:N
:cL="               " :LL="" :cML="   " :cMR=" " :RR="" :cR=" " goto:N
:cL="                " :LL="" :cML="   " :cMR="" :RR="" :cR=" " goto:N
:cL="                 " :LL="" :cML="  " :cMR="" :RR="" :cR=" " goto:N
:cL="                  " :LL="" :cML=" " :cMR="" :RR="" :cR=" " goto:N

:a1=a :a1=a :a1=a :a1=a :a1=a :a1=a :a1=a :a1=a :a1=a :a1=a :a1=a