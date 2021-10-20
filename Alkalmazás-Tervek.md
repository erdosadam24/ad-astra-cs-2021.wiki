# Követelmények

## Bevezetés

Az elkészítendő alkalmazás egy online áruház szolgáltatásait fogja megvalósítani, egyedi formátumú tartalmak megosztására és tárolására. A rendszer segítségével a felhasználók CAFF formátumú animált képeket tudnak tárolni és böngészi. Ez a szolgáltatás több rétegű architektúrából fog állni, amelyek hálózati kommunikációval dolgozzák fel a kéréseket. A rendszertől elvért általános felhasználói követelményeket a következő fejezetben lesz kifejtve.

## Funkcionális Követelmények

Alapvető elvárás az ilyen jellegű rendszerektől, hogy a felhasználók képesek legyenek fiókot létrehozni és kezelni, továbbá, hogy az adminisztrátori felhasználók moderálhassák a tartalmakat. Ezek és a további elvárt felhasználói fiókhoz tartozó funkcionalitások a következőek:

* A felhasználó regisztrálhasson 
* A regisztrált felhasználók azonosíthassák magukat (bejelentkezés)
* Bejelentkezett felhasználó tudjon file-t megosztani és adatot módosítani
* Adminisztrátori joggal lehessen nem adminisztrátori fiókot törölni
* Adminisztrátori joggal lehessen a feltöltött fájlokhoz tartozó adatokat módosítani, moderálni

Elképzelhető lenne egy root felhasználó is, aki az adminisztrátori fiókokat ki tudja jelölni, viszont az alkalmazás implementációja során a biztoság kritikus funkciókra fogunk koncentrálni. Egy további szint bevezetése újabb lehetőséget kínálna a támadóknak, így az adminisztrátori fiókok kezelését nem vezetjük ki a felhasználói interface-re.

<p align = "center">
<img src = "https://user-images.githubusercontent.com/61977074/137365417-cef77eba-feaa-48ec-834b-2f51ec57e92d.png">
</p>
<p align = "center">
1. Felhasználói Fiókok Kezelése
</p>

A szolgáltatás elsődleges célja a felhasználók számára lehetőséget biztosítani az animált tartalmak megosztására és böngészésére. Az alkalmazás publikus tartalmak megosztására szolgál, a feltöltött tartalmak publikus formában lesznek elérhetőek és bármely felhasználó megtekintheti ezeket. Megosztással kapcsolatos elvárások és funkcionalitások:

* CAFF formátumú file feltöltése
* CAFF formátumú file letöltése
* A feltöltött file-ok böngészése file név alapján
* Feltöltött file-hoz megjegyzés csatolása

<p align = "center">
<img src = "https://user-images.githubusercontent.com/61977074/137365502-2fa53f6b-8ffe-4611-84c9-0636574506b7.png">
</p>
<p align = "center">
2. File Kezelése
</p>

## Módszertan

A félév során ezt rendszert tervezzük meg és implementáljuk a biztonság kritikus szempontok kiemelt figyelembe vételével. Számos ilyen jellegű rendszer létezik már, amelyek csak az extra funkcionalitásokban különböznek, viszont az alapvető rendszer számos lehetőséget kínál a támadók számára, így már a tervezési fázisban is biztonság kritikus megközelítést alakamazunk. Az UML diagrammok az UMLsec kiterjesztését használják, illetve a biztonsági követelményeket a következő fejezetekben threat modelling-el egészítjük ki. Továbbá alkalmazni fogunk funkcionális és biztonsági tesztelést is.

# Threat, Risk, Vulnerability Analysis

A threat assessment során meg kell határozni az asseteket, amelyekre biztonsági szempontból kiemelt figyelemmel kell lenni, illetve az assetekre leselkedő veszélyeket.

## Assetek meghatározása

Az assetek meghatározása a use-case-ek elemzésével történik. Három típusa van: fizikai, emberi és logikai.

Jelenlegi rendszerünkben a következő asseteket lehet felsorolni:

- Felhasználó (böngésző)
- Adminisztrátor (böngésző)
- Webszerver (a webes felület miatt)
- Authentikációs komponenes (a belépéshez)
- Felhasználó adatok (adatbázisban)
- Felhasználó adatkezelő (az adatok lekérése az adatbázisból)
- CAFF fájlok (adatbázisban)
- CAFF feldolgozó
- Hozzáférés-védelmi komponens (a különböző felhasználói jogosultságok miatt)

<p align="center">
    <img src="https://user-images.githubusercontent.com/47665647/137790564-8f26a660-3ad4-4dcf-8796-789d03944b81.png"/>
</p>
<p align = "center">
3. Adatfolyam diagram
</p>

## Támadó modell kidolgozása

Az assetekkel kapcsolatos potenciális veszélyforrások meghatározásához a STRIDE keretrendszer nyújt segítséget.

A STRIDE keretrendszer elemei:

- Megszemélyesítés (spoofing)
- Hamisítás (tampering)
- Tevékenységek letagadása (repudiation)
- Információ szivárgás (information disclosure)
- Szolgáltatás-megtagadás (denial of service)
- Jogosultsági szint emelése (elevation of privilege)

## Abuse case-ek

A STRIDE keretrendszer segítségével például a következő támadási szcenáriókat állapíthatjuk meg:

- CAFF fájl feltöltése/letöltése, megjegyzés hozzáfűzése belépés nélkül
- Más felhasználó megszemélyesítése (spoofing)
- Interneten keresztül érkező csomagok manipulálása (tampering)
- Adminisztátori jogok nélkül felhasználó törlése (elevation of privilage)
- REST üzenetek elkapása és az adatok megszerzése (information disclosure)
- Teljes rendszer szándékos túlterhelése (denial of service)
- Fájlok, felhasználók törlése, majd ennek letagadása (repudiation)

## Biztonsági követelmények

A rendszer biztonsági szempontból több követelménynek is eleget kell, hogy tegyen, annak érdekében, hogy az esetleges támadók sikertelenek legyenek. Ezeket a követelményeket hat kategóriába csoportosíthatjuk (CIA és AAA):

- Bizalmasság (confidentiality)
    - A feltöltött fájlok publikusak, azokra bárki rákereshet
- Integritás (integrity)
    - Felhasználói fiókot csak adminisztrátorok törölhetnek
- Elérhetőség (availability)
    - Fájlok fel- és letöltése mindenki számára időtől függetlenül lehetséges
- Authentikáció (authentication)
    - Bárki regisztrájhatja magát a rendszerbe
    - A fájlok feltöltése, letöltése, azokhoz megjegyzés fűzése regisztrációhoz kötött
- Authorizáció (authorization)
    - Felhasználói, illetve adminisztrátori szerepkörök
- Auditálás (auditing)
    - A felhasználók (ideértve az adminisztrátorokat is) tevékenységét naplózni kell

## Biztonsági mechanizmusok

Ahhoz, hogy a különböző biztonsági követelmények eleget lehessen tenni, biztonsági mechanizmusokat kell alkalmazni. Ezen mechanizmusok meghatározhatók a biztonsági követelmények és az abuce-case-ek vizsgálatával.

- Jelszó alapú authentikáció
- Szerep alapú authorizáció (mit tehet meg egy felhasználó és mit csak az adminisztrátor)
- Minden tevékenység naplózása (adminisztrátorok elszámolhatóságához kifejezetten fontos)
- Bejelentkezési adatok biztonságos tárolása és titkosítása
- Jelszó policy (a jelszóval szemben támasztott elvárások meghatározása a biztonság növelésének érdekében, pl. jelszó hossza, tartalmazzon számot és/vagy speciális karaktert, milyen sűrűn kell megváltoztatni stb.)
- Interneten keresztül utazó üzenetek titkosítása

# Tervek

## Architektúra

A rendszer architektúrális szempontból két fő részből fog állni:

* szerver alkalmazás ami REST Api felületet nyújt a műveletek elvégzésére
* Webalkalmazás ami felhasználói felületet nyújt

A felhasználók a webalkalmazás segítségével fognak interakcióba lépni a rendszerrel, ahol bejelentkezés után böngészhetnek a képek között, le és feltölthetnek képeket illetve megjegyzéseket fűzhetnek hozzájuk. A Kliens és a szerver között a kommunikáció REST Api interfész segítszégével Https kérések és válaszok formájában valósul meg. A szerver a beérkezett http kéréseket feldolgozza, végrehajtja a megfelelő műveletet és elküldi a választ a kliensnek.

## Komponens diagram

<p align = "center">
<img src = "https://user-images.githubusercontent.com/47785533/137976728-6d539430-6ee9-4c17-bf55-6baf297316f6.png">
</p>
<p align = "center">
4. Komponens Diagram
</p>

## Komponensek leírása

### User Manager

Felhasználók regisztrációját, bejelentkezését, azonosítását és kijelentkezését megvalósító réteg, feladata hogy a felhasználók állapotát karbantartsa a rendszerben. 

### File Manager

A CAFF fájlokkal kapcsolatos műveleteket végző komponens. A fájlok feltöltésének, letöltésének, megjegyzések hozzáadásának és fájlok törlésének logikáját valósítja meg. Amikor olyan kérés érkezik hozzá amit csak azonosított felhasználó végezhet el, a User Managerhez fordul és a felhasználó azonosítását kéri.

### CAFF Processor

CAFF fájlok feldolgozásáért felelős réteg, Feladata hogy a CAFF fájlokból a felhasználói felületen megjelenítésre alkalmas adatot állítson elő. C++ nyelven írodott komponens.

### Data Access Layer

Az adatelérés konkrét módját el absztraháló réteg. Feladata hogy a felhasználó kezeléssel és a CAFF fájlokkal kapcsolatos adatbázis műveleteket elvégezze. Tartalmazza az adatbázist magát is.


## Szekvencia diagram

### Vizsgált use-case-k

#### Regisztráció 
Szereplők: 
1. User Manager
2. Data Access Layer

Esetek:
* létező felhasználó -> kérés elutásítása
* nem létező felhasználó és biztonságos jelszó -> kérés elfogadása + felhasználó létrehozása
* nem létező felhasználó és nem biztonságos jelszó -> kérés elutasítása
<p align = "center">
<img src = "https://user-images.githubusercontent.com/47665647/138176541-67514107-136b-4a6f-ad50-ee2a32002563.png">
</p>
<p align = "center">
5. Regisztáció Szekvencia Diagram
</p>

#### Bejelentkezés
Szereplők: 
1. User Manager
2. Data Access Layer

Esetek:
* létező felhasználó jó jelszó -> kérés elfogadása
* létező felhasználó rossz jelszó -> kérés elfogadása
* nem létező felhasználó -> kérés elutásítása
<p align = "center">
<img src = "https://user-images.githubusercontent.com/47665647/138176544-75908f02-53b6-4284-ba4d-03772bcae406.png">
</p>
<p align = "center">
6. Bejelentkezés Szekvencia Diagram
</p>

#### Fájl keresése 
Szereplők:
1. File Manager
2. Data Access Layer
3. CAFF Processor

<p align = "center">
<img src = "https://user-images.githubusercontent.com/47665647/138176546-9ba0373b-6b74-422a-9d50-0abb5d439208.png">
</p>
<p align = "center">
7. Fájl keresése Szekvencia Diagram
</p>

#### Fájl feltölése
Szereplők: 
1. User Manager
2. File Manager
3. Data Access Layer

Esetek:
* jogosult felhasználó megfelelő formátum -> kérés elfogadása
* jogosult felhasználó nem megfelelő formátum -> kérés elfogadása
* nem jogosult felhasználó -> kérés elutásítása
<p align = "center">
<img src = "https://user-images.githubusercontent.com/47665647/138176547-eed1c3e6-bc83-4cf6-8fef-9fb662fe041e.png">
</p>
<p align = "center">
8. Fájl feltöltése Szekvencia Diagram
</p>

#### Fájl letöltése, hozzászólás hozzáfűzése, fiók törlése adminisztrátor által
Szereplők: 
1. User Manager
2. File Manager
3. Data Access Layer

Esetek:
* jogosult felhasználói kérés -> kérés elfogadása
* nem jogosult felhasználói kérés -> kérés elfogadása
<p align = "center">
<img src = "https://user-images.githubusercontent.com/47665647/138176550-0a4fa4b3-1160-4cc9-b784-643a36fe2c52.png">
</p>
<p align = "center">
9. Fájl feltöltése Szekvencia Diagram
</p>

# Tesztelés

Az tesztelési célja, hogy sérülékenységet találjunk a rendszerben, illetve hogy meggyőződjünk arról, hogy azok a pozitív és negatív követelmények, amiket eredetileg szerettünk volna, hogy a rendszerünkben teljesüljenek, biztosan a teljesülnek-e az implementáció végére.

## Funkcionális tesztelés
A funkcionális tesztelést integrációs teszttel fogjuk végezni. Az alábbi funkciókat fogjuk ellenőrizni: 
* felhasználó tud regisztrálni
* felhasználó regisztráció után be tud jelentkezni
* egy bejelentkezett felhasználó tud file-t feltölteni
* egy bejelentkezett felhasználó tud adatot módosítani
* egy bejelentkezett felhasználó tud file-t letölteni
* adminisztrátor tud nem adminisztrátor fiókot törölni
* adminisztrátor tudja a fájlokat módosítani
* adminisztrátor tudja a fájlokat törölni

## Biztonsági tesztelés
### Coding standard
Az alkalmazásunk backedje C++, frontendje pedig Angular-ban lesz elkészítve.

A C++ nyelven írt részhez ezt a a coding guide-ot fogjuk követni: https://google.github.io/styleguide/cppguide.html

Az Angular kódunkhoz pedig ezt a coding guide-ot: https://angular.io/guide/styleguide

### Statikus elemzés
A statikus elemzés célja az, hogy a kódban leírt instrukciókat értlemezzük annak végrehajtása nélkül, ezáltal megbizonyosodjunk róla, hogy betartjuk a választott coding standard-et. Ennek az elemzésnek az egyik módja a Code Review, amit lehet manuálisan és automatikusan is végrehajtani. A manuális végrehajtás előnye az emberi kreativitás, míg az automatikus végrehajtás csak olyan hibákat ismer fel, amik előre definiálva lettek, viszont azt biztosan felismeri, míg az a manuális végrehajtásnál jelentős tényező lehet az emberi fáradtság. Emiatt a statikus elemzést manuálisan és automatikusan is végre fogjuk hajtani.

A backend kódjának automatikus elemzéséhez az alábbi eszközt fogjuk használni: https://google.github.io/styleguide/cppguide.html

A frontend-hez pedig ezt az automata statikus elemzőt fogjuk használni: https://www.npmjs.com/package/codelyzer

### Dinamikus elemzés
A natív CAFF parser-ünket nem csak statikusan, hanem dinamikusan is fogjuk tesztelni. A dinamikus elemzés célja, hogy az alkalmazás futtatása közben találjunk hibákat, itt a statikus elemzéssel ellentétben el tudunk érni futás idejű információkat. A dinamikus elemzés előnye, hogy nincs false positive eredmény, hiszen azok a hibák, amik futás közben keletkeznek, azok biztosan léteznek. A dinamukus tesztelés egyik módja a fuzzolás, ahol az alkalmazást véletlenszerű bemenetekkel bombázzuk, az alkalmazásunk tesztelésénél ezt a módszert fogjuk használni.

Ehhez az afl parser tool-t fogjuk használni. Ez úgy működik, hogy a parsolás folyamatát ciklusokra osztja, majd minden ciklust módosítja és azzal futtatja tovább az alkalmazást. Az első ciklushoz meg kell adni működő bemenetet. A dinamikus elemzés végére meg fogjuk tudni, hogy hány db crash-t és hány db timeout-ot sikerült elérni a tesztelés alatt, illetve megadja, hogy pontosan milyen bemenetekre nem működött az alkalmazás.

# Feladatosítás

Az alkalmazás tervek megvalósítását feladatkörökre bontottuk, amelyet az alábbi táblázat szerinti felelősök készítettek el. Az elkészült fejezeteket a csapat összes tagja ellenőrizte. Az egyszerű szerkesztés érdekében (konkurens-en is lehessen dolgozni) az 5 szétválasztott fejezetet külön wiki oldalakon valósítottuk meg, amelyet végül az Alkalmazás Tervek oldalra másoltunk.

| Csapat Tag | Szerep |
| :--- | :---: |
| Nagy Benedek | Requirements |
| Erdős Ádám | Threat, Risk, Vulnerability Analysis |
| Fehérvári Attila Dávid | Design |
| Csuha Júlia Borbála | Design - Sequence Diagram |
| Hartung Éva | Testing |
