## Verkon palvelut

Harjoitusympäristöön rakennetaan seuraavat palvelut.
- DHCP
- DNS
- HTTP

DHCP

DHCP Palvelu toteutetaan isc-dhcp deamonilla Centos 7 virtuaalikoneella. Julkisen verkon IP-osoitteita ei jaeta DHCP:llä vaan ne annettaan stattisesti. 

DNS

DNS nimipalvelu toteutetaan bind9 palvelulla Centos 7 virtuaalikoneelle. 

## Reititys

Harjoitusverkossa on 4 reititintä joiden välinen reititys toteutetaan jollai dynaamisella reititysprotokollalla.

## IP Suunnittelu

Harjoitusverkkoon suunnitellaan vain IPV4 osoitteistus.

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

Topologia voidaan kuvat seuraavalla tavalla.

| Virtuaalikone | Määrä | Palvelut |
| -------------  | ----- | ---------| 
| Centos 7 |(3) |  DHCP, DNS, HTTP | 
| Vyos | (4) | Core routers | 
| Pfsense | (2) | Customer firewalls | 
| Lubuntu | (2) | Client 1, Client 2 | 
| Windows 7 | (1) |  = Client 3 |