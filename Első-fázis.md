<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 4.449 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β31
* Thu Oct 14 2021 09:01:48 GMT-0700 (PDT)
* Source doc: Számítógépbiztonság 1. leadás - Tervezés
* Tables are currently converted to HTML tables.
* This document has images: check for >>>>>  gd2md-html alert:  inline image link in generated source and store images to your server. NOTE: Images in exported zip file from Google Docs may not appear in  the same order as they do in your doc. Please check the images!

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 0; ALERTS: 13.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>
<a href="#gdcalert3">alert3</a>
<a href="#gdcalert4">alert4</a>
<a href="#gdcalert5">alert5</a>
<a href="#gdcalert6">alert6</a>
<a href="#gdcalert7">alert7</a>
<a href="#gdcalert8">alert8</a>
<a href="#gdcalert9">alert9</a>
<a href="#gdcalert10">alert10</a>
<a href="#gdcalert11">alert11</a>
<a href="#gdcalert12">alert12</a>
<a href="#gdcalert13">alert13</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>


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



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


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




<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/adatfolyam_diagram.png)


				1.2. Assetek megjelenítése adatfolyam diagramon 



# **Design**

## UML komponens diagram



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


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



<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/usr01.svg)


**USR02 - Bejelentkezés**



<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image5.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/usr02.svg)


**USR03 - Adminisztrátori módosítás**



<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image6.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/usr03.svg)


**USR04 - Adminisztrátori törlés**

<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image7.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/usr04.svg)


**CAF01 - CAFF fájl feltöltés**



<p id="gdcalert8" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image8.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert9">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/caf01.svg)




**CAF02 - CAFF fájl letöltés**



<p id="gdcalert9" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image9.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert10">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/caf02.svg)




**CAF03 - CAFF fájl keresés**



<p id="gdcalert10" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image10.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert11">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/caf03_image_exists.svg)




<p id="gdcalert11" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image11.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert12">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](https://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/caf03_role_error.svg)


**CAF04 - CAFF fájl megjegyzés**



<p id="gdcalert12" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image12.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert13">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](ihttps://github.com/Sa2x/FiukSzGHomework/blob/master/usecases/caf04_image_exists.svg)




<p id="gdcalert13" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image13.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert14">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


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

A Sonarsource-ról bővebben: https://www.sonarsource.com/java/

A Findbugs -ról bővebben: [http://findbugs.sourceforge.net/](http://findbugs.sourceforge.net/)

A Infer-ről bővebben: https://infer.netlify.app/

### **Natív CAFF parser dinamikus tesztelése**

A CAFF parser dinamikus tesztelésére a **Valgrind**-et néztük ki, ami egy dinamikus memory leak detektáló komponens. A Valgrind-ról bővebben: **https://valgrind.org/**

Fontosnak tartjuk, hogy dinamikus tesztelést a fuzzing módszerrel is megközelítsük. Ez azt jelenti, hogy véletlenszerű bemeneteket generálunk egy programmal és ezeket végig futtatjuk a teszteseteinken.

A dinamikus tesztelésre az AFL fuzzer-t szeretnénk használni. Az AFL jelentése American Fuzzy lop, ez egy brute force megközelítése a fuzzer módszernek. Konkrét implementációja a google által lett kifejlesztve: [https://github.com/google/AFL](https://github.com/google/AFL) . Az algoritmus részletes működéséről a github oldalon lehet olvasni. A munkánk során mi ezt az implementációt fogjuk használni.
