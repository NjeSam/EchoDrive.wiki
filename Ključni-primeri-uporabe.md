# Ključni primeri uporabe

Tukaj je pet najpogostejših načinov uporabe EchoDrive.

### 1. Registracija glasu novega voznika
* **Kaj želi uporabnik storiti:** Avtorizirati novega voznika, da se bo sistem odzval na njegove glasovne ukaze.
* **Koraki implementacije:**
1. Na strežniškem računalniku se v terminalu pomaknite do imenika projekta.
2. Zaženite skript za registracijo glasu: `python neuronska_barve.py`.
3. Sledite navodilom na zaslonu, ki bodo uporabnika pozvala, naj izgovori vrsto fraz, da zajame svoj edinstven glasovni odtis.
4. Počakajte, da skript potrdi, da je bil model uspešno naučen in shranjen.
* **Rezultat:** Sistem ima zdaj glasovni odtis za novega voznika. Glavna aplikacija bo lahko preverila njegovo identiteto, preden bo sprejela ukaze.

### 2. Vklop klimatske naprave
* **Kaj želi uporabnik storiti:** Ohladiti kabino avtomobila, ne da bi pri tem spustil roke z volana.
* **Koraki implementacije:**
1. Prepričajte se, da se aplikacije strežnika EchoDrive (`vse_gui.py`) in odjemalca (`sender.py`) izvajajo in so povezane prek ZeroTier.
2. Če je sistem izklopljen, recite `AI ON`.
3. Ko je sistem aktiven, recite `TURN ON THE CLIMAT CONDITIONER`.
* **Rezultat:** Grafični uporabniški vmesnik se bo vizualno posodobil in prikazal, da je klimatska naprava zdaj aktivna.

### 3. Upravljanje glasnosti radia
* **Kaj želi uporabnik storiti:** Prilagodite glasnost glasbe med vožnjo.
* **Koraki implementacije:**
1. Prepričajte se, da se aplikacije EchoDrive izvajajo in da je umetna inteligenca vklopljena.
2. Za povečanje glasnosti recite `TURN THE VOLUME`.
3. Za zmanjšanje glasnosti recite `TURN THE VOLUME`.
* **Rezultat:** Glasnost radia se ustrezno prilagodi. Grafični uporabniški vmesnik prikazuje novo raven glasnosti.

### 4. Izklop radia
* **Kaj želi uporabnik storiti:** Hitro utišajte radio, da se lahko pogovori s sopotnikom ali osredotoči na prometno situacijo.
* **Koraki implementacije:**
1. Prepričajte se, da aplikacije EchoDrive delujejo in da je umetna inteligenca vklopljena.
2. Izgovorite »IZKLJUČI ZVOK RADIA«.
* **Rezultat:** Zvok radia je izklopljen in grafični uporabniški vmesnik prikaže ikono »Izklopljeno«.

### 5. Aktiviranje navigacije
* **Kaj želi uporabnik storiti:** Prikličite navigacijski zemljevid, da si ogledate svojo pot.
* **Koraki implementacije:**
1. Prepričajte se, da aplikacije EchoDrive delujejo in da je umetna inteligenca vklopljena.
2. Izgovorite »VKLOPITE NAVIGACIJO«.
* **Rezultat:** Grafični uporabniški vmesnik preklopi na navigacijski pogled in prikaže zemljevid.