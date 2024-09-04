# Kapselointi 
Tietoliikenteessä käytetään  samanaikaisesti  useita eri tiedonsiirto sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan. Oosoitteet IP-protokollaan.Usein puhutaan protokolla pinoista (protocol stack). Intyernet-liikenne perustuu TCP/IP-protokollapinoon. Pinoissa on useita eri protokollia, jotka hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata niitä sisäkkäisinä kapseleina (encapsule).

![TCP-IP-Pino](https://github.com/user-attachments/assets/9499d07c-3430-4490-897b-7d17122149a4)

Edellisessä kuvassa näkyy  TCP/IP-protokollapinon rakenne. Ylin kerros on ns. sovelluskerros jossa toimivat palveluohjelmistöjen protokollat, kuten web:n **http** (HyperText Transfer Protocol) ja **https** (Secure HyperText Transfer Protocol). Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaan muuten kuin palomuurisääntöjen yhteydessäö. 

Kuljetuskerooksen toimii kaksi protokollaa: **TCP (Transmission Control Protocol)** ja **UDP (User Datagram, Protocol)** Niiden tehtävänä on pilkkoa asiakkaan ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin (protocol data unit) eli ns. paketteihin (packet). Kuljetuskerroksen tiedoista tärkein on porttinumero (port number), joka kertoo pakettia lähettävän ja vastaanotavan ohjelman.

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datasiirto-operaatioiden suorittamiseen UDP taas on suunniteltu lyhyiden viestien lähettämiseen.

Internet -kerros huolehtii reitityksestä IP-osoitteiden verkkoosan perusteella. **ICMP (internet Control Message Protocol)** mahdollistaa verkon aktiivilaitteiden ja tarvittaessa tietokoneiden asetusten muutamisen tai muutoksista ilmoittamiseen **PING-sovellus (Packet Internet Gropher)
Käyttää ICM-protokollaa. **IGMPI (iINternet Group Management Protocol** mahdollistaa ryhmäosoitteiden  ylläpidon (D-luokan osoitteet). **GRE (Generic Routing Encapsulation) Mahdolistaa erillaisten VPN-ratkaisujen ( Virtual Privat Network) toiminnan.

Kuljetus kerronksen portinumero ja IP-osoite muodostavat yhdessä ns. **soketin (socket)** joka yksilöi asiakkaan ja palvelimen välisen yhteyden.
 
Liityntäkerroksen Ethernet-protokolla tarjoaa fyysiset MAC-osoitteet lähiverkon käyttöön ja sen avulla varmistetaan, että vastaan otetu datapaketit ovat ehjiä. 

![Kapselointi piirros](https://github.com/user-attachments/assets/d087eecb-67db-49a8-8ef1-789f5d2f1051)

Kuvassa näkyy kapselointi periaate. Ethernet-kehys kuljettaa sisälläänm IP-pakettia, jonka sisällä on TVP-paketti,joinka sisällä taas on sovelluksen protogolla, esim. http tai https. Jokainen kerros lisää dataan omat  **Otsakkeensa (header)** TCP porttinumeron, IP-osoitteen ja verkkokortti MAC-osoitteen. Terminä kapselointi takoittaa sitä että , verkkokortti tutkii vain MAC-osoitteita, eikä ota kantaa IP-osoitteeseen tai portti numeroihin. Tietokoneen tai aktiivilaitteen reititys tutkii vain IP-osoitteita jne.