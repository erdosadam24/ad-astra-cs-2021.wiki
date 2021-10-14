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

Angualr webalkalmazás ami a felhasználói felületet biztosít

#### Presentation Layer

A felületet leíró HTML és CSS fájlok ezek határozzák meg a felület kinézetét

#### Services

A felhasználói felülettel történő interakciókat kezeli, meghívja az epi kliens megfeleő függvényeit és lekezeli azok válaszait

#### API Client

A szerver Rest API végpontjait reprezentálja az angular alkalmazás számára. API végpontonként egy-egy függvényt tartalmaz aminek meghívásakor elindul a http kérés a megfelelő API végpont felé majd a függvény visszatér a szerver válaszával.

### Backend

ASP.NET Core REST API alkalmazás ami az angualr kliens Rest APi hívásait feldogozza