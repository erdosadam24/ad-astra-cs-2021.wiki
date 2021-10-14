
Az tesztelési célja, hogy sérülékenységet találjunk a rendszerben, illetve hogy meggyőződjünk arról, hogy azok a pozitív és negatív követelmények, amiket eredetileg szerettünk volna, hogy a rendszerünkben teljesüljenek, biztosan a teljesülnek-e az implementáció végére.

# Funkcionális tesztelés
A funkcionális tesztelést integrációs teszttel fogjuk végezni. Az alábbi funkciókat fogjuk ellenőrizni: 
* felhasználó tud regisztrálni
* felhasználó regisztráció után be tud jelentkezni
* egy bejelentkezett felhasználó tud file-t feltölteni
* egy bejelentkezett felhasználó tud adatot módosítani
* egy bejelentkezett felhasználó tud file-t letölteni
* adminisztrátor tud nem adminisztrátor fiókot törölni
* adminisztrátor tudja a fájlokat módosítani
* adminisztrátor tudja a fájlokat törölni

# Biztonsági tesztelés
## Coding standard
Az alkalmazásunk backedje C++, frontendje pedig Angular-ban lesz elkészítve.

A C++ nyelven írt részhez ezt a a coding guide-ot fogjuk követni: https://google.github.io/styleguide/cppguide.html

Az Angular kódunkhoz pedig ezt a coding guide-ot: https://angular.io/guide/styleguide

## Statikus elemzés
A statikus elemzés célja az, hogy a kódban leírt instrukciókat értlemezzük annak végrehajtása nélkül, ezáltal megbizonyosodjunk róla, hogy betartjuk a választott coding standard-et. Ennek az elemzésnek az egyik módja a Code Review, amit lehet manuálisan és automatikusan is végrehajtani. A manuális végrehajtás előnye az emberi kreativitás, míg az automatikus végrehajtás csak olyan hibákat ismer fel, amik előre definiálva lettek, viszont azt biztosan felismeri, míg az a manuális végrehajtásnál jelentős tényező lehet az emberi fáradtság. Emiatt a statikus elemzést manuálisan és automatikusan is végre fogjuk hajtani.

A backend kódjának automatikus elemzéséhez az alábbi eszközt fogjuk használni: https://google.github.io/styleguide/cppguide.html

A frontend-hez pedig ezt az automata statikus elemzőt fogjuk használni: https://www.npmjs.com/package/codelyzer

## Dinamikus elemzés
A natív CAFF parser-ünket nem csak statikusan, hanem dinamikusan is fogjuk tesztelni. A dinamikus elemzés célja, hogy az alkalmazás futtatása közben találjunk hibákat, itt a statikus elemzéssel ellentétben el tudunk érni futás idejű információkat. A dinamikus elemzés előnye, hogy nincs false positive eredmény, hiszen azok a hibák, amik futás közben keletkeznek, azok biztosan léteznek. A dinamukus tesztelés egyik módja a fuzzolás, ahol az alkalmazást véletlenszerű bemenetekkel bombázzuk, az alkalmazásunk tesztelésénél ezt a módszert fogjuk használni.

Ehhez az afl parser tool-t fogjuk használni. Ez úgy működik, hogy a parsolás folyamatát ciklusokra osztja, majd minden ciklust módosítja és azzal futtatja tovább az alkalmazást. Az első ciklushoz meg kell adni működő bemenetet. A dinamikus elemzés végére meg fogjuk tudni, hogy hány db crash-t és hány db timeout-ot sikerült elérni a tesztelés alatt, illetve megadja, hogy pontosan milyen bemenetekre nem működött az alkalmazás.