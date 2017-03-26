## Sisällysluettelo

* [Asiakastarina](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Asiakastarina-ja-henkil%C3%B6t)
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Asiakaspolku)
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/MOCKUP)
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Nykyään opinnäytetyön palautus ja arviointiprosessi on tuskallisen hidas ja vanhanaikainen. Tarkoituksena olisi määritellä elämää helpottava ohjelma, jonka avulla arvioija ja työntekijä säästäisivät aikaa ja resursseja, kun heillä olisi valmis ohjelma, minkä avulla yhteydenpito sujuisi nopeasti ja helposti, ilman jatkuvaa papereiden siirtoa paikasta toiseen.

# Palvelukuvaus 

Ohjelman avulla pystytään helposti säästämään aikaa ja vaivaa opinnäytetyön arviointi ja palauteprosessissa. Näin pystytään paremmin keskittämään opiskelijan ajankäyttö oikeisiin kohteisiin, kun opinnäytetyön tekijä saa arviota ja palautetta omasta työstään entistä nopeammin ja yksinkertaisemmin, kun nyt hän saisi lukea palautteen suoraan sitä vartavasten rakennetulla ohjelmalla.

Hyödyt
- Nopea
- Ei paperisotaa
- Säästää aikaa
- Vaatii vähemmän resursseja

Haitat
- Kaatumisen riski
- Tietoturva
- Henkilöiden koulutus ohelman käyttöön

### Vaatimusmäärittelyn tilaaja

Tilaajana vaatimusmäärittelyssä on Karo Saharinen, joka määrittelee onko tehty työ vaatimukset täyttävä ja toteutuskelpoinen.

### Vaatimusmäärittelyn toimittaja

Toimittajana toimii opiskelija Jesse Luotio (K1780)

# Asiakastarina

Karo Saharinen on törmännyt ongelmaan liittyen opinnäytetyön palautus- ja arviointiprosessiin liittyen. Tällä hetkellä opinnäytetyön palatus ja arvionti on paperisessa muodossa ja tämä kuormittaa sekä opiskelijaa, että Karoa itseään. Karo on antanut opiskelijoille tehtäväksi suunnitella ja kehittää ohjelma, jonka avulla Karo itse, arvioijat ja opinnäytetyön tekijä saavat projektin hoidettua mahdollisimman sujuvasti ja nopeasti.

## Asiakaspolku

![](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/blob/master/Untitled%20Diagram.png)

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

1. Palvelun käyttö on turvallista
2. Ladatut tiedostot/arvostelut säilyvät järjestelmässä.
3. Palveun käyttö on mahdollista ASIO tunnuksia käyttäen.

## Yleiset käyttötapaukset


| Käyttötapaukset | 
|:-:|
| [Opinnäytetyön palautus](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Use-Case-1) | | |
| [Kirjautuminen](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Use-case-3) | | |
| [Ongelmia opinnäytetyössä](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Use-Case-2) | | |

## Toiminnalliset vaatimukset (Functional Requirements)


| ID | Vaatimuksen kuvaus | 
|:-----:|:-----:|
|TOVA01 | Palvelun tulee sisältää ominausuus, jolla voidaan lähettää viestejä sähköpostilla ja tekstiviestillä | 
|TOVA02 | Palvelun tulee kestää ruuhkaa | 
|TOVA03 | Palvelun tulee löytyä yleisimmällä hakukoneilla | 
|TOVA04 | Mahdollisuus poistaa opinnäytetyö | 
|TOVA05 | Palvelun tulee toimia ASIO tunnuksilla |
|TOVA06 | Palvelussa pitää olla helppo siirtyä ikkunasta toiseen |
|TOVA07 | Palvelun tulee tukea useita kieliä (englanti, suomi, ruotsi) |
|TOVA08 | Palvelun tulee ajoittain tallentaa käyttäjän tekemiä muutoksia |
|TOVA09 | Palvelun tulee tukea yleisimpiä tiedostomuotoja |
|TOVA10 | Palvelun tulee tukea online-dokumentteja, eli ei turhia latauksia |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| ID | Vaatimuksen kuvaus |
|:----:|:----:|
|ETOVA01 | Palvelu ei ole hetken aikaa viikottain käytössä päivityksien johdosta |
|ETOVA02 | Helposti laajennettava pilvitietokanta | 
|ETOVA03 | Mahdollisus littää ulkoisia tietokantoja |
|ETOVA04 | Tulee kestää ruuhkaa |
|ETOVA05 | Sovelluksen tulee ilmoittaa henkilökohtaisista muutoksista sähköpostilla |

## Suorituskyky 

| ID | Vaatimuksen kuvaus |
|:----:|:----:|
|SUOR01 | Palvelun tulee kestää suuria käyttjämääriä samanaikaisesti |
|SUOR02 | Palvelu tallentaa tietoja omaan tietokantaansa välttääksen ASION ylikuormittamsen | 

## Tietoturva 

| ID | Vaatimuksen kuvaus |
|:----:|:----:|
|TIET01 | Tietoja ei luovuteta kolmansille osapuolille |
|TIET02 | HTTPS yhteys |
|TIET03 | Salatut tietokannat |
|TIET04 | Kaksivaiheinen todennus | 
|TIET05 | Unohtunut salasana saadaan sähköpostiin | 

## Palvelun MOCKUP prototyyppi

[Linkki MOCKUP versioon](https://www.fluidui.com/editor/live/preview/p_W2EaI54gE0X1UU1GJqezXlTHFPpKBOqN.1489010865401)

## Touchpoint 

![](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/blob/master/touchpoint.jpg)