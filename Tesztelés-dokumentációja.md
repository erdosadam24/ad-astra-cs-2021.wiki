# A parser tesztelése
## Statikus tesztelés
### Sonarlint
A [sonarlint](https://www.sonarlint.org/) nevű eszközt használtuk, ami rámutatott egy lehetséges memoryleak-re. Ezt javítottuk a `malloc`-`free` páros használatával, ami elüt a kód többi részétől, de enélkül az elemző szerint fent állna a probléma. A [google/syleguide cpplint](https://github.com/cpplint/cpplint ) javaslatait is figyelembe vettük. Ezen két megközelítés néhol ellentmondott egymásnak, ilyenkor a sonarlint javaslata mellett döntöttünk. A feladat megvalósításához elkerülhetetlen warning-ok bennemaradtak. 
### Ghidra
A [ghidra](https://github.com/NationalSecurityAgency/ghidra) egy NSA által fejlesztett reverse engineering tool. Ezzel is megvizsgáltuk a kódunkat, de ezt inkább csak a dolog érdekessége miatt.
![ghidra](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/ghidra4.png)

## Dinamikus tesztelés
### American Fuzzy Lop
Dinamikus teszteléshez a [google/AFL](https://github.com/google/AFL)-t használtuk. A test_tools/afl mappában megtalálható a `afl_run.sh` nevű srcipt amit a futtáshoz használtunk. Mivel a bemeneti file-ok túl nagyok voltak, ezért nem a gyakorlathoz kiadott VM-en előre telepített afl-et használtuk, hanem újra letöltöttük és a config.h file módosításával beállítottuk hogy megfelelően fusson. 
Az első futás során több hibát is találtunk.

![elso](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/afl_first.png)

A hibák nagy része a `main.cpp`-ből kifelejtett try catch block miatt volt. Ezt követően újra lefuttatuk, és már csak 3 új hibát talált, amihez az alábbi ellenőrzéseket írtuk bele a Caff parser-be:
* Ellenőrizzük, hogy a fájl létrehozójának a neve nem hosszabb, mint a Caff block hossza
* Ellenőrizzük, hogy nem több pixelt próbálunk-e beolvasni, mint a Caff block hossza
* Ellenőrizzük, hogy nem hosszabb tag-et próbálunk-e beolvasni, mint a Caff block hossza

Ezeket javítottuk, és utána végül már nem adott hibát. 

![utolso](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/afl_final2.png)

### Valgrind
A [valgrind](https://valgrind.org/) nevű eszköz segítségével is végeztünk dinamikus tesztelést. Ezt szintén a gyakorlathoz kiadott VM-en futtattuk, a test_tools/valgrind nevű mappában található `run_valgrind.sh` script segítésével amit ehhez állítottunk össze. Ebben beállítottuk hogy a logokat a test_tools/valgrind/log mappába generálja. Néhány futtatásunk eredménye is ott található. Az első futása során 11 hibát talált, ezek leginkább a c++-ban használható `new` kulcsszó használata miatt következett be, hiszen ezen memóriafoglalást nem követte a memória-felszabadítás.