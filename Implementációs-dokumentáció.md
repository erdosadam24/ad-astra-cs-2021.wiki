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