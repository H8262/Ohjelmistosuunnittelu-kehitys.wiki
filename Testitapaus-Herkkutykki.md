### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Timo Heinonen
  * Testitapauksen hyväksyjä: Timo Heinonen
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Timo Heinonen - testitapaus luotu

### Testin kuvaus

Herkkutykin ampuma herkku ei saa ampua yli 1 m/s

### Testin tavoite

Ettei herkkutykin herkku vahingoita elukkaa, kun herkkutykillä ammutaan

### Linkit

  * Vaatimus: [REQID10202]() Herkkutykin ampuma herkku ei saa ampua yli 1 m/s.   
  * Käyttötapaus: [Lisälaitteen hallinta](https://github.com/H8262/Ohjelmistosuunnittelu-kehitys/wiki/K%C3%A4ytt%C3%B6tapaus%20Lis%C3%A4laitteen%20hallinta)
  * Ominaisuus: [Lisälaitteen hallinta](https://github.com/H8262/Ohjelmistosuunnittelu-kehitys/wiki/Ominaisuus-Lis%C3%A4laitteet)

### Alkutilanne (Pre-state): 

Herkkutykki on asennettu ja ampumavalmis.

### Testiaskeleet (Test Steps)

Toista askeleet n. 10 kertaa
 1. Aseta herkku tykkiin
 2. Ammu tykillä
 3. Mittaa herkun nopeus

### Huomioitava testin aikana



### Testin lopputilanne (End-State)

 - Jokainen mittaustulos oli alle 1 m/s

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Herkkutykki ei ammu yli 1 m/s