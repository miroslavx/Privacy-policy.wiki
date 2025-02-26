### Koodi struktuur ja töövoog
Programmi töövoog koosneb järgmistest etappidest:

1. **Andmete kogumine**:
   - Ettevõtte nimi (võib sisaldada nii AS, OÜ kui ka täispikka nimetust)
   - Kontakt e-post (valideeritakse õigsust)
   - Andmete kogumise tüüp (millist tüüpi andmeid ettevõte kogub)
   - Andmete kasutamise eesmärk (kuidas kogutud andmeid kasutatakse)
   - Andmete säilitamise periood (kui kaua andmeid hoitakse)
   - Küpsiste kasutamise nõusolek (seaduslikult nõutav element)

2. **Valideerimine**:
   - E-posti aadresside valideerimine toimub `validate_email()` funktsiooni abil
   - Funktsioon kontrollib vähemalt "@" märgi olemasolu e-posti aadressis
   - Tsükkel jätkub seni, kuni sisestatud e-post vastab põhinõuetele

3. **Andmete töötlemine**:
   - Kõik kogutud andmed salvestatakse Pythoni sõnastikku `privacy_data`
   - Küpsiste nõusolek teisendatakse loogilisel viisil "Jah" või "Ei" väärtuseks

4. **Väljundi genereerimine**:
   - JSON-fail luuakse kasutades `json.dump()` meetodit, mis salvestab andmed loetavas vormingus
   - HTML-mall täidetakse stringi formaatimise abil, kasutades `format()` meetodit
   - Mõlemad failid salvestatakse UTF-8 kodeeringus, mis tagab eesti keele täpitähtede korrektse kuvamise

### E-posti valideerimismehhanism

Funktsioon `validate_email()` on lihtne, kuid efektiivne mehhanism, mis kontrollib e-posti aadressi põhilist valiidsust:

```python
def validate_email(email):
    return "@" in email
```

See funktsioon:
- Kontrollib, kas sisestatud string sisaldab "@" märki
- Tagastab `True`, kui märk leidub, ja `False`, kui mitte
- Kasutab Pythoni sisseehitatud stringi operatsiooni `in`, mis on efektiivne ja kiire

Kuigi see valideerimismeetod on lihtne, katab see põhilise nõude e-posti aadressile. Täiendatud versioonis võiks kasutada regulaaravaldisi (regex) või spetsiaalseid e-posti valideerimise teeke täpsemaks valideerimiseks.

### JSON-faili struktuur

Genereeritud JSON-fail järgib järgmist struktuuri:

```json
{
    "company_name": "Ettevõtte nimi",
    "contact_email": "kontakt@ettevote.ee",
    "data_collection_type": "Kogutavate andmete kirjeldus",
    "data_usage": "Andmete kasutamise eesmärk",
    "data_storage_limit": "Andmete säilitamise periood",
    "cookies_consent": "Jah/Ei"
}
```

See struktureeritud formaat:
- Võimaldab andmeid lihtsalt lugeda ja muuta teistes rakendustes
- On ideaalne integratsiooni jaoks andmebaasidega või API-dega
- Järgib standardset JSON-vormingut, mis on laialdaselt kasutusel veebirakenduste ja -teenuste vahel

### HTML-malli ülesehitus

HTML-mall on loodud põhjalikult ja sisaldab kõiki olulisi privaatsuspoliitika osi:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Privaatsuspoliitika</title>
</head>
<body>
    <h1>Poliitika pühendatud ettevõttele - {company_name}</h1>
    <p><strong>Kontakt:</strong> {contact_email}</p>
    <h2>Millised andmed kogume?</h2>
    <p>{data_collection_type}</p>
    <h2>Kuidas andmed kasutatakse?</h2>
    <p>{data_usage}</p>
    <h2>Kui kaua salvestame?</h2>
    <p>{data_storage_limit}</p>
    <h2>Küpsiste kasutamine</h2>
    <p><strong>Kasutaja nõusolek küpsiste kasutamiseks:</strong> {cookies_consent}</p>
</body>
</html>
```

See mall:
- Vastab HTML5 standarditele
- Sisaldab UTF-8 kodeeringu määratlust, mis tagab eesti keele täpitähtede korrektse kuvamise
- Kasutab sobivat struktuuri pealkirjadega (h1, h2) ja lõikudega (p)
- Sisaldab tugevdatud teksti elemente (strong) oluliste andmete rõhutamiseks
- On valmis kohandatud andmete lisamiseks läbi stringi formaatimise

## Seadusandlik taust ja vastavus