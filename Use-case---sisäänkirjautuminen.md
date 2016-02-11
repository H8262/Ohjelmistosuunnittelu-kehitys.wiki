
Tämä wiki-dokumentin runko pohjautuu seuraavaan lähteeseen.

http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173

Kiitokset alkuperäisen tekijöille!

##Use Case - sisäänkirjautuminen

Käyttäjä kirjautuu sisälle järjestelmään x:nnen kerran. 
![](https://www.lucidchart.com/publicSegments/view/2e53c294-2544-41e8-9c8e-9b756146616a/image.png)

Alkuperäinen lähde: wikipedia.org

Carita Tammelin

    11.2.2016 Versio 1.0
    Prosessi kuuluu Puhelun muodostamiseen.

Käyttäjäroolit ja käyttöoikeudet

    rooli 1 Käyttäjä - Luku-, suorittamis- ja kirjoitusoikeudet
    rooli 2 Admin - Kaikki oikeudet

Esitiedot/ehdot

Järjestelmä tietää mitä tietoja tarvitsee, mitä pitää olla tehtynä ja on aktiivisena suorituksen ajan. Käyttötapaus olettaa asiakasprofiilin olevan ihminen - normaalikäyttäjä hyvillä mielin käyttämässä ohjelmaa. 

Käyttäjä syöttää tietonsa kyselyyn, ja kirjautuu täten omaan profiiliinsa. Järjestelmä hakee tiedot järjestelmästä, ja palauttaa ne käyttäjälle. 


Käyttötapauksen kuvaus

    1 Käyttäjä syöttää tiedot
    2 Tietoja verrataan järjestelmän tietoihin (tietoja varmistetaan)
    3 Tiedot palautetaan käyttäjälle
    4 Käyttäjä pääsee omaan profiiliinsa

Poikkeukset

    P1 Käyttäjä syöttää väärät tiedot

Käyttäjä antaa väärän salasanan tai käyttäjätunnuksen. Järjestelmä lähettää käyttäjälle virheilmoituksen. Kun yritykset ovat ylittäneet tietyn rajan, lähetetään virheilmoitus adminille.

    P2 Syötettyä tunnusta ei löydy

Käyttäjän syöttämää tunnusta ei löydy järjestelmän tiedoista. Virheilmoitus käyttäjälle. Käyttäjä voi ottaa yhteyttä adminiin tai luoda uuden tunnuksen.

Lopputulos

Käyttäjä pääsee omaan profiiliinsa käsiksi, muokata tietojaan ja käyttää sovellusta muuten.
 
Muut vaatimukset v1 Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek. 
