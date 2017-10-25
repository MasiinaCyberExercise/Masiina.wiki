![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/jamk.png)
# Kyberharjoitussuunnitelma
## Masiina IoT-hissivalmistaja
<br>
<br>
<br>
<br>
Niko Poutanen<br>
Joni Korpihalkola<br>
Joonas Mankinen<br>
Ville Pulkkinen<br>
Mikael Romanov<br>
Niko Tamminen<br>
<br>
<br>
<br>
<br>
<br>
<br>
Kyberharjoitussuunnitelma<br>
Lokakuu 2017<br>
Tekniikan ja liikenteen ala<br>
Insinööri (AMK), Tieto-ja viestintätekniikka<br>
Kyberturvallisuus<br>
<br><br><br><br><br>

### Contents
**1 Johdanto**<br>
**2 Organisaatio**<br>
**2.1 Alalukuja joko ei ollenkaan tai vähintään kaksi yhden pääluvun alla**<br>
**2.1.1 Pää- ja alalukujen numeron jälkeen ei tule pistettä**<br>
**2.1.2 Tekstin otsikoinnissa korkeintaan kolme otsikkotasoa**<br>
**2.2 Neljännen pääluvun ensimmäinen alaluku**<br>
**2.3 Neljännen pääluvun toinen alaluku**<br>
**3 Harjoitusympäristö**<br>
**4 Yleiset vaatimukset harjoitusympäristölle**<br>
**4.1 Harjoitusympäriston pitää olla eristetty ja hallittavissa**<br>
**4.2 Ympäristön pitää olla etäkäytettävissä**<br>
**4.3 Ulkoverkon palveluiden pitää olla saatavilla**<br>
**4.4 Virtualisointitekniikoiden käyttäminen**<br>
**4.5 Verkkoliikenteen kuuntelu on mahdollista eri osissa verkkoa**<br>
**4.6 Teknisen ympäristön pitää olla modulaarinen**<br>
**4.7 Julkinen palveluntarjoajan runkoverkko**<br>
**4.8 Julkiset DNS ja NTP palvelut**<br>
**4.9 Julkinen sertifikaatti tai PKI rakenne**<br>
**4.10 Kattava tarjonta julkisia verkkosivustoja**<br>
**5 Harjoituksen tekninen suunnittelu**<br>
**5.1 IP-suunnittelu**<br>
**5.2 Harjoitusympäristön topologia**<br>
**5.3 Verkon palvelut**<br>
**5.3.1 DNS**<br>
**5.3.2 NTP**<br>
**6 Harjoitusympäristön toteutus**<br>
**6.1 Virtuaaliympäristö**<br>
**6.2 Virtuaalikoneet**<br>
**6.3 Reititys**<br>
**6.4 FINLAND-R1 Konfiguraatio**<br>
**6.5 RUSSIA-R2 Konfiguraatio**<br>
**6.6 POLAND-R3 Konfiguraatio**<br>
**6.7 SWEDEN-R4 Konfiguraatio**<br>
**6.8 FINLAND-ISP-R5 Konfiguraatio**<br>
**6.9 DNS**<br>
**6.10 NTP**<br>
**6.11 Web-palvelimet**<br>
**6.12 Tietoturva**<br>
**6.13 Yrityksen toimipiste**<br>
**6.13.1 Palomuuri**<br>
**7 Viides pääluku (Johtopäätökset)**<br>
**8 Pohdinta**<br><br>

## 1 Johdanto

## 2 Organisaatio
### 2.1	Alalukuja joko ei ollenkaan tai vähintään kaksi yhden pääluvun alla
###    2.1.1 Pää- ja alalukujen numeron jälkeen ei tule pistettä
###    2.1.2 Tekstin otsikoinnissa korkeintaan kolme otsikkotasoa
### 2.2	Neljännen pääluvun ensimmäinen alaluku
### 2.3	Neljännen pääluvun toinen alaluku
## 3 Harjoitusympäristö
## 4 Yleiset vaatimukset harjoitusympäristölle
### 4.1	Harjoitusympäriston pitää olla eristetty ja hallittavissa
### 4.2	Ympäristön pitää olla etäkäytettävissä
### 4.3	Ulkoverkon palveluiden pitää olla saatavilla
### 4.4	Virtualisointitekniikoiden käyttäminen
### 4.5	Verkkoliikenteen kuuntelu on mahdollista eri osissa verkkoa
### 4.6	Teknisen ympäristön pitää olla modulaarinen
### 4.7	Julkinen palveluntarjoajan runkoverkko 
### 4.8	Julkiset DNS ja NTP palvelut
### 4.9	Julkinen sertifikaatti tai PKI rakenne
### 4.10	Kattava tarjonta julkisia verkkosivustoja
## 5 Harjoituksen tekninen suunnittelu
Harjoitusympäristöä suunniteltaessa on otettava huomioon harjoitukseen osallistujat, suunnitteluun varattu aika sekä itse resurssit harjoitusympäristön toteutukseen. Harjoitusympäristön vaatimuksista kerrotaan luvussa 4.
### 5.1	IP-suunnittelu
Harjoitusympäristön IP-osoitteistus tehdään kuten oikeassa ympäristössä. Ympäristössämme IP-osoitteet ovat asetettu maakohtaisesti. Osoitteet ovat jaettu RIPE NCC IP-tietokannan perusteella eri maiden välille. Esimerkiksi 62.106.5.0 verkko on varattu suomeen tier-3 operaattorille. Ympäristössä on 5 reititintä jotka ovat jaettu maakohtaisesti.<br><br>
IP osoitteet otetaan 4 eri maasta jotka ovat kuvattuna topologiassamme. Alla IP-alueet eri maista mitkä valitsimme.
<ul> <li>Suomi 62.106.4.0 - 62.106.15.255</li><li>Ruotsi 213.142.5.140 - 213.142.5.255</li><li>Venäjä 194.154.64.0 - 194.154.70.255</li><li>Puola 212.75.109.0 - 212.75.110.255</li></ul>
Taulukossa on kuvattu reitittimien rajapintojen osoitteet sekä minne kyseinen verkko on kytketty vastakkaisessa rajapinnassa.<br><br>

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/FIN_R1.PNG)

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/RUS_R2.PNG)

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/POL_R3.PNG)

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/SWE_R4.PNG)

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/FIN_R5.PNG)

<br>

### 5.2 Harjoitusympäristön topologia
Harjoitusympäristön topologia on rengasmainen(Kuvio 1) jossa kaikki reitittimet ovat kytketty renkaaksi. Rengas topologia ei ole redundanttisesti hyvä ratkaisu, sillä jos yksi reititin putoaa pois verkosta niin osa palveluista ei toimi.

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/topologia.png)<br>Kuvio 1 Verkon topologia

### 5.3 Verkon palvelut

###  5.3.1 DNS
DNS palvelu selvittää verkko-osoitteen nimeä vastaavan IP-osoitteen ja IP-osoitetta vastaavan verkko-osoitteen nimen.

### 5.3.2 NTP
NTP(Network Time Protocol) on palvelu joka tarjoaa kellonaikaa verkon yli. NTP on kriittinen osa tietoverkkoa.

## 6 Harjoitusympäristön toteutus

### 6.1	Virtuaaliympäristö
Harjoitusympäristömme on rakennettu Oraclen Virtualbox hypervisorin päälle. Virtualbox on ilmainen hypervisor joka on yksinkertainen käyttää ja soveltuu usealle eri käyttöjärjestelmälle. Virtualboxista löytyy kaikki tarvittavat peruskomponetit virtualisointiin ja ympäristön pyörittämiseen(Kuvio 2)<br>

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/vbox%20n%C3%A4kym%C3%A4.png)<br>Kuvio 2 VirtualBox perusnäkymä

### 6.2 Virtuaalikoneet
Ympäristössämme on 19 virtuaalikonetta eri käyttöjärjestelmillä. Allaolevassa taulukossa on kuvattu virtuaalikoined eri roolit sekä rautaresurssit.<br>

| Virtuaalikone | Käyttö | RAM | HDD | Versio |
| :-----------: | :-------: | :-------: | :-------: | :-------: |
| Vyos | Reititin | 512MB | 2GB | ? |
| Lubuntu | Työasema | 128MB | ? | ? |
| Centos7 | HTTP/DNS | 512MB | ? | ? |
| Pfsense | Palomuuri | 1024MB | ? | ? |<br>

### 6.3 Reititys
Ympäristön runkoverkon reititys on toteutettu Vyos virtuaalireitittimillä jotka pohjautuvat Debian linux käyttöjärjestelmään. Vyos reitittimen konfigurointi perustuu juniperin JUNOS käyttöjärjestelmään ja sen ansiosta reititin on todella helppo konfuguroida.<br><br>
Ympäristön reititys on toteutettu OSPF(Open Shortest Path First) reitysprotokollalla joka mainostaa omat reititintä OSPF naapureillensa.<br><br>
Reititinten isäntänimet:
<ul>
<li>FINLAND-R1</li>
<li>RUSSIA-R2</li>
<li>POLAND-R3</li>
<li>SWEDEN-R4</li>
<li>FINLAND-ISP-R5</li>
</ul>

### 6.4 FINLAND-R1 Konfiguraatio
Jokaiseen reitittimeen OSPF on konfiguroitu samalla tavalla mutta eri reitittimille on konfiguroitu mainostettavat verkot. Suomen reitittimelle(FINLAND-R1) on konfiguroitu mainostettavaksi verkot 62.106.5.0/24 sekä 62.106.6.0/24.

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/fin_R1_OSPF.png)<br>Kuvio 3 R1-reitittimen OSPF konfiguraatio<br>

Reitittimen jokaiseen rajapintaan on konfiguroitu eri aliverkot(Kuvio 4). Verkon loogisesta kuvasta voidaan tarkistaa että osoitteet ja rajapinnat täsmäävät(Kuvio 5)

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/fin_R1_rajapinnat.png)<br>Kuvio 4 FINLAND-R1 rajapinnat

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/loogiset_rajapinnat.png)<br>Kuvio 5 Loogiset rajapinnat

### 6.5	RUSSIA-R2 Konfiguraatio
Venäjän reitittimelle(RUSSIA-R2) on konfiguroitu mainostettavaksi verkot 

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/R2_OSPF.png)<br>Kuvio 6 R2-reitittimen OSPF konfiguraatio

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/R2_rajapinnat.png)<br>Kuvio 7 RUSSIA-R2 rajapinnat

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/R2_loogiset_rajapinnat.png)<br>Kuvio 8 RUSSIA-R2 Loogiset rajapinnat

### 6.6 POLAND-R3 Konfiguraatio

### 6.7	SWEDEN-R4 Konfiguraatio

### 6.8	FINLAND-ISP-R5 Konfiguraatio
FINLAND-ISP-R5 on ympäristössämme operaattori joka tarjoaa DNS, NTP, DHCP sekä HTTP palveluita.

### 6.9 DNS

### 6.10 NTP

### 6.11 Web-palvelimet

### 6.12 Tietoturva

### 6.13 Yrityksen toimipiste
Masiinan päätoimipiste sijaitsee ympäristössämme FINLAND-R1 reitittimen takana osoitteessa 62.106.4.2/24. Yrityksellä on oma palomuuri, http-palvelin sekä hissien valvontaan tarkoitettu palvelin jota verkonvalvonta seuraa(Kuvio 9)

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/looginen_masiinan_toimipiste.png)<br>Kuvio 9 Looginen kuva masiinan toimipisteestä

### 6.13.1 Palomuuri
Yrityksen palomuuriksi valittiin pfsense joka on ilmainen ja todella monipuolinen palomuuri mistä löytyy jo valmiiksi lähes kaikki tarvittava mitä palomuurilta odottaa.<br><br>
Rajapinnassa vtnet1 on masiinan kaikki työasemat aliverkossa 192.168.1.0/24 ja vtnet2 rajapinnassa on HTTP-palvelin sekä hissienvalvontapalvelin aliverkossa 192.168.2.0/24.

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/palomuurin_konsolin%C3%A4kym%C3%A4.png)<br>Kuvio 10 Palomuurin konsolinäkymä<br>

Masiinan työasemat saavat IP-osoitteensa DHCP:ltä joka jakaa osoitteet väliltä 192.168.1.1 - 192.168.1.245(Kuvio 11) DHCP kertoo myös työasemille DNS-palvelimen osoitteen joka on runkoverkossamme osoitteessa 62.106.7.2.

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/word%20document/masiina_lan_dhcp.png)<br>Kuvio 11 Masiina LAN DHCP-konfiguraatio

## 7 Viides pääluku (Johtopäätökset)
Duis a quam non neque lobortis malesuada. Praesent euismod. Donec nulla augue, venenatis scelerisque, dapibus a, consequat at, leo. P

## 8 Pohdinta
Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Maecenas porttitor congue 

## Lähteet
Lisää tähän kohtaan opinnäytetyössäsi käytetyt lähteet aakkosjärjestykseen,  kaikki samaan listaan. Käytä raportointiohjeen mukaisia merkintöjä.
Aatola, O. 2000. Yhteispalvelupisteen kehittäminen Lievestuoreella. Opinnäytetyö. Jyväskylän ammattikorkeakoulu, matkailu-, ravitsemis- ja talousala.
Hakala, J. T. 2004. Opinnäyteopas ammattikorkeakouluille. Helsinki: Gaudeamus.
Hirsjärvi, S., Remes, P. & Sajavaara, P. 2010. Tutki ja kirjoita. 15. – 16. p. Helsinki: Tammi.
X
