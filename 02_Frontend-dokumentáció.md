# A frontend felépítése
A frontend szerkezetét az alábbi mappastruktúrába csoportosítottuk az egyes funkcionalitások alapján:
* A bejelentkezéshez, authentikációhoz és backendhez csatlakozó szolgáltatásokat különszerveztük a _services_ mappa alá. 
* A frontend különböző oldalait külön fájlokba valósítottuk meg, amiket a _pages_ mappa alá helyeztünk. 
* Az oldalakon megjelenő, stílushoz kapcsolódó komponenseket és vizuális elemeket pedig a _components_ mappa tartalmazza.

# Frontend
Home screen: regisztráció (/user/register) és bejelentkezés(/user/login), illetve kell majd ehhez egy logout (/user/logout)
Home screen: összes image

### **Pages:**

* home
* login
* register
* upload
* add comment to caff
* profiles (only admin)


### **NAVBAR és SLIDEBAR:** 
* egy navbar felül és egy slidebar oldalt. 
* az oldalsó elemen lehet változtatni az oldalak közül, oldalsó slidebar-on megjelenik: Home, Upload
* a felső bar tartalmazz egy keresési inputot, jobb oldalt egy felhasználói profilképpel és a bejelentkezett felhasználó nevével.
* ha nincs bejelentkezve a navbar jobb oldalán egy sign in / sing up gomdok vannak. Kattintással elnavigál a megfelelő oldalra. Bejelentkezés után jobb oldalt a porfilkép és a felhasználó neve jelenik meg.
* oldalsó slidebar-on az edit profiles page csak az adminnak jelenik meg

### **HOME**
* képek böngészése
* egy grid van implementálva, a caff-ok egy egy kártyába vannak beleültetve, amelyeket megjelenít az oldal
* egy egy kártyán látszik a maga caff animáció, a neve, a feltötő neve
* ha felhasználó be van jelentkezve megjelenik 2 gomb a kártyán: egy download és egy add comment
* az adminank megjelenik plusz 1 gomb: delete
* a download gomb megnyomásával letöltötödik a kép
* az add comment gomb megnyomásával átnavigál minket a kép oldalára (add comment to caff)
* a delete gomb megnyomásával törlödik a kép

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

### **REGISTER**
* a felhasználó regisztrációja
* felhasználó név
* teljes név
* jelszó
* jelszó megerősítés
* submit -> regisztráció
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
