Osnovni potek dela za vsak primer uporabe vključuje tri korake: pošiljanje zvoka iz odjemalca, njegov prejem na strežniku in obdelavo z glavnim grafičnim uporabniškim vmesnikom.

### 1. Avtorizacija glasu novega voznika
*   **Kaj želi uporabnik storiti:** Naučiti sistem prepoznati njegov glas, da lahko izvaja njegove ukaze.
*   **Koraki implementacije:**
    1.  Datoteke `.wav`, ki vsebujejo glas novega voznika, postavite v mapo `wav_commands`. Imena datotek morajo vsebovati ime voznika (npr. `TURN UP THE VOLUME NJEGOS.wav`).
    2.  Na strežniškem računalniku odprite terminal in zaženite skript za učenje prepoznavanja govorca: `python neuronska_barve.py`.
    3.  Ko ste pozvani, vnesite `1` za začetek učenja.
    4.  Počakajte, da skript potrdi, da je bil model (`govornik_model.h5`) uspešno shranjen.
*   **Rezultat:** Sistem je zdaj usposobljen za prepoznavanje glasu novega voznika.

### 2. Predvajanje glasbe na Spotifyju
*   **Kaj želi uporabnik storiti:** Med vožnjo začeti prostoročno predvajati glasbo.
*   **Koraki implementacije:**
    1.  V odjemalski aplikaciji (`sender.py`) pritisnite **"Record & Send"**.
    2.  Izgovorite ukaz: `TURN ON THE RADIO`.
    3.  V strežniški aplikaciji (`vse_gui.py`) kliknite **"Izberi datoteko WAV"**.
    4.  Odprite datoteko `received_audio_files/temp_file.wav`.
*   **Rezultat:** Če je govorec prepoznan in je umetna inteligenca VKLOPLJENA, bo Spotify začel predvajati glasbo. Grafični uporabniški vmesnik se bo posodobil in prikazal prepoznani ukaz.

### 3. Preskok na naslednjo skladbo
*   **Kaj želi uporabnik storiti:** Spremeniti trenutno predvajano skladbo na Spotifyju.
*   **Koraki implementacije:**
    1.  V odjemalski aplikaciji (`sender.py`) pritisnite **"Snemaj in pošlji"**.
    2.  Izgovorite ukaz: `SWITCH THE RADIO STATION`.
    3.  V strežniški aplikaciji (`vse_gui.py`) kliknite **"Izberi datoteko WAV"** in odprite `temp_file.wav`.
*   **Rezultat:** Spotify preskoči na naslednjo skladbo v čakalni vrsti ali na seznamu predvajanja.

### 4. Prilagajanje glasnosti glasbe
*   **Kaj želi uporabnik storiti:** Povečati ali zmanjšati glasnost glasbe.
*   **Koraki implementacije:**
    1.  V odjemalski aplikaciji (`sender.py`) pritisnite **"Snemaj in pošlji"**.
    2.  Izgovorite ukaz: `TURN UP THE VOLUME` ali `TURN DOWN THE VOLUME`.
    3.  V strežniški aplikaciji (`vse_gui.py`) kliknite **»Izberi datoteko WAV«** in odprite `temp_file.wav`.
*   **Rezultat:** Glasnost predvajanja Spotifyja se poveča ali zmanjša za 15 %.

### 5. Odpiranje navigacije
*   **Kaj želi uporabnik storiti:** Pridobiti navodila, ne da bi umaknil roke z volana.
*   **Koraki implementacije:**
    1.  V odjemalski aplikaciji (`sender.py`) pritisnite **»Posnemi in pošlji«**.
    2.  Izgovorite ukaz: `TURN ON THE NAVIGATION`.
    3.  V strežniški aplikaciji (`vse_gui.py`) kliknite **»Izberi datoteko WAV«** in odprite `temp_file.wav`.
*   **Rezultat:** Odpre se nov zavihek spletnega brskalnika na `https://www.google.com/maps`.