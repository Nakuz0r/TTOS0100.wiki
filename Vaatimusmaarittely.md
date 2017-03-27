# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#profiilikuvaukset)
* [Sidosryhmäkuva](#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset)
* [Yleiset ei-toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset)
* [Palvelu MockUp](#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Testaus ja laadunvarmistus](#testauksen-vaatimukset-testing-requirements)
* [Testitapaukset](#testitapaukset)
* [Julkaisun suunnitelma](#julkaisun-suunnitelma)

## Johdatus

  * Karo Saharinen on pyytänyt meitä tekemään hänelle opparin arviointi työkalun, joka nopeuttaa huomattavasti heidän arviointi mahdollisuuksia kaiken muun kiireen keskellä.

### Palvelukuvaus
  * Asiakas haluaa automatisoida opinnäytetöiden arvioinnin, tällä hetkellä se on todella alkeellisella tasolla ja he arvioivat töitä PDF tiedoston avulla, joka on todella laaja ja rankkaa seurata kokoajan. 

### Vaatimusmäärittelytyön tilaaja
  * Karo Saharinen

### Vaatimusmäärittelyn toimittaja
  * 1 Vuoden opiskelijat Ohjelmisto-suunnittelu ja -testaus kurssilta.

## Asiakastarina
Opiskelijan asiakastarina

Opiskelija alkaa tuskailla opinnäytetyönsä arvoinnista, koska opiskelut ovat loppusuoralla ja opinnäyte työ on viimeistelyjä vaille valmiina. Opiskelija ottaa yhteyttä koulutusvastaavaan ja ohjaajaansa, he neuvovat häntä laittamaan opinnäytetyönsä valmiiksi Opparin Arviointityökaluun lähetettäväksi.

Opiskelija valmistelee työnsä, ja lisää sen Opparin Arviointityökaluun tilaajan(kenelle tehdään, esim. työnantaja), koulutusvastaavan, vertaisarvioijan ja ohjaajien nähtäväksi. Opparin Arviointityökalussa opiskelijan täytyy lisätä työnsä palvelimelle tuetussa muodossa (PDF, RTF, DOCX), jotta se on yhteensopiva monen laitteen kanssa.

## Profiilikuvaukset
[Profiilikuvaukset linkki](https://github.com/Nakuz0r/TTOS0100/wiki/Asiakasprofiilit)

## Sidosryhmäkuva (Stakeholder map)


![](https://i.imgur.com/t0QSLOH.png&disposition=attachment)


## Asiakaspolku (Customer Journey)

![](https://i.imgur.com/BnmRp7O.png&disposition=attachment)
![](https://i.imgur.com/0mbQGCt.png&disposition=attachment)
![](https://i.imgur.com/lww7qfR.png&disposition=attachment)

## Tarttumapinta kuvaus (Touchpoint diagram)

![](https://github.com/Nakuz0r/TTOS0100/blob/master/Untitled%20Diagram3214.png)

## Yleiset käyttötapaukset (General Use Cases)

[Use Case 1 Opinnäytetyön arviointi](https://github.com/Nakuz0r/TTOS0100/wiki/Use-Case-1---Opinn%C3%A4ytety%C3%B6n-arviointi)

[Use Case 2 Opinnäytetyön lähettäminen](https://github.com/Nakuz0r/TTOS0100/wiki/Use-Case-2---Opinn%C3%A4ytety%C3%B6n-l%C3%A4hett%C3%A4minen)


## Palveluun liittyvät toiminnalliset vaatimukset


| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| TVX001 | Mahdollisuus vaihtaa kieltä, suomi ruotsi tai englanti. | Käytettävyys
| TVX002 | Mahdollista kirjautua sisään ja ulos | Tunnistautuminen
| TVX003 | Mahdollisuus lukea opinnäytetöitä | Käytettävyys
| TVX004 | Kaikki osapuolet saavat ilmoituksen kun heille on lisätty työ arvioitavaksi / työ on arvioitu | Ilmoitukset
| TVX005 | Koulutusvastaavan täytyy pystyä lukemaan työ, vaikka ei arvioisi tätä | Käytettävyys
| TVX006 | Arvioijien sekä arvioitavan täytyy pystyä tunnistautumaan | Tunnistautuminen 
| TVX007 | Arvoijat saavat ilmoituksen, kun heille on lisätty työ jonka he voivat arvioida | Ilmoitukset 
| TVX008 | Kaikkien käyttäjien täytyy pystyä tulostamaan itseään koskeva työ | Käytettävyys 
| TVX009 | Pystyy keskeyttämään arvioinnin ja jatkamaan myöhemmin | Käytettävyys   
| TVX010 | Pystyy navigoimaan ohjelman sisällä vaivattomasti | Käytettävyys   


## Palveluun liittyvät ei-toiminnalliset vaatimukset

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| ETX001 | Täytyy toimia kaikilla selaimilla | Ei-toiminnallinen 
| ETX002 | Täytyy toimia mobiililaitteilla | Ei-toiminnallinen 
| ETX003 | Tukee montaa eri kieltä (Suomi, Ruotsi, Englanti) | Ei-toiminnallinen 
| ETX004 | Istunnon aika katkaisu, jos ei havaita aktiivisuutta 60min sisällä | Ei-toiminnallinen 
| ETX005 | Valmiit arvioinnit täytyy olla heti näkyvissä | Ei-toiminnallinen 

### Suorituskyky


| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| SKX001 | Sivun täytyy latautua alle 0,5s | Suorituskyky
| SKX002 | Täytyy kestää minimissään 200 samanaikaisen käyttäjän kuormitus | Suorituskyky

### Luotettavuus


| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| LVX001 | Palvelun täytyy tallentaa tiedot virheen sattuessa, jotta kaikki tiedot eivät häviä | Luotettavuus |

### Tietoturva

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| TTX001 | Suojattu HTTPS yhteys | Tietoturva |
| TTX002 | Tunnistautuminen/kirjautuminen JAMK tunnuksilla | Tietoturva |

## Palvelu MockUp-prototyyppi
### [Linkki rototyyppiin](https://www.fluidui.com/editor/live/livePreview/cF9iWHdLN20weUdyTkhRMDhOa2ZQS1RFeEl2dlFKV0pIRQ==)
![](http://i.imgur.com/UeWpgTL.png)

## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti |
| :-: | :-: |
| [Unohditko Salasanasi](https://github.com/Nakuz0r/TTOS0100/wiki/Ominaisuus-1:-Unohditko-salasanasi) | Korkea | 
| [Ketkä Näkevät](https://github.com/Nakuz0r/TTOS0100/wiki/Ominaisuus-2:-Ketk%C3%A4-n%C3%A4kev%C3%A4t-valintaikkuna) | Matala | 
| [Ilmoitusten lähettäminen](https://github.com/Nakuz0r/TTOS0100/wiki/Ominaisuus-3:-Ilmoitusten-l%C3%A4hett%C3%A4minen) | Korkea |

## Testitapaukset
[Testitapaus 1](https://github.com/Nakuz0r/TTOS0100/wiki/Testitapaus-1:-Ilmoitukset)

[Testitapaus 2](https://github.com/Nakuz0r/TTOS0100/wiki/Testitapaus-2:-Kielen-valitseminen)

[Testitapaus 3](https://github.com/Nakuz0r/TTOS0100/wiki/Testitapaus-3:-Salasanan-palautus)

[Testitapaus 4](https://github.com/Nakuz0r/TTOS0100/wiki/Testitapaus-4:-Arvioinnin-jatkaminen-my%C3%B6hemmin)

[Testitapaus 5](https://github.com/Nakuz0r/TTOS0100/wiki/Testitapaus-5:-Opparin-l%C3%A4hett%C3%A4minen-palveluun)

## Julkaisun suunnitelma

| Aika + Ominaisuuus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|
| 1.4.2017 [Ominaisuus 1](https://github.com/Nakuz0r/TTOS0100/wiki/Ominaisuus-1:-Unohditko-salasanasi) | Mika | Korkea |
| 10.4.2017 [Ominaisuus 2](https://github.com/Nakuz0r/TTOS0100/wiki/Ominaisuus-2:-Ketk%C3%A4-n%C3%A4kev%C3%A4t-valintaikkuna) | Mika | Korkea | 
| 30.4.2017 [Ominaisuus 3](https://github.com/Nakuz0r/TTOS0100/wiki/Ominaisuus-3:-Ilmoitusten-l%C3%A4hett%C3%A4minen) | Mika | Korkea |
