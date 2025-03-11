# Autolainaussovelluksen hallintakäyttöliittymä

Hallintakäyttöliittymästä syötetään autoa lainaavien opiskelijoiden ja henkilökunnan tiedot sekä autojen tiedot. Ne tallentuva tietokantaan, josta saadaan lainauskäyttöliittymän kautta syötetyt ajopäiväkirjatiedot.

## Sovelluksen käyttöönotto

Ennen sovelluksen käyttöönottoa tarvitaan tiedot tietokantapalvelimen asetuksista. Ne saa sovelluksen ylläpitäjältä. Asetukset löytyvät `Asetukset`-valikosta:

![image](https://github.com/user-attachments/assets/f847ec16-e250-41ae-8a08-ec6fe4a850c4)

_Asetukset avataan avaamalla Asetus-valikosta (1) Muokkaa... (2)_.


Jos tietokanta on asennettu samaan tietokoneeseen hallintasovelluksen kanssa asetukset ovat seuraavat:

![image](https://github.com/user-attachments/assets/2e6b898b-01f7-46c9-8834-f0e5f589a53a)

_Tietokantapalvelimen oletusasetukset_


Kysy käytettävä salasana tietokantapalvelimen pääkäyttäjältä. Salasanan tallennetaan tietokoneelle salakirjoitettuna ja se syötetään, kun järestelmä otetaan käyttöön tai jos salasana halutaan tietoturvasyistä muuttaa.

## Käyttäjien lisääminen

Kirjoita käyttäjän henkilötunnus, nimitiedot ja ajokorttitiedot niille varattuihin kenttiin ja paina `Tallenna`-painiketta. Taulukossa näkyvät aiemmin tallennettujen henkilöiden tiedot. Samaa henkilöä ei voi rekisteröidä kahdesti.

![image](https://github.com/user-attachments/assets/e1a28598-2b29-4859-961c-1da941bac25e)

Jos henkilön tiedot ovat jo olemassa, ohjelma antaa virheilmoituksen:

![image](https://github.com/user-attachments/assets/803728e4-f45d-4b50-9dc8-8aeb800ec814)

_Virheilmoitus, joka kertoo, että lainaajan tiedot ovat jo tietokannassa. Virheilmoitus kuitataan painamalla `OK`-painiketta (1). Jos haluaa teknisen selityksen virheen syystä, se saadaan painikkeella (2), jonka nimi on `Show Details...`. Se näyttää ruudun jossa on tietokantapalvelimen antama englannin kielinen virheilmoitus. Sen saa piiloon painamalla painiketta `Hide Details` (2)._

## Autojen lisääminen

Autosta syötetään merkki- ja mallitiedot sekä henkilömäärä, mukaan lukien kuljettaja. Automaattivaihteistolla varustetuissa autoissa rastitetaan ko. vaihtoehto. Lisätietona merkitään auton vastuuhenkilön nimi. Sen ei tarvitse olla tietokannassa, vaan kyseessä on vapaamuotoinen tieto. Ruudun alareunassa olevassa taulukossa näkyvät aiemmin syötettyjen ajoneuvojen tiedot.

![image](https://github.com/user-attachments/assets/36a6ee53-e806-4a18-b5f7-08fcbb265b95)

_Ajoneuvon perustiedot (1), kuvan lisäyspainike (2) ja tallennuspainike (3)_


### Auton kuva

Auton lisäämisen yhteydessä lisätään auton kuva. Sovelluksessa voidaan käyttää `jpg`- ja `png`-kuvia. Sovellus etsii kuvia oletuksena käyttäjän `Kuvat`-kansiosta.

![image](https://github.com/user-attachments/assets/6410a79d-74a5-4146-96d8-2bb1ca56b350)


## Raportit

Raportit ovat suodatettavia näkymiä ajopäiväkirjaan. Tietokantaan tallentuvat autojen lainaus- ja palautusajat sekä kenellä auto on ollut käytössä. Raporttisivu näyttää seuraavalta:

![image](https://github.com/user-attachments/assets/c0c39cda-a6a3-42b9-b035-77695db99d71)
_Raporttityypin valinta (1) mahdollistaa valinnan aikajärjestykseen lajitelluista ajotiedoista (`Ajopaivakirja`) tai autoittain lajitellusta ajopäiväkirjasta (`Autoittain`). Raportteja voi tarkastella tietystä päivämäärästä alkaen (2) ja haluttuun päivämäärään asti (3). Oletuksena rajaus on vuoden alusta kuluvaan päivään. Tarvittaessa tulokset voidaan rajata tiettyyn henkilöön henkilötunnuksen perusteella (4), tai tiettyyn autoon rekisterinumeron perusteella (4). Sekä henkilö- että autorajoitusta voi käyttää samanaikaisesti. Yhdessä aikarajausten kanssa voidaan selvittää esim. tietyn auton käyttöä haluttuna päivänä._


## Käyttäjien ja autojen poistaminen

Käyttäjän tai auton voi poistaa ainoastaan silloin, kun tietokannassa ei ole lainaustapahtumia, joissa auto tai käyttäjä olisi osallisena. Tästä syystä käyttäjien ja ajoneuvojen poistaminen tehdään vasta ajopäiväkirjojen arkistoinnin jälkeen. Arkistointi tehdään tietokannan hallintajärjestelmän kautta ja siitä vastaa tietokannan pääkäyttäjä.

![image](https://github.com/user-attachments/assets/95a5c358-c96b-42e0-aa77-45f44e2ade86)

_Käyttäjä poistetaan valitsemalla jokin solu käyttäjän riviltä (1) ja painamalla sen jälkeen `Poista`-painiketta (2)._


![image](https://github.com/user-attachments/assets/c6bbde3e-3289-4d86-81ec-4a8358f51f4b)

_Ajoneuvo poistetaan valitsemalla jokin solu auton riviltä (1) ja painamalla sen jälkeen `Poista`-painiketta (2)._

