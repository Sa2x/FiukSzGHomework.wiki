# **A házi feladat implementációja**
A házi feladatként elkészített open source alkalmazásunk (online áruházunk) három fő komponensből áll: egy parserből, egy távoli szolgáltatásból (backend) és egy kliensből (frontend). 
* A parser segítségével biztosítjuk, hogy az egyedi formátumú (CAFF - CrySyS Animated File Format) fájlok menedzselését le tudja kezelni a rendszer. 
* A HTTP protokollon keresztül elérhető távoli szolgáltatás segítségével a rendszer funkcionalitása elérhetővé válik távoli hozzáférésből is. 
* A szolgáltatáshoz tartozó klienst pedig egy wepes kliensként valósítottuk meg, amivel a felhasználók számára biztosítjuk a rendszerhez való hozzáférést egy felhasználóbarát interfészen keresztül.

## **Parser**
Az egyedi formátumú (CAFF - CrySyS Animated File Format) fájlok kezeléséhez szükséges parsert C++ kódban valósítottuk meg, annak forráskódja a következő mappában található: [parser kód](https://github.com/Sa2x/FiukSzGHomework/tree/master/caffparser)

A parser működése és annak dokumentálása a következő oldalon lett megvalósítva: [Parser dokumentáció](https://github.com/Sa2x/FiukSzGHomework/wiki/03_Parser-dokument%C3%A1ci%C3%B3)

### A parser tesztelése
A parser tesztelésére vonatkozó információk a parserhez tartozó dokumentációs oldalon találhatóak: [Parser tesztelése](https://github.com/Sa2x/FiukSzGHomework/wiki/03_Parser-dokument%C3%A1ci%C3%B3)

## **Backend**
Az alkalmazás backendjét Spring segítségével valósítottuk meg. A Backend forráskódja a következő mappában található: [backend kód](https://github.com/Sa2x/FiukSzGHomework/tree/master/backend)

A backend dokumentációja a következő oldalon található: [Backend dokumentáció](https://github.com/Sa2x/FiukSzGHomework/wiki/01_Backend-dokument%C3%A1ci%C3%B3)

### A backend tesztelése
A backend tesztelésére vonatkozó információk a backendhez tartozó dokumentációs oldalon találhatóak: [Backend tesztelése](https://github.com/Sa2x/FiukSzGHomework/wiki/01_Backend-dokument%C3%A1ci%C3%B3)

A backend unit teszteléséhez a UserController és a WebShopController osztályokhoz összesen 28 test-case készült. A tesztek a controller osztályok által megvalósított metódusok helyes működését tesztelték, a lehető legátláthatóbb tesztesetek segítségével. A tesztek első lefutása során néhány hibát jeleztek, ezek kijavítása egyszerű volt, keletkezésük kisebb működésbeli hibákból adódtak. A tesztek továbbá felfedték, hogy a JPA egymásba ágyazott objektumstrukturája nem hibátlan, de a program működését ez nem befolyásolja. 

![unit_test_log](https://github.com/Sa2x/FiukSzGHomework/blob/master/test_logs/infer_logs/unit_test.png)

## **Frontend**
Az alkalmazás frontendjét React segítségével valósítottuk meg. A Frontend forráskódja a következő mappában található: [frontend kód](https://github.com/Sa2x/FiukSzGHomework/tree/master/frontend)

A frontend dokumentációja a következő oldalon található: [Frontend dokumentáció](https://github.com/Sa2x/FiukSzGHomework/wiki/02_Frontend-dokument%C3%A1ci%C3%B3)


### A frontend tesztelése
A frontend tesztelésére vonatkozó információk a frontendhez tartozó dokumentációs oldalon találhatóak: [Frontend tesztelése](https://github.com/Sa2x/FiukSzGHomework/wiki/02_Frontend-dokument%C3%A1ci%C3%B3)

