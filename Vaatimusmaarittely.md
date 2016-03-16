# Dokumentista
<img src="http://student.labranet.jamk.fi/~K1625/kuva/IMG-20150122-WA0014.jpg" alt="Drawing" width="350px"/>

PetCapsule soveltuu myös armeijakäyttöön!

Tämä dokumentti on "elävä"-dokumentti, joka päivittyy jatkuvasti. Se on karkea vaatimusmäärittelydokumentin runko, jota voi käyttää projektien vaatimusmäärittelyn pohjana. Rakennetta saa ja pitää muokata! Tavoitteena on luoda dokumentti, joka yhdistää palvelumuotoilun ja ohjelmistosuunnittelun saumattomasti yhteen. Tekijä ei ota mitään vastuuta dokumentin sisällöstä.

tv:NarsuMan



## PetCapsule-palvelun/ohjelmiston vaatimusmäärittely

Dokumentin versionumero 0.1

### Materiaalin luokittelu

Julkinen

### Oikeudet

Ville Pulkkinen ja Joni Korpihalkola



## Sisältö

Sisällysluettelo ?


## Johdatus
Dokumentissa esitellään PetCapsule-ohjelmiston käyttötarkoitukset, asiakasprofiilit jne
  * Mikä on tämän dokumentin tehtävä? 
  * Mihin se liittyy ? 
  * Tärkeätä tietää
  * Oleellista lukijalle ?
PetCapsule-ohjelmiston tarkoituksena on myydä asiakkaille mahdollisuus katsoa lemmikkieläintään esimerkiksi töistä tai lomilta. Palvelu perustuu lemmikkieläinlaatikkoon, jonka mukana voi ostaa pannan, jossa on GPS ja kamera. Laatikon mukana tulee myös kameroita, joilla asiakas voi katsoa lemmikkiäänsä. Lemmikkiä voi seurata PetCapsuleCloud-ohjelmiston kautta, jossa on suoralähetys laatikon ja pannan kameroista sekä mahdollisuus katsoa videokuvaa kuluneesta päivästä. Cloudista voi myös katsoa GPS:n avulla lemmikin sijaintia reaaliajassa.

Asiakkaan vietyä lemmikkinsä PetCapsuleHotel - hoitoon voi hän tilata Cloudin kautta eläimelle esimerkiksi kävelyn, leikkiajan tai parempaa ruokaa.



### Lyhyt tuote/palvelukuvaus/asiakastarina

  * Mitä määritetyltä palvelulta odotetaan? lyhyesti
  * Asiakastarina
[Työukon käyttäjätarina](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/BluePrint)

### Tilaaja

NarsuMan, PetCapsule yritys.

### Toimittaja

  * Kuka on toimittaja, yhteistiedot ?
  * Jos tiedot on projektisuunnitelmassa, niin linkit tänne!

### Aikataulu

  * Mitä alustavasti tullaan tekemään ja milloin ?
  * Kannattaa viedä osaksi projektisuunnitelmaa ?

| Etappi | Alkaa | Loppuu | | | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
| Profiiliasiakastapaamiset | 1.2.2017 | 12.2.2017 |  | P3 |
| Sidosryhmä tapaaminen | 13.2.2017 | |  | P4 |
| Esi-katselmointi | 25.2.2017 | |  | P1 |
| Vaatimusmäärittely luovutetaan | 28.2.2017 | 12.2.2017 |  | P1 |

## Palvelun/ohjelmiston tunnistetut sidosryhmät ja asiakkaat (Stakeholders and customers) 


### Sidosryhmäkartta

![Sidosryhmäkartta](https://www.lucidchart.com/publicSegments/view/03c93710-349b-4148-92b6-30d30c96170b/image.png)

### Sidosryhmät tarkemmin

* PetCapsuleHotels, PetCapsuleHotel - hoitopaikkojen omistajat
* Rahoittaja, Massimiehet Inc.
* PetCapsule-tuotteen myyjät lemmikkieläinkaupoissa
* PetCapsule-laatikon valmistajat, BigIndustry Inc.
* SuurAsiakas1, kolmen tai useamman lemmikkieläimen omistaja. [Jarno Purnu 28v tradenomi](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Asiakasprofiili1)
* Asiakas2, parin lemmikkieläimen omistaja
* Asiakas3, yhden lemmikkieläimen omistaja, [Kalervo Pulsu Kalervo, 72v, yksi verikoira Keijo](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Asiakasprofiili4)
* Asiakas4, eksoottisten eläinten omistaja, [Matias Moilanen, harrastaa eksoottisia eläimiä](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Asiakasprofiili3)
* Viranomainen, [Simo Selin, 55v, Eläinoikeusaktivisti, seuraa palvelua tarkalla silmällä](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/ViranomainenProfiili)
* Palvelun väärinkäyttäjät/hyökkääjät, 9chan ja ebinlauta, [Mauri, 29v, Tilattu hyökkääjä, uhka ohjelmistolle](https://github.com/VilleBulq/Hyökkääjäprofiili)
* Eläinkuiskaajat Oy, Kilpailija

Tunnistetut asiakasprofiilit 

## Asiakasprofiilit (Customer Profiles)

* [Jarno Purnu 28v tradenomi](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Asiakasprofiili1)
* [Olga Tammimäki 36v opiskelija](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Asiakasprofiili2)
* [Matias Moilanen, harrastaa eksoottisia eläimiä](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Asiakasprofiili3)
* [Kalervo Pulsu Kalervo, 72v, yksi verikoira Keijo](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Asiakasprofiili4)
* [Jamppa K. Ukka, 41v, viisi lemmikkiä ](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Asiakasprofiili5)
* [Eliisa Avanto, 85v, lapsenlapset asikkaita, monta lemmikkiä](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Asiakasprofiili6)
* [Mauri, 29v, Tilattu hyökkääjä, uhka ohjelmistolle](https://github.com/VilleBulq/Hyökkääjäprofiili)
* [Maija Laatikka Maija, PetCapsule-hotellin työntekijä](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/TyöntekijäProfiili)
* [Simo Selin, 55v, Eläinoikeusaktivisti, seuraa palvelua tarkalla silmällä](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/ViranomainenProfiili)

## Yleinen palvelun asiakaspolku (General Customer Journey)
[Työmiehen asiakaspolku](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/BluePrint)


## Palvelun osa-aluejako (Service Domain areas)

Millaisiin osa-alueiseiin voidaan ohjelmisto/palvelu voidaan jakaa.

Onko olemassa erilaisia tuoteversioita eri ympäristöihin, mitä?

  * Clientti työpöydille
  * Mobiilisovellus

ohjelmiston osa-alueita/lohkoja?

  * Hallintapaneeli ?
  * Tietokanta-palvelut ?
  * Käyttöliittymät ?
  * Autentikointi ?
  * Laskutus ?

## Tärkeimmät asiakaspolut (Customer Journey Maps) valituiden asiakasprofiilien näkökulmasta

  * Tarkennetaan kuvausta tehtävän mukaisesti ?

### Asiakaspolku rekisteröityminen [https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Asiakasprofiili6](Asiakasprofiili6) näkökulmasta

* 85-vuotias vanha rouva haluaa yksinkertaisen käyttöliittymän, jossa painikkeet ja sivut ovat selkeitä. Rekisteröitymislomake on kirjoitettu selkeällä suomella. Rekisteröitymislomakkeessa voisi olla Help-painike tarkemmille täyttöohjeille.
* Blue Print-kuva: 


### Asiakaspolku palveluiden katsominen [https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Asiakasprofiili5](Asiakasprofiili5) näkökulmasta

* Ukka käyttää palvelua iPadilta, joten käyttöliittymän tulee olla mobiilisovelluksessa tabletille hyvin ja selkeästi suunniteltu. Painikkeet tarpeeksi isoja, jotta ei tapahdu misclickkejä.
* Blue Print-kuva ?

### Asiakaspolku tuotten laatikon poistaminen [asiakasprofiili_3] näkökulmasta

* lorem ipsum
* Blue Print-kuva ?


## Tärkeimmät piirteet/ominaisuudet (Features)

  * Streaming/Suoratoisto, Video ja kuva-arkisto
  * Videopuhelu
  * Laatikon lisääminen
  * Lemmikkien lisääminen
  * Pantakamera
  * Jakaminen sosiaalimediassa
  * Lemmikki: Ruokkiminen, Ulkoilu, Lääkäri
  * Oleelliset ominaisuudet:
  * Login mockup: [FluidUI](https://www.fluidui.com/editor/live/preview/p_erw7n3XWhGgfsTbO7pcWMSSQHP1CHRpA.1457526358059)

### Ominaisuus 1 Suoratoisto

  * Kuvaus: Asiakas voi katsoa suoratoistona videokuvaa joko lemmikkinsä pantakamerasta tai kameroista, jotka on asennettu kotiin. 
  * Vaatimukset: Tarpeeksi nopea internet-liittymä ja laitteisto, joka pystyy suoratoistamana videota.
  * UI-Näkymä: ![](https://raw.githubusercontent.com/VilleBulq/Ohjelmistosuunnittelu/master/SuoratoistoMockUp.PNG) [https://ninjamock.com/s/DH8NS](NinjaMock-linkki)
  * Testauksessa huomioitavaa: Videolaadun määrittäminen, jotta toimii huonommallakin liittymällä. Osaa toistaa reaaliajassa, ei viivettä. 

### Ominaisuus 2 Jakaminen sosiaalisessa mediassa

  * Kuvaus: Asiakas voi jakaa kuvia tai videoita helposti lemmikistään sosiaalisessa mediassa, esim. Facebook, Twitter, Instagram yms.
  * Vaatimukset: Tili jossakin sosiaalisessa mediassa, helppo jakaminen ja viestin liittäminen esim. kuvaan
  * UI-Näkymä: 
  * Testauksessa huomioitavaa: Yhteensopivuus sosiaalisen median sivujen ja palveluiden kanssa. "Confirm"-valinta, että asiakas ei vahingossa jaa sellaista mitä ei halua. 

### Ominaisuus 3 Videopuhelu

  * Kuvaus: Asiakas voi ottaa videopuheluyhteyden lemmikkinsä kanssa
  * Vaatimukset: Laitteisto, joka tukee videopuhelua molemmissa päissä. Tarpeeksi nopea internet-yhteys.
  * UI-Näkymä:
  * Testauksessa huomioitavaa: Videopuhelun

### Ominaisuus 4 Lemmikkipalvelut

  * Kuvaus: Kun asiakkaan lemmikki on PetCapsule hotellissa, hän voi tilata lemmikilleen ulkoilun, ruokintaa tai lääkärin palveluita. 
  * Vaatimukset: Hotellissa on ulkoilu,ruokinta ja lääkäripalvelu. Asiakas halukas tilaamaan kyseisiä palveluita
  * UI-Näkymä:
  * Testauksessa huomioitavaa:
![Petcapsule](https://raw.githubusercontent.com/VilleBulq/Ohjelmistosuunnittelu/master/Capture.PNG)

### Ominaisuus 5 Video- ja kuva-arkisto

  * Kuvaus: Asiakas voi tallentaa kuvia ja videoita pilvipalveluun, josta niitä voi katsoa milloin tahansa.
  * Vaatimukset: Laitteessa internet yhteys ja pystyy katsomaan videoita/kuvia.
  * UI-Näkymä:
  * Testauksessa huomioitavaa: Kuvat ja videoit voi lajitella koon, lisäyspäivämäärän mukaan. Kuvia voi tallentaa omalle koneelle. 


## Käyttötapaukset

### Tärkeimmät käyttötapaukset kuvana

![](https://www.lucidchart.com/publicSegments/view/bb78654e-49bc-4399-bb10-5e9b277dc2e0/image.png)

### Käyttötapaus 1

   * [https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Use-Case-1-%28Rekister%C3%B6ityminen%29](Rekisteröityminen)

### Käyttötapaus 2

   * [https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Use-Case-2-%28Palveluiden-katseleminen%29](Palveluiden katsominen)

### Käyttötapaus 3

   * [Laatikon poistaminen](https://github.com/VilleBulq/Ohjelmistosuunnittelu/wiki/Use-Case-3-%28Laatikon-poistaminen%29)

### Käyttötapaus 4

   * [Esimerkki4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

## Riskit  (Risks)

   * Tunnistetaan ohjelmistoon/palveluun liittyviä riskejä..
   * [Riskienhallinta](https://fi.wikipedia.org/wiki/Riskienhallinta)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|RISK001| Käyttäjämäärän äkillinen lisääntyminen, esim poikkeustilanteen aikana | - | P1 |
|RISK002| Palvelun käytettävyys heikkenee kovan kuormituksen aikana | Toiminnnallinen |  | P5 |
|RISK003| Heikon verkkoyhteyden vaikutus palvelun käyttöön | Toiminnnallinen | - | P3 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali

## Yleiset vaatimukset (Functional Requirements)

  * Tässä osiossa voidaan nostaa esiin huomioitavia tärkeitä vaatimuksia, jotka on hyvä pitää mielessä!

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| Palvelun täytyy toimia Android versiosssa 4.x alkaen | Tekninen | "ASAP"-tuotantotiimi | P1 |
|YVA0002| Palvelun täytyy toimia Windows Phonessa | totetutus |  "ASAP"-tuotantotiimi | P2 |
|YVA0003| Palvelun täytyy toimia Windows 95:ssa, koska johtajalla on moinen koneessaan! | totetuts |  "ASAP"-tuotantotiimi | P5 |

## Tunnistetut toiminnnalliset vaatimukset (Functional Requirements)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAT0001|  | Toiminnnallinen | "ASAP"-tuotantotiimi | P1 |
|VAT0002| Käyttäjä voi tarvittaessa vaihtaa salasanansa | Toiminnnallinen |  "ASAP"-tuotantotiimi | P5 |
|VAT0003| Salasanan vaihdon jälkeen ei käyttäjän tarvitse kirjautua uudestaan | Toiminnnallinen |  "ASAP"-tuotantotiimi | P3 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali


## Tunnistetut laadulliset /ei-toiminnalliset vaatimukset (Non-Functional Requirements)

  * [Esimerkkejä tietoturvavaatimuksista](https://confluence.csc.fi/display/oppija/10.+Tietoturvavaatimukset)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| Palvelun pitää skaalatua hetkellisesti 1000 käyttäjälle | Skaalautuvuus | "ASAP"-tuotantotiimi | P1 |
|VAL0202| Palvelun saatavuus on oltava 99.1 % | Stabiilisuus |  "ASAP"-tuotantotiimi | P5 |
|VAL0203| Käyttäjän tiedot on salattavat | Tietoturva |  "ASAP"-tuotantotiimi | P3 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali

### Käytettävyys

  * Mitä on otettava huomioon ?
  * Asiakkaan toiveet ?
  * Teknologiset osa-alueet/asiat, jotka vaikuttavat käytettävyyteen?

# Käyttöliittymä prototyyppi


### Prototyypin esittely

   * Linkit prototyyppi ympäristöön
   * Tarvittavat tiedot prototyypin tarkasteluun


## Palvelun/ohjelmiston arkkitehtuuri

  * Tämä osio voidaan sisällyttää osaksi teknistä suunnittelua. 
  * Vaatimusmäärittelyssä voi kuitenkin olla  hyvä tarvittaessa kuvata yleistä totetutusta ja siihen liittyviä ongelmakohtia
  

![](https://camo.githubusercontent.com/5c169deb4debb278bb6219208f577843075ddab3/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6179707170797376726831316133312f636f6e747269626f6172642d6172636869746563747572652e706e673f646c3d31)

   * [Esimerkki elävästä elämästä](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)




### Luokkaehdokkaat (Class proposal)

  * Yleensä osa tarkempaa suunnittelua
  * Voidaan viitata linkeillä...

  * Tunnistetut luokkaehdokkaat

![](https://www.lucidchart.com/publicSegments/view/16b2b5a7-f349-48bf-8efb-594521131e09/image.png)

### Luokkamalli (Class Diagram)

  * Ainoastaan karkea kuvaus tarpeen ?

![](https://www.lucidchart.com/publicSegments/view/c680dd6c-6e68-43b7-bf6c-421bbe21a17c/image.png)

### Toiminta kuvaus (Sequence Diagram)

  * Sekvenssikuvalla on aika kätevä esittää muutakin

![](https://en.wikipedia.org/wiki/File:CheckEmail.svg)

### Sijoittelunäkymä (Deployment diagram

  * Vaatimusmäärittelyssä tämä saattaa olla yksi hyödyllisimpiä UML-kuvauksia ?
  * Miten ohjelmisto/palvelu tulee karkeasti toimimaan osana vanhaa totetutusta..
  * Miten olemassa oleva järjestelmä tulee karkeasti toimimaan

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)


## Riskiperustainen esi-testaussuunnitelma

### Tunnistetut riskit ja testikohtee

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve


##  Julkaisusuunnitelma ja priorisointi

Julkaisujärjestys ei aina ole lineaarinen. [Ks. Kriittinen polku](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Joskus se saattaa tuntua siltä: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)


Toiminnallisuudet ja toteuttamisjärjestys

  * Ominaisuus 1 - Maaliskuu 2019
  * Ominaisuus 3 - Huhtikuu 2019
  * Ominaisuus 5 - Toukokuu 2019
  * Ominaisuus 2 - Syyskuu 2019
  *     


### Priorisointi 


  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali


## Standardit ja lähteet

  * ISTQB
  * IPMA
  * etc..



# Lähteet

# Lähteitä

  * https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely

