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

## KÄYTTÖTAPAUKSEN NIMI esim. *Käyttäjätietojen muutos*

Yleiskuvaus	Kuvataan lyhyesti mikä on käyttötapauksen tarkoitus/ tehtävä. 
Esim. Käyttäjä lisää, muuttaa tai poistaa tietoja

## Kuva

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)




###Laatija	Kirjataan laatijan nimi.

  * Päiväys / Versio	Kirjataan laatimispäivä ja versio.
  * Prosessi	Kuvataan mihin prosessiin käyttötapaus kuuluu.
  * Esim. Asiakastietojen käsittelyprosessi.
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	esim. käsittelijä	Luku- ja kirjoitusoikeudet
  * rooli 2	esim. toinen järjestelmä	Luku- ja kirjoitusoikeudet
  * rooli 3	esim. pääkäyttäjä	Kaikki oikeudet

### Esitiedot/ehdot	

  * Kuvataan käyttötapauksen esiehdot, kuten esim. mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee, mitä pitää olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus voidaan suorittaa. 	
  * Esim. Käsittelijä on kirjautunut järjestelmään omilla tunnuksillaan. Käsittelijä on syöttänyt asiakasnumeron järjestelmään. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta ja avannut ne käsittelijälle.

### Käyttötapauksen kuvaus

  * 1	Esim. Käsittelijä syöttää ja tallentaa asiakkaan uudet osoitetiedot järjestelmään.
  * 2	Esim. Järjestelmä tarkistaa osoitetietojen oikeellisuuden (muodollinen tarkistus).
  * 3	Esim.Järjestelmä hakee yleisrekisterijärjestelmästä (esim VTJ) asiakkaan osoitetiedot. Järjestelmä vertailee osoitetietoja.
(P1)
  * 4	Esim. Järjestelmä tallentaa hyväksytyt osoitetiedot kantaan ja ilmoittaa käyttäjälle tietojen tallennuksen onnistumisesta.
  * 5	

### Poikkeukset
 
   * P1	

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



# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!
