### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Joni Korkiakoski
  * Testitapauksen hyväksyjä:
  * Luontipvm : 24.03.2016

### Päivityshistoria

*

### Testin kuvaus

Kirjautuminen alle 80% kuormituksella ei saa ylittää 5s.

### Testin tavoite

Testataan että kuormitusaste ei vaikkuttaisi kirjautumiseen käytettävään aikaan. Testataan eri kuormitusasteilla. Mittaus tehdään käyttäjärajapinnasta. 

### Linkit

  * Käyttötapaus: [Käyttötapaus sisäänkirjautuminen](Kirjautumis)
  * Ominaisuus: [Ominaisuus PetCapsule tili](PetCapsule tili)

### Alkutilanne (Pre-state): 

Palvelu normaali tilassa, tunnus luotu, ajastin käytettävissä, kuormitusgeneraattori käytettävissä

### Testiaskeleet (Test Steps)

Testataan seuraavat askeleet kuormitusasteilla 35% 65% ja 80%
 1. Aseta kuormitusaste
 2. Ota kirjautumiseen kuluva aika
 3. Kirjaudu ulos

### Huomioitava testin aikana

* *Huomioi:* Asetukset ovat samat kuin käyttäjän asettamat.
* *Huomioi:* Yhteys ei katkea kesken kirjautumisen.
* *Huomioi:* Tervetuloviesti näkyy oikein.

### Testin lopputilanne (End-State)

 - Kaikki kirjautumiset menee läpi

### Testin "tuomio"/tulos (Pass/Fail Criteria):

  PASS Kirjaantumiseen kului aikaa 5 sekuntia tai vähemmän.
  FAIL Kirjaantumiseen kului aikaa enemmän kuin 5 sekuntia.
