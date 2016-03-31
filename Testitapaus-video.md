###Testitapaus ID : TCID1444

    Testitapauksen suunnittelija: Carita Tammelin
    Testitapauksen hyväksyjä: Tarhytti
    Luontipvm : 31.03.2016

###Päivityshistoria

    versio 0.1 - 31.03.2016 - Carita Tammelin - testitapaus luotu

###Testin kuvaus

Tarkista että video-ominaisuus toimii vähintään 3G-yhteydellä.

###Testin tavoite

Tarkistetaan, että alhainen nettiyhteys ei vaikuta liiaksi videon laatuun, sekä yhteyden muodostamiseen. Vaikutus testataan eri tasoisilla yhteyksillä.


    Vaatimus: REQID12222 Videopuhelu on laadukas 3G-yhteydellä
    Käyttötapaus: UC1444
    Ominaisuus: Videopuhelu

###Alkutilanne (Pre-state):

Videoyhteys toimii, resoluutio on hyvä, ääni kuuluu, yhteydessä ei viivettä.

###Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet palvelun yhteyksillä 3G, 4G

    Yhdistä laite nettiin
    Yhdistä videopuhelu
    Varmista, ettei viive ole yli 3s
    Sulje yhteys

###Huomioitava testin aikana

    Huomioi: Kirjautuminen ei kestä yli 3s
    Huomioi: Videokuva ei ole rakeinen
    Huomioi: Viive ei ole yli 3s
    Huomioi: Ääni kuuluu, ja on selkeä
    Huomioi: Videokuva ei ole musta

###Testin lopputilanne (End-State)

    Videopuhelu onnistui hyvälaatuisena molemmilla yhteyksillä.

###Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Videokuva oli selkeä
FAIL Videokuva oli musta