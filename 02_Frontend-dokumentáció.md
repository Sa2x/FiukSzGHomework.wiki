# A frontend felépítése
A frontend szerkezetét szétbontottuk az alábbi mappastruktúrára az egyes funkcionalitások alapján:
* A bejelentkezéshez, authentikációhoz és backendhez csatlakozó szolgáltatásokat különszerveztük a [_services_](https://github.com/Sa2x/FiukSzGHomework/tree/master/frontend/src/services) mappa alá. 
* A frontend különböző oldalait külön fájlokba valósítottuk meg, amiket a [_pages_](https://github.com/Sa2x/FiukSzGHomework/tree/master/frontend/src/pages) mappa alá helyeztünk. 
* Az oldalakon megjelenő, stílushoz kapcsolódó komponenseket és vizuális elemeket pedig a [_components_](https://github.com/Sa2x/FiukSzGHomework/tree/master/frontend/src/components) mappa tartalmazza.

### A frontend funkcionalitása
Az alkalmazás frontendjén keresztül a felhasználónak lehetősége van a következő műveletek végrehajtására: 
* Regisztráció
* Bejelentkezés (login)
* Fájl feltöltés
* Böngészés
* Komment
* Fájl letöltés
* Admin funkciók

A felhasználó számára a különböző funkcionalitások különböző oldalakon érhetőek el, amik között a navigálást az oldalsávban és a fejlécben található navigációs menük segítik. A navigációt segítő komponensek (TopAppBar, LeftSiteDrawer) a [_components_](https://github.com/Sa2x/FiukSzGHomework/tree/master/frontend/src/components) mappában találhatóak. 

## **Pages - Oldalak**
A frontend oldalait tartalmazó kódrészletek a [pages](https://github.com/Sa2x/FiukSzGHomework/tree/master/frontend/src/pages) mappában találhatóak. Az alkalmazáshoz a következő oldalak tartoznak:
* Regisztrációs oldal
* Bejelentkező oldal
* Kezdőoldal, (feltöltő oldal, szerkesztési oldal, kommentelési oldal)
* Felhasználók, felhasználói adatok szerkesztése oldal


### Regisztráció
A regisztráció oldalon a felhasználónak lehetősége van regisztrálni az oldalra a mezők megfelelő kitöltésével. A kitöltött adatoknak meg kell felelnie a mezők validációjának. Az adatok kitöltésének helyességéről az oldal tájékoztatja a felhasználót.

**insert register kép here**

A regisztráció forráskódja a [RegisterPage.js](https://github.com/Sa2x/FiukSzGHomework/blob/master/frontend/src/pages/RegisterPage.js) fájlban található.


### Bejelentkezés
A bejelentkezés oldalon a felhasználónak lehetősége van bejelentkezni a korábban megadott regisztrációs adataival az oldalra. A bejelentkezés során megadott adatoknak meg kell felelnie a mezők validációjának. Az adatok kitöltésének helyességéről az oldal a Bejelentkezés gombra való kattintás hatására tájékoztatja a felhasználót. A bejelentkezés forráskódja a [LoginPage.js](https://github.com/Sa2x/FiukSzGHomework/blob/master/frontend/src/pages/LoginPage.js) fájlban található.


**insert bejelentkezős kép here**



### **HOME**
* képek böngészése
* egy grid van implementálva, a caff-ok egy egy kártyába vannak beleültetve, amelyeket megjelenít az oldal
* egy egy kártyán látszik a maga caff animáció, a neve, a feltötő neve
* ha felhasználó be van jelentkezve megjelenik 2 gomb a kártyán: egy download és egy add comment
* az adminank megjelenik plusz 1 gomb: delete
* a download gomb megnyomásával letöltötödik a kép
* az add comment gomb megnyomásával átnavigál minket a kép oldalára (add comment to caff)
* a delete gomb megnyomásával törlödik a kép

### Kezdőoldal
Sikeres bejelentkezést követően a felhasználót a rendszer a kezdőoldal képernyőre navigálja. A kezdőoldalon a felhasználónak lehetősége van böngészni a képfájlok között, amik külön kártyákon kerülnek megjelenítésre, egy négyzetes elosztású listában. Az egyes kártyákon szerepel a képfájl neve, valamint annak tulajdonosa is. Bejelentkezést követően a felhasználók számára a kártyákon elérhetővé válik a letöltés és az új komment hozzáadása funkciógomb. A letöltés funkciógombra való kattintás hatására a képfájl letöltődik, az új komment hozzáadása funkciógombbal pedig a rendszer a képfájl részletének oldalára navigálja a felhasználót, ahol lehetősége adódik komment írására. 
Az admin jogosultsággal rendelkező felhasználók számára a kártyákon szerepel a képfájlhoz tartozó törlés gomb is, ami kattintás hatására törli a kijelölt képfájlt.

A kezdőoldal forráskódja a [HomePage.js](https://github.com/Sa2x/FiukSzGHomework/blob/master/frontend/src/pages/HomePage.js) fájlban található.

**insert kezdőképernyős kép here**


### Felhasználók kezelése oldal
A bejelentkezés oldalon a felhasználónak lehetősége van bejelentkezni a korábban megadott regisztrációs adataival az oldalra. A felhasználók kezelése oldal forráskódja a [UsersPage.js](https://github.com/Sa2x/FiukSzGHomework/blob/master/frontend/src/pages/UsersPage.js) fájlban található.


### **NAVBAR és SLIDEBAR:** 
* egy navbar felül és egy slidebar oldalt. 
* az oldalsó elemen lehet változtatni az oldalak közül, oldalsó slidebar-on megjelenik: Home, Upload
* a felső bar tartalmazz egy keresési inputot, jobb oldalt egy felhasználói profilképpel és a bejelentkezett felhasználó nevével.
* ha nincs bejelentkezve a navbar jobb oldalán egy sign in / sing up gomdok vannak. Kattintással elnavigál a megfelelő oldalra. Bejelentkezés után jobb oldalt a porfilkép és a felhasználó neve jelenik meg.
* oldalsó slidebar-on az edit profiles page csak az adminnak jelenik meg

### **UPLOAD**
* Kép feltöltése
* meg lehet adni a kép nevét
* fel lehet tölteni a képet
* submit gombbal bekerül az adatbázisba a kép
* cancel gombbal visszanavigál a home page-re

### **LOGIN**
* a felhasználó bejelentkezése
* felhasználó név
* jelszó
* submit -> bejelentkezés
* cancel vissza a home-ra


### **ADD_COMMENT**
* megnyitja a kép adatlapját
* alul felsorolja a kommenteket, illetveúj kommenteket lehet hozzáadni

### **PROFILES** (only admin)
* kilistázza az összes regisztrált felhasználót
* a listábanlátszik a felhasználó neve, a képe (caff file), illetve 3 gomb
  * Törlés : felhasználó törlése
  * Módosítás : felhasználó módosítása -> átnavigál az edit_user-re

### **EDIT_PROFILE**
* felhasználó adatainak módosítása
* input elemek
* submit -> mentés
* cancel vissza a PROFILES-ra
