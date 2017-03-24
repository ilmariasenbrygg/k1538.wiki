### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Ilmari Å
  * Testitapauksen hyväksyjä: Esko Aho
  * Luontipvm : 24.03.2017

### Päivityshistoria

* versio 0.1 - 24.03.2017- Ilmari Å- testitapaus luotu

### Testitapauksen kuvaus

Pyritään tarkastamaan voiko käyttäjä jatkaa tilin käyttöä ennen sähköpostin vahvistusta.

### Lähde testille

Testi on suunniteltu (Ominaisuus 3) [Ominaisuus-3] pohjalta.


### Alkutilanne (Pre-state): 

* Ennen testin suorittamista täytyy olla käyttäjätili luotuna mutta ei varmistettuna.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Käyttäjätili on luotu.
 2. Yritetään kirjautua järjestelmään kyseisellä käyttäjätilillä.
 3. Järjestelmä valittaa ettei käyttäjätiliä ole vahvistettu.
 4. Käydään vahvistamassa tili sähköpostissa.
 5. Yritetään kirjautua uudestaan.
 6. Järjestelmä päästää sisään.
 
### Huomioitava testin aikana

* Täytyy huomioida ettei käyttäjätiliä ole varmistettu jo.

### Testin lopputilanne (End-State)

Käyttäjätiliä päästään käyttämään vasta varmistuksen jälkeen.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Käyttäjätiliä ei päästy käyttämään ennen varmistusta
* FAIL: Käyttäjä pääsee kirjautumaan ennen varmistusta.