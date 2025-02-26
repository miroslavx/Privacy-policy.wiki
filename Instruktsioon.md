# Käivitusjuhend: Oigused.py

## Detailne käivitusjuhend Pythoni programmile Oigused.py

### Eeltingimused

Enne programmi käivitamist veenduge, et teie arvutis on olemas:

1. **Python 3.x** - Oigused.py on loodud Pythoni versiooni 3.6 või uuema jaoks. Programm ei pruugi korrektselt töötada Pythoni vanema versiooniga (2.x).

2. **Standardteegid** - Programm kasutab standardset `json` moodulit, mis on Pythoni sisseehitatud teek. Täiendavate teekide paigaldamine pole vajalik.

### Samm-sammult käivitamine

#### Windows operatsioonisüsteemil:

1. **Faili allalaadimine ja salvestamine**:
   - Salvestage fail "Oigused.py" teile sobivasse kataloogi teie arvutis
   - Pidage meeles, kuhu te faili salvestasite, näiteks: "C:\Kasutajad\TeieSuvalineNimi\Dokumendid\"

2. **Käsurea avamine**:
   - Vajutage klaviatuuril klahvikombinatsiooni `Windows + R`
   - Kirjutage avanevasse aknasse `cmd` ja vajutage Enter
   - Avaneb must käsureaaken (Command Prompt)

3. **Liikumine õigesse kausta**:
   - Kasutage käsku `cd` (change directory), et liikuda kataloogi, kuhu salvestasite faili:
   ```
   cd C:\Kasutajad\TeieSuvalineNimi\Dokumendid\
   ```
   - Asendage näites toodud kataloog selle asukohaga, kuhu teie fail salvestasite

4. **Programmi käivitamine**:
   - Kirjutage käsureal:
   ```
   python Oigused.py
   ```
   - Kui teil on mitu Pythoni versiooni, võib olla vajalik täpsustada:
   ```
   python3 Oigused.py
   ```

5. **Alternatiivsed käivitusmeetodid**:
   - Te võite ka teha paremklõpsu failil ja valida "Ava programmiga" -> "Python"
   - Või avada IDLE (Pythoni arenduskeskkond) ja avada seal fail ning käivitada see klahviga F5

#### macOS või Linux operatsioonisüsteemil:

1. **Faili allalaadimine ja salvestamine**:
   - Salvestage fail "Oigudes.py" teile sobivasse kataloogi
   - Näiteks: "/Users/TeieSuvalineNimi/Documents/"

2. **Terminali avamine**:
   - macOS: Avage Applications -> Utilities -> Terminal
   - Linux: Kasutage klaviatuurikombinatsiooni Ctrl+Alt+T või avage terminal rakenduste menüüst

3. **Liikumine õigesse kataloogi**:
   - Kasutage käsku `cd`, et liikuda kataloogi, kuhu salvestasite faili:
   ```
   cd /Users/TeieSuvalineNimi/Documents/
   ```
   - Asendage näites toodud asukoht selle aadressiga, kuhu teie faili salvestasite

4. **Programmi käivitamine**:
   - Kirjutage terminalis:
   ```
   python3 Oigused.py
   ```

5. **Täiendavad tegevused** (vajadusel):
   - Kui fail pole käivitatav, lisage sellele käivitusõigused:
   ```
   chmod +x Oigused.py
   ```
   - Seejärel võite programmi käivitada ka nii:
   ```
   ./Oigused.py
   ```

