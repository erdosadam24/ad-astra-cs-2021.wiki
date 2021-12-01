# Caff parser
A Caff parserünk feladata, hogy egy adott Caff fájlt beolvasa, elemezze és ellenőrizze, hogy megfelelő formátumú-e, majd generáljon egy képet belőle. 
## Felépítése
A megvalósításhoz létrehoztunk két osztályt, amik a Ciff és Caff formátumot reprezentálják.
### Caff osztály
A Caff osztályban létrehoztunk `struct`-okat, amik a Caff fájl felépítésének a részeit reprezentálják, ezek a `CaffBlock`, ˛`CaffHeader`, `CaffCredit` és `CaffAnimation` voltak. Az osztálynak van egy konstruktora, egy elérési út alapján megadásával lehet létrhozni egy Caff objektumot. Ezen kívül két publikus függvénye van az osztályunknak, a `parseCaff()`, aminek segítségével el lehet indítani a Caff fájl beolvasását és formátumának ellenőrzését, illetve a `saveAsImage(const char* path, int ciff_number = 0)` amivel a Caff fájlból egy képet tudunk generálni.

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