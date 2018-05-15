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