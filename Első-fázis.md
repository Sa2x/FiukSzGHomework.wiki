
# **Követelmények**

Az online áruházunk számára megvalósítandó követelmények listáját szigorúan a feladatkiírásban található funkcionalitás (funkcionális követelmények) alapján gyűjtöttük össze. Az egyes követelményekhez az alábbi használati eseteket társítottuk. 



## **Use-case-ek felsorolása**

<table>
  <tr>
   <td colspan="2" >
<strong>Felhasználó kezeléshez kapcsolódó követelmények</strong>
<p>
<strong>(User management)</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Use-case azonosító</strong>
   </td>
   <td><strong>Use case leírás</strong>
   </td>
  </tr>
  <tr>
   <td>USR01
   </td>
   <td>A felhasználónak legyen lehetősége a rendszerbe való regisztrálásra. 
   </td>
  </tr>
  <tr>
   <td>USR02
   </td>
   <td>A felhasználónak legyen lehetősége a rendszerbe való belépésre.
   </td>
  </tr>
  <tr>
   <td>USR03
   </td>
   <td>Az adminisztrátor jogosultságú felhasználónak legyen lehetősége más felhasználói adatok módosítására.
   </td>
  </tr>
  <tr>
   <td>USR04
   </td>
   <td>Az adminisztrátor jogosultságú felhasználónak legyen lehetősége más felhasználói adatok törlésére.
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" ><strong>CAFF támogatással kapcsolatos követelmények</strong>
<p>
<strong>(CAFF funkcionalitás)</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Use-case azonosító</strong>
   </td>
   <td><strong>Use case leírás</strong>
   </td>
  </tr>
  <tr>
   <td>CAF01
   </td>
   <td>A felhasználónak legyen lehetősége CAFF fájl feltöltésére.
   </td>
  </tr>
  <tr>
   <td>CAF02
   </td>
   <td>A felhasználónak legyen lehetősége CAFF fájl letöltésére.
   </td>
  </tr>
  <tr>
   <td>CAF03
   </td>
   <td>A felhasználónak legyen lehetősége CAFF fájl keresésére.
   </td>
  </tr>
  <tr>
   <td>CAF04
   </td>
   <td>A felhasználónak legyen lehetősége CAFF fájlokhoz megjegyzés fűzésére.
   </td>
  </tr>
</table>



### **Use-case diagram**



![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/usecase_actor.png)



    1.1 Use-Case diagram: A felhasználó és az adminisztrátor




## Threat, Risk, Vulnerability Analysis

### **Stride használata threatek meghatározásánál**



* Userek/Adminok spoofolása
* Userek/Adminok nem megfelelően használják a rendszert
* Szándékosan elrontott/Hibás CAFF fájl feltöltése
* Tranzakció teljesítéséhez tartozó kötelességeit nem teljesíti a vásárló/eladó
* Szerver és kliens kommunikáció közbeni adatok jogtalan megszerzése
* Kliens/Szerver terheléses megtámadása
* Admin jogosultság megszerzése a támadó által
* Admin által szándékos kártétel az adatbázisban

### **Abuse casek**



* Rossz fájlformátum feltöltése
* Hibás fájl feltöltése
* illegálisan megszerzett CAFF fájl eladása

### **Biztonsági követelmények**


<table>
  <tr>
   <td>
   </td>
   <td><strong>Biztonsági követelmény</strong>
   </td>
   <td><strong>Biztonsági mechanizmus</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Confidentiality</strong>
   </td>
   <td>Személyes adatokat kötelező megvédeni külső entitásoktól
   </td>
   <td>Adattitkosítás, Hozzáférés korlátozás
   </td>
  </tr>
  <tr>
   <td><strong>Integrity</strong>
   </td>
   <td>Felhasználók csak azon CAFF fájlokhoz férhetnek hozzá, amiket ők töltöttek fel vagy vettek meg.
   </td>
   <td>Hozzáférés korlátozás
   </td>
  </tr>
  <tr>
   <td><strong>Availability</strong>
   </td>
   <td>Nagy százalékban használt böngésző verziók támogatása.
   </td>
   <td>Platformfüggetlen fejlesztés
   </td>
  </tr>
  <tr>
   <td><strong>Authentication</strong>
   </td>
   <td>Csak Admin típusú felhasználó módosíthat adatokat.
   </td>
   <td>Felhasználó authentikáció
   </td>
  </tr>
  <tr>
   <td><strong>Authorization</strong>
   </td>
   <td>A CAFF fájlokat ne lehessen fizetés előtt birtokba venni.
   </td>
   <td>Biztonságos fizetés megvalósítása.
   </td>
  </tr>
  <tr>
   <td><strong>Auditing</strong>
   </td>
   <td>Bejelentkezési próbálkozások rögzítése szükséges.
   </td>
   <td>Loggolási megoldások használata
   </td>
  </tr>
</table>



![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/adatfolyam_diagram.png)


				1.2. Assetek megjelenítése adatfolyam diagramon 



# **Design**

## UML komponens diagram


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/komponensdiagram.png)


				2.1. Komponens diagram



## UML szekvencia diagramok 

A szekvenciadiagramokat egy online diagramszerkesztő eszköz, a Mermaid segítségével készítettük el. Mivel a követelményeket atomi részekre vagyis use-case-kre bontottuk, ezért minden egyes használati esethez csupán egy szekvenciadiagram tartozik. A használati esetek hiba nélküli és hibás lefutásait egy szekvencián ábrázoltuk, alternatív blokkok használatával. 

Egy szekvencia diagram Mermaid leírása:


```
sequenceDiagram
autonumber
    User->>+Webshop: Signin (username, password)
   alt matching credentials
           Webshop->>+Authenticator: Signin (username, password)
           Authenticator->>+UserData: ManageUserData (username, password)
           UserData->>-Authenticator: success
           Authenticator->>-Webshop: token
    Webshop->>User: success
    else non-matching credentials
           Webshop->>+Authenticator: Signin (username, password)
           Authenticator->>+UserData: ManageUserData (username, password)
           UserData->>-Authenticator: fail
           Authenticator->>-Webshop: fail
    Webshop->>-User: fail
    end     
```




**USR01 - Regisztrálás**


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/usr01.svg)


**USR02 - Bejelentkezés**


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/usr02.svg)


**USR03 - Adminisztrátori módosítás**


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/usr03.svg)


**USR04 - Adminisztrátori törlés**


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/usr04.svg)


**CAF01 - CAFF fájl feltöltés**


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/caf01.svg)




**CAF02 - CAFF fájl letöltés**


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/caf02.svg)




**CAF03 - CAFF fájl keresés**

![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/caf03_image_exists.svg)

![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/caf03_role_error.svg)


**CAF04 - CAFF fájl megjegyzés**

![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/caf04_image_exists.svg)

![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/caf04_role_error.svg)

# **Tesztelési** **tervek**

## Funkcionális tesztelés

A tesztelés határait a következőképpen határoztuk meg:

A rendszerünk komponenseit külön-külön teszteljük, hogy megbizonyosodjunk hogy azok önálló működése helyes, ezután pedig a komponensek együttes működését egy integrált tesztelésnek is alávetjük hogy azok együttes működése is helyes legyen. A funkcionális tesztelés során a komponensek működésén túl a rendszer egyéb elemeit nem teszteljük. 

A funkcionális tesztelésünket White-box alapú teszteléssel fogjuk elvégezni, a komponensek szempontjából pedig a statikus és a dinamikus működést is tesztek alá vetjük majd. 


## Biztonsági tesztelés 

### **Coding standard kiválasztva**

Az előadáson tanult módszerek alapján a SEI CERT Coding Standards-okat vizsgáltuk meg, amiket a következő oldalon találtunk meg: 

[https://wiki.sei.cmu.edu/confluence/display/seccode/SEI+CERT+Coding+Standards](https://wiki.sei.cmu.edu/confluence/display/seccode/SEI+CERT+Coding+Standards)

Mivel Spring Java alapú backendet tervezünk a rendszer backendjének, ezért a Java Coding Standards listájából válogattunk. 

### **Coding standard betartásához statikus elemző**

Több elemzőt is kiválasztottunk az általunk használt coding standard teszteléséhez. Ezek a Sonarsource, Findbugs és az Infer.
Ezeket mind kipróbáljuk a fejlesztés során és a legmegfelelőbbet fogjuk használni hosszútávon.

A Sonarsource-ról bővebben: https://www.sonarsource.com/java/

A Findbugs -ról bővebben: [http://findbugs.sourceforge.net/](http://findbugs.sourceforge.net/)

A Infer-ről bővebben: https://infer.netlify.app/

### **Natív CAFF parser dinamikus tesztelése**

A CAFF parser dinamikus tesztelésére a **Valgrind**-et néztük ki, ami egy dinamikus memory leak detektáló komponens. A Valgrind-ról bővebben: **https://valgrind.org/**

Fontosnak tartjuk, hogy dinamikus tesztelést a fuzzing módszerrel is megközelítsük. Ez azt jelenti, hogy véletlenszerű bemeneteket generálunk egy programmal és ezeket végig futtatjuk a teszteseteinken.

A dinamikus tesztelésre az AFL fuzzer-t szeretnénk használni. Az AFL jelentése American Fuzzy lop, ez egy brute force megközelítése a fuzzer módszernek. Konkrét implementációja a google által lett kifejlesztve: [https://github.com/google/AFL](https://github.com/google/AFL) . Az algoritmus részletes működéséről a github oldalon lehet olvasni. A munkánk során mi ezt az implementációt fogjuk használni.
