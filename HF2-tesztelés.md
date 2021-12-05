# Tesztelés
A megfelelő működés teszteléséhez a rendszer komponenseit statikusan az Infer eszközzel, dinamikusan pedig unit tesztekkel, vagy egyéb dinamikus keretrendszerekkel ellenőrizzük.

## Parser
### Infer
* Caff.cpp

  ![Caff.cpp_infer_log](https://github.com/Sa2x/FiukSzGHomework/blob/testing/test_logs/infer_logs/caff_cpp.PNG)

* CaffParser.cpp

  ![CaffParser.cpp_infer_log](https://github.com/Sa2x/FiukSzGHomework/blob/testing/test_logs/infer_logs/caffparser_cpp.PNG)

* Ciff.cpp

  ![Ciff.cpp_infer_log](https://github.com/Sa2x/FiukSzGHomework/blob/testing/test_logs/infer_logs/ciff_cpp.PNG)

* main.cpp

  ![main.cpp_infer_log](https://github.com/Sa2x/FiukSzGHomework/blob/testing/test_logs/infer_logs/main_cpp.PNG)

Ahogy az Infer logokon is látszik, komoly probléma a statikus analízis során nem keletkezett. Az eszköz kettő hibát talált a CaffParser.cpp fájlban, ahol a függvényívások eredményei változókba kerültek tárolásra, amelyekkel aztán a külső függvény módosítás nélkül vissza is tért. Ezt ugyan az Infer hibának jelzi, valójában a helyes működés szempontjából nincs jelentősége, a változóba kiemelés az olvashatóságot segíti.

### Valgrind

A Valgrind memóriaszivárgás tesztelő nem talált szivárgást a program futása során.
![valgrind_log](https://github.com/Sa2x/FiukSzGHomework/blob/master/test_logs/infer_logs/valgrind_log.png)

## Backend
### Infer


### Unit tesztelés

A backend unit teszteléséhez a UserController és a WebShopController osztályokhoz összesen 28 test-case készült. A tesztek a controller osztályok által megvalósított metódusok helyes működését tesztelték, a lehető legátláthatóbb tesztesetek segítségével. A tesztek első lefutása során néhány hibát jeleztek, ezek kijavítása egyszerű volt, keletkezésük kisebb működésbeli hibákból adódtak. A tesztek továbbá felfedték, hogy a JPA egymásba ágyazott objektumstrukturája nem hibátlan, de a program működését ez nem befolyásolja. 

![unit_test_log](https://github.com/Sa2x/FiukSzGHomework/blob/master/test_logs/infer_logs/unit_test.png)

