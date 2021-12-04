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

### Autentikációs Komponens
A feladat megvalósítása során egy harmadik felhasználói azonosító szerver-t használtunk a felhasználói aututetikáció és autorizáció megvalósítására. Ez a szerver a saját felhasználói felületét szolgálja ki, amelyre az általunk fejlesztett frontend alkalamzás csak átirányít. Az így keletkezett felhasználói felületek számos extra funckionalítással bírnak, így kiegészítve a felhasználói élményt.

Bejelentkezési Oldal:
![Login](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/login_page.JPG)

Regisztrációs Oldal:
![Registration](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/registration.JPG)

### File Keresési Komponens

A bejelentkezés után a felhasználó a keresési oldalra kerül, ahol filter nélkül betölti az oldal a file-okat egy előnézeti borítóval. A felhasználónak lehetősége van keresni a file-ok között a file név alapján. A felhasználó egy képre kattintva tudja megjeleníteni a file-hoz tartozó részletes nézetett. 

![File Search](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/file_search.JPG)

### File részletes nézet

A File-okra kattintva a file keresés oldalon egy részletes nézet jelenik meg a file-ról. A részletes oldalon lehetőség van a file-ok letöltésére, módosítására / törlésére (saját file-ok vagy admin joggal rendelekző felhasználók számára), illetve új megjegyzés hozzáfűzésére.

![File Preview](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/file_preview.JPG)

### Kommenek

A file-okhoz a bejelentkezett felhasználó komment tud hozzáadni. Egy komment egy szöveges részből áll és eltárolja a szerző nevét és a létrehozásnak a dátumát.

![Comment](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/comments.JPG)

###  Navigációs link

Az alkalmazás tartalmaz egy navigációs komponenst, amely tartalmaza a főbb oldalakhoz tartozó linkeket. A navigációs sáv azokat az elemeket jeleníti csak meg a felhasználónak, amelye a jelenelegi autentikációnak megfelelően logikus, így például a bejelentkezési funkciókat nem jeleníti meg az azonosított állapothoz. Ezzel azonos módon nem jelenít meg még nem azonosított felhasználóhoz profil és kijelentkezési opciókat. 

További elemei a navigációs sávnak a file keresési, illetve a file feltöltési link.

![Navbar](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/navbar.JPG)

### Felhasználói file-ok megjelenítése

Az alkalmazás szolgáltat az azonosított felhasználók számára egy saját file-ok nézetett. A nézett megjeleníti a feltöltött file nevét és egy linket a részletes megtekintéshez.

![My Files](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/myfiles.JPG)

### File Feltöltés
A File Feltöltési komponens felelős a file base64 kódolású szöveges reprezentációjának az előállításáért. A file kódolása után a komponens meghívja a file kezelésért felelős szolgáltatást.

![File Upload](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/file_upload.JPG)

## Szolgáltatások
Az alkalmazás három fő szolgáltatást biztosít, ezek a következőek:
* Autorizációs Modul
* Felhasználó Kezelés
* File Kezelés
* Komment Kezelés

A kliens a szerverrel a HTTPS kérésekkel kommunikál és a Rest szabvány szerinti kéréseket kezel. A szolgáltatások elsődleges feladata a http kérések összeállítása, amelyekre a komponensben feliratkozva küldjük el a kérést a szervernek.

### Autorizációs Modul
Az Autorizációs Modul feladata a autentikációs szerver-re történő átírányítás és a visszakapott válasz kezeléséért. Az ide tartozó kéréseket a generált kód automatikusan kezeli és meghívja az OIDC klienst, így a többi komponensnek nem szükséges feliratkozni http kérésekre.

### Felhasználó Kezelés
A felhasználói szolgáltatás komponens felelős az autentikált felhasználóhoz tartozó extra adatok lekérdezéséért, továbbá az alkamazáshoz tartozó szerepkörök feldolgozásáért és ezek megadásáért.

* grantAdmin(userName: string) -> Admin jog megadása egy másik felhasználónak név alapján [Jogosultság: Admin]
* loadUserInformation() -> Felhasználói információk betöltése [Jogosultság: Azonosított felhasználó]
* getUserInformation() -> Betöltött felhasználói információk elérése
* deleteLocalUserInformation() -> Betöltött felhasználói információk törlése
* isAdmin() -> Betöltött felhasználó adminisztrároi jogainak ellenőrzése

### File Kezelés
A File kezelő szolgáltatás felelős az alkalmazás legtöbb alapvető funkciójáért. A file-okat base64 kódolású szövegként kapja meg és állítja elő a http kérést a komponens számára. 

* getFileList(query: string) -> File-ok lekérdezése (szűrővel és oldalanként)
* getMyFileList() -> Bejelentkezett felhasználói file-ok lekrédezése (szűrővel és oldalanként) [Jogosultság: Azonosított felhasználó]
* getPreviewFile(userName: string, fileName: string) -> File-hoz tartozó részletes nézett betöltése (borítóval és adat nélkül)
* downloadFile(userName: string, fileName: string) -> File-hoz tartozó részletes nézett betöltése (borító nélkül és adattal) [Jogosultság: Azonosított felhasználó]
* modifyFile(file: FileData, userName: string, fileName: string) -> File módosítása felhaszálónév és filenév alapján [Jogosultság: Saját file / Admin]
* deleteFile(author: string, fileName: string) -> File törlésefelhaszálónév és filenév alapján [Jogosultság: Saját file / Admin]



### Komment Kezelés

Komentek kezelése, a kommentek betöltése nélkül. A kommenteket a részletes file adatok betöltésénél megkapjuk, így erre nem definiáltunk külön végpontot.

* saveComment(comment: AddCommentRequest) -> Komment mentése [Jogosultság: Azonosított felhasználó]
* removeComment(commentId: number) -> Kommnet törlése [Jogosultság: Saját file / Admin]

# Tesztelés

A kliens oldali technológiához használt statikus kód elemző:
[link](https://www.npmjs.com/package/codelyzer)

## Codealyzer

A Codealyzer során futatott kiemenet számos formázási hibát megjelenített, amelyeket az eszköz képes volt automatiksuan kijavítani. A javítás után hátra maradt veszély forrásokat pedig manuálisan javítottuk.

Az automatikus javítás utáni kimenet:

![After Automatic Fixing](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/codealyzer1.JPG)

A manuális javítás után:

![After manual Fixing](https://github.com/erdosadam24/ad-astra-cs-2021/blob/main/documents/codealyzer2.JPG)
