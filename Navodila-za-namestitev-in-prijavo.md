EchoDrive je večkomponentni sistem. Ta priročnik zajema nastavitev odjemalca, strežnika in zahtevanih storitev.

### 1. korak: Predpogoji

1.  **Poverilnice za Spotify API:**
    *   Pojdite na [Nadzorno ploščo za razvijalce Spotify](https://developer.spotify.com/dashboard/).
    *   Ustvarite novo aplikacijo.
    *   Zapišite si **Client ID** in **Client Secret**.
    *   Pojdite na »Edit Settings« in dodajte `http://127.0.0.1:8000/callback` kot URI za preusmeritev.
2.  **Nastavitev ZeroTier:**
    *   Namestite odjemalca ZeroTier One na strežnik in odjemalski računalnik.
    *   Ustvarite zasebno omrežje na nadzorni plošči ZeroTier.
    *   Naj se oba računalnika pridružita omrežju in ju avtorizirajte. Zapišite si **IP-naslov strežnika ZeroTier**.
3.  **MQTT Broker:**
    *   Namestite in zaženite MQTT posrednika (kot je Mosquitto) na strežniškem računalniku ali drugem dostopnem računalniku. Prepričajte se, da je dosegljiv prek omrežja ZeroTier.

### 2. korak: Kloniranje repozitorija in namestitev odvisnosti

Izvedite ta dejanja na **strežniških** in odjemalskih računalnikih.

1.  Klonirajte repozitorij:
    ```bash
    git clone https://github.com/Djordje04/EchoDrive.git
    cd EchoDrive
    ```
2.  Namestite knjižnice Python:
    ```bash
    pip install numpy librosa tensorflow scikit-learn paho-mqtt sounddevice scipy pillow spotipy
    ```

### 3. korak: Posodobite kodo s svojimi poverilnicami

1.  **Na strežniškem računalniku** odprite datoteko `vse_gui.py` in zamenjajte poverilnice za Spotify s svojimi:
    ```python
    sp = spotipy.Spotify(auth_manager=SpotifyOAuth(
        client_id="YOUR_CLIENT_ID_HERE",
        client_secret="YOUR_CLIENT_SECRET_HERE",
        redirect_uri="http://127.0.0.1:8000/callback",
        scope="user-modify-playback-state user-read-playback-state"
    ))
    ```
2.  **Na odjemalskem računalniku** odprite `sender.py` in se prepričajte, da je `MQTT_BROKER_ZT_IP` nastavljen na IP naslov vašega strežnika ZeroTier.
3.  **Na strežniškem računalniku** odprite `reciever.py` in se prepričajte, da je `MQTT_BROKER_ZT_IP` nastavljen na IP naslov vašega strežnika.

### 4. korak: Priprava podatkov in učenje modelov (strežniški računalnik)

Oba modela morate usposobiti z uporabo lastnih glasovnih podatkov.

1.  **Priprava zvočnih podatkov:** Datoteke `.wav` shranite v mapo z imenom `wav_commands`. Datoteke morajo biti poimenovane glede na ukaz in govorca, na primer: `TURN ON THE RADIO DJORDJE 1.wav`, `TURN ON THE RADIO LAN 1.wav` itd.

2.  **(Opcijsko) Pred-procesiranje spektrogramov:** Skript `spektrogrami_barva.py` lahko uporabite za pretvorbo in razvrščanje `.wav` datotek v `.npy` datoteke s spektrogrami. Ta korak ni nujen, saj glavni skripti za učenje to naredijo sproti.

3.  **Učenje modela za ukaze (`keras_model.h5`):**
    *   Zaženite učni skript: `python neuronska_projekt.py`
    *   Ko ste pozvani, vnesite `1` za začetek učenja.

4.  **Učenje modela za govorce (`govornik_model.h5`):**
    *   Zaženite učni skript: `python neuronska_barve.py`
    *   Ko ste pozvani, vnesite `1` za začetek učenja.

### 5. korak: Zagon celotne aplikacije

To zahteva zagon treh ločenih skript v treh ločenih terminalih.

1.  **Na strežniškem računalniku (Terminal 1):** Zaženite avdio sprejemnik. Ta skript bo poslušal dohodni zvok in ga shranil.
    ```bash
    python reciever.py
    ```
2.  **Na odjemalskem računalniku (Terminal 2):** Zaženite GUI za pošiljanje. To je aplikacija, ki jo uporablja voznik.
    ```bash
    python sender.py
    ```
3.  **Na strežniškem računalniku (Terminal 3):** Zaženite glavni GUI aplikacije.
    ```bash
    python vse_gui.py
    ```

### 6. korak: Potek dela in uporaba

1.  Na odjemalskem računalniku kliknite gumb **»Record & Send (3s)«** in izgovorite ukaz.
2.  Skript `reciever.py` na strežniku bo shranil zvok kot `received_audio_files/temp_file.wav`.
3.  V glavnem GUI (`vse_gui.py`) na strežniku kliknite gumb **»Izberi WAV datoteko«**.
4.  Pomaknite se do mape `received_audio_files` in izberite `temp_file.wav`.
5.  GUI se bo posodobil, prikazal prepoznanega govorca in ukaz ter izvedel ustrezno dejanje (npr. predvajanje glasbe Spotify).