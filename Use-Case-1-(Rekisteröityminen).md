

## Rekisteröityminen PetCapsule-palveluun

### Yleiskuvaus
Käyttäjä rekisteröityy PetCapsule palveluun ostettuaan PetCapsule kopan.

### Joni Korpihalkola ja Ville Pulkkinen

* 27.1.2016 Versio 1.0
* Rekisteröityminen
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	esim. käsittelijä	Luku- ja kirjoitusoikeudet
  * rooli 2	esim. toinen järjestelmä	Luku- ja kirjoitusoikeudet
  * rooli 3	esim. pääkäyttäjä	Kaikki oikeudet

### Esitiedot/ehdot	

  * Kuvataan käyttötapauksen esiehdot, kuten esim. mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee, mitä pitää olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus voidaan suorittaa. 	
  * Esim. Käsittelijä on kirjautunut järjestelmään omilla tunnuksillaan. Käsittelijä on syöttänyt asiakasnumeron järjestelmään. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta ja avannut ne käsittelijälle.

### Käyttötapauksen kuvaus
* 1. Käyttäjä avaa petcapsule.fi verkkosivun tai mobiilisovelluksen
* 2. Käyttäjä painaa "Rekisteröidy" painiketta
* 3. Käyttäjä täyttää nimensä, sähköposti, puhelinnumeronsa, osoitteensa, postinumero.
* 4. Sivusto ilmoittaa, että rekisteröinti onnistui.
* 5. Sivusto lähettää käyttäjän sähköpostiin varmistusviestin.
* 6. Käyttäjä avaa sähköpostinsa, klikkaa varmistuslinkkiä.
* 7. Sivusto ilmoittaa, että sähköpostiosoite on varmistettu.


### Poikkeukset
 
* P1. Verkkosivu on alhaalla
* P2. Rekisteröityminen ei onnistunut (esim. väärä puhelinnumero tai osoite, sähköpostiosoite varattu)
* P3. Tietokantaan ei saatu yhteyttä
* P4. Sähköposti ei saapunut perille  

Esim. P1 Järjestelmä ilmoittaa käyttäjälle, että tiedoissa on eroja. Järjestelmä näyttää käyttäjän syöttämät ja yleisrekisterijärjestelmästä saadut tiedot rinnakkain käsittelijän ruudulla.
HUOM! Poikkeukset numeroidaan ja kukin sijoitetaan omaan ”lokeroon” ”, jotta niihin voidaan viitata tekstikuvauksesta.(Esim. P1) 
Poikkeukseen kirjoitetaan vain poikkeus, ei tilannetta/käsittelysääntöä, joka johtaa poikkeukseen, ne on kirjoitettu tekstikuvaukseen tai tarvittaessa käsittelysääntöön. 

Oletusarvoisesti käyttötapauksen suoritus keskeytyy poikkeukseen. Jos ei, siitä on mainittava.

  * P2	
	
### Lopputulos	

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.
