# regex

## first
- `.` nimporte quel caracteree n.m  = nqm ndm ncm
- `+` une ou plusieur auccurence n+m = nm nnm nnnm
- `*` zero ou plusieur auccurence n*m  = m nm nnm ...
- `?` zero ou une auccurence n?m = nm  our m
- `[]`  de jusqu'a [a-z] =tous les lettre minuscule
- `[^]` negation ;[^0-9] tous sauf chiffres
- `|`  ou ; cat|dog cat or dog 
- `\b` limite de mot \bselect\b == select pas 
- `\s`  space \s+ un ou plusieur space 
- `\d` chiffre \d{3} =123 528 ...
- `\w` lettre chifre il correspondant a [a-zA-Z0-9_]
- `(?i)` case insensitivity (?i) = (?i)select =select Select SELECT ...
- `^` le debut de ligne par exemple ^debut = debutee beb 
- `$` fin du ligne ligne  \fin$  == finfin  lafin ..
- `()` groupe finding (cat|dog) capture cat or dog 
- `{n}` combient de caractere \d{5}  =55555 44444 12345 ...
- `{n,m}` from to \d{2,5} = 12,123,1234,12345

## matching exact caractere 

- use `\` 
  - `\.` pour matcher un point literer 
  - `\(` parentese ...


## exemple pratique pour la detection 

- sql  injection 
  -Union select : `\bUNIONS\sSELCT\b`
- AUTH bypass
  -'\s*(AND|OR)\s*  ' 
