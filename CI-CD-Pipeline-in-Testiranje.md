Kontinuirana integracija (CI) in kontinuirana dostava (CD) sta ključni praksi v sodobnem razvoju programske opreme. Avtomatizirata proces testiranja in nameščanja kode, kar zagotavlja višjo kakovost in hitrejšo dostavo. Naš projekt uporablja **GitHub Actions** kot svojo CI/CD platformo.

## Potek dela CI/CD (`.github/workflows/python.yml`)

Naš cevovod je definiran v datoteki `python.yml` in se samodejno zažene ob vsakem `push` ali `pull request` na veje `main`, `devel`, `feature/*` in `release/*`. Izvaja naslednje korake:

1.  **Prevzem kode:** Proces se začne s prenosom najnovejše različice kode na svežo virtualno mašino (`ubuntu-latest`).
2.  **Nastavitev okolja Python:** Namesti zahtevano različico Pythona (3.10).
3.  **Namestitev odvisnosti:** Z uporabo `pip` namesti vse potrebne knjižnice, definirane v datoteki `requirements.txt`.
4.  **Preverjanje sintakse:** Izvede osnovno preverjanje sintakse na naših glavnih Python skriptah, da se zagotovi, da so brez napak.
5.  **Zagon enotnih testov:** To je najpomembnejši korak. Cevovod izvede ukaz `pytest`, ki samodejno odkrije in zažene vse teste, ki se nahajajo v naši mapi `tests/`. Če kateri koli test ne uspe, cevovod javi napako, kar preprečuje združevanje pokvarjene kode.
6.  **Gradnja in namestitev (Placeholder):** Cevovod vključuje koraka za gradnjo in namestitev, ki sta trenutno le prikazna. V realnem okolju bi tukaj bile dejanske komande za pripravo in namestitev aplikacije.

### Posnetek zaslona uspešnega zagona cevovoda

Naslednja slika prikazuje uspešen zagon našega cevovoda po potrditvi sprememb kode, kar potrjuje, da so vsi testi uspešno opravljeni.

<div align="center">
  <img src="your_actions_screenshot.png" alt="Uspešen zagon GitHub Actions" width="800"/>
  <br/>
  <em>Slika: Uspešen zagon CI/CD cevovoda v GitHub Actions po dodaji enotnih testov.</em>
</div>

---

## Enotni testi (`tests/test_core_functions.py`)

Za zagotavljanje zanesljivosti naše jedrne logike smo implementirali enotne teste. Ti testi preverjajo majhne, izolirane dele naše kode, da se prepričamo, da delujejo, kot je pričakovano.

### Test 1: Preverjanje ekstrakcije ukazov

Ta test zagotavlja, da naša funkcija `extract_command` lahko pravilno razčleni ukaz iz podanega imena datoteke in pravilno obravnava primere, ko ukaz ni prisoten.

```python
def test_extract_command_from_filename():
    """
    Testira, ali funkcija extract_command pravilno prepozna ukaz
    iz podanega imena datoteke.
    """
    # Testni primer 1: Preprost ukaz
    filename1 = "TURN ON THE RADIO DJORDJE 1.wav"
    assert extract_command(filename1) == "TURN ON THE RADIO"

    # Testni primer 2: Ukaz z več besedami
    filename2 = "TURN OFF THE AIR CONDITIONER LAN.wav"
    assert extract_command(filename2) == "TURN OFF THE AIR CONDITIONER"
    
    # Testni primer 3: Ime datoteke brez veljavnega ukaza
    filename3 = "random_sound.wav"
    assert extract_command(filename3) is None