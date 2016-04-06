### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Overloadi
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 23.03.2016 - Overloadi - testitapaus luotu

### Testin kuvaus

Videopuhelun muodostaminen ei kestä 10 sekuntia enempää palvelun kuormituksen kasvaessa.

### Testin tavoite

Videopuhelun muodostaminen testataan eri kuormitusasteilla. 

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan videopuhelun muodostaminen kestää korkeintaan 10 sekuntia.
  * Ominaisuus: [Videopuhelu](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Ominaisuus-3-Videopuhelu)

### Alkutilanne (Pre-state): 

Kirjauduttu PetCapsule palveluun, puhelun molemmissa päissä videokamera, nettiyhteys tarpeeksi nopea tukemaan videopuhelua. 

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 40%, 60% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa videopuhelun muodostamiseen kuluva aika
 3. Lopeta videopuhelu

### Huomioitava testin aikana

 * *Huomioi:* Videopuhelun laatu on hyvä.
 * *Huomioi:* Videopuhelu ei katkea yli kahden sekunnin ajaksi
 * *Huomioi:* Videopuhelun yhteydessä ei ole katkoja paljon.

### Testin lopputilanne (End-State)

esim.
 - Videopuhelun muodostaminen onnistui, videopuhelun laatu oli riittävä, videopuhelun lopetus onnistui.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia
