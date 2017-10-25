Kokouspöytäkirja<br><br>
Paikalla:<br>
**Mikael Romanov** (Projektipäällikkö)(Sihteeri)<br>
**Joni Korpihalkola**<br>
**Niko Tamminen**<br>
**Ville Pulkkinen**<br>

| Ukko | Tehtävä | Tila | Kesto | Yhteensä |
| ---- | :-------: | :----: | :---: | :---: |
| Ville | Reititys<br>Testaus | Kesken<br>Kesken | 5h<br>??? | 5h |
| Joni | NTP<br>Mailservu | 🌮<br>Kesken | 4h<br>??? | 4h |
| Niko T | HTTP<br>Wordpress | 🌮<br>🌮 | 1.5h<br>1.5h | 3h |
| Mikael | DNS<br>HTML<br>Hissien testaus | 🌮<br>Kesken<br>🌮  | 3h<br>30min<br>30min | 4h |
| Niko P | BlueTeam<br>tietoturvakontrollit | Kesken | ??? | ??? |
| Joonas | BlueTeam<br>tietoturvakontrollit | Kesken | ??? | ??? |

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

[VYOS Reitittimien konffit](https://github.com/MasiinaCyberExercise/Masiina/blob/master/vyos_konffit.txt)