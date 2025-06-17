# Specifikacije projekta: EchoDrive

## 1. Uvod

### 1.1 Namen projekta
Projekt EchoDrive je sistem za kabino z glasovnim upravljanjem za avtomobile. Njegov glavni namen je izboljšati varnost voznikov, saj uporabnikom omogoča upravljanje ključnih funkcij vozila – kot so klimatska naprava, radio in navigacija – z uporabo glasovnih ukazov. To zmanjšuje motnje in vozniku omogoča, da ima roke na volanu in oči na cesti.

### 1.2 Uporabniške skupine in potrebe
* **Uporabniška skupina:** Dnevni vozniki in vozniki na dolge razdalje.
* **Potrebe:** Ti uporabniki potrebujejo varen in intuitiven način interakcije z infozabavnimi in komfortnimi sistemi avtomobila, ne da bi pri tem odvrnili pozornost od vožnje. Igranje z zasloni na dotik ali fizičnimi gumbi je lahko moteče in nevarno. EchoDrive obravnava potrebo po prostoročnem sistemu za upravljanje, ki ohranja pozornost.

### 1.3 Opis rešitve
EchoDrive je porazdeljena aplikacija, ki uporablja strojno učenje za prepoznavanje glasovnih ukazov in pooblaščenih govorcev. Sistem deluje prek varnega omrežja **ZeroTier VPN**, kar omogoča prilagodljivo in oddaljeno komunikacijo med komponentami.

Odjemalska komponenta zajame voznikov glas in ga prek posrednika sporočil MQTT pošlje strežniku v obdelavo. Strežnik uporablja dva različna modela Keras: enega za preverjanje identitete govorca in drugega za interpretacijo ukaza. Po uspešnem prepoznavanju sistem izvede ustrezno funkcijo, ki je vizualno potrjena na grafičnem uporabniškem vmesniku.

---

## 2. Funkcionalne zahteve

### 2.1 Ključne funkcionalnosti
Sistem mora biti sposoben prepoznati in izvesti naslednje glasovne ukaze pooblaščenega uporabnika:

**Nadzor sistema:**
* `AI ON`: Aktivira sistem za prepoznavanje glasu.
* `AI OFF`: Deaktivira sistem za prepoznavanje glasu.

**Klimatska naprava:**
* `VKLOP KLIMATSKE NAPRAVE`
* `IZKLOP KLIMATSKE NAPRAVE`

**Upravljanje radia:**
* `VKLOP RADIO`
* `IZKLOP RADIO`
* `PREKLOP RADIO POSTAJE`
* `IZKLOP RADIO`
* `ZMANJŠAJ GLASNOST`

**Upravljanje navigacije:**
* `VKLOP NAVIGACIJE`
* `IZKLOP NAVIGACIJE`

### 2.2 Sistemske zahteve
* **Dva omrežno povezana računalnika/naprave:**
* **Odjemalski računalnik (v avtomobilu):** Naprava z mikrofonom za zagon skripte za pošiljanje zvoka.
* **Strežniški računalnik (obdelava):** Zmogljivejši stroj za zagon nevronskih mrež, posrednika MQTT in grafičnega uporabniškega vmesnika.
* **Programska oprema:** Python 3.8+, Git, **ZeroTier One Client**.
* **Operacijski sistem:** Windows, macOS ali Linux.
* **Omrežje:** Internetna povezava v obeh napravah.