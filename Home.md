# Specifikacije projekta: EchoDrive

## 1. Uvod

### 1.1 Namen projekta
Projekt EchoDrive je sistem za kabino avtomobilov z glasovnim upravljanjem. Njegov glavni namen je izboljšati varnost voznikov, saj uporabnikom omogoča upravljanje ključnih funkcij vozila – kot so klimatska naprava, predvajanje glasbe Spotify in spletna navigacija – z glasovnimi ukazi. To zmanjšuje motnje in vozniku omogoča, da ima roke na volanu in oči na cesti.

### 1.2 Uporabniške skupine in potrebe
*   **Uporabniška skupina:** Dnevni vozniki in vozniki, ki uporabljajo Spotify za zabavo v avtomobilu.
*   **Potrebe:** Ti uporabniki potrebujejo varen in prostoročni način za interakcijo s sistemi svojega avtomobila, ne da bi pri tem preusmerjali pozornost z vožnje. Projekt obravnava potrebo po glasovno aktiviranem vmesniku, ki lahko razlikuje pooblaščene voznike in zanesljivo izvaja ukaze.

### 1.3 Opis rešitve
EchoDrive je porazdeljena aplikacija, ki uporablja strojno učenje in posrednika za sporočanje MQTT za obdelavo glasovnih ukazov. Odjemalska aplikacija (`sender.py`) posname voznikov glas in pošlje zvočno datoteko prek **ZeroTier VPN** na strežnik. Sprejemni skript (`reciever.py`) na strežniku shrani ta zvok.

Glavna grafična aplikacija (`vse_gui.py`) se nato uporabi za nalaganje prejete zvočne datoteke. Zvok obdeluje z uporabo dveh različnih modelov Keras:
1.  **Model prepoznavanja govorca** za preverjanje identitete voznika.
2.  **Model prepoznavanja ukazov** za interpretacijo ukaza.

Po uspešnem prepoznavanju sistem izvede ustrezno funkcijo, kot je odpiranje Google Zemljevidov v spletnem brskalniku ali upravljanje predvajanja Spotify prek svojega API-ja.

### 1.4 Fizična komponenta: 3D natisnjen nosilec
Poleg programske opreme smo zasnovali tudi 3D model nosilca za telefon v OpenSCAD. Namen nosilca je, da varno pritrdi napravo (telefon), na kateri teče odjemalska aplikacija `sender.py`, na zračnik v avtomobilu.

---

## 2. Funkcionalne zahteve

### 2.1 Ključne funkcionalnosti
Sistem mora biti sposoben prepoznati in izvesti naslednje glasovne ukaze pooblaščenega uporabnika:

**Nadzor sistema:**
*   `AI ON`: Aktivira sistem prepoznavanja glasu.
*   `AI OFF`: Deaktivira sistem prepoznavanja glasu.

**Klimatska naprava:**
*   `TURN ON THE AIR CONDITIONER`
*   `TURN OFF THE AIR CONDITIONER`

**Upravljanje glasbe Spotify:**
*   `TURN ON THE RADIO` (Predvaja Spotify)
*   `TURN OFF THE RADIO` (Ustavi Spotify)
*   `SWITCH THE RADIO STATION` (Preskoči na naslednjo skladbo)
*   `MUTE THE RADIO` (Nastavi glasnost na 0)
*   `TURN UP THE VOLUME`
*   `TURN DOWN THE VOLUME`

**Upravljanje navigacije:**
*   `TURN ON THE NAVIGATION` (Odpre Google Zemljevide v novem zavihku brskalnika)
*   `TURN OFF THE NAVIGATION`

### 2.2 Sistemske zahteve
*   **Dva omrežno povezana računalnika/naprave:** Odjemalski računalnik in strežniški računalnik.
*   **Programska oprema:** Python 3.8+, Git, **odjemalec ZeroTier One**, posrednik MQTT (npr. Mosquitto).
*   **Račun Spotify:** Potreben je račun Spotify.
*   **Poverilnice za Spotify API:** Veljavna podatka `client_id` in `client_secret` iz nadzorne plošče za razvijalce Spotify.

---

## 3. Zaključek

Projekt EchoDrive uspešno demonstrira izvedljivost porazdeljenega sistema za glasovno upravljanje v avtomobilskem okolju. Z uporabo dveh ločenih nevronskih mrež smo dosegli tako prepoznavanje ukazov kot tudi identifikacijo govorca, kar povečuje varnost in uporabnost sistema. Integracija s storitvami, kot sta Spotify in Google Maps, kaže na praktično vrednost projekta. Arhitektura, ki temelji na MQTT in ZeroTier, zagotavlja robustnost in prilagodljivost sistema.

## 4. Možnosti za prihodnji razvoj

Projekt postavlja odlične temelje za nadaljnje izboljšave:

*   **Obdelava v realnem času:** Namesto ročnega nalaganja datotek bi lahko sistem nadgradili tako, da `reciever.py` samodejno sproži obdelavo v `vse_gui.py`, kar bi omogočilo takojšen odziv.
*   **Razširitev nabora ukazov:** Dodajanje novih ukazov, kot so iskanje določene pesmi na Spotifyju, klicanje kontaktov ali pošiljanje sporočil.
*   **Izboljšanje odpornosti na hrup:** Učenje modelov na podatkih, posnetih v realnem avtomobilskem okolju z različnimi stopnjami hrupa v ozadju.
*   **Razvoj mobilne aplikacije:** Namesto `tkinter` GUI-ja za pošiljanje bi lahko razvili namensko mobilno aplikacijo za Android/iOS, ki bi poenostavila uporabo.
*   **Podpora za več jezikov:** Sistem bi lahko razširili za prepoznavanje ukazov v različnih jezikih.