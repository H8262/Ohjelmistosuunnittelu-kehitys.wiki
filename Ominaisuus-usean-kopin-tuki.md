# Ominaisuus usean kopin tuki

* Ominaisuuden vastuuhenkilö: Timo Heinonen
* Ehdotus

### Kuvaus

Käyttäjä voi rekisteröidä tililleen useita koppeja ja hallinnoida niitä yhden tilin avulla.


### Käyttötapaukset (Use Cases)

* [Käyttötapaus kopin valinta](Käyttötapaus Kopin valinta)


### Alustavat käyttäjätarinat (User Storys)

* Käyttäjänä haluan, että voin valita kahden kopin välillä, koska minulla on useita elukoita.
* Käyttäjänä haluan, että etusivulla on kuva elukastani, koska minulla on huono nimimuisti.

### Käyttöliittymänäkymä/mock

![](http://i.imgur.com/rEmFFa7.png)
Painamalla kuvaa päästään elukan profiiliin

### Ominaisuuteen liittyvät vaatimukset

| Vaatimus ID | Kuvaus | Tyyppi | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
|V2001| Kopin valinta saa kestää maksimissaan 4 sekuntia. | Toiminnnallinen | Timo Heinonen |
|V2002| Jos käyttäjällä on vain yksi koppi, ei kopin valintaa suoriteta.  | Toiminnnallinen | Timo Heinonen |
|V2003| Koppia valitessa tulee sovelluksen yhdistää oikeaan koppiin. | Toiminnnallinen | Timo Heinonen |
|V2004| Jos käyttäjä valitsee väärän kopin, tulee olla paluu painike kopinvalinta sivulle. | Toiminnnallinen | Timo Heinonen |

## Ominaisuuteen kuuluvat testitapaukset

[Testitapaus usean kopin hallinta](Testitapaus usean kopin hallinta)
