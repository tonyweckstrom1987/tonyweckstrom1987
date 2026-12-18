# Lopetin tulosteiden kopioinnin agentin ja Clauden välillä

*18.12.2026*

Oma avustaja-agenttini Varjo korjasi työkalujaan, ja minä toimin postinkantajana. Ajoin palvelimella laaturaportin, kopioin tulosteen Claudelle, kopioin Clauden palautteen takaisin Varjolle ja aloitin alusta. Iltapäivällä totesin ääneen, että tämä on pelkkää järjetöntä toistoa.

## Mitä rakennettiin

- Palvelin ajaa Varjon laaturaportin itse viiden minuutin välein ja vie tuloksen yksityiseen GitHub-repoon aina, kun jokin muuttuu. Mukaan menee vain anonymisoitu yhteenvetotaulukko: työkalukoodit (T01, T02 …) ja luvut. Ei koodia, ei työkalujen nimiä eikä keskusteluja.
- Sama tehdään palvelimen tilalle: ovatko kontit käynnissä, onko agentin yhdyskäytävä pystyssä ja montako virheriviä lokissa on ollut. Lokista lähtee vain määrä, ei rivien sisältöä.
- Koodien ja nimien vastaavuus jää palvelimelle. Varjo saa siitä kopion omaan työtilaansa, joten se tunnistaa palautteen koodit itse.

Claude lukee tulokset repossa ja antaa palautteen. Minun osuuteni kutistui yhteen sanaan: "katso".

## Mitä tarkistus löysi matkan varrella

Palvelinkomennot kulkivat ennen ajoa erillisen tarkastaja-agentin kautta. Se löysi kolme vikaa ennen kuin ne ehtivät palvelimelle:

1. Avaimen tallennuskomento olisi jättänyt avaintiedoston hetkeksi muiden käyttäjien luettavaksi ennen oikeuksien rajaamista.
2. Tilan muutoksia seuraava tiiviste olisi laskettu myös levyn tavumääristä, jotka muuttuvat koko ajan. Tila olisi julkaistu turhaan noin 288 kertaa päivässä.
3. Koodikartan kopiointi agentin työtilaan root-oikeuksin olisi voinut seurata agentin luomaa symbolista linkkiä ja ylikirjoittaa kontin muita tiedostoja. Nyt kopio kirjoitetaan agentin omana käyttäjänä.

Yksi aukko löytyi omasta kysymyksestäni ("ja yksityisyys säilyy?"). Ensimmäinen versio olisi julkaissut koko raportin, ja sen alkuosan virheilmoituksissa voi näkyä funktioiden nimiä. Nyt julkaistaan vain taulukko.

## Tulos

| | Aamulla | Klo 15.51 |
|---|---|---|
| Kaikki kuusi laatukriteeriä täyttäviä työkaluja | 2 / 36 | 11 / 36 |
| Kaatuvia testejä | 16 | 0 |

Isoin yksittäinen syy oli tylsä. Testit toimivat agentin omassa ajossa mutta eivät palvelimen ajossa, koska ne avasivat tiedostoja työhakemiston suhteen. Kun se korjattiin, kattavuus jäi silti jumiin: uudet testit olivat tiedostoissa, joiden nimeä raportti ei osannut yhdistää työkaluun. Nimen vaihto nosti yhden työkalun kattavuuden 68 prosentista sataan.

## Opittua

Pullonkaula ei ollut malli vaan minä välikätenä. Ja tarkastaja ennen palvelinkomentoja maksoi itsensä takaisin jo samana iltapäivänä.
