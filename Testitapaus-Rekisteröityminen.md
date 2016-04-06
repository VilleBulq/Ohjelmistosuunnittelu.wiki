### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Ville Pulkkinen
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 23.03.2016 - VilleBulq - testitapaus luotu

### Testin kuvaus

Tarkista että rekisteröitymisen vahvistukseen sähköpostin avulla ei mene yli 60sek, kuormistus 100%

### Testin tavoite

esim: Tarkistetaan, että palvelun kuormitusaste ei vaikuta liiaksi rekisteröitymiseen käytettävään aikaan. rekisteröityminen testataan palvelun ollessa eri kuormitusasteilla. Mittaus tehdään käyttäjärajapinnasta.

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan rekisteröitymispyyntö palveluun saa kestää korkeintaan 60 sekuntia, normaalisti 10 sekuntia.
  * Käyttötapaus: [[Käyttötapaus 1](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Use-Case-1-%28Rekister%C3%B6ityminen%29)](1)
  * Ominaisuus: [Rekisteröinti](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Ominaisuus-6-Rekister%C3%B6inti)

### Alkutilanne (Pre-state): 

esim: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 100%
 1. Aseta palvelun kuormitus
 2. Mittaa rekisteröitymisen vahvistusviestin saapumiseen kulunut aika

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Rekisteröitymisen vahvistus tapahtuu heti
 * *Huomioi:* esim. Rekisteröitymisen vahvistuslinkki latautuu nopeasti (alle 2s)
 * *Huomioi:* esim. Rekisteröityminen onnistui ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim.
 - Jokainen rekisteröityminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Rekisteröitymisen vahvistusviestin saapumiseen kului aikaa < 60 sekuntia
FAIL Rekisteröitymisen vahvistusviestin saapumiseen kului aikaa > 60 sekuntia. Rekisteröityminen ei onnistunut tai viesti ei saapunut perille sähköpostiin.