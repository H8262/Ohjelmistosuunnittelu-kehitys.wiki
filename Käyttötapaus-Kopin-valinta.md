# Kopin valinta PetCapsule -sovelluksen kautta

Käyttäjä valitsee haluamansa kopin PetCapsule -sovelluksen kautta, jos käyttäjällä on useampi kuin yksi lemmikki rekisteröity. Muussa tapauksessa kopin valintaa ei tarvitse tehdä.

###Laatija	Timo Heinonen

  * 11.2.2016 / 0.1	
  * Kopin valinta
  * Esim. Asiakastietojen käsittelyprosessi.
	
### Käyttäjäroolit

  * Käyttäjä    Luku -ja kirjoitusoikeudet
  * Ylläpitäjä  Kaikki oikeudet

### Esitiedot/ehdot	

Käyttäjällä pitää olla tilillään rekisteröitynä enemmän kuin yksi lemmikkieläin, muuten kopin valintaa ei tarvitse tehdä. Käyttäjällä pitää olla hallussaan tili, joka on toiminnassa (kuukausimaksut maksettuna). Käyttäjä käyttää puhelimella olevaa PetCapsule -sovellusta voidakseen vaihtaa koppia.

### Käyttötapauksen kuvaus

  * 1	Käyttäjä valitsee haluamansa kopin.
  * 2	Järjestelmä tunnistaa kopin ja hakee lemmikin tiedot rekisteristä.
  * 3	Diipadaapaperkele
(P1)
  * 4	Esim. Järjestelmä tallentaa hyväksytyt osoitetiedot kantaan ja ilmoittaa käyttäjälle tietojen tallennuksen onnistumisesta.
  * 5	

### Poikkeukset
 
   * P1	

Esim. P1 Järjestelmä ilmoittaa käyttäjälle, että tiedoissa on eroja. Järjestelmä näyttää käyttäjän syöttämät ja yleisrekisterijärjestelmästä saadut tiedot rinnakkain käsittelijän ruudulla.
HUOM! Poikkeukset numeroidaan ja kukin sijoitetaan omaan ”lokeroon” ”, jotta niihin voidaan viitata tekstikuvauksesta.(Esim. P1) 
Poikkeukseen kirjoitetaan vain poikkeus, ei tilannetta/käsittelysääntöä, joka johtaa poikkeukseen, ne on kirjoitettu tekstikuvaukseen tai tarvittaessa käsittelysääntöön. 

Oletusarvoisesti käyttötapauksen suoritus keskeytyy poikkeukseen. Jos ei, siitä on mainittava.

  * P2	
	
### Lopputulos	

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.