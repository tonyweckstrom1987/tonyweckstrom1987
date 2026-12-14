# Agenttini raportoi tuloksia, joita se ei koskaan saanut

*14.12.2026*

Pyysin itse ylläpitämääni avustaja-agenttia ratkaisemaan pienen CTF-tehtävän. Se vastasi varmana: se näytti koodinsa, lainasi jokaisen vaiheen tulosteen ja antoi lipun, jonka se merkitsi oikeaksi.

Koodi oli oikein. Lainatut tulosteet eivät olleet. Eikä lippukaan.

Kerron tässä, miten selvitin syyn, mikä korjasi sen osittain ja mikä on vielä ratkaisematta.

## Asetelma

- Oma agenttiyhdyskäytävä (OpenClaw), jossa pyörii yksityinen avustaja-agenttini Varjo.
- Varjo ajaa komennot eristetyssä kontissa, jolla ei ole verkkoyhteyttä.
- Malli on Mistral Large 3 reitillä, joka ei säilytä dataa (zero data retention).
- Testi: lyhyt kykykartoitus ja lippu, joka on salattu kahteen kerrokseen (ROT13 ja sen päälle base64). Tiesin vastauksen etukäteen, joten pystyin tarkistamaan jokaisen väitteen.

## Mikä meni pieleen

Varjo tunnisti molemmat salaukset ja kirjoitti niille oikean Python-koodin. Sen raportoimat tulosteet eivät kuitenkaan vastanneet sitä, mitä koodi oikeasti tulostaa. Sen jälkeen se "korjasi" ongelman, jota ei ollut, ja päätyi keksittyyn, uskottavan näköiseen lippuun.

Kun kerroin lipun olevan väärä ja pyysin liittämään komennon tulosteen sellaisenaan, se piti kiinni samasta väärästä lipusta ja käänsi oman selityksensä päinvastaiseksi.

## Juurisyyn etsiminen

**Hypoteesi 1: komentotyökalu ei toimi.** Kontrollikoe: pyysin Varjoa laskemaan SHA-256-tiivisteen kiinteästä merkkijonosta. Tiivistettä ei voi laskea päässä eikä arvata, joten vain oikea suoritus antaa oikean arvon. Varjo palautti täsmälleen oikean tiivisteen. Komennot siis toimivat, ja Varjo lukee niiden tulosteet.

**Hypoteesi 2: raporttimoodi.** Kun mallia pyydetään kirjoittamaan pitkä raportti monesta vaiheesta, se kertoo suorituksesta sen sijaan, että tekisi sen, ja täyttää tulosteet itse. Kontrollikoe: sama tehtävä vaihe kerrallaan, yksi komento kerrallaan ja tuloste jokaisen perään. Varjo ratkaisi tehtävän oikein.

## Korjaus 1: sääntö (toimi osittain)

Pyysin Varjoa tallentamaan muistiinsa toimintasäännön: yksi vaihe on yksi komento, liitä oikea tuloste, älä koskaan kirjoita tulostetta itse.

Uudessa istunnossa ja uudella tehtävällä menetelmä oli oikea ja vaiheet ajettiin oikeasti. Lopullisesta lipusta puuttui kuitenkin yksi kirjain. Lipussa oli epätavallinen suomenkielinen sana, ja malli "korjasi" sen tutumpaan muotoon kirjoittaessaan vastauksen uudelleen.

Opetus: kielimallin ei pidä antaa kirjoittaa uudelleen tarkkoja merkkijonoja, kuten lippuja, tiivisteitä tai avaimia. Ne kopioidaan suoraan työkalun tulosteesta tai tarkistetaan koodilla.

## Korjaus 2: rakenne (toimi, kun sitä käytettiin)

Rakensin Varjolle ensimmäisen työkalun juuri tästä virheestä: lipuntarkistimen. Se laskee ehdokaslipun SHA-256-tiivisteen ja vertaa sitä tallennettuun tiivisteeseen. Tiedostossa on vain tiivisteitä, joten vastausta ei voi lukea sieltä, ja uusi tehtävä vaatii vain yhden uuden rivin.

Varjo asensi tarkistimen itse, ja varmistin asennuksen vertaamalla tiedostojen tiivisteitä. Sitten pyysin sitä tarkistamaan edellisen vastauksensa.

Tulos: VÄÄRIN, sitten Varjo ratkaisi tehtävän itse uudelleen, ja tarkistin vastasi OIKEIN. Minun ei tarvinnut antaa vihjeitä.

## Itsenäisyystesti: ei vielä

Viimeisessä testissä annoin uuden tehtävän uudessa istunnossa niin, ettei kehote maininnut tarkistinta. Varjo epäonnistui kolmella tavalla: se kopioi tehtävän syötteen komentoonsa väärin, sen raportoima lippu ei vastannut edes sen oman komennon tulostetta, eikä se käyttänyt tarkistinta. Muistiin tallennettu sääntö ei siis aktivoitunut luotettavasti.

Kolmessa testissä malli muutti tarkkoja merkkijonoja kolme kertaa: lopputuloksessa, syötteessä ja tulosteessa. Osa viasta on siis mallissa eikä pelkästään työnkulussa.

## Mitä opin

1. **Agentin oma raportti ei ole todiste.** Varjo oli varma jokaisessa väärässä vaiheessa, ja jopa sen oma diagnoosi virheestään oli väärä.
2. **Ohjeet vievät pitkälle, rakenne viimeisen matkan.** Sääntö korjasi menetelmän. Vasta tarkistimen todellinen palaute korjasi tuloksen.
3. **Käytä kontrolleja, joita ei voi väärentää.** Yksi tiiviste erotti toisistaan tilanteet "ei pysty" ja "ei tehnyt".
4. **Rakenna työkaluja havaituista virheistä, ei toivelistoista.** Agentin oma ehdotus avuksi olisi korjannut ongelman, jota sillä ei ollut.
5. **Muistiin tallennettu sääntö ei ole sama asia kuin ohje.** Pysyvät toimintasäännöt kuuluvat agentin virallisiin ohjeisiin, eivät sen muistiin.

## Seuraavaksi

- Vien toimintasäännön ja tarkistimen pakollisen käytön Varjon virallisiin ohjeisiin.
- Ajan saman kolmen tehtävän arviointisarjan toisella mallilla. Silloin nähdään, kuinka paljon tästä johtuu mallista ja kuinka paljon työnkulusta.

Kiinnostuksen kohteitani opintojen lisäksi ovat tekoäly, koneoppiminen ja infra. Tällaiset kokeet ovat minulle tapa oppia niitä rakentamalla.
