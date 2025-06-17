# Dokumentacija razvitih funkcij

Ta razdelek opisuje tehnično izvedbo ključnih funkcij EchoDrive.

### 1. Funkcija: Model prepoznavanja glasovnih ukazov

* **Namen izvedbe:** Razumevanje fiksnega nabora ukazov (npr. »Vklopi radio«), ki jih izgovori kateri koli pooblaščeni uporabnik. Ta model se osredotoča na to, *kaj* je rečeno, ne na to, *kdo* je to rekel.
* **Metoda izvedbe:**
* **Tehnologija:** Model globokega učenja Keras/TensorFlow.
* **Arhitektura:** Uporablja se konvolucijska nevronska mreža (CNN). Zvočni ukazi so predhodno obdelani v 2D spektrograme (vizualna predstavitev frekvence zvoka skozi čas).
* **Potek dela:** Slike spektrogramov se vnesejo v CNN, ki je bil usposobljen za njihovo razvrščanje v eno od vnaprej določenih kategorij ukazov (npr. »povečaj_glasnost«, »vklop_zvoka«). Model (`neuronska_projekat.py`) napove, kateri ukaz je bil izrečen.

### 2. Funkcija: Model prepoznavanja govorca

* **Namen implementacije:** Deluje kot varnostna plast, ki zagotavlja, da se EchoDrive odziva le na ukaze predhodno vpisanega, pooblaščenega voznika.
* **Metoda implementacije:**
* **Tehnologija:** Model globokega učenja Keras/TensorFlow.
* **Arhitektura:** Uporablja se ločen CNN, usposobljen na edinstvenih značilnostih (glasovnem odtisu) glasu določenega uporabnika.
* **Potek dela:** Med vpisom (`neuronska_barve.py`) se zvočni vzorci uporabnika pretvorijo v spektrograme in se uporabijo za učenje modela. Med delovanjem ta model najprej preveri dohodni glasovni ukaz. Če glas razvrsti kot "pooblaščen", se ukaz posreduje modelu glasovnih ukazov. V nasprotnem primeru se prezre.

### 3. Funkcija: Porazdeljen sistem prek ZeroTier in MQTT

* **Namen izvedbe:** Ločiti nalogo zajemanja zvoka (lahka rešitev) od naloge obdelave z umetno inteligenco (računalniško zahtevna) in omogočiti varno komunikacijo prek katere koli internetne povezave.
* **Način izvedbe:**
* **Tehnologija:** Sistem uporablja odjemalca za virtualno omrežje **ZeroTier** in knjižnico **Paho-MQTT**.
* **Potek dela:**
1. **Omrežna plast:** Tako odjemalski kot strežniški računalnik se najprej povežeta z zasebnim virtualnim omrežjem z uporabo odjemalca ZeroTier. To zagotavlja stabilen in varen naslov IP za vsak računalnik, ne glede na njegovo fizično lokacijo.
2. **Zajem zvoka:** Skript `sender.py` na odjemalskem računalniku zajame zvok iz mikrofona.
3. **Sporočanje:** Ti zvočni podatki so objavljeni v temi MQTT (npr. `echodrive/audio`). Odjemalec je konfiguriran tako, da to sporočilo pošlje na IP-naslov strežnika ZeroTier.
4. **Obdelava:** Glavna aplikacija `vse_gui.py` na strežniškem računalniku se naroči na temo MQTT. Ko prejme zvočne podatke, jih obdela z modeli umetne inteligence.
5. **Povratne informacije:** Po uspešnem prepoznavanju ukaza strežniški skript sproži funkcijo za posodobitev grafičnega uporabniškega vmesnika PyQt5 in zagotovi vizualne povratne informacije.