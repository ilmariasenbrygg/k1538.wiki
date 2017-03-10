## Yleiset käyttötapaukset (General Use Cases)

# Tapaus 1

  * Matti kohtaa ongelman sivustoa käyttäessään. Sivu ei tallenna valintoja. Matti ottaa yhteyttä ylläpitoon vian korjaamiseksi. Ylläpito ottaa asian korjattavakseen. Matti pääsee illalla täyttämään lomakkeen ilman ongelmia.


# Tapaus 2

  * Kello lyö jo lähemmäksi kaksitoista. Kaisa päättää koittaa onneaan arviointityökalussa. Kaisa luo tunnukset ja arvio työnsä pienessä viini hiprakassa. 

## Käyttötapauksen nimi: Käyttäjätietojen tekeminen

Käyttäjä tekee itselleen käyttäjätunnukset, joiden avulla hän voi sitten tehdä arvioinnin.

## Kuva

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)




###Laatija	Ilmari Åsenbrygg

  * 10.3.2017/ V. 1.01
  * Prosessi: Asiakastietojen luominen.
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * Käyttäjä     Kaikki oikeudet
  * Toinen järjestelmä      Luku- ja kirjoitusoikeudet
  * Ylläpitäjä      Kaikki oikeudet

### Esitiedot/ehdot	

  *Järjestelmä tunnistaa, että uusi käyttäjä on alkanut luomaan tunnuksia. Järjestelmä valmistautuu tietojen tallennukseen tietokantaan.
  *Käyttäjä on avannut sivuston ja alkanut syöttämään tietojaan järjestelmään. Käyttäjä luo tunnukset joilla hän pääsee myöhemminkin kirjautumaan sisään, koska ne tallentuu tietokantaan.

### Käyttötapauksen kuvaus

  * 1	Käyttäjä syöttää tietonsa järjestelmään ja luo tunnukset.
  * 2	Järjestelmä luo tunnukset käyttäjälle ja tallentaa ne tietokantaan.
  (P1)
  * 3	Järjestelmä ilmoittaa, että tiedot on tallennettu ja käyttäjän pitää käydä vahvistamassa tili sähköpostissa.
  * 4	Käyttäjä pääsee käyttämään tunnuksiaan sähköpostin vahvistuksen jälkeen.	

### Poikkeukset
 
   * P1	

Käyttäjällä on jo tunnus kyseisellä sähköpostilla. Järjestelmä ilmoittaa, että kyseinen sähköposti on jo käytössä ja pyytää tarkistamaan sen. Järjestelmä ehdottaa myös "Oletko unohtanut salasanasi?" toimintoa.
	
	
### Lopputulos	

Käyttäjällä on tiedot tietokannassa luonnin jälkeen. Hän on käynyt vahvistamassa ne sähköpostistaan. Käyttäjä pystyy ensikerralla kirjautumaan järjestelmään samoilla tunnuksilla ja järjestelmä tarkistaa ne tietokannasta.
	

### Käyttötiheys

Käyttäjiä luodaan n. 5 päivässä.

### Muuta