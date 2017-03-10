## Käyttötapauksen nimi: Unohtunut salasana.

Käyttäjä yrittää kirjautua järjestelmään, mutta järjestelmä valittaa väärästä salasanasta. Käyttäjä joutuu palauttamaan salasanansa sähköpostin avulla.

## Kuva

![](http://i.imgur.com/gy1s3XC.png)




###Laatija	Ilmari Åsenbrygg

  * 10.3.2017/V 1.01
  * Prosessi: Salasana unohtunut. Salasanan palautus tietokannasta.
	
### Käyttäjäroolit

  * Käyttäjä     Kaikki oikeudet
  * Toinen järjestelmä     luku- ja kirjoitusoikeudet
  * Ylläpitäjä     Kaikki oikeudet

### Esitiedot/ehdot	

  * Järjestelmä tunnistaa, että tilille yritetään kirjautua väärällä salasanalla. Järjestelmä tunnistaa tämän ja kertoo että väärä salasana. Järjestelmä ehdottaa "Onko salasana unohtunut?" toimintoa.	
  * Käyttäjä yrittää kirjautua sisään, mutta ei muista salasanaansa. Yrittää muutaman kerran kirjautua sisään, mutta epäonnistuu.

### Käyttötapauksen kuvaus

  * 1	Käyttäjä yrittää kirjautua sisään väärällä salasanalla.
  * 2	Järjestelmä ilmoittaa, että väärä salasana. Ehdottaa "Onko salasana unohtunut?" toimintoa.
  * 3	Käyttäjä avaa "Onko salasana unohtunut?" toiminnon. Järjestelmä pyytää käyttäjätilin sähköpostin.
  * 4	Järjestelmä ilmoittaa, että sähköpostiin on lähetetty linkki jonka kautta salasanan voi vaihtaa.
 (P1)
  * 5	Käyttäjä menee sähköpostiin ja klikkaa linkkiä, jonka jälkeen hän pääsee vaihtamaan salasanansa ja jatkamaan tilin käyttöä.
  * 6   Järjestelmä tallentaa käyttäjätilin uuden salasanan tietokantaan.

### Poikkeukset
 
   * P1	

Järjestelmä ilmoittaa käyttäjälle jos sähköposti on ollut väärä.	
	
### Lopputulos	

Käyttäjä on aktivoinut salasanan vaihtolinkin sähköpostissaan. Salasanan vaihdettuaan uusi salasana tallentuu tietokantaan ja käyttäjä pääsee käyttämään tiliään uudella salasanalla.	

### Käyttötiheys

Salasanoja unohtuu n. 100 päivässä.

### Muuta
Järjestelmässä on oltava käyttäjätili kyseiselle sähköpostille, että salasanaa voi vaihtaa.