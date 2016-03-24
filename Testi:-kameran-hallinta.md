**Testitapaus ID : Kameran hallinta**

    Testitapauksen suunnittelija: Akseli
    Testitapauksen hyväksyjä: Illuminati
    Luontipvm : 24.03.2016

**Päivityshistoria**

    versio 0.1 - 24.03.2016 - Akseli - testitapaus luotu ja hyväksytty

**Testin kuvaus**

    Kameran tulee kääntyä 1.5s viiveellä siitä, kun käyttäjä on laittanut päätteltään käskyn.

    Tarkistetaan, että palvelun kuormitusaste ei vaikuta liiaksi kameran liikuttamiseen käytettävään aikaan. Kameran liikuttaminen testataan palvelun ollessa eri kuormitusasteilla. Mittaus tehdään käyttäjärajapinnasta.
Linkit [Linkkiä](https://github.com/H8262/Ohjelmistosuunnittelu-kehitys/wiki/Ominaisuus-kameran-hallinta)

    Vaatimus: Kameran liikuttaminen; kameran pitää liikkua 1.5s viiveellä.
    Käyttötapaus: Kameran hallinta
    Ominaisuus: XXX

**Alkutilanne (Pre-state):**

    Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kamera kiinnitetty, ajanmittaus mahdollista
    Testiaskeleet (Test Steps)

**Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%**

    Aseta palvelun kuormitus
    Mittaa kameran kääntymiseen kuluva aika
    Lopeta palvelun käyttö

**Huomioitava testin aikana**

    Huomioi: Käytön aikana kuva ei häviä/välky/vääristy.
    Huomioi: Kamera pysyy koko ajan liikuteltavissa ja liikkuu kaikkii suuntiin.

**Testin lopputilanne (End-State)**


    Kuva näkyi koko ajan.

**Testin "tuomio"/tulos (Pass/Fail Criteria):**

    PASS Kameran kääntymiseen kului aikaa =< 3 sekuntia FAIL Kääntymiseen kului aikaa > 3 sekuntia