### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Samu Juutinen
  * Testitapauksen hyväksyjä: Karva
  * Luontipvm : 24.03.2017

### Päivityshistoria

* versio 0.1 - 24.03.2017

### Testitapauksen kuvaus

Pyritään testaamaan, että pääseekö käyttäjä kirjautumaan järjestelmään vanhalla salasanalla salasanan vaihdon jälkeen.

### Lähde testille

Testi on suunniteltu Ominaisuuden "Salansana vaihto/palautus" pohjalta.


### Alkutilanne (Pre-state): 

* Pitää olla olemassa oleva käyttäjätili jolle salasana vaihdetaan

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Aloitetaan salasanan vaihto valitsemalla vaihda salasanaa taikka salasana unohtunut.
 2. Syötetään vanha salasana ja uusi.
 3. Salasanan vaihdon jälkeen yritetään kirjautua vanhalla salasanalla.
 4. Järjestelmä valittaa väärästä salasanasta.
 5. Yritetään kirjautua uudella salasanalla. 
 6. Järjestelmä päästää läpi.
 7. Ollaan järjestelmässä uudella salasanalla.
 
### Huomioitava testin aikana

* Ei huomioitavaa.

### Testin lopputilanne (End-State)

Järjestelmään päästiin kirjautumaan uudella salasanalla mutta ei vanhalla.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Vanhalla salasanalla kirjautuminen epäonnistui.
* FAIL: Vanha salasana toimii ja järjestelmä päästää sisään.