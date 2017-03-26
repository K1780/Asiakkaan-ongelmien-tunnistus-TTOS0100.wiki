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
|:-: | :-:|
| Kayt001 | [Opinnäytetyön palautus](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Use-Case-1)  |
| Kayt002 | [Ongelmia opinnäytetyön teossa](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Use-Case-2) | 
| Kayt003 | [Kirjautuminen](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Use-case-3) | 

| Käyttötapaukset | | | 
|:-:|:-:|:-:|
| [Opinnäytetyön palautus](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Use-Case-1) | | |
| [Kirjautuminen](https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Use-case-3) | | |
| [Ongelmia opinnäytetyössä] (https://github.com/K1780/Asiakkaan-ongelmien-tunnistus-TTOS0100/wiki/Use-Case-2)| | |

## Toiminnalliset vaatimukset


| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YLVA01| Sovelluksen tulee toimia yleisimmissä älypuhelin-malleissa ja kaikissa selaimissa | Tekninen |Koodaaja| Kehittäjä | 1 |
|YLVA02| Sovelluksen tulee kestää ruuhkaa | Totetutus |  Ylläpito | Ylläpitäjä  | 2 |
|YLVA03| Sovellus ei saa vuotaa tietoa kolmansille osapuolisille | Turvallisuus |  Tekninen |Tietoturvavastaava| 3 |

  * Prioriteetit: 1 = Tärkein asia, 2 = Hoidettava nopeasti 3 = Huomioon otettava


Mahdollisuus käyttää usealla eri laitepohjalla

  * Nettiversio
  * Mobiiliversio 