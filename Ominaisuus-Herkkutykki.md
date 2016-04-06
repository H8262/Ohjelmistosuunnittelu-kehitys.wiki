# Ominaisuus Herkkutykki

* Ominaisuuden vastuuhenkilö: Timo Heinonen
* Ehdotus

### Kuvaus

Herkkutykki on lisälaite, joka ampuu herkun käyttäjän osoittamaan suuntaan.


### Käyttötapaukset (Use Cases)

* [Käyttötapaus "Herkkutykin käyttö"](Käyttötapaus Herkkutykin käyttö)


### Alustavat käyttäjätarinat (User Storys)

* Käyttäjänä haluan, ettei herkkutykki vahingoita elukkaa, koska eläimen hyvinvointi on minulle tärkeää.


### Käyttöliittymänäkymä/mock

![](https://raw.githubusercontent.com/H8262/Ohjelmistosuunnittelu-kehitys/master/tykkiherkunherkkutykin.png)

### Ominaisuuteen liittyvät vaatimukset

| Vaatimus ID | Kuvaus | Tyyppi | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
|V2201| Herkkutykin ampuma herkku ei saa vahingoittaa elukkaa. | Ei-Toiminnallinen | Timo Heinonen |
|V2202| Herkkujen käydessä vähiin, tulee sovelluksen ilmoittaa siitä käyttäjälle.  | Toiminnnallinen | Timo Heinonen |
|V2203| Herkkutykkiin yhdistäminen saa kestää maksimissaan 5 sekuntia. | Toiminnnallinen | Timo Heinonen |
|V2204| Herkkutykkiin tulee mahtua kerrallaan n. 50 herkkua. | Toiminnnallinen | Timo Heinonen |
|V2205| Tykki pitää olla irroitettavissa ja pestävissä. | Laadullinen | Timo Heinonen |
|V2206| Tykki ei saa ampua herkkua elukkaa kohti. | Toiminnallinen | Timo Heinonen |
|V2207| Tykkin ampuman herkun nopeus ei saa ylittää 1 m/s | Toiminnallinen | Timo Heinonen |
|V2208| Tykin tulee kääntyä käyttäjän mukaan 180 astetta. | Toiminnallinen | Timo Heinonen |

### Ominaisuuteen liittyvät testitapaukset

[Testitapaus "Herkkutykki"](Testitapaus Herkkutykki)