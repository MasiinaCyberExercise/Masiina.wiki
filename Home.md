![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/jamk.png)
# Harjoitussuunnitelma
## Masiina IoT-hissivalmistaja
<br>
<br>
<br>
<br>
Joni Korpihalkola<br>
Joonas Mankinen<br>
Niko Poutanen<br>
Ville Pulkkinen<br>
Mikael Romanov<br>
Niko Tamminen<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
Harjoitustyö<br>
Syyskuu 2017<br>
Tieto- ja viestintätekniikka<br>
Tekniikan ala<br>
<br>
<br>

### Contents
**1 Johdanto**<br>
**1.1 Organisaatio**<br>
**1.2 Tekniikka**<br>
**1.2.1 Konesali**<br>
**1.2.2 Verkko**<br>
**1.2.3 Toimintamalli**<br>
**1.2.4 Prosessit**<br>
**1.3 Harjoituksen toiminta-ajatus ja käytettävä harjoitusmuoto**<br>
**1.4 Harjoituksen tavoitteet**<br>
**1.5 Rajaukset**<br>
**1.6 Harjoituksen osallistujat ja toiminnallisuudet**<br>
**2 Harjoituksen suunnittelu**<br>
**2.1 Suunnittelun aikataulu**<br>
**2.2 Suunnitteluryhmän tehtävä**<br>
**2.3 Suunnitteluryhmän kokoonpano**<br>
**3 Harjoituksen ajankohta**<br>
**4 Harjoituksen toteutus**<br>
**4.1 Skenaario**<br>
**4.1.1 Taustakertomus**<br>
**4.1.2 Uhkatoimijat**<br>
**4.1.3 Uhkatoimijoiden toimenpiteet**<br>
**4.2 Pelitapahtumat**<br>
**4.3 Pelisyötteet**<br>
**5 Harjoitusympäristö**<br>
**6 Harjoituksen arviointi**<br>
**7 Harjoituksen säännöt**<br>
<br>
<br>

## 1 Johdanto
### 1.1 Organisaatio
Valitsimme ryhmällemme kuvitteellisen hissi-yrityksen jonka liiketoiminta perustuu hissien valmistamiseen ja myyntiin. Kyberharjoitus piti suunnitella siten, että IoT teknologia on osana palveluja.<br><br> 
Organisaatio, jolle kyberharjoitus suoritetaan, päätettiin hissejä valmistavaksi yritykseksi, joka hyödyntää IoT-laitteita hisseissä. Masiina on johtava hissivalmistaja kyseisten IoT-laitteiden ja ratkaisujen takia. Masiinan hissit lähettävät jatkuvasti dataa hissien toiminnasta, kunnosta ja ongelmatilanteista, joten hissien huoltaminen ja ylläpitäminen on helpompaa ja ongelmatilanteiden havaitseminen nopeampaa.<br><br> 
Yrityksemme on kuvitteellinen hissivalmistaja “Masiina”. Yritys on globaali jonka palveluja on lähes jokaisessa maassa.  Yrityksen pääkonttori sijaitsee Jyväskylässä.<br><br> 
Masiinan kaikki hissit ovat samassa tietoverkossa jonka kaikki data tallennetaan Masiinan konesaliin jossa sijaitsee myös yrityksen pilvipalvelut.<br><br> 
Yrityksellä on oma IT-osasto, ja sillä on monta tuotantolaitosta, missä hissejä valmistetaan. Yrityksellä on talossa asiakaspalvelu, myyntiosasto ja oma huoltotiimi.<br><br> 
Yrityksellä on seuraavanlaisia yhteistyökumppaneita:

<ul>
<li>Teleoperaattorit (esim. Telia)</li>
<li>Raaka-aineet (esim. Purso)</li>
<li>Logistiikka (esim. DB Schenker)</li>
<li>Antureiden, sensoreiden ja muiden IoT-laitteiden valmistajat (IT firma esim. IBM)</li>
</ul>

Mahdolliset uhkatilanteet voivat olla fyysisiä organisaation kohdistuvia uhkia tai loogisia tietoverkkoihin liittyviä uhkia.<br><br> 
Mahdollisia uhkatilanteita:
<ul>
<li>Palvelunestohyökkäykset</li>
<li>Hissien anturitiedon väärentäminen</li>
<li>Mahdollinen hissin manipulointi/mielivaltainen hallinta</li>
<li>Haittaohjelmien levitys hissien verkossa</li>
<li>Phishing huijaukset</li>
<li>Ransomware ohjelmat</li>
</ul>

### 1.2 Tekniikka
Hissien verkkoyhteys saadaan joltain paikalliselta operaattorilta xdsl, fttx ratkaisulla.<br>
Hisseissä olevat “IoT” laitteet ovat arm piirin päälle rakennettuja laitteita.<br>
Hississä on useita eri antureita jotka mittaavat esimerkiksi lämpötilaa, hississä olevaa painoa, hätäpainikkeet, mikrofoni valvomoon, hissin nopeuden mittaus. Hissin voi myös pysäyttää etänä tiettyyn kerrokseen hätätapauksessa.

### 1.2.1 Konesali

Yrityksellä on oma konesali jossa pyörivät kaikki tarvittavat pilvipalvelut. Konesalin palvelimet kyselevät hisseiltä anturidataa ja päivittävät ne tietokantaan. Hissi voi itse lähettää myös trappejä jos jokin on pielessä.

### 1.2.2 Verkko
Kaikki hissit ovat kytketty samaan MPLS-VPN verkkoon. IoT laitteet eivät ole suoraan yhteydessä julkiseen internetiin. Hissit ovat siis samassa privaattiverkossa.

### 1.2.3 Toimintamalli
Masiinan hissien antureiden dataa valvotaan valvomossa. Ongelmatilanteen sattuessa valvomosta soitetaan huolto-osastolle, josta huoltomies lähtee kiinteistöön tarkistamaan hissin toimivuuden ja tarvittaessa suorittamaan toimenpiteitä. Huoltomies voi tarvittaessa soittaa kiinteistön vastaavalle talonmiehelle, ja kysyä lisätietoa ongelmasta. Esimerkiksi valvomoon tulee hissianturista tietoa, että hissi on otettu pois käytöstä vikatilanteen takia, huoltomies voi kysyä kiinteistön vastaavalta, että pitääkö tieto paikkansa vai onko hissin lähettämä data väärää.

### 1.2.4 Prosessit
Yrityksessä käytetään ITIL-prosesseja tietoteknisten asioiden käsittelyssä. Hissin tietojen käsittelyssä käytetään ITILV3 Service operations osion alta Incident management prosessia joka kuvaa miten toimitaan vikatilanteessa, esimerkiksi jos hissiin ei saada yhteyttä. Incident management prosessissa voidaan käsitellä kaikki  vikatilanteet mukaan lukien asiakkaan ilmoittamat ja valvonnassa huomatut ongelmat. ITILV3 service operations prosesseissa on kuvattu myös muutoksenhallinta, mittaus, valvonta ja kontrolliprosessit.<br><br> 
Prosessi käynnistyy kun incidentistä ilmoitetaan joko asiakaspalveluun tai se huomataan valvomossa. Asiasta luodaan tiketti jota voidaan täten liikutella eri tiimeille. Jos vikaa ei saada korjattua ensimmäisellä tasolla, se siirretään toiselle tasolle eli jollekkin asiantuntijatiimlle. Kun puhutaan kyberuhista niin asian tiimoilta voidaan käynnistää myös muita prosesseja tilanteen selvittämiseksi. 

### 1.3 Harjoituksen toiminta-ajatus ja käytettävä harjoitusmuoto
Harjoituksessa on punainen, sininen ja valkoinen tiimi. Punainen tiimi suorittaa erilaisia teknisiä hyökkäyksiä organisaation verkkoon ja laitteisiin. Sinisen tiimin tehtävänä on havaita, kirjata ja torjua punaisen tiimin hyökkäykset. Valkoinen tiimi ohjaa harjoituksen kulkua, jotta harjoituksen tavoitteet saavutettaisiin. Tämä tapahtuu syötteillä, esimerkiksi lähettämällä sähköposteja tai keksimällä uutisartikkeleita, jotka vaikuttavat pelin tilaan.<br><br>  
Harjoituksen toiminta-ajatuksena on ennestään päätetyn kyberuhan demoaminen ja henkilöstön valmiuden ja toiminnan testaaminen. Tarkoituksena on myös, että henkilöstö oppisi mahdollisista harjoituksen aikana suoritetuista virheistä tai nykyisen tietoturvajärjestelmän puutteista, ja osaisi sitten korjata ne normaaliin työarkeen palatessa.  

### 1.4 Harjoituksen tavoitteet
Tavoitteena vahvistaa yrityksen tietoturvaa ja parantaa toimintamallia kyberhyökkäyksen sattuessa. Oppia kuinka tunnistaa ja ehkäistä hyökkäyksiä, miten toivutaan hyökkäyksistä ja kuinka yrityksen toiminnan jatkuminen taataan hyökkäyksen alla (kuinka kauan servut alhaalla DDoSin takia esim). Tilanteiden laskelmointi, haittakohtien tarkastelu ja paikkaaminen.<br><br> 
Harjoituksen tavoitteena on lisätä organisaation valmiutta ja kykyjä kyberuhkan sattuessa. Kehitetään toimintatapoja, jaetaan tärkeitä työtehtäviä ja -rooleja ja varmistutaan siitä, että oikeat henkilöt hoitavat yrityksen turvallisuutta. Harjoituksen jälkeen käydään läpi ongelmakohdat ja kehityksen kohteet, joita kehitetään koulutuksilla ja harjoituksilla.
 
### 1.5 Rajaukset
Yksi organisaatio, ja keskitytään vain hisseistä löytyviin IoT-laitteisiin ja dataan, jota ko. laitteet lähettää, varastoi tai välittää.<br><br> 
Harjoituksen kesto on maksimissaan 3 tuntia.

### 1.6 Harjoituksen osallistujat ja toiminnallisuudet
Harjoitukseen osallistuu yrityksen asiakaspalvelu, valvomo, sekä IT-ylläpito. Jokaisesta edellämainitusta yksiköstä harjoitukseen osallistuu 2 henkilöä. Asiakaspalvelu hoitaa sisäistä viestintää ja ohjaa tapahtumia eteenpäin vastaavalle tiimille. IT-ylläpito vastaa myös tietoturvasta. 

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/kybersuunnittelu/hierarkia.JPG)

| Osasto | Rooli |
| :----: | :---------: |
| IT-Hallinto | Tietoturvapäällikkö |
| Valvomo | Tilannekuva, alihankinta |
| IT-yksikön johtaja | Tietohallinto päällikkö |
| Asiakaspalvelu | Ulkoinen viestintä |

## 2 Harjoituksen suunnittelu
### 2.1 Suunnittelun aikataulu
### 2.2 Suunnitteluryhmän tehtävä
Suunnitteluryhmän tehtävänä on suunnitella yritykselle sopiva kyberharjoitus, ja määritellä harjoitukselle tavoitteet, jotka harjoituksen aikana on saavutettava. Tehtävänä on myös keksiä harjoitukseen syötteitä, esimerkiksi antamalla punaiselle tiimille hyökkäyskohde, jolla testataan sinisen tiimin havaitsemiskykyä ja puolustusvalmiutta. Syötteiden tulisi olla realistisia ja ottaa huomioon sinisen tiimin koulutustaso. Tällöin sininen tiimi saa uskottavan kuvan tilanteesta, ja myös oppii miten harjoituksen skenaariota voisi soveltaa työelämän tilanteisiin.<br><br>
Suunnittelussa pitää ottaa huomioon, miten yrityksen henkilöstö jaetaan eri joukkueisiin, miten harjoitusympäristö rakennetaan ja mitä kalustoa harjoituksen toteuttamiseen pitäisi saada. Suunnittelijoiden pitää myös informoida yrityksen johtoa siitä, miten harjoitus saattaa vaikuttaa yrityksen toimintaan. Jos esimerkiksi käytetään yrityksen yksityisiä verkkoja, harjoituksen käyttämä verkko ja yrityksen käytössä oleva verkko tulisi erottaa toisistaan. 

### 2.3 Suunnitteluryhmän kokoonpano
Suunnitteluryhmä:<br>
<ul>
<li>Joni Korpihalkola</li>
<li>Joonas Mankinen</li>
<li>Niko Poutanen</li>
<li>Ville Pulkkinen</li>
<li>Mikael Romanov</li>
<li>Niko Tamminen</li>
</ul>

## 3 Harjoituksen ajankohta
Harjoitus järjestetään 2018 vuoden keväällä.

## 4 Harjoituksen toteutus
### 4.1 Skenaario
Tilanne: Hissiantureiden tietoja yritetään manipuloida ja hissejä hallita mielivaltaisesti etäisesti. Esim. Masiinan hisseissä on lämpötila-anturit, jos lämpötila liian kuuma, hissi otetaan pois käytöstä. Hyökkääjä manipuloi lämpötila-antureiden tietoa oikeaa lämpötilaa korkeammaksi ja saa hissit pois käytöstä.<br><br>
Tai sitten hissien antureiden tiedot menee ristiin eli tulee väärän hissin tietoja firman pilveen. Voisi manipuloida esim. hissin painoanturia, joka moninkertaistaa matkustajan oikean painon ja saa sen ylittämään painorajan. Voisi myös manipuloida kerrosnumeroa, jolloin hissi menee sekaisin nykyisestä kerroksesta ja päämäärästänsä.<br><br> 
Mahdollisuutena myös vakoilla hissien anturitietoja muokkaamatta niitä, jos hyökkääjä hyötyisi antureiden lähettämästä tiedosta.<br><br>
Manipuloidaan hissiä jotta päästään tiettyyn kerrokseen rakennuksessa johon ei pääse “tavalliset” ihmiset kulkemaan ns. arkaluontoiseen paikkaan.<br><br>
Hissit otetaan osaksi bottiverkkoa jolla voidaan suorittaa ddos palvelunestohyökkäyksiä.

### 4.1.1 Taustakertomus
Kilpaileva hissiyritys Moottori on vuodesta 2010 yrittänyt päästä hissimarkkinoille omilla edullisimmilla hisseillään. Moottori ei ole onnistunut tavoitteessaan ja yrityksen elinkaari on lähenemässä loppuaan, jos he eivät pysty kehittämään hisseistään parempia. Moottori on yrittänyt tehdä omista hisseistään yhtä hyviä kuin Masiinan hissit mutta he eivät ole siinä onnistuneet, koska Masiinan suurin markkinaetu on hissianturit, jonka lähettämä data on salaista. Tästä syystä Moottorin viimeisenä oljenkortena on saada tietoon Masiinan hissiantureiden toimintaperiaate ja niiden lähettämä data, ja sitä kautta saada omiin hisseihin vastaavia tai jopa parempia antureita, joiden avulla Moottori saavuttaa paremman markkina-arvon.  Moottori palkkaa hakkeriryhmän vakoilemaan ja kaappaamaan hissiantureiden lähettämää dataa, jota Moottorin IT-osasto voi tutkia ja näin kehittää omiin hisseihin vastaavia antureita ja parantaa hissien toimintaa kyseisellä osa-alueella.

### 4.1.2 Uhkatoimijat
Uhkatoimijana kilpaileva yritys ja heidän palkkaama hakkeriryhmä.<br>
------------------------------------------------UUTISLINKKEJÄ-----------------------------------------------------------<br>
Kilpaileva yritys haluaa vakoilla IoT laitteista tulevaa dataa.<br>[https://securityintelligence.com/will-internet-things-leveraged-ruin-companys-day-understanding-iot-security/](https://securityintelligence.com/will-internet-things-leveraged-ruin-companys-day-understanding-iot-security/)<br><br>
Hakkeriryhmä haluaa haittaa yrityksen toimintaa tai haluaa injektoida haittaohjelman IoT-laitteisiin, jotta saa niistä botnetin, jolla DDoSSaa muita verkkoja (Mirai-bottiverkko) tai jumittaa laitteet kokonaan (BrickerBot)<br><br>
[https://www.viestintavirasto.fi/kyberturvallisuus/tietoturvanyt/2016/10/ttn201610181402.html](https://www.viestintavirasto.fi/kyberturvallisuus/tietoturvanyt/2016/10/ttn201610181402.html)<br><br>
“Viime aikoina on uutisoitu historian suurimmista hajautetuista palvelunestohyökkäyksistä (DDoS), joissa hyökkäykseen käytetyn liikenteen volyymi on ollut jopa 660 Gbps ja 1 Tbps tasoilla. Nykytietojen mukaan hyökkäykset on toteutettu IoT-laitteista (mm. valvonta- ja turvakamerat, kotireitittimet, ym.) koostuvaa Mirai-bottiverkkoa hyväksikäyttämällä. Mirai-bottiverkko on maailmanlaajuinen ja saastuneita laitteita löytyy myös Suomesta. Arvioiden mukaan jopa sadat tuhannet laitteet ovat alttiita haittaohjelmalle. Viestintävirasto raportoi saamiensa havaintojen perusteella Suomesta löytyneet saastuneet laitteet eteenpäin teleoperaattoreille.”<br><br>
[https://www.digitaltrends.com/computing/brickerbot-malware-targets-iot-with-pdos-attacks/](https://www.digitaltrends.com/computing/brickerbot-malware-targets-iot-with-pdos-attacks/)<br><br>
“Now, a new piece of malware, dubbed BrickerBot, is in the wild and targeting IoT device running the open-source Linux operating system, as [Readwrite reports](http://readwrite.com/2017/04/10/brickerbot-iot-devices-dl4/).<br><br>
[According to security firm Radware](https://security.radware.com/ddos-threats-attacks/brickerbot-pdos-permanent-denial-of-service/), whose honeypot was used to discover the malware, BrickerBot works in similar fashion to Mirai in that both programs attempt to leverage the tendency for users to neglect to change the factory default username and password combo that ships on IoT devices. The primary difference between the two is that while Mirai aims to take over and add them to botnets with the express purpose of conducting DDoS attacks, BrickerBot — as its name implies — simply wants to kill the devices instead. This kind of attack is called Permanent Denial of Service (PDoS), and it’s apparently becoming increasingly popular. Because they both rely on remote access into unsecured devices, both BrickerBot and Mirai can most easily be combatted by simply changing the default username and password and by turning off Telnet remote access wherever possible. Radware notes a few other highly technical responses to BrickerBot that technology staff can use but that are likely beyond the means of the typical smart home customer.”<br><br>
IoT uhkia tässä linkissä myös<br>[https://datafloq.com/read/internet-of-things-iot-security-privacy-safety/948](https://datafloq.com/read/internet-of-things-iot-security-privacy-safety/948)

### 4.1.3 Uhkatoimijoiden toimenpiteet
Moottori: Hissiantureiden datan kaappaus palkkaamalla hakkeriryhmä
Hakkeriryhmä: Masiinan verkon skannaus, haittaohjelmien injektointi IoT-laitteisiin.
### 4.2 Pelitapahtumat
Hakkeriryhmä löytää verkosta Masiinan hissin ja löytää sitä kautta haavoittuvuuden, josta he pystyvät seuraamaan ja kaappaamaan hissin antureiden lähettämää dataa, jota he välittävät eteenpäin Moottorin henkilöstölle.
Hakkeriryhmä löytää verkosta Masiinan muitakin hissejä ja välittää niiden antureiden datan myös Moottorin henkilöstölle.
Hakkeriryhmä löytää lisää haavoittuvuuksia, joiden avulla he voivat manipuloida hissien antureiden dataa ja päättää aiheuttaa haittaa Masiinan hissien toimintaan, vaikka siitä ei ollut Moottorin toimeksiannossa mitään puhetta. 
Hakkeri menee yritykseen, jossa on Masiinan hissi. Hakkeri skannaa verkkoa ja löytää julkisesta verkosta Masiinan hissin. Tämän jälkeen hän tutkii tarkemmin hissin avoimia portteja ja löytää sieltä haavoittuvuuden, jota voi hyödyntää. Haavoittuvuuden avulla hakkeri onnistuu murtautumaan Masiinan järjestelmään, johon hän tekee takaoven myöhempää käyttöä varten. Hakkeri laittaa Masiinan järjestelmän lähettämään dataa eteenpäin, jota kilpaileva yritys voi tarkkailla.
Hakkeriryhmä aikoo myös käyttää haavoittuvuutta tehdäkseen haittaa Masiina yritykselle, esimerkiksi sorkkii antureiden kanssa ja pysäyttää hissien kulun(Palohälytys, painoraja, lämpötila, ilmastointi..jne).
Lamauttamisen jälkeen Masiinan puhelimet rupeavat soimaan, kun epätyytyväiset asiakkaat soittavat, että hissit ei toimi. Masiina lähettää huoltomiehet selvittämään tilannetta, josta huomataan että hisseissä ei ole mitään mekaanisesti vikana, vaan hissien hallintalaitteita ja antureita häiritään.

### 4.3 Pelisyötteet

| ID | Otsikko | Kuvaus | Seuraus |
| :--: | :--: | :--: | :--: |
| 01 | Verkon skannaus | Punainen tiimi skannaa yrityksen<br> verkkoa ja etsii sieltä haavoittuvuuksia | Skannausta ei huomata |
| 02 | Haittaohjelman injektio | Punainen tiimi hyödyntää löytynyttä<br> haavoittuvuutta ja laittaa haittaohjelman laitteisiin,<br> jolla se myös vakoilee anturien dataa ja lähettää sen Moottorille | Ei huomata |
| 03 | Hissien lamautus | Hakkeriryhmä lamauttaa haittaohjelmalla<br> hissit, esim. painorajaa muokkaamalla | Asiakkaat soittavat asiakaspalveluun, että <br> hissit eivät toimi. Tieto välitetään siniselle tiimille. |
| 04 | Huoltomiehet tutkivat hissejä | Huoltomiehet saapuvat tutkimaan, mikä hisseissä on vialla. | Huoltomiehet huomaavat, että hisseissä ei ole mekaanisesti<br> mikään vikana, soittavat valvomoon, että vika on softassa. |
| 05 | Hakkeriryhmän takinkääntö | Hakkeriryhmä ilmoittaa julkisuuteen,<br> että Moottori on palkannut heidät häiritsemään Masiinan hissejä | Paskamyrsky sosiaalisessa mediassa,<br> lakimiehet koputtaa Moottorin ovella. |
| - | - | - |
| - | - | - |
| - | - | - |
| - | - | - |

<br>
Harjoitus alkaa (kello xx)
Sininen tiimi tutustuu harjoitusympäristöön (kello xx - xx)
Valkoinen tiimi antaa punaiselle tiimille tehtäväksi skannata Masiinan verkko (kello xx - xx)
Punainen tiimi hyödyntää löytynyttä haavoittuvuutta, injektoi haittaohjelman ja varastaa dataa IoT-laitteista (kello xx -xx)
Punainen tiimi lamaannuttaa hissit haittaohjelmalla (kello xx-xx)
Masiinan asiakaspalveluun tulee soittoja, että hissit ei toimi, tieto siniselle tiimille (kello xx-xx)
Huoltomiehet soittavat valvomoon, että hisseissä ei ole mekaanista vikaa, ja että laitteistossa vikaa. (kello xx-xx)

## 5 Harjoitusympäristö
Harjoitus  voidaan toteuttaa virtuaaliympäristössä. Tietoverkko voitaisiin toteuttaa esimerkiksi GNS3 ympäristön avulla jolloin oikeita verkkolaitteita ei tarvita. IoT laitteita voitaisiin simuloida myös virtuaalikoneilla.

## 6 Harjoituksen arviointi
Harjoituksen arvioinnissa otetaan huomioon seuraavat asiat:
<ul>
<li>Onnistutaanko ratkaisemaan ongelmat joita tulee vastaan</li>
<li>Huomataanko ongelmia</li>
<li>Millä tavalla ongelmiin reagoidaan kun ne huomataan</li>
<li>Kuinka kauan reagoimiseen menee aikaa</li>
<li>Miten yrityksen toiminta jatkuu ongelmien aikana</li>
<li>Voidaanko yrityksen tietoturvaa parantaa</li>
<li>Millä osa-alueilla henkilöstön osaamista pystytään parantamaan</li>
<li>Onnistuttiinko parantamaan yrityksen valmiutta toimia ongelmatilanteissa</li>
<li>Saatiinko harjoitus toteutettua halutulla tavalla</li>
</ul>

## 7 Harjoituksen säännöt

## Linkit ja lähteet
