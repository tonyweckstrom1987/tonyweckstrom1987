# Tekoälyagenttien jono kuusi viikkoa käytössä: mikä hajosi ja mitä mittaan nyt

*14.12.2026 · luvut ajalta 30.10.–12.12.2026*

> Omalla palvelimellani pyörivä agenttijono on saanut valmiiksi 1 372 tehtävää 30. lokakuuta jälkeen.
> Kiinnostavinta eivät ole ominaisuudet vaan katkokset, joita kukaan ei huomannut, ja tarkistukset, jotka lisäsin niiden jälkeen.
> Tämä on rehellinen loki agenttien operoinnista, kun operaattoreita on yksi.

## Mikä jono on ja miksi

Olen ohjelmistokehittäjäopiskelija ja suuntaan tekoälyinfraan. Pelkän lukemisen sijaan ajan LLMOpsista pientä versiota itse: tehtäväjonoa, jossa tekoälyagentit työstävät omaa koodiani ja infraani sillä aikaa, kun olen koulussa tai nukun. Ne kirjoittavat koodia ja raportteja ja avaavat pull requesteja. Minä päätän yhdistämisestä.

Tavoite on valvottu itsenäisyys: mitä paremmin näen, mitä agentit tekevät, sitä enemmän voin antaa niiden tehdä. Siksi varsinainen tuote on operointi, ei ominaisuudet.

## Miten se toimii

1. **Tehtävä.** Markdown-tiedosto Git-repossa: tavoite, vaiheet, rajat ja "valmis, kun". Tehtäviä kirjoitan minä ja pilvessä toimiva suunnitteluagentti.
2. **Nouto.** Palvelimen ajuri ottaa omalle kaistalleen vanhimman avoimen tehtävän. Kaistat toimivat rinnakkain.
3. **Ajo.** Agentti toimii oikeudettomana Linux-käyttäjänä omassa kloonissaan. Se ei pysty lukemaan API-avaimia eikä muuttamaan kulukattoja, koska ne ovat koodissa eivätkä promptissa.
4. **Tulos.** Agentti kirjoittaa raportin. Ajuri merkitsee sen VALMIIKSI vain, jos raportissa kerrotaan, miten työ todennettiin käytännössä. Muuten tulos on KESKEN.
5. **Pull request.** Koodi lähtee erillisen bottikäyttäjän kautta forkista. Agentti ei koskaan näe sen tokenia eikä yhdistä mitään itse.
6. **Katselmointi.** Tarkastaja-agentti kommentoi, ja minä päätän yhdistämisestä.

## Kolme vikaa ja mitä ne opettivat

**1. 20 tunnin katkos, jota kukaan ei huomannut (30.–31.10.).** Siirsin agentin omalle Linux-käyttäjälleen. Ajuri käynnisti sen `runuser`-komennolla, mutta rajatussa PATH-muuttujassa ei ollut hakemistoa `/usr/sbin`, joten jokainen ajo kaatui virheeseen "No such file or directory". Testit menivät läpi, koska ne tarkistivat komennon kirjoitusasun eivätkä sitä, että se oikeasti käynnistyy. Pahempaa oli, että valvontaraportti näki kaatuneen palvelun samana iltana, eikä mikään hälyttänyt. Kahden tuloksen väli oli 19 h 44 min.

Korjaus oli yksi rivi: absoluuttinen polku. Opetuksen korjaaminen vei pidempään. Ensin tuli Telegram-hälytys jokaisesta kaatumisesta, ja vasta 22.11. elonmerkki, jonka avulla ulkopuolinen valvoja erottaa tilanteet "ei töitä" ja "kuollut" toisistaan.

**2. Kaksi kirjoittajaa, yksi tulostiedosto (8.12. ja 11.12.).** Pilvessä toimiva suunnittelija ja palvelimen kaista kirjoittivat tuloksen samaan tehtävään lähes samanaikaisesti. Git ei pystynyt rebasettamaan kaistan committia, ja jokainen seuraava ajo kaatui samaan konfliktiin. 8.12. jono oli jumissa noin viisi tuntia. Ensimmäinen ennaltaehkäisy oli sääntö: vain palvelin kirjoittaa tuloksia. 11.12. sama toistui eri syystä, ja tulosten väli venyi 16 h 17 minuuttiin, kunnes korjaus yhdistettiin seuraavana aamuna.

Nyt ajuri ratkaisee konfliktin itse: etäpään tulos voittaa, ja paikallinen tulos säilytetään sivuviitteessä. Tekstinä kirjoitettu sääntö auttaa joskus. Koodi auttaa joka kerta.

**3. Lokitusvirhe, joka maksoi rahaa (löytyi 28.10.).** [mcp-model-router](https://github.com/tonyweckstrom1987/mcp-model-router)-reitittimessäni kutsulokin kirjoitus oli samassa `try`-lohkossa kuin onnistunut mallikutsu. Jos SQLite-loki oli vain luku -tilassa, täynnä tai varattu, reititin tulkitsi sen mallivirheeksi ja kutsui maksullista varamallia turhaan. Kirjanpito on kriittisellä polulla, suunnitteli sitä tai ei. Nyt lokitus kulkee turvallisen apufunktion kautta, ja sille on testi, joka kaatuu ilman korjausta.

## Luvut (30.10.–12.12.2026)

| Mitä | Arvo |
|---|---|
| Kirjoitettuja tehtävätiedostoja | 1 631 |
| Kirjoitettuja tuloksia | 1 630 |
| VALMIS-tuloksia | 1 372 |
| KESKEN-tuloksia | 215 |
| Epäonnistuneita tai hylättyjä | 29 + 12 |
| Päiviä, joina oli tehtäviä | 44 |
| Pull requesteja jonon koodirepossa ([agentti-pohja](https://github.com/tonyweckstrom1987/agentti-pohja)) | 613 (9 avoinna) |
| …joista yhdistetty (Git-historian mukaan) | 460 |
| Virhelokin merkintöjä | 102 (joista 32 luokiteltu juurisyyn mukaan) |

Luokitelluista merkinnöistä 16 oli tyyppiä "muistista eikä lähteestä", 9 "väärä oletus omasta ympäristöstä", 6 "valmis ei ole sama kuin toimiva" ja 2 muita. Suurin luokka ei ole malliongelma vaan prosessiongelma: joku, agentti tai ihminen, väitti jotain tarkistamatta.

KESKEN ei ole sama kuin epäonnistunut. Usein työ oli tehty mutta ei todennettu, tai se odottaa minun yhdistämistäni. Näen mieluummin tämän luvun kuin jonon, joka kutsuu kaikkea valmiiksi.

## Seuraavaksi

- Mitataan havaitsemisaika. Vain uudemmissa virhemerkinnöissä on tieto siitä, milloin vika huomattiin, joten mediaania ei vielä ole.
- Muutetaan "muistista"-virheet koodin tarkistuksiksi uusien promptisääntöjen sijaan.
- Tehdään jonon koodista muille luettavaa: README ja siivottu esimerkkiasetus [agentti-pohja](https://github.com/tonyweckstrom1987/agentti-pohja)-repoon.

Tämä on keskeneräistä. Jono pysähtyy yhä useammin kuin haluaisin. Mutta jokainen yllä kuvattu katkos päättyi testiin tai koodin tason tarkistukseen, ja siinä haluan kehittyä.
