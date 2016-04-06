### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Overloadi
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 23.3.2016

### Päivityshistoria

* versio 0.1 - 23.03.2016 - Overloadi - testitapaus luotu

### Testin kuvaus

esim: Tarkista, että jakaminen sosiaalisessa mediassa ei ylitä 10 sekuntia korkeintaan kuormituksella 90%.

### Testin tavoite
Jakaminen sosiaalisessa mediassa ei hidastu palvelun kuormituksen takia liian paljon. Normaaliaika tulisi olla 2-5 sekuntia. Jakaminen testataan palvelun eri kuormitusasteilla

### Linkit

  * Vaatimus: [REQID1234]() Asiakkaan videoiden ja kuvien jakaminen sosiaalisessa mediassa saa kestää normaalisti korkeintaan (3) sekuntia   
  * Ominaisuus: [Jakaminen sosiaalisessa mediassa](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Ominaisuus-2-Jakaminen-sosiaalisessa-mediassa)

### Alkutilanne (Pre-state): 

Jakaminen sosiaalisessa mediassa alustettu, kuormitusgeneraattori asennettu, kirjauduttu palveluun sisälle. Tunnukset johonkin sosiaalisen median palveluun.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet palvelun kuormitusasteilla 50%,70%,90%
 1. Asetetaan palvelun kuormitus
 2. Mitataan jakamiseen kulunut aika
 3. Katsotaan sosiaalisen median sivulta, että jako onnistui.

### Huomioitava testin aikana

esim
 * *Huomioi:* Tekstin kirjoitus ei lagaa

### Testin lopputilanne (End-State)
 - Jako sosiaalisessa mediassa onnistui, teksti ja video tulivat oikein perille.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Jakamiseen kului <= 10 sekuntia
FAIL Jakamiseen kului > 10 sekuntia tai video/teksti ei mennyt perille sosiaaliseen mediaan.
