### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Ilmari Å
  * Testitapauksen hyväksyjä: Pablo Esko
  * Luontipvm : 24.03.2017

### Päivityshistoria

* versio 0.1 - 24.03.2017 - Ilmari Å- testi luotu

### Testitapauksen kuvaus

Pyritään testaamaan, että käyttäjä voi vaihtaa salasanan niin monta kertaa kuin haluaa.

### Lähde testille

Testi on suunniteltu [Ominaisuus 1](Ominaisuus-1) pohjalta.


### Alkutilanne (Pre-state): 

* Valmiina täytyy olla käyttäjätili, joka on varmennettu sähköpostissa.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Aloitetaan salasanan vaihto
 2. Salasana vaihdettu
 3. Toistetaan 10x
 4. Huomataan että järjestelmä ei valita.
 5. Lopetetaan testi.
 
### Huomioitava testin aikana

* Ei huomioitavaa.

### Testin lopputilanne (End-State)

Salasanan sai vaihdettua toistakymmentä kertaa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Salasanan vaihdossa ei kohdattu ongelmia missään vaiheessa.
* FAIL: Järjestelmä ei hyväksy salasanan vaihtoa.