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

* Työ on valmis lisättäväksi palveluun.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet.

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Lisää työ | Ilmoitukset lähetetään ja ne tulevat perille arvioijille |
| 2. Mittaa aika, kuinka kauan siinä kestää. | |
| 3. Arvioi työ | Ilmoitukset lähetetään kun työ on arvioitu |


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