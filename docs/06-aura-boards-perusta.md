# Perusta: Aura Boards -itsepalvelupaketti

*Luettu 30.12.2026: itsepalvelupaketti v1.3, Aloita tästä v1.4, Käsitteet ja periaatteet v1.2, Tekoälyn käynnistysohje v1.2, Projektin ohjetiedosto v1.0 ja Kehotekirjasto v1.0.*

Tämä työ rakennetaan Ville Tolvasen Aura Boards -itsepalvelupaketin päälle. Paketti on avoimesti saatavilla: [Itsepalvelupaketti](https://drive.google.com/drive/folders/1Mbwe4U9f314HqcJZspcCuWRC0zC6Z4xo) ja sen esittely sivulla [villetolvanen.com/aura-boards](https://villetolvanen.com/aura-boards/).

## Miksi juuri tämä

Se on tähän paras ja luonnollisin valinta:

- **Täsmällisesti kuvattu.** Jokaisella käsitteellä on yksi nimi, ja sama nimi toistuu kaikissa pohjissa. Menetelmä, suunnitelmat, rytmi ja koneen rajat ovat yhdessä asiakirjassa.
- **Pitkäjänteisesti kehitetty.** Taustalla on kolmen vuosikymmenen hallitustyö, ja paketti on koottu vuoden 2026 työstä: noin kymmenestä hallitustyön terveystarkastuksesta ja viidestä pilottiyhtiöstä.
- **Versioitu ja rehellinen.** Jokaisella asiakirjalla on versio ja päiväys, ja paketti sanoo itse, mitä se ei vielä tiedä.
- **Ei sidottu yhteen ohjelmistoon.** Pohjat toimivat tavallisilla toimisto-ohjelmilla ja millä tahansa yrityskäyttöön tarkoitetulla tekoälypalvelulla.
- **Tehty käytettäväksi ja muokattavaksi.** Jokainen yhtiö saa ottaa pohjat ja tehdä niistä omansa. Siksi se sopii hyvin perustaksi, jonka päälle kukin rakentaa oman muunnelmansa.

## Missä kohtaa Aura Boardsia tämä työ on

Aura Boards kuvaa tekoälyn käytön kuutena askelmana A1–A6. Tämä työ on askelma A4: **agentit ja virtuaaliset asiantuntijat**, jossa hallitus "saa useita näkökulmia ennen päätöstä". Askelman ehto on, että tehtävätyyppiportti on kirjattu.

Siitä seuraa kaksi asiaa:

1. **Askelmat A1–A3 tulevat ensin.** Raportointi toimii, aineisto on tarkastettu ja omistajan tahto on kirjattu. Paketti sanoo sen näin: tekoäly palkitsee järjestyksen, mutta ei korjaa prosessia, jota ei ole.
2. **Agentti ei ole hallituksen jäsen.** Paketin sanoin: "Agentti ei ole hallituksen jäsen: se on analyysi, ei ääni." Agentin nimeäminen jäseneksi on paketissa lueteltu tyypillisten virheiden joukossa.

Tämä työ on samaa mieltä virallisesta jäsenyydestä, äänestä ja päätöksistä. Epävirallisen aseman osalta se kulkee hieman eri suuntaan. Katso [agenttien asema](08-agenttien-asema.md).

## Säännöt, jotka otetaan sellaisinaan

Nämä ovat Aura Boardsin sääntöjä, ja jokainen [rosterin](../rosteri/README.md) profiili noudattaa niitä.

| Sääntö | Mitä se tarkoittaa täällä |
|---|---|
| Kone laskee, ihminen päättää | Agentti valmistelee, tarkistaa ja suosittelee. Päätökset tekee virallinen hallitus, ja ne kirjataan pöytäkirjaan kuten ennenkin. |
| Proof Stack | Jokainen luku ja väite merkitään: T todistettu, M malli, O oletus, K koneen synteesi. |
| Tehtävätyyppiportti | Poiminnan ja yhteenlaskun omistaa kone. Synteesin, syyanalyysin, arvioinnin ja suosituksen omistaa nimetty ihminen: nimi, ei rooli. |
| Poissaoloväitteen kielto | "En löytänyt käsittelyä" ei ole sama kuin "asiaa ei ole käsitelty". |
| Vastuu ei siirry koneelle | Huolellisuus- ja lojaliteettivelvoite ovat hallituksen jäsenten, työkaluista riippumatta. |
| Tietoturva | Luottamuksellinen aineisto käsitellään vain yhtiön omalla sopimuksella palvelussa, joka ei käytä aineistoa mallin opettamiseen. |
| Loki | Agenttien keskustelu jää lokiin, jonka ihmiset lukevat. |

## Mitä paketista käytetään mihin

| Paketin osa | Käyttö tässä työssä |
|---|---|
| 01 Itsearvio: pikatesti ja terveystarkastus | Tehdään ennen kokeilua. Kertoo heikoimman funktion, ja siitä näkee, mitä profiileja kokoonpanoon tarvitaan. |
| 02 Perusmalli: omistajastrategia, 1000 päivän suunnitelma, 12 kuukauden suunnitelma | Omistajan tahto, jota vasten jokainen profiili lukee päätösesityksen. |
| 02 Hallituksen vuosisuunnitelma | Rytmi, jota puheenjohtajan työpari seuraa. |
| 02 CEO/CFO-hallitusraportti | Kaikkien profiilien yhteinen lähtöaineisto joka kuukausi. |
| 02 Rekisterit: aineisto ja päätökset | Aineistorekisteri kertoo, mitä agentit saavat käyttää. Päätöskortit ovat [päätösmuisti](03-paatokset.md). |
| 03 Projektin ohjetiedosto | Kaikkien agenttien yhteiset pysyvät ohjeet. Profiili tulee sen päälle, ei tilalle. |
| 03 Kehotekirjasto | Kuukausirytmin tehtävät. Alla ehdotus siitä, mikä profiili ajaa minkä. |
| 04 Käsitteet ja periaatteet | Sanasto. Täällä käytetään samoja nimiä samoista asioista. |

### Kehotteet ja profiilit

| Kehote | Profiili |
|---|---|
| 1 Aineiston kuntotarkastus | Tekla, Tyyne |
| 2 Hallitusraportin luonnos | Eero |
| 3 Poikkeamat ja kysymykset | Aino, ja päätöksen mukaan valitut vastuualueet |
| 4 Rullaava ennuste ja skenaariot | Eero, Frans |
| 5 Proof Stack -tarkistus | Tyyne |
| 6 Päätösrekisteri ja oletusten tarkastus | Pirkko |
| 7 Markkinavirta | Kerttu |
| 8 Hetki huomiselle | Pirkko, Frans, Hilla |
| 9 Virheprofiilin testi | Tekla |

Tämä on ehdotus, jota ei ole vielä kokeiltu.

## Mitä tämä työ lisää

- **Useita profiileja yhden analyytikon sijaan.** Paketin ohjetiedosto kuvaa yhden tilannehuoneen analyytikon. Täällä sama aineisto luetaan usean vastuualueen ja ajattelutavan kautta.
- **Profiilit avoimessa muodossa.** Jokainen profiili on oma tekstitiedostonsa, jota voi muokata, vaihtaa ja siirtää työkalusta toiseen.
- **Kokoonpanot.** Profiileja on enemmän kuin tarvitaan, ja kokoonpano valitaan yhtiön ja päätöksen mukaan.
- **Digitaaliset kaksoset.** Profiili voi perustua oikean ihmisen tapaan toimia, hänen omalla luvallaan.
- **Kopioitava kokeiluympäristö.** Katso [kokeilu](07-kokeilu.md).

## Käyttöehto ja miksi pakettia ei ole kopioitu tänne

Paketin käyttöehto (Aloita tästä, luku 9) sanoo tiivistettynä:

- Pohjat ja työkalut (kansiot 01–03): saa käyttää, muokata ja jakaa omassa yhtiössä ja hallitustyössä maksutta. Lähde mainittava: Aura Boards.
- Julkaisut (kansiot 04–05): saa jakaa ja siteerata, lähde nimettävä, ei muunnelmia.

Siksi tässä työssä pakettiin viitataan ja sen päälle rakennetaan, mutta sen tiedostoja ei tuoda tänne. Hae paketti aina alkuperäisestä osoitteesta, niin saat myös uusimman version. Jos tekijä haluaa, että osa pohjista on täällä muokattavana, se tehdään hänen sanastaan.

Aura Boards on Ville Tolvasen nimi ja työ. Tämä työ ei ole osa Aura Boardsia eikä puhu sen nimissä.
