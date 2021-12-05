# A frontend (felhasználói) felület dokumentációja
A felhasználói felület segítségével a felhasználónak lehetősége van a weboldalon a következő műveletek végrehajtására:
* Regisztráció
* Bejelentkezés
* CAFF fájl feltöltése
* Böngészés a feltöltött CAFF fájlok között
  * Keresés funkció
* Megjegyzés írása a kiválasztott CAFF fájlhoz
* CAFF fájl letöltése
* Adminisztrátori jogosultsággal járó kiegészítő funkciók
  * Képfájl törlése
  * Felhasználói profil módosítása
  * Felhasználói profil törlése


### A frontend felépítése
A frontend szerkezetét az alábbi mappastruktúrára bontottuk szét, az egyes funkcionalitások alapján:
* A bejelentkezéshez, authentikációhoz és backendhez csatlakozó szolgáltatásokat különszerveztük a [_services_](https://github.com/Sa2x/FiukSzGHomework/tree/master/frontend/src/services) mappa alá. 
* A frontend különböző oldalait külön fájlokba valósítottuk meg, amiket a [_pages_](https://github.com/Sa2x/FiukSzGHomework/tree/master/frontend/src/pages) mappa alá helyeztünk. 
* Az oldalakon megjelenő, stílushoz kapcsolódó komponenseket és vizuális elemeket pedig a [_components_](https://github.com/Sa2x/FiukSzGHomework/tree/master/frontend/src/components) mappa tartalmazza.


## **Pages - Oldalak**
A felhasználó számára elérhető funkcionalitások különböző oldalakon találhatóak. Az oldalak közötti navigálást az oldalsávban és a fejlécben található navigációs sávok segítik a felhasználó számára.

### Navigációt segítő menük
A weboldal tetején egy navigációs sáv, míg az alkalmazás bal szélén egy oldalsó menüsáv található. 
**Navigációs sáv**
Amennyiben a felhasználó még nem rendelkezik fiókkal, tehát nincs regisztrálva vagy bejelentkezve az alkalmazásba, úgy számára ezek a funkciók a navigációs sávon található _Register_ és _Login_ funkciógombok segítségével érhetőek el. 
A bejelentkezést követően a navigációs sávon megjelenik a bejelentkezett felhasználó neve, valamint a _Logout_ funkciógomb és a _Register_ és _Login_ funkciógombok elrejtésre kerülnek. 

**Oldalsó menü**
Az menüben található menüelemek segítségével a felhasználónak lehetősége van a különböző oldalak közötti navigálásra. A menüben szerepel a Home (Kezdőlap) és az Upload (Feltöltés) menüelem is. A Home funkciógombra való kattintással a felhasználót a rendszer a kezdőlap felületre, az Upload funkciógombra való kattintás hatására pedig a Feltöltést felületre. 
A Users menüpont kizárólag adminisztrátori jogosultsággal látható és érhető el a felhasználók számára.

A navigációs komponensek (TopAppBar, LeftSiteDrawer) forráskódja a [_components_](https://github.com/Sa2x/FiukSzGHomework/tree/master/frontend/src/components) mappában találhatóak. 

### Oldalak
Az alkalmazáshoz a következő oldalak tartoznak:
* Regisztrációs oldal
* Bejelentkező oldal
* Kezdőlap, (feltöltő oldal, szerkesztési oldal, kommentelési oldal)
* Felhasználók, felhasználói adatok szerkesztése oldal

A oldalak forráskódját tartalmazó fájlok a [pages](https://github.com/Sa2x/FiukSzGHomework/tree/master/frontend/src/pages) mappában találhatóak.

### Regisztráció
A regisztráció oldalon a felhasználónak lehetősége van regisztrálni az oldalra a mezők megfelelő kitöltésével. A kitöltött adatoknak meg kell felelnie a mezők validációjának. Az adatok kitöltésének helyességéről az oldal tájékoztatja a felhasználót.

![Registration](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/register.png)

A regisztráció forráskódja a [RegisterPage.js](https://github.com/Sa2x/FiukSzGHomework/blob/master/frontend/src/pages/RegisterPage.js) fájlban található.


### Bejelentkezés
A bejelentkezés oldalon a felhasználónak lehetősége van bejelentkezni a korábban megadott regisztrációs adataival az oldalra. A bejelentkezés során megadott adatoknak meg kell felelnie a mezők validációjának. Az adatok kitöltésének helyességéről az oldal a Bejelentkezés gombra való kattintás hatására tájékoztatja a felhasználót. A bejelentkezés forráskódja a [LoginPage.js](https://github.com/Sa2x/FiukSzGHomework/blob/master/frontend/src/pages/LoginPage.js) fájlban található.


![Bejelentkezés](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/login.png)
### Kezdőlap
Sikeres bejelentkezést követően a felhasználót a rendszer a kezdőlap képernyőre navigálja. A kezdőlap a felhasználónak lehetősége van böngészni a képfájlok között, amik külön kártyákon kerülnek megjelenítésre, egy négyzetes elosztású listában. Az egyes kártyákon szerepel a képfájl neve, valamint annak tulajdonosa is. Bejelentkezést követően a felhasználók számára a kártyákon elérhetővé válik a letöltés és az új komment hozzáadása funkciógomb. A letöltés funkciógombra való kattintás hatására a képfájl letöltődik, az új komment hozzáadása funkciógombbal pedig a rendszer a képfájl részletének oldalára navigálja a felhasználót, ahol lehetősége adódik komment írására. 
Az admin jogosultsággal rendelkező felhasználók számára a kártyákon szerepel a képfájlhoz tartozó törlés gomb is, ami kattintás hatására törli a kijelölt képfájlt.

A kezdőlap forráskódja a [HomePage.js](https://github.com/Sa2x/FiukSzGHomework/blob/master/frontend/src/pages/HomePage.js) fájlban található.

![Kezdőlap](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/kezdolap.png)


### **PROFILES** (only admin)
* kilistázza az összes regisztrált felhasználót
* a listábanlátszik a felhasználó neve, a képe (caff file), illetve 3 gomb
  * Törlés : felhasználó törlése
  * Módosítás : felhasználó módosítása -> átnavigál az edit_user-re


### Felhasználók oldal
A felhasználók oldal kizárólag az admin jogosultsággal rendelkező felhasználók számára érthető el. Az admin felhasználók megtekinthetik az oldalra regisztrált felhasználókat és módosíthatják azok email címét, valamint az adott felhasználóhoz tartozó fiók törlésére is lehetőségük van.  A felhasználók kezelése oldal forráskódja a [UsersPage.js](https://github.com/Sa2x/FiukSzGHomework/blob/master/frontend/src/pages/UsersPage.js) fájlban található.

![Felhasználók](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/users.png)


### Felhasználók szerkesztése oldal
A felhasználók oldalon a felhasználó megtekintheti a saját adatait és profilját.  A felhasználók kezelése oldal forráskódja a [UsersPage.js](https://github.com/Sa2x/FiukSzGHomework/blob/master/frontend/src/pages/UsersPage.js) fájlban található.

![Felhasználók szerkesztése](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/admin_user_modify.png)


### **UPLOAD**
![Feltöltés](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/upload.png)

* Kép feltöltése
* meg lehet adni a kép nevét
* fel lehet tölteni a képet
* submit gombbal bekerül az adatbázisba a kép
* cancel gombbal visszanavigál a home page-re
