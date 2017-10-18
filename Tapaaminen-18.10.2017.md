Konffataan

| Ukko | Tehtävä | Tila | Kesto |
| ---- | :-------: | :----: | :---: |
| Ville | <ul><li>Reititys<br>Testaus</li></ul> | Kesken<br>Kesken | 5h |
| Joni | <ul><li>NTP<br>Mailservu</li></ul> | 🌮<br>Kesken | 4h |
| Niko T | <ul><li>HTTP<br>Wordpress</li></ul> | 🌮<br>🌮 | 3h |
| Mikael | <ul><li>DNS<br>HTML<br>Hissien testaus</li></ul> | 🌮<br>Kesken<br>🌮  | 4h |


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