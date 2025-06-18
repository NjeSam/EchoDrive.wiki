Ta razdelek podrobno opisuje tehnično izvedbo ključnih komponent projekta EchoDrive.

## 1. Jedro sistema: Nevronske mreže in spektrogrami

Osrednja ideja našega sistema je pretvorba zvočnih podatkov v slikovno obliko, ki jo lahko obdelujejo konvolucijske nevronske mreže (CNN), specializirane za prepoznavanje vzorcev v slikah. To dosežemo z **Melovimi spektrogrami**.

### Kaj je Melov spektrogram?
Melov spektrogram je 2D vizualna predstavitev zvoka.
*   **Os X** predstavlja čas.
*   **Os Y** predstavlja frekvenco, prilagojeno Melovi lestvici, ki posnema človeško uho (bolj občutljivo na spremembe pri nižjih frekvencah).
*   **Barvna intenzivnost** predstavlja amplitudo (glasnost) določene frekvence v določenem času.

S pretvorbo `.wav` datoteke v spektrogram dejansko ustvarimo "sliko zvoka", ki jo nato lahko uporabimo za učenje naših modelov.

<div align="center">
  <img src="images/spektrogram1.png" alt="Primer Melovega spektrograma 1"/>
  <br/>
  <em>Slika: Primer Melovega spektrograma za izgovorjeno besedo (Uporabnik Đorđe)</em>
</div>

<div align="center">
  <br/>
  <img src="images/spektrogram2.png" alt="Primer Melovega spektrograma 2"/>
  <br/>
  <em>Slika: Primer Melovega spektrograma za izgovorjeno besedo (Uporabnik Njegoš)</em>
</div>

<div align="center">
  <br/>
  <img src="images/spektrogram3.png" alt="Primer Melovega spektrograma 3"/>
  <br/>
  <em>Slika: Primer Melovega spektrograma za izgovorjeno besedo (Uporabnik Lan)</em>
</div>

---

## 2. Model za prepoznavanje ukazov (`neuronska_projekt.py`)

*   **Namen:** Razvrstiti izgovorjen ukaz v eno od 12 kategorij (npr. "TURN ON THE RADIO").
*   **Priprava podatkov:**
    1.  **Avgmentacija podatkov:** Za vsako vhodno `.wav` datoteko se ustvari več različic z rahlimi spremembami (premik višine, časovno raztezanje, dodajanje šuma). To naredi model bolj robusten in manj občutljiv na motnje v realnem okolju.
    2.  **Standardizacija dolžine:** Vsi zvočni posnetki so obrezani ali dopolnjeni na natanko 3 sekunde.
    3.  **Generiranje spektrogramov:** Vsaka različica zvoka se pretvori v normaliziran Melov spektrogram.
*   **Arhitektura modela:** Model je sekvenčni CNN, zgrajen v Kerasu:
    *   **Vhodna plast:** `Conv2D` (32 filtrov) z aktivacijo ReLU, ki deluje kot prvi detektor osnovnih značilnosti (npr. robovi, preproste oblike) v spektrogramu. `BatchNormalization` stabilizira učenje.
    *   **Skriti sloji:** Dva dodatna bloka `Conv2D` (64 in 128 filtrov) za učenje bolj kompleksnih vzorcev.
    *   **Zmanjševanje dimenzionalnosti:** Po vsakem konvolucijskem sloju se uporabi `MaxPooling2D` za zmanjšanje velikosti slike, kar ohrani najpomembnejše značilnosti in zmanjša računsko zahtevnost.
    *   **Regularizacija:** `Dropout` se uporablja po vsakem bloku za preprečevanje preprileganja (overfitting) z naključnim izklapljanjem nevronov med učenjem.
    *   **Izravnava:** `Flatten` pretvori 2D matriko značilnosti v 1D vektor.
    *   **Izhodna plast:** Dve `Dense` plasti delujeta kot klasifikator. Zadnja plast uporablja `softmax` aktivacijo, ki izračuna verjetnost za vsako od 12 kategorij ukazov.

<div align="center">
  <img src="images/trening.png" alt="Graf uspešnosti učenja modela za ukaze"/>
  <br/>
  <em>Slika: Uspešnost in izguba modela za prepoznavanje ukazov med učenjem. Graf prikazuje, kako se je natančnost modela (accuracy) povečevala, medtem ko se je napaka (loss) zmanjševala skozi epohe učenja</em>
</div>

## 3. Model za prepoznavanje govorca (`neuronska_barve.py`)

*   **Namen:** Identificirati, ali je govorec eden od pooblaščenih uporabnikov (`DJORDJE`, `LAN`, `NJEGOS`), in zavrniti neznane govorce.
*   **Priprava podatkov:** Podobno kot pri ukazih, le da se oznake (labels) določijo na podlagi imena govorca v imenu datoteke.
*   **Arhitektura modela:** Arhitektura je podobna modelu za ukaze, vendar nekoliko preprostejša, saj je naloga manj kompleksna. Prav tako uporablja `Conv2D`, `MaxPooling2D` in `Dropout` sloje.
*   **Logika preverjanja:** Po napovedi modela se uporabi dodatna logika za varnost:
    *   **Prag zaupanja (`CONFIDENCE_THRESHOLD`):** Najvišja verjetnost napovedi mora biti nad določenim pragom (npr. 0.6).
    *   **Prag meje (`MARGIN_THRESHOLD`):** Razlika med verjetnostjo najboljše in druge najboljše napovedi mora biti dovolj velika.
    *   Če kateri od teh pogojev ni izpolnjen, je govorec označen kot **"NEPOZNATO"**, tudi če je model podal napoved.

<div align="center">
  <img src="images/trening2.png" alt="Graf uspešnosti učenja modela za govorce"/>
  <br/>
  <em>Slika: Uspešnost in izguba modela za prepoznavanje govorcev med učenjem. Podobno kot pri modelu za ukaze, graf prikazuje izboljšanje natančnosti in zmanjšanje napake skozi epohe</em>
</div>

---

## 4. Porazdeljen prenos zvoka (MQTT)

*   **Namen:** Ločiti lahko nalogo zajemanja zvoka od naloge obdelave z umetno inteligenco.
*   **Tehnologija:** **ZeroTier VPN** za varno omrežje, **MQTT posrednik** za sporočanje in knjižnica **Paho-MQTT**.
*   **Potek dela:**
    1.  **Odjemalec (`sender.py`):** GUI z `tkinter` posname 3-sekundni zvočni posnetek in ga objavi na MQTT temo `audio/files/new`.
    2.  **Sprejemnik (`reciever.py`):** Skript na strežniku se naroči na isto temo, sprejme zvočne bajte in jih shrani kot `received_audio_files/temp_file.wav`.

---

## 5. Glavni GUI in 3D Model

### Glavni grafični uporabniški vmesnik (`vse_gui.py`)
*   **Namen:** Zagotoviti osrednji vmesnik za obdelavo datotek in vizualni odziv.
*   **Tehnologija:** `tkinter` za GUI, `Pillow` za prikaz slik/GIF-ov, `spotipy` za Spotify API.
*   **Potek dela:** Uporabnik ročno naloži `.wav` datoteko. Aplikacija zažene oba modela, prikaže rezultate (ukaz in govorca) ter izvede dejanje (npr. `webbrowser.open("https://www.google.com/maps")`).

<div align="center">
  <img src="images/app_gui.png" alt="Glavni GUI aplikacije"/>
  <br/>
  <em>Slika: Glavni uporabniški vmesnik aplikacije EchoDrive</em>
</div>

### 3D natisnjen nosilec za telefon (OpenSCAD)
*   **Namen:** Za projekt smo oblikovali tudi fizično komponento – nosilec za telefon, ki se pritrdi na zračnik avtomobila. To omogoča stabilno namestitev naprave, na kateri teče odjemalska aplikacija `sender.py`.
*   **Dizajn:** Model je parametričen in animiran v OpenSCAD. Vsebuje mehanizem s vzmetjo in vrtljivim zglobom.

<div align="center">
  <img src="images/3d_model1.png" alt="Render 3D modela kot nima telefona"/>
  <br/>
  <em>Slika: Renderiran 3D model nosilca za telefon kot nima telefona</em>
</div>

<div align="center">
  <br/>
  <img src="images/3d_model2.png" alt="Render 3D modela kot ima telefona"/>
  <br/>
  <em>Slika: Renderiran 3D model nosilca za telefon ima telefona</em>
</div>

<div align="center">
  <br/>
  <img src="images/3d_model3.png" alt="Render notranjih komponent 3D modela"/>
  <br/>
  <em>Slika: Renderiran 3D model nosilca za telefon (notranje komponente)</em>
  <br/>
</div>

*   **Koda modela:**
    ```scad
    w = 140;
    h = 90; 
    thickness = 10;
    fillet = 5; 
    hole_dia = 5; 
    hole_rad = hole_dia/2;

    $fn = 100;

    animation_factor = ( 1 + cos(360 * $t)) / 2;
    amplitude = 23.5;

    coil_diameter = 2;
    wire_diameter = 2;
    num_coils = 12; 
    min_height = 20.5;
    max_height = 44; 
    spring_height = min_height + (max_height - min_height) * animation_factor; 

    coil_radius = coil_diameter / 2;
    wire_radius = wire_diameter / 2;
    total_twist = 360 * num_coils; 

    module filleted_block() {
        minkowski() {
            cube([w, h, thickness], center = false);
            sphere(r = fillet);
        }
    }
    
    // ... preostala koda modela ...
    
    color("Gold") {
        bottom(); 
        top_cap();
        hook();
    }

    color("red") {
        translate([60, 43.5 - amplitude * (1 - animation_factor), 5.001]) handle();
        translate([120, 56.5 + amplitude * (1 - animation_factor), 5.001]) rotate() handle();
    }

    translate([90, 50, -4]) color("cyan") swivel();

    translate([65 - amplitude * (1 - animation_factor), 25, 5.001]) color("indigo") lower_handle();
    translate() rotate() color("white") spring();
    ```

---

## 6. Primer kode za analizo spektrograma

Ta skript prikazuje, kako lahko posamezno `.wav` datoteko naložimo, iz nje ustvarimo Melov spektrogram in ga prikažemo kot sliko z uporabo knjižnic `librosa` in `matplotlib`.

```python
import librosa
import librosa.display
import matplotlib.pyplot as plt
import numpy as np

def visualize_spectrogram(wav_path):
    """
    Naloži WAV datoteko, ustvari Melov spektrogram in ga prikaže.
    """
    try:
        # Naloži zvočno datoteko
        y, sr = librosa.load(wav_path, sr=22050)

        # Ustvari Melov spektrogram
        S = librosa.feature.melspectrogram(y=y, sr=sr, n_mels=128)

        # Pretvorba v decibele (dB) za boljšo vizualizacijo
        S_dB = librosa.power_to_db(S, ref=np.max)

        # Prikaz spektrograma
        plt.figure(figsize=(10, 4))
        librosa.display.specshow(S_dB, sr=sr, x_axis='time', y_axis='mel')
        plt.colorbar(format='%+2.0f dB')
        plt.title(f'Mel Spectrogram za: {wav_path}')
        plt.tight_layout()
        plt.show()

    except Exception as e:
        print(f"Napaka pri obdelavi datoteke {wav_path}: {e}")

# Primer uporabe:
# Zamenjajte z dejansko potjo do ene od vaših WAV datotek
# primer_datoteke = 'wav_commands/TURN ON THE RADIO DJORDJE 1.wav'
# visualize_spectrogram(primer_datoteke)