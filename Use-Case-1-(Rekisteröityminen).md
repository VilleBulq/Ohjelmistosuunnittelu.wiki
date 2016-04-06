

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

* Käyttäjä ostanut PetCapsule laatikon
* Käyttäjällä toimiva yhteys internettiin

### Käyttötapauksen kuvaus
1. Käyttäjä avaa petcapsule.fi verkkosivun tai mobiilisovelluksen
2. Käyttäjä painaa "Rekisteröidy" painiketta
3. Käyttäjä täyttää nimensä, sähköposti, puhelinnumeronsa, osoitteensa, postinumero ja PetCapsule laatikon numeron.
4. Sivusto ilmoittaa, että rekisteröinti onnistui.
5. Sivusto lähettää käyttäjän sähköpostiin varmistusviestin.
6. Käyttäjä avaa sähköpostinsa, klikkaa varmistuslinkkiä.
7. Sivusto ilmoittaa, että sähköpostiosoite on varmistettu.


### Poikkeukset
 
* P1. Verkkosivu on alhaalla
* P2. Rekisteröityminen ei onnistunut virheellisten tietojen takia
* P3. Tietokantaan ei saatu yhteyttä
* P4. Sähköposti ei saapunut perille  

### Poikkeusten kuvaukset

* P1: Järjestelmä ilmoittaa käyttäjälle, että verkkosivu on alhaalla, eikä rekisteröityminen onnistu tällä hetkellä.
* P2: Järjestelmä ilmoittaa käyttäjälle, että rekisteröityminen ei onnistunut virheellisten tietojen takia (esim. väärä puhelinnumero tai osoite, sähköpostiosoite varattu)
* P3: Järjestelmä ilmoittaa käyttäjälle, että rekisteröityminen ei onnistunut, koska tietokantaan ei saatu yhteyttä tai se on alhaalla. Käyttäjää pyydetään rekisteröitymään uudestaan.
* P4: Käyttäjä ei saanut rekisteröintivahvistusta sähköpostiin. Käyttäjää pyydetään varmistamaan sähköposti uudestaan ja järjestelmä lähettää rekisteröitymisvahvistuksen uudestaan.

### Lopputulos	

Käyttäjä on rekisteröity PetCapsule tietokantaan ja hän voi käyttää PetCapsule palvelua tunnu
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	

Uusia käyttäjiä rekisteröityy n. 100 päivässä.