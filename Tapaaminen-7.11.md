Paikalla: Kaikki

## Red Team kampanjan määrittely
Ideoita:
* Skannaus
* Hissin ARP-spoofaus, hissin dataa haltuun
* Masiinan toimipisteen skannaus
* Tvitter tili kirjoittaa, että jännää dataa liikkuu hisseistä
* Hissipalvelimen dossaus, ettei data kulje Valvomoon asti
* Rogue laitteen kytkeminen yrityksen sisäverkkoon

## Miten blue tiimi vastaa
Ideoita:
* Ei huomaa skannausta
* ARP-spooffauksesta ilmoitetaan tvitteriin, että hissien dataa vuotaa.
* Blue tiimin pitäisi huomata itse, jos ei niin laitetaan tvitteriin kuva huppupäisestä hakkerista ja "@masiina"

## Syötteet

Dokumenttiin lisätty tapahtuma aikataulu, jossa on valkosen, punasen ja sinisen tiimin toiminnot ja odotetut reaktiot/tavoitteet
### Venäjän verkon hissin skannaus

Verkkoskannaus on ensimmäinen vaihe, kun yritetään etsiä mahdollisia hyökkäyksen kohteita. Route komennolla voidaan nähdä, että kaikki paketit hyökkääjältä menevät verkkoon 194.154.65.0. Voimme aloittaa skannaamisen tästä verkosta.

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/screenshots/Skannaus.png)

Ensimmäinen yksinkertainen skannaus voidaan suorittaa netdiscover työkalulla, joka löytyy Kali Linuxista valmiiksi asennettuna.

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/screenshots/Skannaus2.png)

Samasta verkosta löytyi kaksi hostia, joista toinen on yhdyskäytävä hyökkääjälle. Voimme nyt suorittaa tarkempia skannauksia koneelle, jonka IP-osoite on 194.154.65.11.

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/screenshots/Skannaus3.png)

Nmap työkalulla voimme skannata kohteesta avonaisia portteja, käyttöjärjestelmää, sekä palveluita joita kohde mahdollisesti tarjoaa. Skannauksen tulosteesta voimme nähdä että käyttöjärjestelmänä on Linux ja avoimia portteja on 22/tcp jossa on koneen SSH-palvelu.

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/screenshots/Skannaus4.png)

### ARP-spoof

![](https://github.com/MasiinaCyberExercise/Masiina/blob/master/screenshots/ARPSpoof.png?raw=true)
![](https://raw.githubusercontent.com/MasiinaCyberExercise/Masiina/master/screenshots/ARPSpoof2.png)
![](https://raw.githubusercontent.com/MasiinaCyberExercise/Masiina/master/screenshots/ARPSpoof3.png)

