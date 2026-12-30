# Kokeilu

*Suunnitelma. Konetta ei ole vielä perustettu eikä mitään ajettu.*

Tavoite on aito, toimiva kokeilu: yksi virtuaalikone, jolle perustetaan yhtiön aineisto ja rosterin agentit, ja jolla ajetaan hallituksen kuukausirytmi ihmisen toimiessa puheenjohtajana. Kokoonpano on epävirallinen: neuvoa-antava hallitus tai varjohallitus, ei yhtiön virallinen hallitus. Kokeilu tehdään niin, että kuka tahansa voi kopioida saman omalle koneelleen ja ottaa sen omaan käyttöönsä.

## Mitä koneella on

| Osa | Mitä se on |
|---|---|
| Tämä työ | Kopio tästä repositoriosta: rosteri, mallit ja ohjeet. |
| Yhtiön kansio | Yhtiön aineisto aineistorekisterin mukaan: suunnitelmat, kuukausiraportti, pöytäkirjat, päätösrekisteri. Aura Boards kutsuu tätä datalammeksi. |
| Yhteiset ohjeet | Aura Boardsin projektin ohjetiedosto täytettynä tälle yhtiölle. |
| Agentit | Kokoonpanoon valitut profiilit rosterista, kukin omana tiedostonaan. |
| Loki | Kaikki, mitä agentit tuottavat, tallessa ihmisen luettavana. |
| Tekoälytyökalu | Mikä tahansa työkalu, jolle voi antaa ohjeet tiedostosta. Profiilit eivät ole sidottuja yhteen työkaluun. |

## Kokeiluyhtiö

Ensimmäinen kierros ehdotetaan ajettavaksi kuvitteellisella yhtiöllä, jotta kaiken voi näyttää avoimesti. Aura Boardsin paketissa on valmiiksi täytetty kuvitteellinen Esimerkki Oy (Perusmalli ja hallituksen vuosisuunnitelma 2027) ja hallitusraportin esimerkkidata. Ne haetaan paketista koneelle, eikä niitä kopioida tänne.

Toinen kierros oikealla yhtiöllä: aineisto pysyy yhtiön omalla koneella ja omalla sopimuksella, ja tänne tuodaan vain se, mitä opittiin.

## Kulku

Rytmi on Aura Boardsin: T on kokouspäivä.

| Milloin | Mitä tapahtuu | Kuka |
|---|---|---|
| Ennen | Pikatesti. Omistajan tahto kirjattu. Aineistorekisteri ja kuntotarkastus. Tehtävätyyppiportti kirjattu: kuka nimetty ihminen omistaa minkäkin arvion. | Ihmiset, Tekla |
| T−5 | Hallitusraportin luonnos, poikkeamat, ennuste ja skenaariot. | Eero, Aino, Frans |
| T−5 | Jokainen kokoonpanon profiili lukee raportin ja päätösesityksen ja kirjoittaa enintään yhden sivun: havainnot, kysymykset ja varaumat merkintöineen. | Kokoonpano |
| T−3 | Tarkastus: lähteet, merkinnät, poissaoloväitteet. | Tyyne |
| T−3 | Yksi sivu puheenjohtajalle: missä profiilit ovat eri mieltä, mitkä oletukset ovat auki, mitkä kysymykset kannattaa esittää. | Pirkko |
| T | Kokous. Raporttia ei esitetä. Vähintään puolet ajasta tulevaan. | Ihminen puheenjohtajana |
| T+5 | Päätökset päätöskorteille oletuksineen. Aiempien päätösten oletukset tarkastetaan toteumaa vasten. | Pirkko luonnostelee, puheenjohtaja hyväksyy |

## Mistä näemme, toimiiko tämä

Keskustelussa varoitettiin, että tällaisten roolien vastaukset jäävät helposti yleisiksi. Siksi kokeilu mittaa juuri sitä.

1. **Yleisyys.** Sama kysymys ajetaan kahdesti: profiili ilman yhtiön aineistoa ja profiili aineiston kanssa. Ihminen arvioi, kumpi vastaus olisi voinut koskea mitä tahansa yhtiötä.
2. **Lisäarvo.** Nostiko jokin profiili esiin asian, jota ihmiset eivät olisi itse huomanneet? Kirjataan tapaus kerrallaan.
3. **Erimielisyys.** Olivatko profiilit oikeasti eri mieltä, vai sanoivatko ne saman eri sanoin?
4. **Virheet.** Aura Boardsin virheprofiilin testi: sarja A (vastaukset tiedetään) ja sarja B (ei tiedetä). Virheet kirjataan tyypeittäin.
5. **Aika.** Paljonko puheenjohtajalta kului aikaa lukemiseen, ja säästyikö sitä jostain?

Jos hyötyä ei synny, se kirjataan yhtä avoimesti kuin onnistuminen.

## Kopioi omaan käyttöösi

1. Kopioi tämä repositorio (fork) tai lataa se.
2. Hae Aura Boards -itsepalvelupaketti alkuperäisestä osoitteesta ja tee pikatesti.
3. Perusta oma kone tai työtila. Yhtiön aineisto kuuluu vain yhtiön omalle koneelle ja yhtiön omalle sopimukselle. Älä vie sitä julkiseen kopioon.
4. Täytä ohjetiedosto yhtiöllesi ja valitse kokoonpano [rosterista](../rosteri/README.md). Anna jokaiselle käyttöön otetulle profiilille oma `pal_id`.
5. Muokkaa profiileja vapaasti. Kerro, mitä opit.

Yksi valmis pohja agenttien työkoneelle on avoin [Staff in a Box](https://peecos.github.io/agent-vm-starter/). Sitä ei ole vielä sovitettu tähän kokeiluun.

## Mitä ei ole vielä päätetty

- Missä kone on ja kuka sen maksaa.
- Kuka toimii kokeilun puheenjohtajana.
- Mikä tekoälytyökalu ensimmäisellä kierroksella.
- Mikä päätösesitys Esimerkki Oy:lle annetaan käsiteltäväksi.
