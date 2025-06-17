Ta razdelek opisuje tehnično izvedbo ključnih komponent EchoDrive.

### 1. Funkcija: Model prepoznavanja glasovnih ukazov
* **Namen izvedbe:** Razvrstitev govorjenega zvočnega ukaza v eno od 12 vnaprej določenih kategorij. Ta model je učen s skriptom `neuronska_projekt.py`.
* **Metoda izvedbe:**
* **Tehnologija:** Konvolucijska nevronska mreža (CNN) TensorFlow/Keras.
* **Potek dela:** Skript vzame surove datoteke `.wav` iz imenika `wav_commands`, uporabi povečanje podatkov (premik višine tona, časovno raztezanje, dodajanje šuma) za povečanje robustnosti in jih pretvori v Melove spektrograme. Ti spektrogrami se uporabljajo za učenje CNN. Končni učen model je shranjen kot `keras_model.h5`.

### 2. Funkcija: Model prepoznavanja govorca
* **Namen implementacije:** Prepoznati, ali je govorec eden od pooblaščenih uporabnikov (`DJORDJE`, `LAN`, `NJEGOS`). To zagotavlja plast varnosti. Model je usposobljen s skriptom `neuronska_barve.py`.
* **Metoda implementacije:**
* **Tehnologija:** TensorFlow/Keras CNN.
* **Potek dela:** Skript obdeluje datoteke `.wav`, poimenovane z imenom določenega govorca. Generira Melove spektrograme in jih uporabi za učenje CNN za razvrščanje glasovnih odtisov. Končni model je shranjen kot `govornik_model.h5`. Logika napovedovanja vključuje prag zaupanja in meje za razvrščanje neznanih govorcev kot "NEPOZNATO".

### 3. Funkcija: Porazdeljen prenos zvoka
* **Namen implementacije:** Ločiti lahko nalogo zajemanja zvoka od naloge obdelave z umetno inteligenco, ki zahteva veliko virov, kar jim omogoča delovanje na različnih računalnikih.
* **Metoda implementacije:**
* **Tehnologija:** Sistem uporablja **ZeroTier VPN** za varno omrežje, **MQTT posrednika** za sporočanje in Python knjižnico **Paho-MQTT**.
* **Potek dela:**
1. **Odjemalec (`sender.py`):** Preprost grafični uporabniški vmesnik `tkinter` posname 3-sekundni zvočni posnetek z uporabo `sounddevice`. Nato objavi surove zvočne bajte v temi MQTT `audio/files/new`.
2. **Strežnik (`reciever.py`):** Python skript brez glave se naroči na temo `audio/files/new`. Po prejemu sporočila zapiše koristni tovor (zvočne bajte) v lokalno datoteko: `received_audio_files/temp_file.wav` in prepiše prejšnjo.

### 4. Funkcija: Glavni grafični uporabniški vmesnik in logika aplikacije
* **Namen implementacije:** Zagotoviti osrednji uporabniški vmesnik za obdelavo zvočnih datotek in nadzor funkcij vozila. To ureja `vse_gui.py`.
* **Metoda implementacije:**
* **Tehnologija:** `tkinter` za grafični uporabniški vmesnik, `Pillow` za prikaz slik/GIF-ov in `spotipy` za komunikacijo s Spotify API-jem.
* **Potek dela:** Grafični uporabniški vmesnik ni neposredno povezan s sprejemnikom MQTT. Uporabnik mora ročno sprožiti pogovorno okno datoteke, da izbere datoteko `.wav`, ki jo je shranil skript `reciever.py`. Ko je datoteka naložena, grafični uporabniški vmesnik pokliče funkcije za nalaganje modelov govorca in ukazov, izvede napovedi in posodobi oznake. Če je zaznan veljaven ukaz prepoznanega govorca, medtem ko je AI "ON", izvede ustrezno dejanje. Na primer, pokliče `sp.next_track()` za nadzor Spotifyja ali `webbrowser.open("https://www.google.com/maps")` za navigacijo.