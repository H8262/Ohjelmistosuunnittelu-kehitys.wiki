# Ominaisuus PetCapsule tili
* Ominaisuuden vastuuhenkilö: Joni Korkiakoski
* Status (Ehdotus/Hyväksytty/Hylätty)

### Kuvaus
PetCapsule tilillä voi hallita useampaa PetCapsulea jos useamman on ostanut. 


### Käyttötapaukset (Use Cases)

Näitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Käyttötapaus Rekisteröinti](Käyttötapaus Rekisteröinti)


### Alustavat käyttäjätarinat (User Storys)

* Matias Moilasella on kaiken karvaisia eksoottisia eläimiä joten hän tarvitsee useamman PetCapsulen. PetCapsule tilin avulla hän voi hallita kaikkia PetCapsuleita omalta älypuhelimeltaan.
* Simo Selin on ostanut kahdelle koirallensa omat PetCapsulet. PetCapsule tilillänsä hän pystyy kumpaakin seuraamaan ja hän pystyy kustomoimaan tilin PetCapsule sivut vastaamaan kummankin koiran tarpeita.

### Mockup
[Mockup - Fluidui](https://www.fluidui.com/editor/live/preview/p_uwOU6UbFbAWImDE0aOUPmKhgro9SUeUh.1458217067713)

![](https://raw.githubusercontent.com/H8262/Ohjelmistosuunnittelu-kehitys/master/mockup.PNG)

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Yhteys on salattu.
* Mahdollisuus palauttaa salasana.
* Käyttäjä saa lisätä oman käyttäjäkuvan.

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Selkeä ja helppokäyttöinen käyttöliittymä.
* Yhteydenotto palvelimelle saa kestää enintään 30s.
* Kirjautumis istunto vanhentuu 30min toimettomana olon jälkeen.


### Ominaisuuteen liittyvät rajaukset

* Maksimi määrä PetCapsuleja yhdellä tilillä 7 laitetta.
* Samaa PetCapsulea ei voi liittää moneen tiliin.
* Käyttäjänimi saa olla eninetään 20 merkkiä pitkä.
* Salasanan on oltava vähintään 8 merkkiä pitkä ja sisältää isoja ja pieniä kirjaimia sekä numeroita.


### Testauksessa huomioitavaa:

* Käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa


### Testitapaukset

* [Testitapaus PetCapsule tili](Testitapaus PetCapsule tili)



