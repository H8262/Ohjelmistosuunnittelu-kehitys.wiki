### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Timo Heinonen
  * Testitapauksen hyväksyjä: Timo Heinonen
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2015 - Timo Heinonen - Testitapaus luotu
* versio 1.0 - 06.04.2015 - Timo Heinonen - Testitapaus valmis

### Testin kuvaus

Kopin valintaan ei saa kulua yli 4 sec

### Testin tavoite

Testataan usean kopin valintaa, kun palvelinta kuormitetaan.

### Linkit

  * Vaatimus: [V2001](Ominaisuus usean kopin tuki) Kopin valinta ei saa kestää yli (4) sekuntia
  * Käyttötapaus: [Kopin valinta](https://github.com/H8262/Ohjelmistosuunnittelu-kehitys/wiki/K%C3%A4ytt%C3%B6tapaus-Kopin-valinta)
  * Ominaisuus: [Usean kopin tuki(https://github.com/H8262/Ohjelmistosuunnittelu-kehitys/wiki/Ominaisuus-usean-kopin-tuki)

### Alkutilanne (Pre-state): 

PetCapsule -sovellukseen on kirjauduttu ja tilillä on useita koppeja.

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 20%, 40% ja 75%
 1. Aseta palvelun kuormitus
 2. Mittaa kopin valintaan kuluva aika
 3. Palaa alkuvalikkoon

### Huomioitava testin aikana

Kopin tulee olla oikea

### Testin lopputilanne (End-State)

Kopin valinta on suoritettu vähintään 10 kertaa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS kopin valintaan kului aikaa =< 4 sekuntia ja koppi oli oikea.
FAIL kopin valintaan kului aikaa > 4 sekuntia ja/tai kopin valinta epäonnistui.

