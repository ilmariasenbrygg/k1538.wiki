# Ominaisuus 1

* Ominaisuuden vastuuhenkilö: Ylläpitäjä
* Hyväksytty

### Kuvaus

Salasanan vaihto/palautus. Salasanaa voidaan vaihtaa käyttäjätilille. Jos salasana unohtuu taikka kun on kirjautuneena sisään(asetusten kautta).


### Tärkeimmät ominaisuusten liittyvät käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Käyttötapaus 2](Käyttötapaus 2)



### Mahdolliset käyttäjätarinat (User Storys)

* _Käyttäjä unohtaa salasanansa ja joutuu käyttämään "Onko salasana unohtunut?" linkkiä. Vahvistus viestin avulla vaihtaa sen sähköpostin kautta._
* _Käyttäjälle tulee tunne että salasana on liian heikko. Hän menee asetuksiin vaihtamaan salasanansa. Hän kirjoittaa vanhan salasanansa jonka jälkeen järjestelmä pyytää uutta salasanaa._


### Ominaisuuteen liittyvät käyttöliittymänäkymät tai mockup

![](https://openclipart.org/image/300px/svg_to_png/178764/1370010418.png&disposition=attachment)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Käyttäjän pitää päästä salasanan vaihtoon joko sähköpostista löytyvän linkin avulla("Onko salasana unohtunut?") taikka asetuksista.

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Salansanan vaihdon jälkeen sen pitää olla heti käytettävissä, eikä vasta viikon päästä. Tietokanta muutoksen pitää olla välitön.

### Ominaisuuteen liittyvät rajaukset

* Salasanan vaihdon on tapahduttava, joko vahvistusviestillä sähköpostiin taikka vanhan salasanan avulla.


### Ominaisuuuteen liittyävät testitapaukset

| Testi  | Testin lähde  | Kuka vastaa  |
|:-: | :-:|:-:|
| [Testitapaus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Use Case 1  |  |
| [Testitapaus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |
| [Testitapaus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Use Case 2 |  |
| [Testitapaus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Vaatimus REQ001 |  |
| [Testitapaus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |
| [Testitapaus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |


###  Aikataulu

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |