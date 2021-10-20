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
<img src = "regisztracio.png">
</p>
<p align = "center">
2. Regisztáció Szekvencia Diagram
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
<img src = "bejelentkezes.png">
</p>
<p align = "center">
3. Bejelentkezés Szekvencia Diagram
</p>

#### Fájl keresése 
Szereplők: 
    1. File Manager
    2. Data Access Layer
    3. CAFF Processor
<p align = "center">
<img src = "file_keresese.png">
</p>
<p align = "center">
4. Fájl keresése Szekvencia Diagram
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
<img src = "feltoltes.png">
</p>
<p align = "center">
3. Fájl feltöltése Szekvencia Diagram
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
<img src = "tobbi.png">
</p>
<p align = "center">
3. Fájl feltöltése Szekvencia Diagram
</p>


