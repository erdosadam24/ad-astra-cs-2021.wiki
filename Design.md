# Design

## Architektúra

A rendszer architektúrális szempontból két fő részből fog állni:

* szerver alkalmazás ami REST Api felületet nyújt a műveletek elvégzésére
* Webalkalmazás ami felhasználói felületet nyújt

A felhasználók a webalkalmazás segítségével fognak interakcióba lépni a rendszerrel, ahol bejelentkezés után böngészhetnek a képek között, le és feltölthetnek képeket illetve megjegyzéseket fűzhetnek hozzájuk. A Kliens és a szerver között a kommunikáció REST Api interfész segítszégével Https kérések és válaszok formájában valósul meg. A szerver a beérkezett http kéréseket feldolgozza, végrehajtja a megfelelő műveletet és elküldi a választ a kliensnek.

## Komponens diagram

<p align = "center">
<img src = "ComponentDiagramV2.png">
</p>
<p align = "center">
1. Komponens Diagram
</p>

## Komponensek leírása

### User Manager

Felhasználók regisztrációját, bejelentkezését, azonosítását és kijelentkezését megvalósító réteg, feladata hogy a felhasználók állapotát karbantartsa a rendszerben. 

### File Manager

A CAFF fájlokkal kapcsolatos múveleteket végző komponens. A fájlok feltöltésének, letöltésének, megjegyzések hozzáadásának és fájlok törlésének logikáját valósítja meg. Amikor olyan kérés érkezik hozzá amit csak azonosított felhasználó végezhet el, a User Managerhez fordul és a felhasználó azonosítását kéri.

### CAFF Processor

CAFF fájlok feldolgozásáért felelős réteg, Feladata hogy a CAFF fájlokból a felhasználói felületen megjelenítésre alkalmas adatot állítson elő. C++ nyelven írodott komponens.

### Data Access Layer

Az adatelérés konkrét módját el absztraháló réteg. Feladata hogy a felhasználó kezeléssel és a CAFF fájlokkal kapcsolatos adatbázis műveleteket elvégezze. Tartalmazza az adatbázist magát is.