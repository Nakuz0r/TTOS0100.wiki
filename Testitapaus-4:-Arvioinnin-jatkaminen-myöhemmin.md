### Testitapaus ID  : 004

  * Testitapauksen suunnittelija: Mika
  * Testitapauksen hyväksyjä: Mika
  * Luontipvm : 26.3.2017

### Päivityshistoria

* versio 0.1 - 26.06.2015 - Mika - testitapaus luotu

### Testin kuvaus
- Testataan, että arvioinnin tekemistä pystytään jatkamaan myöhemmin.

### Linkit

  * Vaatimus: [TVX009](https://github.com/Nakuz0r/TTOS0100/wiki/Vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset) Pystyy keskeyttämään arvioinnin ja jatkamaan myöhemmin   

### Alkutilanne (Pre-state): 

- Palvelu on käynnissä, arvioitava työ valmiina palvelussa.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Valitse arvioitava työ | Kuormitus muuttuu asetetuksi |
| 2. Aloita työn arviointi kuluva aika | |
| 3. Jätä arviointi kesken jossain vaiheessa | Palvelusta uloskirjautuminen onnistuu |
| 4. Poistu palvelusta |
| 5. Tule takaisin palveluun ja yritä jatkaa arviointia joka jäi kesken |


### Testin lopputilanne (End-State)

- Palveluun palattu ja arvioinnit ovat vielä tallella ja niitä voidaan jatkaa huoletta.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS - Arviointia pystyttiin jatkamaan vaikka se keskeytettiin.