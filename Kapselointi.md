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

## Porttinumerot ja socketit
Soketti (socket tarkoittaa asianmukaisesti pistotulppaa. Töpselissä on kaksi nastaa. Samoin tietoliikenneyhteys muodostuu kahden IP-osoitteen ja porttinumeron perusteella. Palvelinsovelluksilla on aina tietty kiinteä portti numero. Esim. web-sovellusten http:n porttinumero 80, SQL serverin 1433. Asiakasohjelmat, kuten selain käyttää dynaamista porttinumeroa, eli jotain vapaa numeroa joka ei ole käytössä. Kun selain muodostaa yhteyden web-palvelimeen sen IP-osoitteen ja TCP-porttinumeron `80`perusteella. Samalla se ilmoittaa oman IP-osoitteeen IP-datagrammissa ja sen portin numeron, johon haluaa ladatun sivun TCP-segmentin lähettäjän porttinumeron avulla.

Portti numeroita voi tarkastella komennolla `netstat`. Se kertoo, mitä soketteja on käytössä. Palvelimen portit eli ns. kuuntelevat portit voi selvittää komennolla `netstat -a`

```shell
  CP    192.168.32.185:58223   104.22.74.206:https    ESTABLISHED
  TCP    192.168.32.185:58225   20.103.156.88:https    ESTABLISHED
  TCP    192.168.32.185:58226   20.42.73.30:https      ESTABLISHED
  TCP    192.168.32.185:58228   20.103.156.88:https    ESTABLISHED
  TCP    192.168.32.185:58230   13.107.21.239:https    FIN_WAIT_2
  TCP    192.168.32.185:58232   204.79.197.239:https   TIME_WAIT
  TCP    192.168.32.185:58233   204.79.197.239:https   TIME_WAIT
  TCP    192.168.32.185:58243   13.107.21.239:https    TIME_WAIT
  TCP    192.168.192.1:139      DESKTOP-IEB369K:0      LISTENING
  TCP    192.168.196.1:139      DESKTOP-IEB369K:0      LISTENING
  TCP    192.168.222.1:139      DESKTOP-IEB369K:0      LISTENING
  TCP    [::]:135               DESKTOP-IEB369K:0      LISTENING
  TCP    [::]:445               DESKTOP-IEB369K:0      LISTENING
  TCP    [::]:7680              DESKTOP-IEB369K:0      LISTENING
  TCP    [::]:49664             DESKTOP-IEB369K:0      LISTENING
  TCP    [::]:49665             DESKTOP-IEB369K:0      LISTENING
  TCP 
```
Jos tilana on `ESTALISHED` koneesta on aktiivinen yhteys toiseen koneeseen. `TIME_WAIT`- tila kertoo , että yhteyttä ollaan lopettamassa, mutta odotetaan vielä mahdollisesti  puuttuvia paketteja. `CLOSE_WAIT`-tilassa on yhteyden aloittaja on ilmoittanut katkaisevan yhteyden, mutta odottaa toisen pään ilmoittavan myös yheyden katkaisemisesta.`LISTENING` kertoo, että koneessa on palvelin sovellus, joika käyttää porttia ja ottaa vastaan yhteyksiä ulkopuolelta.

![socketit](https://github.com/user-attachments/assets/759587f9-66f6-4cdb-9ec1-06cded365a35)

työaseman täytyy tietää palvelimen IP-osoite ja palvelinohjelman käyttämä kuljetusprotokolla  (TCP tai UPD) ja porttinumero. Ensimmäisen viestin yhteydessä palvelin saa tietää, mihin porttiin ja IP-Osoitteeseen työasemalle vastataan (return socket). Tyä aseman portit ovat **Dynaamisia**,  joka tarkoittaa sitä , että portiksi valitaan jokin yli 1024 oleva portti, joka ei ole muussa käytössä sillä hetkellä. Käytännössä numerot ovat Windows-koneissa yli 10000. Socketit esitetään usein muodossa _IP-osoite_ `:`porttinumero.

# Osoitteenkääntöpalvelu
edellisessä kuvassa työasemat käytävät intranet-osoitteita, joissa ei voi todellisuudessa käydä suoraan internet-liikennettä. Työaseman IP-osoite pitää vaihtaa julkiseksi IP-osoitteksi ennen reititystä internettiin. IPV4-toteutuksissa tämä tehdään  yleensä reitittimeen asennetun NAT_palvelimen (Network Address Translation) avulla.
Alkuperäinen NAT toimii siten, että organisaatiolla on esim. 100 kpl julkisia osoitteita, jotka annetaan koneille silloin, kun en liikennöivät interrnettiin. Nykyisin kuitenkin käytettään  NAPT (Network Address and Port Translation), joss kaikki sisäverkon koneet käyttävät internet-liikenteessä  rteitittimen julkisia IP-osoitteita ja muutettua porttinumeroa. Tästä saatetaan käyttää myös lyhennettä PAT (Port Address Translation). Arkikielessä terminä on yleensä pelkkä NAT.

![Natti](https://github.com/user-attachments/assets/51dc10f9-90f9-4e71-aed1-5c07d1de44a4)

Kuvassa NAPT-palvelu luo uudet soketit paluupaketteja varten. Niissä vastaanottajana on  reititin-NAPT-palvelimen julkinen IP-osoite ja jokainen yhetys saa uuden porttinumeron, esim. 10 000 eteenpäin. Yhteyksien ylläpito perustuu yksinkertaiseen taulukkoon:

| Alkuperäinen Lähettäjä | Alkuperäinen vastaanottaja | Muutettu lähettäjä | Muutettu vastaanottaja |
|---|---|---|---|
192.168.253.100 : 32101 | 135.181.140.230 : 447 | 83.138.183.2 : 10001| 135.181.140.230 : 447
192.168.253.150 : 12550 | 135.181.140.230 : 447 | 83.138.183.2 : 10002 |135.181.140.230 : 447
