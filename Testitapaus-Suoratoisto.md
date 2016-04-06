### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Ville Pulkkinen
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 23.03.2016 - VilleBulq - testitapaus luotu

### Testin kuvaus

Tarkista että suoratoiston lataamiseen ei mene yli 30sek yli 1MB/S internet yhteydellä

### Testin tavoite

esim: Tarkistetaan, että palvelun kuormitusaste ei vaikuta liiaksi rekisteröitymiseen käytettävään aikaan. rekisteröityminen testataan palvelun ollessa eri kuormitusasteilla. Mittaus tehdään käyttäjärajapinnasta.

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan rekisteröitymispyyntö palveluun saa kestää normaalisti korkeintaan 10sek sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [Suoratoisto](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Ominaisuus-1-Suoratoisto)

### Alkutilanne (Pre-state): 

esim: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kirjaantumiseen kuluva aika
 3. Kirjaudu ulos palvelusta

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim.
 - Jokainen kirjaantuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia