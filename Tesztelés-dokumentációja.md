## A parser tesztelése:
### Statikus tesztelés:

A [sonarlint](https://www.sonarlint.org/) nevű eszközt használtuk, ami rámutatott egy lehetséges memoryleak-re. Ezt javítottuk a `malloc`-`free` páros használatával, ami elüt a kód többi részétől, de enélkül az elemző szerint fent állna a probléma. A [google/syleguide cpplint](https://github.com/cpplint/cpplint ) javaslatait is figyelembe vettük. Ezen két megközelítés néhol ellentmondott egymásnak, ilyenkor a sonarlint javaslata mellett döntöttünk. A feladat megvalósításához elkerülhetetlen warning-ok bennemaradtak. 

### Dinamikus tesztelés:
Dinamikus teszteléshez a [google/AFL](https://github.com/google/AFL)-t használtuk. 
