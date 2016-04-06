### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Overloadi
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 23.03.2016 - Overloadi - testitapaus luotu

### Testin kuvaus

esim: Video- ja kuva-arkiston kuvat ja videot latautuvat 70% kuormituksen alla. Kuvat korkeintaan 3 sekuntia, videot korkeintaan 15 sekuntia.

### Testin tavoite

Videoiden ja kuvien lataaminen ja katselu ei hidastu liian paljon palvelun kuormitusasteen noustessa.

### Linkit

  * Vaatimus: [REQID10202]() Kuvien lataaminen kestää enintään 3 sekuntia, videoiden 15 sekuntia.   
  * Ominaisuus: [Video- ja kuva-arkisto](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Ominaisuus-5-Video--ja-kuva-arkisto) 

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, kuormitusgeneraattori asennettu, tunnukset luotu PetCapsuleCloudiin, video- ja kuva-arkistossa erikokoisia videoita ja kuvia

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 40%, 60% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kuvien ja videoiden latautumiseen kuluva aika

### Huomioitava testin aikana

esim
 * *Huomioi:* Videot ei bufferoi kesken katsomisen paria sekuntia enempää
 * *Huomioi:* Kuvat latautuvat oikein, ei vääristymisiä tai epätarkkuuksia

### Testin lopputilanne (End-State)

 * Jokainen vidoe ja kuva latautuu onnistuneesti 

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kuvat latautuvat <= 3 sekunnissa, videot <= 15 sekunnissa.
FAIL Kuvien latautumiseen kului aikaa > 3 sekuntia, videoihin > 15 sekuntia. Video bufferoi kesken katsomisen yli 3 sekuntia. Videoiden tai kuvien lataus epäonnistui tai kuva oli vääristynyt/epätarkka.
