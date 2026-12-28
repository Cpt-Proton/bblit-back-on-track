# Változások

## Beta 1.1 – Version support

### Saját kód
- A modnak mostantól saját kódja van, a BBLIT.exe. Az eredeti bugs.exe maradjon a mappában, mert a játék adatai abból jönnek, de a mod soha nem indítja el és nem módosítja.

### Verziótámogatás
- Az európai 1.0 mellett már az észak-amerikai 1.6 és az orosz 1.6 (CITY) kiadás is működik.
- Azok a lemezképek is települnek, amelyeken ugyanez a játék van, csak más a címkéjük.
- Ha a launcher nem ismeri a lemezedet, de minden rajta van, ami a játékhoz kell, akkor is telepítheted. Ilyenkor figyelmeztet, hogy ezt a kiadást még senki nem próbálta ki.
- Mindegyik lemezről ugyanaz a játék lesz: ami az európai változatban jobb volt az amerikainál, azt most mindenki megkapja.

### Orosz kiadás
- Angol és orosz nyelv közül választhatsz, és az új menük is megvannak oroszul.
- Az orosz betűk már nem csúsznak egymásra.
- A címképernyőn a logó mögül eltűnt a fekete téglalap.

### Launcher
- Rendesen lejátszódik a telepítés és a frissítés végi animáció: a nyúlüreg bezárul, majd kinyílik a launcherre. Eddig az ablak eltűnt, és csak másodpercekkel később ugrott fel egy új.
- Ha a telepítés nem sikerül, vagy megszakítod, minden bemásolt fájl eltűnik, még a legutolsó lépésnél is, így ugyanoda újra megpróbálhatod.
- Ha a kiválasztott mappában már van játék, vagy nincs elég hely, a telepítő azonnal szól, nem csak a Telepítés gomb után.
- A betöltés szövege és a telepítő saját hibaüzenetei is a választott nyelven jelennek meg.
- A felhasználási feltételek rendesen látszanak, felesleges jelek nélkül.

### Apróságok
- A naplófájl angol lett, így a hibajelentéseket könnyebb elolvasni.
- A Gyorsmentések képernyő figyelmeztetése franciául és németül is elfér 4:3-ban.

**Frissítés:** a launcher mindent elintéz. Ha a ZIP-et használod, az új fájlok kicsomagolása után töröld a régi `bin\dsound.dll` fájlt, és a `bin\BBLIT.exe`-t indítsd.

## Beta 1.0.1

### Az én bányám!
- A bányában mindig az eredeti látótávolság érvényes, így a távolban semmi nem lebeg a sötétben.
- Felvehető az utolsó csillés rész eddig elérhetetlen aranyrépája.
- A sínszálak már nem tűnnek el a deszkák alatt a csille közelében.
- A Kalózöbölben a talaj már nem üt át az óriáskagylókon.
- Tapsi kezében már nem néma a fáklya.

## Beta 1.0 – az első nyilvános kiadás

Az európai 1.0-s PC-s kiadáshoz készült, más kiadást nem támogat.

### Az eredeti PC-s változat hibái
- **Indítás:** Az eredeti játékhoz bent kellett lennie a CD-nek, és kellett hozzá egy registry-bejegyzés is, amit a régi telepítő hozott létre. Modern Windowson sokszor el sem indult rendesen. Ez a változat telepítés nélkül, egy mappából fut Windows 10-en és 11-en. A játék eredeti fájljait nem módosítja, a javítások futás közben, a memóriában történnek.
- **Színek és fényerő:** A PC-s változat nagyjából fele olyan világos volt, mint a PlayStation-ös, a textúrák fakók és hidegek voltak, a fények és az átlátszó effektek pedig másképp keveredtek. A színeket, a fényerőt és az effekteket a PS1-es változathoz igazítottuk. Ahol a PC-s átirat a pályák színeit is átfestette (például a kalózkorszak egyes pályáin), ott visszakerültek az eredeti, sötétebb, alkonyi színek.
- **Grafikai hibák:** A PC-s átiratban rengeteg apró képhiba volt: sötét szegély a fák és a kerítések szélén, rések ott, ahol két felület összeér, vibráló talaj a távolban. A nyúlüregek pereme belesüllyedt a földbe, és még sok más. Ezek nagy részben javítva lettek.
- **Hang és zene:** Volt olyan hang, ami egyáltalán nem szólt (például az egyik forgó erőtér zúgása), és olyan is, ami gyorsítva, túl magasan (Tapsi búcsúja Merlintől). A távoli hangok halkabbak voltak a PS1-es változatnál. Halálnál és ellenőrzőpontnál a zene újrakezdődött. A szünetmenüben néha ok nélkül megszólalt rövid időre a játék zenéje. A teljes hangkezelés át lett nézve, és újra lett írva.
- **Térhangzás:** A bal és a jobb oldal fel volt cserélve – ami balról szólt, jobbról hallatszott –, és a távoli gépek hangja mind középre gyűlt. Egy hang akkor is az induló hangerején szólt, ha eltávolodtál tőle, a hallótávolságon kívüli hangok pedig lefoglalták a hanghelyeket, így zsúfolt helyeken új hangok vesztek el. A térhatás most a PS1-es változatot követi.
- **Szereplők és tárgyak:** Tapsi árnyéka és cipője belelógott a talajba, főleg lejtőn, az árnyékok pedig rávetültek a szereplőkre is. Hazel, a boszorkány haja a szemére lógott. Néhány tárgy átlátszott azon, ami előtte van, vagy fordítva. Ezek egyenként rendbe lettek téve, a PS1-es változattal összevetve.
- **Menük és feliratok:** A szünetmenü szürke fátyol helyett a PS1-es változathoz hasonlóan elsötétül, a nem kijelölt sorok olyan színűek, mint a PS1-es változatban. A címképernyő alsó felirata már nem túl nagy, és nem ég ki fehérre.
- **Kontroller:** A régi PC-s változat a mai kontrollerekkel alig boldogult. Xbox- és PlayStation (DualShock 4) kontrollerrel is működik, a gombok a PS1-es kiosztás szerint vannak, és a kontroller játék közben is csatlakoztatható.
- **Stabilitás és hibakeresés:** A játék stabilan fut modern hardveren is. Beépített logfájlt ír, amiben rögzíti az esetleges hibákat, illetve egy belső felvevő is bekapcsolható, ami rögzíti Tapsi mozgását, így minden visszajátszható, a hibák könnyebben megtalálhatóak.
- **Kamera:** Az eredeti kamera falak és tárgyak közelében egy-egy pillanatra beugrott, ettől rángatott a kép.

### Új funkciók
- **Preset-beállítások:** Három előbeállítás: Eredeti PS1, Hiteles és Modern. Mindegyik előbeállítás öt Videó-beállítást állít át. A Vsync és a teljes képernyő marad, ahogy beállítottad, és minden beállítás külön is módosítható.
- **Kétszeres látótávolság:** Kétszer olyan messzire látsz, mint a PS1-es változatban, és a szereplők meg a tárgyak a pályával együtt bukkannak elő a ködből. A Hiteles és a Modern előbeállításban alapból be van kapcsolva. Három pályán mindig az eredeti látótávolság marad: Szökésben a nyúl!, A bűvös nyúlfúvó és az Örvényszoba.
- **Fotómód:** A játék kamerája teljesen függetlenül irányítható. Akár le is lehet fixálni, és abból a szögből irányítani Tapsit. Beépített vezérlőkkel készíthetsz képet, és gyorsan vagy lassan is mozgathatod a kamerát – videófelvételhez is tökéletes.
- **Kameravezérlés:** Ha szeretnéd, a kamerát egérrel vagy a jobb karral szabadon forgathatod, saját érzékenységgel. Beállítható, hogy a kamera magától is forduljon-e, és hogy visszaálljon-e alaphelyzetbe. A pályák kényszerített kameraállásai is kikapcsolhatók.
- **Irányítás:** Klasszikus vagy modern (WASD) billentyűkiosztás, vagy akár teljesen saját. A kontroller gombjai átállíthatók, a rezgés olyan, mint a PS1-es változatban, az erőssége állítható. Felismeri az Xbox vagy PlayStation kontrollert, és annak megfelelő gombjeleket rajzol. (PlayStation-kontrollerhez a DS4Windows program ajánlott)
- **Új menürendszer:** Átlátható, az eredeti verzióhoz hű újragondolt menürendszer. A főmenüben minden beállítás állítható, új játék és Betöltés a mentések képeivel, gyorsmentések. Induláskor a PS1-es nyelvválasztó fogad, a bevezető logók átugorhatók, a gyors indítás egyből a menübe visz.
- **Előrehaladás:** Egy képernyőn látod korszakonként és pályánként, hol tartasz a játékban. Mutatja, miket gyűjtöttél össze, és hogy milyen képességeket szereztél. Innen bármelyik megnyitott pályára egyből át is ugorhatsz.
- **Csalások:** Új csalások menüpont, ahol aktiválható pl. a sérthetetlenség, vízen és láván járás, csúszásmentes jég, dupla vagy folyamatos ugrás, megállás nélküli gurulás, de Tapsi akár gyorsabban is futhat, vagy gyorsabban cipelheti a ládákat. Mind külön kapcsolható.
- **Pályaváltás:** Bármelyik pályára vagy pályarészre teleportálhatsz. Képes választóval tudod kiválasztani, hogy hova szeretnél menni.
- **Gyorsmentések:** Az emulátorokhoz hasonló gyorsmentés rendszer, amivel akár egy pálya közepén is menthetsz.
- **Nyelvválasztó:** Visszakerült az eredeti PS1-es nyelvválasztó, benne az összes kiválasztható eredeti nyelv + a magyar nyelv is bekerült.

### Megjelenítés és képfrissítés
- Saját, új megjelenítő: a játék ugyanazt mutatja, mint eddig, de a rajzolás a mai videokártyákhoz készült. OpenGL 3.3 kell hozzá; ha a gép nem tudja, vagy nem az európai 1.0-s kiadás van telepítve, egy hibaüzenet megmondja, mi hiányzik.
- Szélesvászon (16:9, 16:10, 21:9) helyes látószöggel, belső felbontás akár 4K-ig, és a feliratok a felbontással együtt nőnek.
- A játék továbbra is másodpercenként 30 lépéssel fut, mint a PS1-es változatban, de a lépések közé köztes képek kerülnek, így a mozgás a monitorhoz igazodva sima (60, 120 és 240 Hz-en is). Választható FPS-korlát (30 / 60 / 120 / 240), a vsync kikapcsolható.
- Az ablak átméretezhető, Alt+Enter vagy F11: keret nélküli teljes képernyő. A játék megjegyzi az ablak helyét és méretét.
