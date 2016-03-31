### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Joni Korkiakoski
  * Testitapauksen hyväksyjä:
  * Luontipvm : 24.03.2016

### Päivityshistoria

*

### Testin kuvaus

PetCapsule appsi asennetaan yleisimmille mobiili alustoille.

### Testin tavoite

PetCapsule appsin pitää asentua android, iOS, ja Windows alustoille.

### Linkit

  * Käyttötapaus: [Käyttötapaus PetCapsulen käyttö puhelimella](PetCapsule puhelimella)
  * Ominaisuus: [Ominaisuus PetCapsule Appsi](PetCapsule Appsi)

### Alkutilanne (Pre-state): 

Uusimmat versiot Android, iOS ja Windows alustoista käytettävissä, PetCapsule asennus paketti käytettävissä

### Testiaskeleet (Test Steps)

Testataan PetCapsule appsin asennusta eri asetuksilla seuraavilla askeleilla
 1. Ladataan PetCapsule asennus paketti laitteelle
 2. Aloitetaan asennus
 3. Lopetetaan asennus

### Huomioitava testin aikana

* *Huomioi:* Ei tule poikkeuksia asennuksen aikana.
* *Huomioi:* Asennus ei haittaa laitteen normaalia käyttöä.
* *Huomioi:* Asennus ei kestä kauempaa kuin 30min.

### Testin lopputilanne (End-State)

 - PetCapsule appsi asentuu oikein alle 30 minuutissa ja toimii halutulla tavalla. Laite toimii normaalisti asennuksen jälkeen.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Laite ja appsi toimii normaalisti asennuksen jälkeen.

PASS Asennus kesti vähemmän kuin 30min.

FAIL Laite ja appsi eivät toimi normaalisti asennuksen jälkeen.

FAIL Asennus kesti enemmän kuin 30min.
