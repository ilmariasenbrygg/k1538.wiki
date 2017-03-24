### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Ilmari Å
  * Testitapauksen hyväksyjä: Pablo Escobar
  * Luontipvm : 24.03.2017

### Päivityshistoria

* versio 0.1 - 24.03.2017 - EsMan - testitapaus luotu

### Testitapauksen kuvaus

Pyritään testaamaan saako käyttäjä luotua tunnuksensa ilman salasanaa.

### Lähde testille

Testi on suunniteltu käyttäjätilin luomisen pohjalta. Koitetaan välttää ongelmia.

* Vaatimus on se ettei käyttäjätiliä saa luotua ilman salasanaa.

### Alkutilanne (Pre-state): 

* Testiin ei tarvitse valmiiksi mitään erityistä.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Aloitetaan käyttäjätilin luominen. 
 1. Syötetään kaikkiin muihin kenttiin tietoa paitsi salasana kenttään.
 1. Yritetään luoda tunnus ilman salasanaa.
 1. Ohjelma ilmoittaa, että salasana puuttuu.
 1. Syötetään salasana
 1. Järjestelmä päästää käyttäjän eteenpäin.
 
### Huomioitava testin aikana

* Kaikki muut kentät täytettynä.

### Testin lopputilanne (End-State)

Tili saatiin luotua toisella kerralla, kun salasana syötettiin.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Järjestelmä ei anna luoda käyttäjää ilman salasanaa.
* FAIL: Järjestelmä päästää läpi ilman salanan syöttöä.