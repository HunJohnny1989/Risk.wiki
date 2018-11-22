# Részletes ütemterv
Február 27 | Március 6 | Március 13 | Március 27  | Április 24 | Május 15
------------ | ------------- | ------------- | ------------- | ------------- | -------------
**Témajavaslat** | **Követelmények leírása, részletes specifikáció** | **Tervezés** | **Megvalósítás** | **Tesztelés** | **Teljes részletességi programterv**
RISK | Funkcionális és nem funkcionális követelmények, NetBeans telepítés, Github repo + clone, Ütemezés, Játékszabályok, Hálózattal kapcsolatos kutatás, Projektindító | Statikus modell, Dinamikus modell, Használati esetek diagramja, Enterprise Architect telepítése, Architektúra kitalálása + ki melyik réteggel foglalkozik (Model, View, Controller), Képernyőterv | Prototípus: látszólag magában hordozza a program szükséges funkcionális elemeit | Verifikáció, Validáció, Egységteszt, Fekete + Fehér doboz tesztelés, Automatikus tesztelés, JUnit | Végleges dokumentáció, Komplex osztályleírás, Osztálydiagram 

# Dokumentáció
## Szerepkörök
* Felhasználó
  * Játék létrehozása
    * Játékosszám beállítása
  * Név megadása
  * Játékhoz csatlakozás
* Játékhoz csatlakozott felhasználó
  * Erősítés
    * Rizikó kártya beváltása
    * Hadosztály elhelyezése
  * Szomszédos terület megtámadása
  * Hadosztályok átcsoportosítása

## Használati eset diagram
![use-case](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/use_case_model.png.png)

## Folyamatok pontos menete
### Játék létrehozásának folyamata
1. A felhasználó az oldalra lépve saját nevet állít be magának
2. A főoldalon a Játék létrehozása gombra kattintva új oldalra érkezik
3. Az új oldalon beállítja a játékosok számát
4. A Játék indítása gombbal elindítja a játékot

## Képernyőtervek
### Hadosztályok elhelyezése - Rizikó kártya beváltása
![Hadosztályok elhelyezése, Rizikó kártya beváltása](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/kepernyoterv_hadosztalyok_elhelyezese.png)
### Lobby
![Lobby](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/kepernyoterv_lobby.png)
### Támadás
![Támadás](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/kepernyoterv_tamadas.png)
### Átcsoportosítás
![Átcsoportosítás](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/kepernyoterv_atcsoportositas.png)

## Végső megvalósítás kinézete
### KezdőKépernyő
![Kezdőképernyő](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/vegso_megvalositas_kinezete.png)
### Hadosztályok elhelyezése
![Hadosztályok elhelyezése](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/vegso_megvalositas_kinezete_had_elh.png)
### Támadás
![Támadás](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/vegso_megvalositas_kinezete_had_tamadas.png)
### Elfoglalt kontinens
![Elfoglalt kontinens](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/vegso_megvalositas_kinezete_elfoglalt_k.png)

## Osztálydiagramok
### Controller réteg
![Controller](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/osztalydiagram_controller.png)
### Model réteg
![Model](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/osztalydiagram_model.png)
### View réteg
![View](https://github.com/HunJohnny1989/Risk/blob/master/EA_images/osztalydiagram_view.png)

## Implementáció
### Fejlesztői környezet bemutatása
**Lokális környezet**
* Github account szükséges
* Github kódtár létrehozása és klónozása (git clone https://...)
* Külön mappa létrehozása a beadandó feladatnak
* NetBeans letöltése és telepítése (JDK-val együtt, amennyiben nincs a gépen)
* NetBeans elindítása, majd a beadandó program NetBeans projektjének importálása
* Ezután elkezdhetjük a kód írását
* NetBeans-en belül mentjük a változásokat
* A terminál segítségével a git add, git commit, git push parancsokkal feltöltjük a változásokat
* A Github oldalán leellenőrizhetjük a munkánkat

### Könyvtárstruktúrában lévő mappák funkciójának bemutatása
* Risk
  * src
    * model - Az üzleti logikát, illetve a játék fő komponenseinek osztályait tartalmazza
      * Battle.java
      * BattleResult.java
      * Color.java
      * Continent.java
      * Dice.java
      * GameField.java
      * Mission.java
      * MissionAgent.java
      * MissionCard.java
      * Model.java
      * Player.java
      * RiskCard.java
      * Territory.java
    * controller - A játék vezérlőjének osztályát tartalmazza
      * Controller.java
    * .idea - .xml fájlok gyűjteménye

## Szekvenciadiagram

## Tesztelés
### Tesztesetek felsorolása

## Felhasználói dokumentáció
### A futtatáshoz ajánlott hardver-, szoftver konfiguráció

Operációs rendszer: Windows 7/ Windows 10 / Ubuntu 
Egyéb: Java 8

### Telepítés lépései: hogyan kerül a Githubról a célgépre a program, hogyan kell elindítani

#### Kód letöltése:
* ZIP letöltése
* https://github.com/HunJohnny1989/Risk klónozása (terminál futtatása + git clone ..)

#### Terminálban a Risk mappában elvégzendő műveletek:
* kód fordítása a javac paranccsal
* kód futtatása a java paranccsal
Illetve használhatjuk valamenyik kedvelt IDE-t is, ekkor nyissuk meg a Risk projektet és futtassuk.

### A program használata
Program indítása után várni kell, amíg a képernyő betöltődik.
A bal felső sarokban a soron következő játékos nevét, színét, illetve az adott fázist látjuk.

**Első lépés a hadosztályok elhelyezése.**

Ekkor kattintsunk arra a területre, amelyre hadosztályokat szeretnénk elhelyezni, majd a felugró ablakon állítsuk be, hány hadosztállyal szeretnénk növelni az adott területen levőket.
Ezt addig folytatjuk, amíg el nem fogynak az elhelyezésre kapott hadosztályaink (9 db).

**Miután minden játékos végzett az elhelyezéssel, a második fázis a támadás.**

Jelöljük ki azt a területünket, ahonnan támadást szeretnénk indítani.
Ekkor a szomszédos támadható területeket kijelöli a program, nekünk csak ki kell választani kattintással, majd a felugró ablakon meg kell adnunk, hány hadosztállyal indítunk támadást.
Amennyiben megnyerjük a támadást, az ismét felugró ablakon az áthelyezendő hadosztályok számát adhatjuk meg.
Támadás befejezéséhez kattintsunk a jobb felső sarokban található gombra.


***

# Második félév - Részletes ütemterv
Október 18 | Október 25 | November 8 | November 29 | December 13 
------------ | ------------- | ------------- | ------------- | ------------- 
**Továbbfejlesztési tervek véglegesítése** | **Eredeti verzió kijavítása** | **Továbbfejlesztések megvalósítása** | **Továbbfejlesztések tesztelése** | **Dokumentáció befejezése**
Fejlesztések elkezdése, rétegek átrendezése, hálózati előkészületek | Funkcionális követelmények ellenőrzése, kimaradt funkciók befejezése, hálózattal kapcsolatos kutatás | Model, View, Controller hálózattal való megvalósítása | Verifikáció, Validáció | Végleges dokumentáció befejezése, osztálydiagram frissítése, játék bemutatása

![](https://github.com/HunJohnny1989/Risk/blob/master/doc_images/feladatkiosztas.png)

![](https://github.com/HunJohnny1989/Risk/blob/master/doc_images/tovabbfejlesztesi_terv.png)

## Könyvtárstruktúrában lévő mappák funkciójának bemutatása
* Risk
    * Source Packages : Forráskódokat tartalmazó mappa
        * .idea
        * controller : A program vezérléséért felelős kódfájlok gyűjteménye
        * model : A program modelrétegét alkotó objektumok forráskódjai
        * model.dto
        * network : : A program hálózati rétegéhez kapcsolódó forráskódok
        * network.converter
        * view : A program felhasználói felületét képező elemek forráskódjai
    * Test Packages : Tesztfájlokat tartalmazó mappa
        * model

## Szekvencia diagramok

* Szerver-Kliens kapcsolódás

![](https://github.com/HunJohnny1989/Risk/blob/master/doc_images/ServerClientConnect.png)

* Terület támadása

![](https://github.com/HunJohnny1989/Risk/blob/master/doc_images/AttackTerritory.png)

## Tesztelés
### Tesztesetek felsorolása
#### model réteg tesztelése
* testIsPlayerDead: 'Model.isPlayerDead(Player): boolean' tesztelése, amivel eldöntjük hogy egy konkrét játékos játékban van-e.
* testParseContinent: 'Continent.parseContinent(continentName: String): Continent' tesztelése: megfelelően töltjük-e be a kontinenseket a szövegfájlból.
* testHasOccupiedContinents: 'Player.hasOccupiedContinents(Continent... continents): boolean' tesztelése, amivel eldöntjük hogy egy konkrét játékos elfoglalta-e az összes felsorolt kontinenst. Ezt a feladatkártyák teljesítésének ellenőrzéséhez használjuk.

#### Fekete doboz tesztelés
**Feladat** | **Elvárt kimenet** | **Sikeres**
------------ | ------------- | ------------- 
Risk.jar-t elindítva a Create gombra kattintás | Szerver elindult | Igen
Risk.jar-t elindítva a Connect gombra kattintás | Szerverhez kapcsolódás | Igen
Megadott számú játékossal kapcsolódás | Megjelenik a játék felülete | Igen
Ablak bezárás megerősítése | Kliens és az ablak bezáródik | Igen
Területre kattintás, abban a fázisban, amikor másik játékoson a sor | Nem történik semmi | Igen
Területre kattintás, abban a fázisban, amikor a játékoson a sor | Felugró ablak a letehető hadosztályokkal | Igen
Másik területre kattintás | Terület támadása | Igen

## Felhasználói dokumentáció kiegészítése

### A futtatáshoz ajánlott hardver-, szoftver konfiguráció

* Operációs rendszer: Windows 7/ Windows 10
* NetBeans, Java 8, Git

### Telepítés lépései: hogyan kerül a Githubról a célgépre a program, hogyan kell elindítani
* NetBeans megfelelő verziójának telepítése
* https://github.com/HunJohnny1989/Risk/ oldalon jobb oldalon található Clone ikonra kattintva másoljuk ki az ott látható linket
* Parancssorban: git clone <link>
* Nyissuk meg a NetBeanst
* Importáljuk be a Risk NetBeans projektjét a letöltött mappából
* Run > Build project
* A NetBeans consoljából másoljuk ki a megadott parancsot
* Parancssorban futtassuk a parancsot

### A program használata
* A Risk.jar fájlt megnyitva a csúszkán válasszuk ki, hogy hány játékossal szeretnénk játszani, majd kattintsunk a Create gombra
* A Risk.jar fájlt újra futtassuk és egy nevet megadva a Connect gombbal kapcsolódjunk a játékhoz
* Megfelelő számú játékos kapcsolódása után a képernyőn megjelenik a játék felülete, illetve egy Chat ablak, ahol a többi játékossal kommunikálhatunk
* A játékfelület felső részén látjuk, hogy ki a következő játékos, milyen színnel rendelkezik a saját felhasználó, melyik fázisban található a játék
* A játékszabályoknak megfelelően folytathatjuk a játékot, amíg be nem zárjuk az ablakot, vagy véget nem ér a játék

