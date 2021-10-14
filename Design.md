# Design

## Architektúra

A rendszer architektúrális szempontból két fő részből fog állni:

* ASP.NET Core REST API mint szerver
* Angualr webalkalmazás mint kliens

A felhasználók Az angular webalkalmazás segítségével fognak interakcióba lépni a rendszerrel, ahol bejelentkezés után böngészhetnek a képek között, le és feltölthetnek képeket illetve megjegyzéseket fűzhetnek hozzájuk. A Kliens és a szerver között a kommunikáció REST Api interfész segítszégével Https kommunikáció formájában valósul meg. A szerver a beérkezett http kéréseket feldolgozza, végrehajtja a megfelelő műveletet és elküldi a választ a kliensnek.

## Komponens diagram

<p align = "center">
<img src = "ComponentDiagram.png">
</p>
<p align = "center">
1. Komponens Diagram
</p>

## Komponensek leírása

### Frontend

Angular webalkalmazás ami a felhasználói felületet biztosít

#### Presentation Layer

A felületet leíró HTML és CSS fájlok ezek határozzák meg a felület kinézetét

#### Services

A felhasználói felülettel történő interakciókat kezeli, meghívja az epi kliens megfeleő függvényeit és lekezeli azok válaszait

#### API Client

A szerver Rest API végpontjait reprezentálja az angular alkalmazás számára. API végpontonként egy-egy függvényt tartalmaz aminek meghívásakor elindul a http kérés a megfelelő API végpont felé majd a függvény visszatér a szerver válaszával.

### Backend

ASP.NET Core REST API alkalmazás ami az angualr kliens Rest APi hívásait feldogozza 

#### API Controller

A Rest API végpontokat reprezentáló függvéyneket tartalmazza (végpontonként egy-egy függvény). AMikor egy végpontot meghívnak a neki megfelelő Controller függvény elindul, meghívja a szükséges Üzleti logikai réteg beli függvényeket majd visszatér az eredménnyel ami elküldésre kelrül a kliens felé.

#### User Manager

Felhasználók registrálációját, bejelentkezését és kijelentkezését megvalósító réteg, feladata hogy a felhasználók állípotát karbantartsa a rendszerben

#### Business Logic

Minden egyéb nem felhasználó kezeléssel kapcsolatos művelet logikai megvalósításáért felelős osztályok öszessége

#### CAFF Processor

CAFF fájlok feldolgozásáért felelős réteg, a szerveren található CAFF fájlokat konkrét feldolgozásának logikáját tartalmazza. C++ nyelven írodott komponens

#### Data Access Layer

Az adatelérés konkrét módját el absztraháló réteg feladata hogy a felhasználó kezeléssel kapcsolatos adatbázis műveleteket és a CAFF fájlokkal kapcsolatos CAFF Processor műveleteket elvégezze.