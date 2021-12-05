# A CAFF Parser dokumentációja
A CAFF Parser struktúrája a következőképp épül fel: 
## Caff.h (Caff osztály)
A Caff kiterjesztésű fájlok alapstruktúrája és azok szükséges adattagjainak felépítése.

## CAFFParser.cpp (CAFFParser osztály) metódusai:
### parseCaff
   * elso 20 byte, ebbol ki kell nyernunk a num-anim-ot, utolso 8 byte (numanim+1)-szer parseBlock-ot()

### parseBlock
   * id alapjan eldonti, hogy parseCredits vagy parseAnimation

### parseCredits
   * Első 6 byte feldolgozása ( 2-1-1-1-1) Ez a dátum. 
   * Ezután 8 byte-ot beolvasunk, ez lesz a creator nevének hossza és utána 
   * ezt a hosszt felhasználva pedig beolvassuk a következő creator_length hosszú részt. Ezzel előállítjuk a szignatúrát.
### parseAnimation
  * Első 8 byte beolvasása, ez lesz a képkocka láthatóságának hossza miliszekundumban.
  * Ezután átadjuk a readObjectet a parseCiff függvénynek.

### parseCiff
  * Első 4 byte a magic, erre csak vizsgálunk, hogy tényleg CIFF fájl-e. 
  * Utána 8 byte a header hossz, ezt le kell menteni, mivel vannak a headerben változó hosszú részek és ezzel lehet azokat kezelni. 
  * 24 byte olvasása (8-8-8) ezek a content size, Width, Height, ezeket lementjük, mivel csekkolni kell, hogy a content size = Width * Height * 3.
  * Ezután beolvassuk a caption-t a \n-ig, számoljuk az olvasott byteokat.
  * A tags része a következő hosszú: Header size - 36 - előbb beolvasott(caption rész). A kiszámolt számnyi byte-ot beolvassuk úgy, hogy folyamatosan byte-onként tároljuk a beolvasottat és a \0 beolvasásánál értelmezzük az eddig eltárolt részt és az lesz egy tag. 
  * Ezután jön a content olvasása ez Width*Height*3 hosszú rész lesz, ez maga egy RGB kódolt kép, ezt le kell mentenünk valahová.

Ezzel a parserral rengeteg meta adatot gyűjtünk ki és rendszerezünk és hozzá a képek pixeleit( byte sorban) és ezt küldjük ki a Java alkalmazásnak, ami majd ezt az információt kezeli és feldolgozza.


Tesztelés
# Tesztelés
A megfelelő működés teszteléséhez a rendszer komponenseit statikusan az Infer eszközzel, dinamikusan pedig unit tesztekkel, vagy egyéb dinamikus keretrendszerekkel ellenőrizzük.

## Parser:
### Infer:
* Caff.cpp

  ![Caff.cpp_infer_log](https://github.com/Sa2x/FiukSzGHomework/blob/testing/test_logs/infer_logs/caff_cpp.PNG)

* CaffParser.cpp

  ![CaffParser.cpp_infer_log](https://github.com/Sa2x/FiukSzGHomework/blob/testing/test_logs/infer_logs/caffparser_cpp.PNG)

* Ciff.cpp

  ![Ciff.cpp_infer_log](https://github.com/Sa2x/FiukSzGHomework/blob/testing/test_logs/infer_logs/ciff_cpp.PNG)

* main.cpp

  ![main.cpp_infer_log](https://github.com/Sa2x/FiukSzGHomework/blob/testing/test_logs/infer_logs/main_cpp.PNG)

Ahogy az Infer logokon is látszik, komoly probléma a statikus analízis során nem keletkezett. Az eszköz kettő hibát talált a CaffParser.cpp fájlban, ahol a függvényívások eredményei változókba kerültek tárolásra, amelyekkel aztán a külső függvény módosítás nélkül vissza is tért. Ezt ugyan az Infer hibának jelzi, valójában a helyes működés szempontjából nincs jelentősége, a változóba kiemelés az olvashatóságot segíti.

### Valgrind:

* Beolvasásnál van-e adat, túl sok-e az adat (legalább egyik) (1p)
* Szemantikai ellenőrzések (magic, blokk ID-k) (2p)
* Struktúrális ellenőrzések (melyik blokkból mennyit olvastunk be, hossz mezők) (2p)