## Verkon palvelut

Harjoitusympäristöön rakennetaan seuraavat palvelut CentOS 7 virtuaalikoneeseen.
- DHCP
- DNS
- HTTP
- NTP
- Email
- Tiedostonjakelu
- XPKI

## TOPOLOGIA
Kuva on todella karkea mutta siinä on peruskomponentit
Hissejä on 8 kappaletta eri puolilla verkkoa. Ajatuksena olisi että joka maassa oli muutama hissi jotka olisivat suoraan julkisessa verkossa kiinni. Masiinan toimipisteellä on SNMP/HVP(Hissien valvonta palvelin) sekä Työpiste valvojalle/työntekijälle. 

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/verkonlooginenkuva.PNG)

### DHCP

DHCP Palvelu toteutetaan isc-dhcp deamonilla Centos 7 virtuaalikoneella. Julkisen verkon IP-osoitteita ei jaeta DHCP:llä vaan ne annettaan stattisesti. [Asennusohje](https://www.centos.org/docs/5/html/Deployment_Guide-en-US/s1-dhcp-configuring-server.html)

### DNS

DNS nimipalvelu toteutetaan bind9 palvelulla Centos 7 virtuaalikoneelle. [Asennusohje](https://www.digitalocean.com/community/tutorials/how-to-configure-bind-as-a-private-network-dns-server-on-centos-7)

### HTTP

HTTP palvelu toteutetaan apachella, yritykselle luodaan pienet kotisivut.

###  NTP

CentOS:n voi asentaa myös aikapalvelun paketin NTP, jolla toteutetaan tietokoneen kellojen synkronointi. [Asennusohje](http://www.thegeekstuff.com/2014/06/linux-ntp-server-client/)

### Email palvelu

Emailin voi toteuttaa vaikka [Apache Jamesilla](http://james.apache.org/)

### Tiedostonjakelu palvelu

Tiedoston jakamine toteutetaan asentamalla [Samba](https://www.unixmen.com/install-configure-samba-server-centos-7/)

## Reititys

Harjoitusverkossa on 5 reititintä joiden välinen reititys toteutetaan jollai dynaamisella reititysprotokollalla.
Reititys tehdään 5 vyos reitittimen väliin.

## IP Suunnittelu

Harjoitusverkkoon suunnitellaan vain IPV4 osoitteistus. IP osoitteet otetaan 4 eri maasta jotka ovat kuvattuna topologiassamme. Alla IP-alueet eri maista mitkä valitsimme. 
- Suomi 62.106.4.0 - 62.106.15.255
- Ruotsi 213.142.5.140 - 213.142.5.255
- Venäjä 194.154.64.0 - 194.154.70.255
- Puola 212.75.109.0 - 212.75.110.255

Alustava IP-suunnitelma runkoverkkoon ja asiakas reunoille.
![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/ips.PNG)

## Virtuaalikoneet

Harjoitusympäristössä valmiita Templateja on useista eri kääyttöjärjestelmistä.
- VYOS
- Debian
- PFSENSE
- Lubuntu
- Ubuntu 
- Windows 7 
- Centos 7

## Topologia

Topologia voidaan kuvata seuraavalla tavalla.

| Virtuaalikone | Määrä | Palvelut |
| -------------  | ----- | ---------| 
| Centos 7 | 4|  DHCP, DNS, HTTP | 
| Vyos | 5 | Core routers | 
| Pfsense | 1 | Customer firewalls | 
| Lubuntu | 12  | Client 1, Client 2 | 
| Ubuntu | 1 | Slack Channel |
| Kali | 2 | Hacker group |

## Rautaresurssit


| Käyttöjärjestelmä | Muistivaatimus MB | HDD Vaatimus MB | Määrä | Yhteensä RAM |
|-------------------|----------------|--------------|-------------|----------| 
| Centos 7 | 1024 | 4 GB | 4 | 4096 |
| Lubuntu | 1024 | 4 GB | 12 | 12288 |
| Ubuntu | 1024
| PFsense | 1024 | 4 GB | 1 | 1024 |
| Vyos | 1024 | 4 GB | 5 | 5120 |
| Kali | 2048 | 4 GB | 2 | 4096 |
| | | 96 GB | 24 | 26 GB |

Vyos reititin 5 Kpl 
- muistivaatimus 256MB

Lubuntu työpöytä 4 Kpl
- muistivaatimus 512MB

Hissit Lubuntu 8 Kpl
- muistivaatimus 128MB

Palomuuri Pfsense 1 Kpl
- muistivaatimus 512MB
- 2GB

Slack Ubuntu 1 Kpl
- muistivaatimus 1024

Hyökkääjät Kali 2 Kpl
- muistivaatimus 2048

Centos 7 Julkiset palvelut DNS/DHCP/HTTP/NTP + Masiina HTTP + Masiina SNMP 6Kpl
- muistivaatimus 512MB 


