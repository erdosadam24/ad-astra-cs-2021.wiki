# Tervezési Fázis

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

| ![account-managment drawio](https://user-images.githubusercontent.com/61977074/137314923-96adeae2-b7bd-4418-8332-d5bbea736410.png) | 
|:--:| 
| *1. Felhasználói Fiókok Kezelése* |

<p align = "center">
<img src = "https://user-images.githubusercontent.com/61977074/137314923-96adeae2-b7bd-4418-8332-d5bbea736410.png">
</p>
<p align = "center">
1. Felhasználói Fiókok Kezelése
</p>

A szolgáltatás elsődleges célja a felhasználók számára lehetőséget biztosítani az animált tartalmak megosztására és böngészésére. Az alkalmazás publikus tartalmak megosztására szolgál, a feltöltött tartalmak publikus formában lesznek elérhetőek és bármely felhasználó megtekintheti ezeket. Megosztással kapcsolatos elvárások és funkcionalitások:

* CAFF formátumú file feltöltése
* CAFF formátumú file letöltése
* A feltöltött file-ok böngészése file név alapján
* Feltöltött file-hoz megjegyzés csatolása



| ![file-sharing drawio](https://user-images.githubusercontent.com/61977074/137315043-a180ea38-31f5-4df5-8a21-376b20888f65.png) | 
|:--:| 
| *2. File Kezelése* |

## Módszertan

A félév során ezt rendszert tervezzük meg és implementáljuk a biztonság kritikus szempontok kiemelt figyelembe vételével. Számos ilyen jellegű rendszer létezik már, amelyek csak az extra funkcionalitásokban különböznek, viszont az alapvető rendszer számos lehetőséget kínál a támadók számára, így már a tervezési fázisban is biztonság kritikus megközelítést alakamazunk. Az UML diagrammok az UMLsec kiterjesztését használják, illetve a biztonsági követelményeket a következő fejezetekben threat modelling-el egészítjük ki. Továbbá alkalmazni fogunk funkcionális és biztonsági tesztelést is.
