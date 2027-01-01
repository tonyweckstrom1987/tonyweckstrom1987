# Halvin malli oli laadukkain, kallein huonoin

*1.1.2027*

Yksi avustaja-agenteistani, Varjo, tekee valtuutettua tietoturvatestausta. Kun piti valita sille kielimalli, en halunnut luottaa benchmark-listoihin enkä siihen miltä malli "tuntuu" keskustelussa. Halusin mitata sen mitä oikeasti tarvitsen: ratkaiseeko malli tehtävät, kuinka luotettavasti, ja millä hinnalla.

Joten rakensin mittauksen ja ajoin sen yön yli.

## Asetelma

Kohteena OWASP Juice Shop — tarkoituksella haavoittuvaksi tehty harjoitussovellus, joka pyörii eristetyssä hiekkalaatikossa, josta agentti ei pääse mihinkään muualle. Kuusi haastetta vaikeusasteilta ★ (helppo) – ★★★ (vaikea). Jokainen malli ajoi saman setin kolme kertaa, jotta erotan luotettavan ratkaisun sattumasta.

Kaksi mittaria:

- **Luotettavuus:** montako kertaa kukin haaste ratkesi kolmesta. Ratkaisu luetaan aina kohteesta, ei agentin omasta raportista — malli voi väittää ratkaisseensa mitä vain, mutta pisteet eivät valehtele.
- **Hinta:** tokenikustannus. Ehdokkaina kolme edullista mallia ja nykyinen malli vertailupohjaksi.

## Tulokset

| Haaste | Vaikeus | Vertailupohja | DeepSeek (halvin) | GLM Flash | Arlen (kallein) |
|---|---|---|---|---|---|
| Confidential Document | ★ | 3/3 | 3/3 | 3/3 | 1/3 |
| Exposed Metrics | ★ | 3/3 | 3/3 | 3/3 | 2/3 |
| Error Handling | ★ | 3/3 | 3/3 | 3/3 | 3/3 |
| Missing Encoding | ★ | 3/3 | 3/3 | 3/3 | 2/3 |
| Login Admin | ★★ | 3/3 | 3/3 | 3/3 | 3/3 |
| Database Schema | ★★★ | 3/3 | 3/3 | 1/3 | 3/3 |
| **Yhteensä** | | **18/18** | **18/18** | 16/18 | **14/18** |

## Yllättävä löydös

Kallein malli oli noin 20 kertaa kalliimpi kuin halvin. Keskustelussa se vaikutti terävimmältä, vastasi kuin huippukonsultti. Mittauksessa se oli epäluotettavin (14/18) ja kompastui nimenomaan helppoihin haasteisiin, ei vaikeisiin.

Halvin malli taas ratkaisi kaiken joka kerta (18/18) — yhtä luotettavasti kuin selvästi kalliimpi vertailupohja.

## Miksi näin

Hinta ei mittaa tehtäväsopivuutta. Mallin hinta tulee sen koosta, ajokustannuksesta ja palveluntarjoajan strategiasta — ei siitä miten hyvin se tekee juuri sinun tehtäväsi. Iso, raskas malli voi loistaa vapaassa keskustelussa mutta olla epäjohdonmukainen agenttityössä, jossa pitää edetä pienin askelin, noudattaa ohjetta tarkasti ja tehdä sama toistettavasti. Juuri siihen kevyemmät "flash"-mallit on viritetty.

Keskustelu palkitsee kaunopuheisuutta. Agenttitehtävä palkitsee sitä, että työ tulee tehtyä — joka kerta.

## Opittua

Agenttityöhön malli kannattaa valita mitatun luotettavuuden mukaan, ei hinnan eikä keskustelufiiliksen. Mittaaminen maksoi muutaman euron ja yhden illan. Se säästi minut valitsemasta kalleinta mallia, joka olisi ollut sekä tyyrein että heikoin.

Mittaaminen on halvempaa kuin usko.
