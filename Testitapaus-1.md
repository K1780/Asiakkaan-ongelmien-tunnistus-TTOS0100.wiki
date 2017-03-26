### Testitapaus ID  : TESTA1234

  * Testitapauksen suunnittelija: Jesse Luotio
  * Luontipvm : 25.03.2017


### Testin kuvaus

Testissä laitetaan suuri määrä "botteja" ottamaan yhteyttä sivulle ja kirjautumaan sisään samanaikaisesti.

### Testin tavoite

Pyritään selvittämään, kuinka hyvin palvelu kestää suuria määriä käyttäjiä ja halutaan tietä palvelun maksimi käyttäjämäärä


### Linkit

  * Vaatimus: [TOVA02](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#TOVA02) Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

1.Valjastetaan botit ottamaan yhteys sivulle ja kirjautumaan sivustolle samanaikaisesti.

2.Seurataan sivuston kuormitusta ja sen latausnopeutta.

3.Kun sivston maksimi käyttäjämäärä saavutetaan ja sivusto saadaan toimintakyvyttömäksi, sammutetaan botit ja seurataan tuloksia.

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Botit ohjataan ottamaan yhteys| Sivuston liikennemäärä kasvaa |
| 2. Seurataan sivuston kävijämäärää ja nopeutta | Sivuston toiminta alkaa hidastua --> lopettaa toimintansa |
| 3. Botit sammutetaan | Sivuston toiminta palautuu normaaliksi |



### Huomioitava testin aikana

1.Sivustolla ei saa olla vielä käyttäjiä, vaan testin tulee tapahtua suljetussa ja valvotussa ympäristössä.

2.Testaajan tulee seurata, miten paljon liikennettä sivusto kestää ja kirjata tuloksia ylös.

3.Testaajan täytyy pystyä kontrolloimaan bottien toimitaa.

### Testin lopputilanne 

1.Testaaja on saanut tarvitu datan sisäänkirjautuneiden bottien määrästä.

2.Testaaja on sammuttanut botit ja sivuston toiminta palautuu normaaliksi.

### Testin tulos

SUCCESS

1.Testaajalla on suurin piirten arvio siitä, kuinka paljon sivusto kestää liikennettä.

2.Sivusto toimii taas normaalisti

FAIL 

1.Testaaja ei saanut dataa, ennenkuin sivuston toiminta häiriintyi.

2.Testaaja ei saa sivuston toimintaa palaamaan normaaliksi

