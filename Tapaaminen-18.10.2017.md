Konffataan

| Ukko | Tehtävä | Tila |
| ---- | ------- | ---- |
| Ville | Reititys+Testaus | Kesken, Kesken |
| Joni | NTP+Mailservu | :clap:, Kesken |
| Niko T | HTTP+Wordpress | :clap: :clap: |
| Mikael | DNS+Html+Hissien testaus | :clap:, Kesken, :clap: |


## NTP

Servun IP 62.106.8.2

CentOS 7 koneelle asennettiin ntp paketti, ja /etc/ntp.conf tiedostoa muokattiin vastaavasti: 

Restrictillä sallitaan kaikki topologiassa näkyvät verkot
![conf1](https://github.com/MasiinaCyberExercise/Masiina/blob/master/screenshots/NTP_conf1.PNG?raw=true)

Aika haetaan centossin NTP-poolista, ja paikallista kelloa käytetään backuppina, jos nettiyhteyttä ei ole

![conf2](https://github.com/MasiinaCyberExercise/Masiina/blob/master/screenshots/NTP_conf2.PNG?raw=true)

## Hissien toiminta
Hissi scripti toimii, hissit lähettävät dataa serverille ja serveri vastaanottaa sekä näyttää vastaanotetun datan.
![hissi](https://github.com/MasiinaCyberExercise/Masiina/blob/master/screenshots/hissien%20testaus.PNG)