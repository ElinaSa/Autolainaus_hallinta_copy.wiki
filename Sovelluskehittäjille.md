# Sovelluksen rakenne

Sovellus on **Python 3.12** -versiolla kirjoitettu **PySide6**-sovellus. Se on muutettu ajattavaksi tiedostoksi **PyInstaller**-ohjelmalla ja siitä on tehty **NSIS**-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositorioon. Mukana ovat myös PyInstallerin NSIS:n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

| Tiedosto tai hakemisto | Käyttötarkoitus |
|---|---|
`administrative.py` | Varsinainen ohjelma
`administrative_ui.py` | Sovelluksen käyttöliittymä Python-muodossa
`administrative.ui` | Sovelluksen käyttöliittymä QtDesigner-muodossa
`aboutDialog_ui.py`| Tietoja ohjelmasta -dialogin käyttöliittymä Python-muodossa
`aboutDialog.ui`| Tietoja ohjelmasta -dialogin käyttöliittymä QtDesigner-muodossa
`settingsDialog_ui.py`| Asetusdialogin käyttöliittymä Python-muodossa
`settingsDialog.ui`| Asetusdialogin käyttöliittymä QtDesigner-muodossa
`setting.json`| Tietokantayhteyden asetukset
`lendingModules` | Hakemistossa on sovelluksen käyttämät Python-moduulit


## Moduulit
Sovellusta varten on luotu moduulit, joita käytetään sekä asiakas- että hallintasovelluksessa. Moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus |
|---|---|
`dbOperations.py` | Tietokantaoperaatiot: haku, lisäys, päivitys ja poisto
`cipher.py`| Tietokantayhteyden salasanan salaus ja purkaminen 

## Tarvittavat kirjastot
Sovellus käyttää PySide6:n kirjastoja käyttöliittymän tuottamiseen. Tietokantaoperaatiossa käytetään **Psycopg2**-kirjastoa ja salauksessa **cryptography**-kirjastoa. Tarkemmat tiedot ilmenevät `requirements.txt`-tiedostosta.

## Toimenpiteet repositorion kloonaamisen jälkeen
Kun repositorio on kloonattu tai siitä on luotu fork, tehdään ohjelmointiympäristön vaatimat asetukset. Sovellus on kirjoitettu `Python 3.12.3`-versiolla. Sitä varten luodaan virtuaaliympäristö komennolla `python -m venv venv`. Jos koneessa on asennettuna oikea Python-versio, riittää, että virtuaaliympäristö aktivoidaan komennolla `./Activate.ps1` hakemistosta `venv\scripts`. Jos koneessa on useampia Python-versioita, virtuaaliympäristö luodaan komennolla `py -3.12 -m venv venv`. Virtuaaliympäristön aktivoinnin jälkeen on syytä varmistaa tilariviltä, että Visual Studio Code on ottanut tämän tulkin käyttöön. Jos aktivointi ei onnistu puuttuvien oikeuksien takia, suorita pääkäyttäjänä **Powershell**-komento `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`, joka mahdollistaa paikallisesti tallennettujen PowerShell-skriptien suorittamisen.

Kun virtuaaliympäristö on luotu ja otettu käyttöön, asennetaan tarvittavat kirjastot komennolla `pip install -r requirements.txt`. Sovelluksen toiminta testataan suorittamalla `administrative.py`.

