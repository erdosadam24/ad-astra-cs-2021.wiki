# Bevezetés

Ez az oldal tartalmazza a projekt implementációs részleteinek dokumentációját. A rendszer három fő alrendszerből áll:
* C++ Caff parser
* ASP.NET Core Rest API szerver alkalmazás
* Angualr webalkalmazás


# Caff parser
A Caff parserünk feladata, hogy egy adott Caff fájlt beolvasa, elemezze és ellenőrizze, hogy megfelelő formátumú-e, majd generáljon egy képet belőle. A parsert C++ nyelven implementáltuk.
## Felépítése
A megvalósításhoz létrehoztunk két osztályt, amik a Ciff és Caff formátumot reprezentálják.
### Caff osztály
A Caff osztályban létrehoztunk `struct`-okat, amik a Caff fájl felépítésének a részeit reprezentálják, ezek a `CaffBlock`, `CaffHeader`, `CaffCredit` és `CaffAnimation` voltak. Az osztálynak van egy konstruktora, egy elérési út alapján megadásával lehet létrhozni egy Caff objektumot. Ezen kívül két publikus függvénye van az osztályunknak, a `parseCaff()`, aminek segítségével el lehet indítani a Caff fájl beolvasását és formátumának ellenőrzését, illetve a `saveAsImage(const char* path, int ciff_number = 0)` amivel a Caff fájlból egy képet tudunk generálni.

Ebben az osztályban ellenőrizzük, hogy megfelelő formátumú Caff elérési utat kaptunk-e meg, és ha nem akkor nem tudjuk elkezdeni a Caff fájl elemzését. Ha sikeresen megkezdtük a Caff fájl elemzését, akkor az alábbi ellenőrzéseket végezzük el:
* A block id tényleg 1, 2 vagy 3
* A header fájl tényleg az első block
* A header magic-ben a CAFF szöveg szerepel
* A header mérete megegyezik a block méretével
* Megfelelő formátumú a Caff fájl létrehozásának a dátuma
* Az animációban szereplő Ciff fájlok header magic szövege CIFF
* Az animációban szereplő Ciff fájlok mérete egyenlő szélesség*magasság*3-mal
* Megfelelő a Ciff fájlok pixel száma
* Ha nincs beolvasva Caff fájl, akkor nem tudunk létrehozni belőle képet
* Ha a Ciff fájl pixel száma 0, akkor nem tudunk létrehozni belőle képet

### Ciff osztály
A könyebb átláthatóság érdekében létrehoztunk egy másik osztályt, ami a Ciff fájt reprezentálja. Itt definiáltuk a `struct`-okat, amik egy Ciff fájl leírásához szükségesek, ezek a `CiffHeader` és a `CiffContent`. A Ciff objektumot egy üres konstruktor segítségével lehet létrehozni.

Az osztálynak egy publikus metódusa van, a  `saveAsImage(const char* path)`, ez felel a tényleges bmp formátummá generálásért. A bmp formátum felépítését az alábbi weboldal alapján implementáltuk: [Bmp file format](https://web.archive.org/web/20080912171714/http://www.fortunecity.com/skyscraper/windows/364/bmpffrmt.html)

Először definiáltuk a `bmpfileheader` illetve a `bmpfileheader`értékeit. A képt magasságát megszoroztuk -1-gyel, mert különben az elkészült kép fejjel lefelé állt volna. Ezt követően definiáltuk a padding-et, hiszen egy bmp fájlnál egy sorban a bájtok száma 4-gyel osztható kell, hogy legyen. Ezek után már csak az volt hátra, hogy megcseréljük a pixel értékeket, hiszen a bmp formátum-nál a szín leírása kék színnel kezdődik, nem rgb szerint. 
Abban az esetben, ha nem megfelelő az elérési út, ahova szeretnénk elmenteni a készült képet, akkor hibaüzenetet kapunk.

### main.cpp
Paraméterként a beolvasni kívánt Caff fájl elérési útját várjuk. Ha nem adunk meg paramétert, akkor hibajelzést kapunk, és nem tudjuk megkezdeni a Caff fájl elemzését. Abban az esetben, ha a paraméter megfelelő, akkor elkezdődhet az elemzés. Ha az elemzés alatt sem kaptunk hibaüzenetet, akkor pedig megkezdjük a kép generálást. 

# Rest API

Az alkalmazás backend-jeként egy ASP.NET Core Rest API szolgál amiylen https üzenetek segítségével kommunikál a frontend-el. A backend feladata kiszolgálni a frontendről jövő http kéréseket, biztosítani az authentikációt és az authorizációt illetve megvalósítania a fájlkezelési műveleteket. A Backend két féle struktúrában tárol eadatokat. Egyrészről használ egy MSSQL adatbázist amiben a felhasználók adatait illetve a fájlokhoz kapcsolódó kommenteket tárolja. Másrészről használ egy fájl rendszert ahol minden felhasználónak van egy mappája amiben az adott felhasználó fájljai találhatóak.

## Struktúra

A backend struktúráját a Visual Studio "ASP.NET Core with Angular" [template](https://docs.microsoft.com/en-us/aspnet/core/client-side/spa/angular?view=aspnetcore-6.0&tabs=visual-studio)-jére építettük. Ez a template alapból tartalmaz egy kiinduló adatbázis struktúrát amely felhasználók tárolására alkalmas, illetve egy [ASP.NET core Identity](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/identity?view=aspnetcore-6.0&tabs=visual-studio)-t használó authentikációs flow-t. A backend fontos része még a fájlrendszer és a parser használata. A szerverre feltöltött fájlokat úgy tároljuk hogy regisztrációkor minden felhasználónak létrehozunk egy mappát és az adott felhasználó által feltöltött fájlokat a hozzá tartozó mappában tároljuk. A caff fájlokból előnézeti kép generálását a Parser végzni, a generált előnézeti képeket szintén a felhasználó mappájában tároljuk. A felhasználói adatokatokat és kommenteket egy MSSQL adatbázisban tároljuk, melynek sémáját az alap Identity sémából kiindulva, azt egy "Comments" táblával kiegészítve alakítottuk ki.

## Adatkezelés

A caff fájlok és előnézeti képek tárolásának feladatát egy `DataService` osztály végzi és az alábbi alábbi műveletekez tartalmazza:
* `public static string UploadFileForUser(string userID, string fileName, byte[] data)` Ez a metódus felel a fájl feltöltéséért, megkeresi a felhasználó mappáját és feltölti oda a caff fájlt. Ezek után meghívja a Parsert ami legenerálja a caff fájlhoz tartozó előnézeti képet. A függvény az újonna feltöltött fájl elérési útjával (vagy null-al ha a parse-olás sikertelen) tér vissza.
* `public static byte[] DownloadFile(string userID, string fileName)` Beolvassa a megadott felhasználó megadott nevű fájl-ját és visszatér vele. Null-al tér vissza ha nem találta vagy nem tudta beolvasni a megadott fájlt
* `public static bool DeleteFile(string userID, string fileName)` Kitörli az adott felhasználó adott nevű fájl-ját, false-al tér vissza ha a megadott fájl nem található
* `public static bool DeleteUserDirectory(string userID)` Kitörli az adott felhasználó mappáját, false-al tér vissza ha nem talál mappát az adott felhasználóhoz
* `public static PagedCaffFiles GetAllFiles(GetAllFilesRequest request)` Visszaadja a fájlrendszerben található összes fájlt egy lapozott listában
* `public static PagedCaffFiles GetUserFiles(string userID, GetAllFilesRequest request)` Visszadja egy adott felhasználó össze fájl-ját egy lapozott listában

A felhasználói adatokat Az ASP.NET Core alap sémájának megfelelően tároljuk egy MSSQL adatbázisban. Az adatbázis Entity Framework segítségével hoztuk létre "Code First" megközelítésben, vagyis a kódban megadott tulajdonságok alapján generáltuk az adatbázist. AZ Identity séma általunk használt táblái:
* Users: A felhasználók alap adatait tartalmazó tábla. Az itt tárolt adatok a felhasználónév, azonosító, email cím, jelszó hash.
* Roles: A felhasználói szerepeköröket tároló tábla, mi jelenleg csak egy iylen szerepkört használunk az "admin". Ha egy felhasználó admin szerepkörrel rendelkezik akkor adminisztrátor és joga van felhasználókat törölni, más felhasználók fájlait módosítani és törölni. Amennyiben egy felhasználó nak nincs semiylen szerepköre akkor sima felhasználónak számít és csak saját fiókját és fájlait tudja módosítani és törölni.
* UserRoles: A felhasználókat a szerepkörökkel összekapcsoló tábla, UserID-RoleID párokat tartalmaz amik azt fejezik ki hogy az adott user rendelkezik az adott szerepkörrel.
Az adatbázis séma ezen kívül 

## Authentikáció és Authorizáció

Az authenzikáció és authorizáció módja a következő (Fontos előre megjegyezni hogy minden kommunikáció a szerver és a webalkalmazás között https csatornán történik a hálózaton így a csomag elkapása esetén a támadó nem fér hozzá az adatokhoz.):
1. A felhasznéló a webalkalmazás bejelentkező képernyőjére navigál.
2. A felhasználó megadja a bejelentkezési adatait.
3. A szerver fogadja az adatokat és ellenőrzi hogy helyesek-e.
4. Amennyiben az adatok helyesek a szerver előállít egy [JWT Tokent](https://jwt.io/introduction) amibe beleírja a felhasználó azonosítóját, aláírja és ezt elküldi a kliensnek.
5. A Kliens ezt a tokent elmenti és minden további üzenet Authorization fejlécébe beleteszi.
6. Amennyiben e kliens egy kérése olyan végponthoz szól ami védett, az Authorizációs middleware ellenőrzi hogy a kérés Authorization fejléce tartalmaz-e érvényes tokent és ha igen akkor feldolgozza azt és a benne található adatokkal feltölt egy `User` objektumot. Ezt az objektumot a végpont függvényekből el lehet érni így minde kérés feldolgozásakor pontosan tudjuk hogy a kérés melyik felhasználótól jött. Amennyiben valaki megfelelő token nélkül akar gehívni egy védett végpontot akkor 403 Unauthorized státuszú választ kap.

## Biztonsági követelmények teljesítése

A [biztonsági követelmények](https://github.com/erdosadam24/ad-astra-cs-2021/wiki/Threat,-Risk,-Vulnerability-Analysis) wiki oldalon abuse case-ek formájában rögzítettük hogy pontosan milyen támadások ellen kívánjuk biztonságossá tenni a rendszert. Ezeket a backend az alábbi módokon teljesíti:

* CAFF fájl feltöltése/letöltése, megjegyzés hozzáfűzése belépés nélkül: Az ezen műveleteket végző végpontok védettek így a nem vagyunk belépve és nincs tokenünk nem érjük el őket
* Más felhasználó megszemélyesítése (spoofing): Más felhasználót a tokenjének segítségével tudna a támadó megszemélyesíteni. Ezt a tokent azonban egyrészt a szerver álatal alá van írva másrészt a kiadásakor https csatornán jutott el a klienshez így az adott kliensen kívül más nem fér hozzá
* Interneten keresztül érkező csomagok manipulálása (tampering): Ez ellen a https csatorna véd.
* Adminisztátori jogok nélkül felhasználó törlése (elevation of privilage): ezen végpontok meghívásakor a rendszer ellenőrzi hogy az adott felhasználó rendelkezik-e admin joggal és ha nem akkor 403 Unauthorized választ ad.