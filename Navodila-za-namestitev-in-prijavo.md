# Navodila za namestitev in prijavo

EchoDrive uporablja porazdeljeno arhitekturo, povezano prek omrežja ZeroTier VPN. Konfigurirati morate dve ločeni komponenti: **strežnik** (ki izvaja modele umetne inteligence in grafični uporabniški vmesnik) in **odjemalec** (ki zajame zvok).

### 1. korak: Klonirajte repozitorij projektov

Na **obeh** strežniških in odjemalskih računalnikih odprite terminal ali ukazni poziv in klonirajte repozitorij:

```bash
git clone https://github.com/Djordje04/EchoDrive.git
cd EchoDrive
```

### 2. korak: Konfigurirajte omrežje ZeroTier VPN

Ta korak ustvari varno, zasebno omrežje za komunikacijo med odjemalcem in strežnikom prek interneta.

1. **Namestite ZeroTier:** Na **obeh** računalnikih prenesite in namestite odjemalca ZeroTier One z uradnega [spletnega mesta ZeroTier](https://www.zerotier.com/download/).

2. **Pridružite se omrežju:** Na **obeh** računalnikih odprite terminal (Linux/macOS) ali PowerShell kot skrbnik (Windows) in se pridružite omrežju ZeroTier vašega projekta. **Zamenjajte `[VAŠ_ID_OMREŽJA]` z dejanskim 16-mestnim ID-jem omrežja.**
```bash
zerotier-cli join [VAŠ_ID_OMREŽJA]
```

3. **Pooblastite naprave:** Pojdite na [nadzorno ploščo ZeroTier Central](https://my.zerotier.com/). Za vaše omrežje boste videli dve novi napravi. Označite polje v stolpcu »Pooblastilo?« za obe napravi, da ju pooblastite.

4. **Preverite povezavo:** Na nadzorni plošči ZeroTier si oglejte »upravljane IP-naslove«, dodeljene vašemu strežniku in odjemalskemu računalniku. Na odjemalskem računalniku poskusite `ping` IP-naslovu ZeroTier strežniškega računalnika, da potrdite, da lahko komunicirata.

### 3. korak: Namestitev odvisnosti

1. Na **obeh** računalnikih ustvarite novo datoteko z imenom `requirements.txt` v mapi `EchoDrive`.

2. Kopirajte in prilepite naslednje besedilo v to datoteko:
```
numpy
librosa
tensorflow
scikit-learn
paho-mqtt
sounddevice
scipy
PyQt5
```

3. Na **obeh** računalnikih zaženite v terminalu naslednji ukaz, da namestite vse potrebne knjižnice:
```bash
pip install -r requirements.txt
``````

### 4. korak: Usposabljanje modelov umetne inteligence (strežniški računalnik)

Preden zaženete aplikacijo, morate usposobiti modele na **strežniškem računalniku**.

1. **Usposobite model prepoznavanja ukazov:** Ta model se nauči razumeti splošne ukaze.
```bash
python neuronska_projekat.py
```

2. **Vpis pooblaščenega gonilnika (prepoznavanje govorca):** Ta model se nauči prepoznati vaš edinstven glas. Sledite vsem pozivom na zaslonu.
```bash
python neuronska_barve.py
``````

### Korak 5: Zagon EchoDrive

1. **Zaženite strežnik:** Na strežniškem računalniku zaženite glavno aplikacijo. S tem se zažene poslušalnik MQTT in grafični uporabniški vmesnik.
```bash
python vse_gui.py
```

2. **Zaženite odjemalca:** Na odjemalskem računalniku (tistem z mikrofonom) zaženite skript pošiljatelja. **Pomembno:** Morda boste morali ta skript urediti, da bo za povezavo MQTT uporabljal **IP-naslov strežnika ZeroTier**.
```bash
# Preverite ime skripta pošiljatelja na strani odjemalca.
python sender.py
``````

### Korak 6: Prijava in uporaba sistema

"Prijava" v EchoDrive se izvede z vašim glasom.

1. Prepričajte se, da se tako strežniški kot odjemalski skript izvajata in sta povezana prek ZeroTier.
2. Izgovorite aktivacijski ukaz: `AI ON`.
3. Sistem je zdaj aktiven. Model prepoznavanja govorca bo obdelal ukaze le, če prepozna vaš predhodno vpisan glas. Zdaj lahko uporabite druge funkcionalne ukaze.