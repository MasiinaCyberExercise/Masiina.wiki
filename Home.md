Harjoitussuunnitelma
Masiina IoT-hissivalmistaja

Joni Korpihalkola
Joonas Mankinen
Niko Poutanen
Ville Pulkkinen
Mikael Romanov
Niko Tamminen








Harjoitustyö
Syyskuu 2017
Tieto- ja viestintätekniikka
Tekniikan ala


Contents
Johdanto    3
Organisaatio    3
Tekniikka    4
Konesali    4
Verkko    4
Toimintamalli    4
Harjoituksen toiminta-ajatus ja käytettävä harjoitusmuoto    5
Harjoituksen tavoitteet    5
Rajaukset    6
Harjoituksen osallistujat ja toiminnallisuudet    6
Harjoituksen suunnittelu    6
Suunnittelun aikataulu    6
Suunnitteluryhmän tehtävä    6
Suunnitteluryhmän kokoonpano    7
Harjoituksen ajankohta    7
Harjoituksen toteutus    7
Skenaario    7
Taustakertomus    9
Uhkatoimijat    9
Uhkatoimijoiden toimenpiteet    9
Pelitapahtumat    9
Pelisyötteet    9
Harjoitusympäristö    9
Harjoituksen arviointi    9
Harjoituksen säännöt    10


Johdanto
Organisaatio
Valitsimme ryhmällemme kuvitteellisen hissi-yrityksen jonka liiketoiminta perustuu hissien valmistamiseen ja myyntiin. Kyberharjoitus piti suunnitella siten, että IoT teknologia on osana palveluja. 
Organisaatio, jolle kyberharjoitus suoritetaan, päätettiin hissejä valmistavaksi yritykseksi, joka hyödyntää IoT-laitteita hisseissä. Masiina on johtava hissivalmistaja kyseisten IoT-laitteiden ja ratkaisujen takia. Masiinan hissit lähettävät jatkuvasti dataa hissien toiminnasta, kunnosta ja ongelmatilanteista, joten hissien huoltaminen ja ylläpitäminen on helpompaa ja ongelmatilanteiden havaitseminen nopeampaa.
Yrityksemme on kuvitteellinen hissivalmistaja “Masiina”. Yritys on globaali jonka palveluja on lähes jokaisessa maassa.  Yrityksen pääkonttori sijaitsee Jyväskylässä.
Masiinan kaikki hissit ovat samassa tietoverkossa jonka kaikki data tallennetaan Masiinan konesaliin jossa sijaitsee myös yrityksen pilvipalvelut.
Yrityksellä on oma IT-osasto, ja sillä on monta tuotantolaitosta, missä hissejä valmistetaan. Yrityksellä on talossa asiakaspalvelu, myyntiosasto ja oma huoltotiimi. 
Yrityksellä on seuraavanlaisia yhteistyökumppaneita:
Teleoperaattorit (esim. Telia)
Raaka-aineet (esim. Purso)
Logistiikka (esim. DB Schenker)
Antureiden, sensoreiden ja muiden IoT-laitteiden valmistajat (IT firma esim. IBM)

Mahdolliset uhkatilanteet voivat olla fyysisiä organisaation kohdistuvia uhkia tai loogisia tietoverkkoihin liittyviä uhkia. 
Mahdollisia uhkatilanteita: 
Palvelunestohyökkäykset
Hissien anturitiedon väärentäminen
Mahdollinen hissin manipulointi/mielivaltainen hallinta
Haittaohjelmien levitys hissien verkossa    
Phishing huijaukset
Ransomware ohjelmat
Tekniikka
Hissien verkkoyhteys saadaan joltain paikalliselta operaattorilta xdsl, fttx ratkaisulla.
Hisseissä olevat “IoT” laitteet ovat arm piirin päälle rakennettuja laitteita.
Hississä on useita eri antureita jotka mittaavat esimerkiksi lämpötilaa, hississä olevaa painoa, hätäpainikkeet, mikrofoni valvomoon, hissin nopeuden mittaus. Hissin voi myös pysäyttää etänä tiettyyn kerrokseen hätätapauksessa.

Konesali

Yrityksellä on oma konesali jossa pyörivät kaikki tarvittavat pilvipalvelut. Konesalin palvelimet kyselevät hisseiltä anturidataa ja päivittävät ne tietokantaan. Hissi voi itse lähettää myös trappejä jos jokin on pielessä.

Verkko
Kaikki hissit ovat kytketty samaan MPLS-VPN verkkoon. IoT laitteet eivät ole suoraan yhteydessä julkiseen internetiin. Hissit ovat siis samassa privaattiverkossa.

Toimintamalli
Masiinan hissien antureiden dataa valvotaan valvomossa. Ongelmatilanteen sattuessa valvomosta soitetaan huolto-osastolle, josta huoltomies lähtee kiinteistöön tarkistamaan hissin toimivuuden ja tarvittaessa suorittamaan toimenpiteitä. Huoltomies voi tarvittaessa soittaa kiinteistön vastaavalle talonmiehelle, ja kysyä lisätietoa ongelmasta. Esimerkiksi valvomoon tulee hissianturista tietoa, että hissi on otettu pois käytöstä vikatilanteen takia, huoltomies voi kysyä kiinteistön vastaavalta, että pitääkö tieto paikkansa vai onko hissin lähettämä data väärää.
Prosessit
Yrityksessä käytetään ITIL-prosesseja tietoteknisten asioiden käsittelyssä. Hissin tietojen käsittelyssä käytetään ITILV3 Service operations osion alta Incident management prosessia joka kuvaa miten toimitaan vikatilanteessa, esimerkiksi jos hissiin ei saada yhteyttä. Incident management prosessissa voidaan käsitellä kaikki  vikatilanteet mukaan lukien asiakkaan ilmoittamat ja valvonnassa huomatut ongelmat. ITILV3 service operations prosesseissa on kuvattu myös muutoksenhallinta, mittaus, valvonta ja kontrolliprosessit.
Prosessi käynnistyy kun incidentistä ilmoitetaan joko asiakaspalveluun tai se huomataan valvomossa. Asiasta luodaan tiketti jota voidaan täten liikutella eri tiimeille. Jos vikaa ei saada korjattua ensimmäisellä tasolla, se siirretään toiselle tasolle eli jollekkin asiantuntijatiimlle. Kun puhutaan kyberuhista niin asian tiimoilta voidaan käynnistää myös muita prosesseja tilanteen selvittämiseksi. 
Harjoituksen toiminta-ajatus ja käytettävä harjoitusmuoto
Harjoituksessa on punainen, sininen ja valkoinen tiimi. Punainen tiimi suorittaa erilaisia teknisiä hyökkäyksiä organisaation verkkoon ja laitteisiin. Sinisen tiimin tehtävänä on havaita, kirjata ja torjua punaisen tiimin hyökkäykset. Valkoinen tiimi ohjaa harjoituksen kulkua, jotta harjoituksen tavoitteet saavutettaisiin. Tämä tapahtuu syötteillä, esimerkiksi lähettämällä sähköposteja tai keksimällä uutisartikkeleita, jotka vaikuttavat pelin tilaan. 
Harjoituksen toiminta-ajatuksena on ennestään päätetyn kyberuhan demoaminen ja henkilöstön valmiuden ja toiminnan testaaminen. Tarkoituksena on myös, että henkilöstö oppisi mahdollisista harjoituksen aikana suoritetuista virheistä tai nykyisen tietoturvajärjestelmän puutteista, ja osaisi sitten korjata ne normaaliin työarkeen palatessa.  
Harjoituksen tavoitteet
Tavoitteena vahvistaa yrityksen tietoturvaa ja parantaa toimintamallia kyberhyökkäyksen sattuessa. Oppia kuinka tunnistaa ja ehkäistä hyökkäyksiä, miten toivutaan hyökkäyksistä ja kuinka yrityksen toiminnan jatkuminen taataan hyökkäyksen alla (kuinka kauan servut alhaalla DDoSin takia esim). Tilanteiden laskelmointi, haittakohtien tarkastelu ja paikkaaminen. 
Harjoituksen tavoitteena on lisätä organisaation valmiutta ja kykyjä kyberuhkan sattuessa. Kehitetään toimintatapoja, jaetaan tärkeitä työtehtäviä ja -rooleja ja varmistutaan siitä, että oikeat henkilöt hoitavat yrityksen turvallisuutta. Harjoituksen jälkeen käydään läpi ongelmakohdat ja kehityksen kohteet, joita kehitetään koulutuksilla ja harjoituksilla. 
Rajaukset
Yksi organisaatio, ja keskitytään vain hisseistä löytyviin IoT-laitteisiin ja dataan, jota ko. laitteet lähettää, varastoi tai välittää.
Harjoituksen kesto on maksimissaan 3 tuntia.
Harjoituksen osallistujat ja toiminnallisuudet
Harjoitukseen osallistuu yrityksen asiakaspalvelu, valvomo, sekä IT-ylläpito. Jokaisesta edellämainitusta yksiköstä harjoitukseen osallistuu 2 henkilöä. Asiakaspalvelu hoitaa sisäistä viestintää ja ohjaa tapahtumia eteenpäin vastaavalle tiimille. IT-ylläpito vastaa myös tietoturvasta. 


Osasto
IT-hallinto
Valvomo
IT-yksikön johtaja
Asiakaspalvelu
Rooli
Tietoturvapällikkö
Tilannekuva, alihankinta
Tietohallinto päällikkö
Ulkoinen viestintä

Harjoituksen suunnittelu
Suunnittelun aikataulu
Suunnitteluryhmän tehtävä
Suunnitteluryhmän tehtävänä on suunnitella yritykselle sopiva kyberharjoitus, ja määritellä harjoitukselle tavoitteet, jotka harjoituksen aikana on saavutettava. Tehtävänä on myös keksiä harjoitukseen syötteitä, esimerkiksi antamalla punaiselle tiimille hyökkäyskohde, jolla testataan sinisen tiimin havaitsemiskykyä ja puolustusvalmiutta. Syötteiden tulisi olla realistisia ja ottaa huomioon sinisen tiimin koulutustaso. Tällöin sininen tiimi saa uskottavan kuvan tilanteesta, ja myös oppii miten harjoituksen skenaariota voisi soveltaa työelämän tilanteisiin. 
Suunnittelussa pitää ottaa huomioon, miten yrityksen henkilöstö jaetaan eri joukkueisiin, miten harjoitusympäristö rakennetaan ja mitä kalustoa harjoituksen toteuttamiseen pitäisi saada. Suunnittelijoiden pitää myös informoida yrityksen johtoa siitä, miten harjoitus saattaa vaikuttaa yrityksen toimintaan. Jos esimerkiksi käytetään yrityksen yksityisiä verkkoja, harjoituksen käyttämä verkko ja yrityksen käytössä oleva verkko tulisi erottaa toisistaan. 

Suunnitteluryhmän kokoonpano
Suunnitteluryhmä:
Joni Korpihalkola, Joonas Mankinen, Niko Poutanen, Ville Pulkkinen, Mikael Romanov ja Niko Tamminen
Harjoituksen ajankohta
Harjoitus järjestetään 2018 vuoden keväällä.
Harjoituksen toteutus
Skenaario
Tilanne: Hissiantureiden tietoja yritetään manipuloida ja hissejä hallita mielivaltaisesti etäisesti. Esim. Masiinan hisseissä on lämpötila-anturit, jos lämpötila liian kuuma, hissi otetaan pois käytöstä. Hyökkääjä manipuloi lämpötila-antureiden tietoa oikeaa lämpötilaa korkeammaksi ja saa hissit pois käytöstä. 
Tai sitten hissien antureiden tiedot menee ristiin eli tulee väärän hissin tietoja firman pilveen. Voisi manipuloida esim. hissin painoanturia, joka moninkertaistaa matkustajan oikean painon ja saa sen ylittämään painorajan. Voisi myös manipuloida kerrosnumeroa, jolloin hissi menee sekaisin nykyisestä kerroksesta ja päämäärästänsä. 
Mahdollisuutena myös vakoilla hissien anturitietoja muokkaamatta niitä, jos hyökkääjä hyötyisi antureiden lähettämästä tiedosta.
Manipuloidaan hissiä jotta päästään tiettyyn kerrokseen rakennuksessa johon ei pääse “tavalliset” ihmiset kulkemaan ns. arkaluontoiseen paikkaan.
Hissit otetaan osaksi bottiverkkoa jolla voidaan suorittaa ddos palvelunestohyökkäyksiä.
Taustakertomus
Kilpaileva hissiyritys Moottori on vuodesta 2010 yrittänyt päästä hissimarkkinoille omilla edullisimmilla hisseillään. Moottori ei ole onnistunut tavoitteessaan ja yrityksen elinkaari on lähenemässä loppuaan, jos he eivät pysty kehittämään hisseistään parempia. Moottori on yrittänyt tehdä omista hisseistään yhtä hyviä kuin Masiinan hissit mutta he eivät ole siinä onnistuneet, koska Masiinan suurin markkinaetu on hissianturit, jonka lähettämä data on salaista. Tästä syystä Moottorin viimeisenä oljenkortena on saada tietoon Masiinan hissiantureiden toimintaperiaate ja niiden lähettämä data, ja sitä kautta saada omiin hisseihin vastaavia tai jopa parempia antureita, joiden avulla Moottori saavuttaa paremman markkina-arvon.  Moottori palkkaa hakkeriryhmän vakoilemaan ja kaappaamaan hissiantureiden lähettämää dataa, jota Moottorin IT-osasto voi tutkia ja näin kehittää omiin hisseihin vastaavia antureita ja parantaa hissien toimintaa kyseisellä osa-alueella.
Uhkatoimijat
Uhkatoimijana kilpaileva yritys ja heidän palkkaama hakkeriryhmä.
-------------------------------------------UUTISLINKKEJÄ------------------------------------------------------
Kilpaileva yritys haluaa vakoilla IoT laitteista tulevaa dataa. https://securityintelligence.com/will-internet-things-leveraged-ruin-companys-day-understanding-iot-security/
Hakkeriryhmä haluaa haittaa yrityksen toimintaa tai haluaa injektoida haittaohjelman IoT-laitteisiin, jotta saa niistä botnetin, jolla DDoSSaa muita verkkoja (Mirai-bottiverkko) tai jumittaa laitteet kokonaan (BrickerBot)
https://www.viestintavirasto.fi/kyberturvallisuus/tietoturvanyt/2016/10/ttn201610181402.html
“Viime aikoina on uutisoitu historian suurimmista hajautetuista palvelunestohyökkäyksistä (DDoS), joissa hyökkäykseen käytetyn liikenteen volyymi on ollut jopa 660 Gbps ja 1 Tbps tasoilla. Nykytietojen mukaan hyökkäykset on toteutettu IoT-laitteista (mm. valvonta- ja turvakamerat, kotireitittimet, ym.) koostuvaa Mirai-bottiverkkoa hyväksikäyttämällä. Mirai-bottiverkko on maailmanlaajuinen ja saastuneita laitteita löytyy myös Suomesta. Arvioiden mukaan jopa sadat tuhannet laitteet ovat alttiita haittaohjelmalle. Viestintävirasto raportoi saamiensa havaintojen perusteella Suomesta löytyneet saastuneet laitteet eteenpäin teleoperaattoreille.”
https://www.digitaltrends.com/computing/brickerbot-malware-targets-iot-with-pdos-attacks/
“Now, a new piece of malware, dubbed BrickerBot, is in the wild and targeting IoT device running the open-source Linux operating system, as Readwrite reports.
According to security firm Radware, whose honeypot was used to discover the malware, BrickerBot works in similar fashion to Mirai in that both programs attempt to leverage the tendency for users to neglect to change the factory default username and password combo that ships on IoT devices. The primary difference between the two is that while Mirai aims to take over and add them to botnets with the express purpose of conducting DDoS attacks, BrickerBot — as its name implies — simply wants to kill the devices instead. This kind of attack is called Permanent Denial of Service (PDoS), and it’s apparently becoming increasingly popular. Because they both rely on remote access into unsecured devices, both BrickerBot and Mirai can most easily be combatted by simply changing the default username and password and by turning off Telnet remote access wherever possible. Radware notes a few other highly technical responses to BrickerBot that technology staff can use but that are likely beyond the means of the typical smart home customer.”
IoT uhkia tässä linkissä myös https://datafloq.com/read/internet-of-things-iot-security-privacy-safety/948
Uhkatoimijoiden toimenpiteet
Moottori: Hissiantureiden datan kaappaus palkkaamalla hakkeriryhmä
Hakkeriryhmä: Masiinan verkon skannaus, haittaohjelmien injektointi IoT-laitteisiin.
Pelitapahtumat
Hakkeriryhmä löytää verkosta Masiinan hissin ja löytää sitä kautta haavoittuvuuden, josta he pystyvät seuraamaan ja kaappaamaan hissin antureiden lähettämää dataa, jota he välittävät eteenpäin Moottorin henkilöstölle.
Hakkeriryhmä löytää verkosta Masiinan muitakin hissejä ja välittää niiden antureiden datan myös Moottorin henkilöstölle.
Hakkeriryhmä löytää lisää haavoittuvuuksia, joiden avulla he voivat manipuloida hissien antureiden dataa ja päättää aiheuttaa haittaa Masiinan hissien toimintaan, vaikka siitä ei ollut Moottorin toimeksiannossa mitään puhetta. 
Hakkeri menee yritykseen, jossa on Masiinan hissi. Hakkeri skannaa verkkoa ja löytää julkisesta verkosta Masiinan hissin. Tämän jälkeen hän tutkii tarkemmin hissin avoimia portteja ja löytää sieltä haavoittuvuuden, jota voi hyödyntää. Haavoittuvuuden avulla hakkeri onnistuu murtautumaan Masiinan järjestelmään, johon hän tekee takaoven myöhempää käyttöä varten. Hakkeri laittaa Masiinan järjestelmän lähettämään dataa eteenpäin, jota kilpaileva yritys voi tarkkailla.
Hakkeriryhmä aikoo myös käyttää haavoittuvuutta tehdäkseen haittaa Masiina yritykselle, esimerkiksi sorkkii antureiden kanssa ja pysäyttää hissien kulun(Palohälytys, painoraja, lämpötila, ilmastointi..jne).
Lamauttamisen jälkeen Masiinan puhelimet rupeavat soimaan, kun epätyytyväiset asiakkaat soittavat, että hissit ei toimi. Masiina lähettää huoltomiehet selvittämään tilannetta, josta huomataan että hisseissä ei ole mitään mekaanisesti vikana, vaan hissien hallintalaitteita ja antureita häiritään.

Pelisyötteet

ID
Otsikko
Kuvaus
Seuraus
01
Verkon skannaus
Punainen tiimi skannaa yrityksen verkkoa ja etsii sieltä haavoittuvuuksia
Skannausta ei huomata
02
Haittaohjelman injektio
Punainen tiimi hyödyntää löytynyttä haavoittuvuutta ja laittaa haittaohjelman laitteisiin, jolla se myös vakoilee anturien dataa ja lähettää sen Moottorille
Ei huomata
03
Hissien lamautus
Hakkeriryhmä lamauttaa haittaohjelmalla hissit, esim. painorajaa muokkaamalla
Asiakkaat soittavat asiakaspalveluun, että hissit eivät toimi. Tieto välitetään siniselle tiimille. 
04 
Huoltomiehet tutkivat hissejä
Huoltomiehet saapuvat tutkimaan, mikä hisseissä on vialla.
Huoltomiehet huomaavat, että hisseissä ei ole mekaanisesti mikään vikana, soittavat valvomoon, että vika on softassa. 
05
Hakkeriryhmän takinkääntö
Hakkeriryhmä ilmoittaa julkisuuteen, että Moottori on palkannut heidät häiritsemään Masiinan hissejä
Paskamyrsky sosiaalisessa mediassa, lakimiehet koputtaa Moottorin ovella.











































Harjoitus alkaa (kello xx)
Sininen tiimi tutustuu harjoitusympäristöön (kello xx - xx)
Valkoinen tiimi antaa punaiselle tiimille tehtäväksi skannata Masiinan verkko (kello xx - xx)
Punainen tiimi hyödyntää löytynyttä haavoittuvuutta, injektoi haittaohjelman ja varastaa dataa IoT-laitteista (kello xx -xx)
Punainen tiimi lamaannuttaa hissit haittaohjelmalla (kello xx-xx)
Masiinan asiakaspalveluun tulee soittoja, että hissit ei toimi, tieto siniselle tiimille (kello xx-xx)
Huoltomiehet soittavat valvomoon, että hisseissä ei ole mekaanista vikaa, ja että laitteistossa vikaa. (kello xx-xx)
Harjoitusympäristö
Harjoitus  voidaan toteuttaa virtuaaliympäristössä. Tietoverkko voitaisiin toteuttaa esimerkiksi GNS3 ympäristön avulla jolloin oikeita verkkolaitteita ei tarvita. IoT laitteita voitaisiin simuloida myös virtuaalikoneilla.
Harjoituksen arviointi
Harjoituksen arvioinnissa otetaan huomioon seuraavat asiat:
Onnistutaanko ratkaisemaan ongelmat joita tulee vastaan
Huomataanko ongelmia
Millä tavalla ongelmiin reagoidaan kun ne huomataan
Kuinka kauan reagoimiseen menee aikaa
Miten yrityksen toiminta jatkuu ongelmien aikana
Voidaanko yrityksen tietoturvaa parantaa
Millä osa-alueilla henkilöstön osaamista pystytään parantamaan
Onnistuttiinko parantamaan yrityksen valmiutta toimia ongelmatilanteissa
Saatiinko harjoitus toteutettua halutulla tavalla

Harjoituksen säännöt

Linkit ja lähteet
