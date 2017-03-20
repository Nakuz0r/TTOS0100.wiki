### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Mika
  * Testitapauksen hyväksyjä: Mika
  * Luontipvm : 20.3.2017

### Päivityshistoria

* versio 0.1 - 20.03.2017 - Mika - testitapaus luotu

### Testin kuvaus

* Tarkastetaan, että ilmoitukset lähetetään alle 2min ajassa kaikille osapuolille.

### Testin tavoite

* Testin tavoitteena on varmistaa, että ilmoitukset toimivat kuten niiden pitää.

### Linkit

  * Vaatimus: [TVX004](https://github.com/Nakuz0r/TTOS0100/wiki/Vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset) Kaikki osapuolet saavat ilmoituksen, kun niille on tarvetta.   
  * Käyttötapaus: [Use Case 2](https://github.com/Nakuz0r/TTOS0100/wiki/Use-Case-2---Opinn%C3%A4ytety%C3%B6n-l%C3%A4hett%C3%A4minen)
  * Ominaisuus: [Ominaisuus 3: Ilmoitusten lähettäminen](https://github.com/Nakuz0r/TTOS0100/wiki/Ominaisuus-3:-Ilmoitusten-l%C3%A4hett%C3%A4minen)

### Alkutilanne (Pre-state): 

esim 1: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

esim 2: Palvelu saavutettavissa, puhelinumero asetettu kosteushälytykseen

### Testiaskeleet (Test Steps)

esim 1:
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta palvelun kuormitus | Kuormitus muuttuu asetetuksi |
| 2. Mittaa kirjaantumiseen kuluva aika | |
| 3. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |

esim 2:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta kosteuden hälytysraja 50%:iin | Hälytysraja muuttuu näytöllä |
| 2. Nosta kosteus yli 50%:in | Järjestelmä lähettää hälytyksen käyttäjälle |
| 3. Laske kosteus alle 50%:in | Järjesteläm lähettää hälytyksen peruutuksen |


### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim 1:
 - Jokainen kirjaantuminen onnistui

esim 2:
 - Järjestelmässä ei ole päällä kosteushälytystä

### Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia

FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia

esim 2:

PASS: hälytysrajan pystyi asettamaan ja hälytys lähetettiin määriteltyyn numeroon rajan ylittyessä

FAIL: hälytystä ei lähetetty