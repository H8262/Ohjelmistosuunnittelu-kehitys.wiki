#Ominaisuus: Video-ominaisuus

Ominaisuuden vastuuhenkilö: Carita Tammelin

Status (Ehdotus/Hyväksytty/Hylätty)

###Kuvaus

Voit puhelun aikana katsella lemmikkisi tekemisiä laatikkoon asennetun kameran kautta. Myös lemmikkisi voi katsella sinua laatikossa olevalta näytöltä jos puhelimessasi on kamera. Ominaisuuden voi myös sulkea pois käytöstä. 

###Käyttötapaukset (Use Cases)

Tätä käyttötapausta voidaan käyttää pohjana.

  * [Use Case](Puhelun muodostaminen)

###Alustavat käyttäjätarinat (User Storys)

Käyttäjänä haluan, että voin ottaa video-ominaisuuden myös pois käytöstä, jos puhelimessani ei ole kameraa. 

Käyttäjänä haluan, että voin muokata lemmikkini tietoja myös soiton aikana.

Käyttäjänä haluan, että puhelun saa myös kaiuttimelle. 

###Käyttöliittymänäkymä/mock


![](http://i.imgur.com/TLl5sGh.png)


Täältä löytyy [linkitetty mock-up](https://ninjamock.com/s/WDDMS).

###Ominaisuuteen liittyvät toiminnalliset vaatimukset

Vaatimus 1452. Lemmikin nimi näkyy puhelun aikana ruudussa.

Vaatimus 2342. Lemmikin nimen saa pois näkyvistä puhelun aikana asetuksista.

Vaatimus 3124. Asetukset-valikon on oltava yhden napin takana.

Vaatimus 4654. Asetukset-valikko on saatava auki siististi.

Vaatimus 5123. Asetukset-valikosta on löydyttävä mute.

Vaatimus 6342. Kamera-napin on oltava esillä näytöllä. 

Vaatimus 8435. Puhelu on pystyttävä lopettamaan milloin vain.

Vaatimus 9438. Soiton aikana on pystyttävä liikkumaan lemmikin profiiliin.

Vaatimus 5536. Soitto on pystyttävä tekemään pelkän äänen kanssa.

Vaatimus 3646. Soiton aikana on pystyttävä vaihtelemaan kuvan sekä pelkän äänen välillä.

Vaatimus 2353. Puhelun aikana on asetukset-valikosta pystyttävä ohjaamaan PetCapsule-laatikon kameran kulmaa.

Vaatimus 2357. Video-ominaisuuden saa poistettua käytöstä ennen puhelun yhdistämistä.

Vaatimus 7456. Näytölle tulee ilmoitus, jos internet-yhteys on huono.

Vaatimus 9893. Asetuksista saa puhelun myös kaiuttimelle, jotta muiden ominaisuuksien käyttö puhelun aikana helpottuisi.


###Ominaisuuteen liittyvät ei-toiminnalliset vaatimukset

Vaatimus 23490. Puhelun yhdistäminen saa kestää < 10 s

Vaatimus 45366. Puhelunäytön vaihtamisessa kameranäyttöön saa kestää < 0.5 s

Vaatimus 34563. Puhelun lopettaminen saa kestää < 1 s

###Ominaisuuden testitapaus:

* [Testitapaus](Testitapaus video)