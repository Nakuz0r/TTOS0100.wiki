# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset)
* [Yleiset ei-toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset)
* [Palvelu MockUp](#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma](#julkaisun-suunnitelma)
* [Palvelun/ohjelmiston arkkitehtuuri](#palvelunohjelmiston-arkkitehtuuri)
* [Testaus ja laadunvarmistus](#testauksen-vaatimukset-testing-requirements)
* [Lähteet](#dokumentit-standardit-ja-l%C3%A4hteet)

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


## Yleiset käyttötapaukset (General Use Cases)

[Use Case 1](https://github.com/Nakuz0r/TTOS0100/wiki/Use-Case-1---Opinn%C3%A4ytety%C3%B6n-arviointi)

[Use Case 2](https://github.com/Nakuz0r/TTOS0100/wiki/Use-Case-2---Opinn%C3%A4ytety%C3%B6n-l%C3%A4hett%C3%A4minen)


## Palveluun liittyvät toiminnalliset vaatimukset


| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|:-:|
| TVX001 | Mahdollisuus vaihtaa kieltä, suomi ruotsi tai englanti. | Käytettävyys
| TVX002 | Mahdollista kirjautua sisään ja ulos | Tunnistautuminen
| TVX003 | Mahdollisuus lukea opinnäytetöitä | Käytettävyys
| TVX004 | Opiskelija saa ilmoituksen kun hänen opinnäytetyö on arvioitu | Ilmoitukset
| TVX005 | Koulutusvastaavan täytyy pystyä lukemaan työ, vaikka ei arvioisi tätä | Käytettävyys
| TVX006 | Arvioijien sekä arvioitavan täytyy pystyä tunnistautumaan | Tunnistautuminen 
| TVX007 | Arvoijat saavat ilmoituksen, kun heille on lisätty työ jonka he voivat arvioida | Ilmoitukset 
| TVX008 | Kaikkien käyttäjien täytyy pystyä tulostamaan itseään koskeva työ | Käytettävyys 
| TVX009 | Pystyy keskeyttämään arvioinnin ja jatkamaan myöhemmin | Käytettävyys   
| TVX010 | Pystyy navigoimaan ohjelman sisällä vaivattomasti | Käytettävyys   


## Palveluun liittyvät ei-toiminnalliset vaatimukset

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|:-:|

| ETX001 | Täytyy toimia kaikilla selaimilla | Ei-toiminnallinen 
| ETX002 | Täytyy toimia mobiililaitteilla | Ei-toiminnallinen 
| ETX003 | Tukee montaa eri kieltä (Suomi, Ruotsi, Englanti) | Ei-toiminnallinen 
| ETX004 | Istunnon aika katkaisu, jos ei havaita aktiivisuutta 60min sisällä | Ei-toiminnallinen 
| ETX005 | Valmiit arvioinnit täytyy olla heti näkyvissä | Ei-toiminnallinen 

### Suorituskyky


| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|:-:|
| SKX001 | Sivun täytyy latautua alle 0,5s | Suorituskyky
| SKX002 | Täytyy kestää minimissään 200 samanaikaisen käyttäjän kuormitus | Suorituskyky

### Luotettavuus


| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|:-:|
| LVX001 | Palvelun täytyy tallentaa tiedot virheen sattuessa, jotta kaikki tiedot eivät häviä | Luotettavuus |

### Tietoturva

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|:-:|
| TTX001 | Suojattu HTTPS yhteys | Tietoturva |
| TTX002 | Tunnistautuminen/kirjautuminen JAMK tunnuksilla | Tietoturva |
| TTX003 | Vaatimus? | Tietoturva |
| TTX004 | Vaatimus? | Tietoturva |
| TTX005 | Vaatimus? | Tietoturva |
| TTX006 | Vaatimus? | Tietoturva |

## Palvelu MockUp-prototyyppi



![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

