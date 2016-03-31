###Use case
![](https://www.lucidchart.com/publicSegments/view/d0b6905a-e414-40d9-af30-d2aa99d2a181/image.png)

Carita Tammelin

11.2.2016 Versio 1.0
Prosessi kuuluu Puhelun muodostamiseen.

###Käyttäjäroolit ja käyttöoikeudet

rooli 1 Käyttäjä - Suorittamisoikeus

rooli 2 Admin - Kaikki oikeudet

###Esitiedot/ehdot

Järjestelmä tietää mitä tietoja tarvitsee, mitä pitää olla tehtynä ja on aktiivisena suorituksen ajan. Käyttötapaus olettaa verkkoyhteyden olevan vahva, sekä oikeiden laitteiden olevan valittuna.

Käyttäjä odottaa yhteyden muodostumista. Järjestelmä hakee tarvitsemansa tiedot, sekä yhdistää laitteet.

###Käyttötapauksen kuvaus

1 Käyttäjä valitsee Soitto-ominaisuuden
2 Tietoja verrataan järjestelmän tietoihin (tietoja varmistetaan)
3 Laitteet yhdistetään
4 Videoyhteys kytkeytyy päälle

###Poikkeukset

P1 Profiiliin on linkitetty väärä koppi

Käyttäjä on syöttänyt profiiliinsa väärän capsule-tunnuksen. Järjestelmä lähettää käyttäjälle virheilmoituksen, jos kyseistä koodia ei ole. 

P2 Puhelimessa ei ole kameraa

Käyttäjä valitsee videopuhelun, mutta puhelimessa ei ole kameraa. Virheilmoitus käyttäjälle. Käyttäjä valitsee soiton ilman video-ominaisuutta.

###Lopputulos

Käyttäjä saa yhteyden PetCapsule laatikkoonsa.

###Sekvenssikaavio
![](https://www.lucidchart.com/publicSegments/view/f7540edd-c594-4df4-9896-2e00250f6d7b/image.png)