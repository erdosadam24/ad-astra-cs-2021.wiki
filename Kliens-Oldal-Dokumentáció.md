# Bevezetés

Az elkészítendő alkalmazás egy online áruház szolgáltatásait fogja megvalósítani, egyedi formátumú tartalmak megosztására és tárolására. A rendszer segítségével a felhasználók CAFF formátumú animált képeket tudnak tárolni és böngészi. Ez a szolgáltatás több rétegű architektúrából fog állni, amelyek hálózati kommunikációval dolgozzák fel a kéréseket. A rendszertől elvért általános felhasználói követelményeket a következő fejezetben lesz kifejtve.

CAFF fájlformátum
* Tömörítés nélküli animációformátum
* CIFF képek tárolására alkalmas
* Az animációhoz tartozó metaadatokat tárolja
* Példa fájlok a teszteléshez

CIFF fájlformátum
* Tömörítés nélküli képformátum
* Pixel informácikat tartalmaz
* A képhez tartozó metaadatokat tárolja

##  A kliens oldallal szemben elvárt követelménye

Funkcionalitás
* Authentikációs és authorizációs funkciók
    * A felhasználó regisztrálhasson
    * A regisztrált felhasználók azonosíthassák magukat (bejelentkezés)
    * Bejelentkezett felhasználó tudjon file-t megosztani és adatot módosítani
    * Adminisztrátori joggal lehessen nem adminisztrátori fiókot törölni
    * Adminisztrátori joggal lehessen a feltöltött fájlokhoz tartozó adatokat módosítani, moderálni
* Alapvető funkciók
    * CAFF formátumú file feltöltése
    * CAFF formátumú file letöltése
    * A feltöltött file-ok böngészése file név alapján
    * Feltöltött file-hoz megjegyzés csatolása

# Megvalósítás

A projekt kliens oldali felületét az Angular keretrendszerrel valósítottuk meg. Ez egy modern SPA alapú keretrendszer, amely támogatja a legújabb tervezési mintákat és eszközöket. Az kliens oldali alkalamzást a Node.js szerver segítségével futatjuk, amelyet a szerver oldali keretrendszer automatikusan indít a rendszer indulásakor. 

Egy Angular alkalamzás több részre / komponenesre osztható. A több rétegű felépítés segíti a hibák detektálását és javítását. Másik nagy előnye, hogy támogatja a TypeScript alapú fejlesztést, amely a tipusos felépítésének köszönhetően megoldást kínál a statikus tipus eltéréseket.

Az alkalmazás több részre osztható, ezek a részek közül három kiemelt fontosággal bír:
* Komponensek (Components)
* Szolgáltatások (Services)

A további nem részletezett komponensek
* Routing
* Model (Model or DTO)

## Komponensek


## Szolgáltatások