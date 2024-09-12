# TCP/IP-verkot
Nykyisin lähes kaikki tietoverkot toimivat **TCP/IP**-protokollan varassa. Se on lyhenne sanoista **Transmission Control / Internet Protokol** Liikenne internetissä liikkuu IP-Osoitteiden perusteella. Käyttäjät eivät kuitenkaan kirjoita osoitteita suoraan, vaan käyttävät koneiden nimiä. Ylensä nim selviää hakukonetta käyttämällä, kuten Googlea tai bingiä käytämällä. **DNS-palvelu (Domain Name service)** vaihtaa nimen sitä vastaavaksi IP-osoiteeksi. 

## IP-osoitteet 
Nykyään käytetään rinnan kahta erillaista IP-osoitejärjestelmää **IPv6** ja **IPv4** Ipv6 on uudempi standardi, jossa osoitteen pituus 128 bittiä, josta 48 bittiä on koneen varkkokortin osoitteita. Pää osin järjestelmistä kuitenkin käyttää edelleen vanhaa 32 bittistä IPv4 standardia. Siinä Ip-osoite on ns. looginen osoite, jonka käyttäjä tai koneen asentaja määrittelee koneelle. Sen lisäksi määritellään ns. **verkkopeite** eli **maski**, joka kertoo, mitkä bitit osoitteesta kuuluvat verkon osoitteesee Ja mitkä ovat konen osoitetta verkon sisällä, Lisäksi tarvitaan vielä erillinen fyysinen osoite, jota kutsutaan **MAC-osoitteeksi** (Media Access Control). 

## Luokan A253/103 koneen asetukset
`ipconfig /all` -komennolla  koneen asetukset
```Shell
Windows IP Configuration

   Host Name . . . . . . . . . . . . : a253-03
   Primary Dns Suffix  . . . . . . . : starasoft.intra
   Node Type . . . . . . . . . . . . : Hybrid
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No
   DNS Suffix Search List. . . . . . : starasoft.intra

Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . : starasoft.intra
   Description . . . . . . . . . . . : Intel(R) Ethernet Connection (7) I219-LM
   Physical Address. . . . . . . . . : 84-A9-3E-8C-24-C1
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::df6:b6cc:6510:497b%10(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.253.103(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Sunday, 18 August 2024 23.31.28
   Lease Expires . . . . . . . . . . : Thursday, 29 August 2024 10.14.20
   Default Gateway . . . . . . . . . : 192.168.253.1
   DHCP Server . . . . . . . . . . . : 10.66.0.2
   DHCPv6 IAID . . . . . . . . . . . : 109357374
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-2D-E1-39-4F-84-A9-3E-8C-24-C1
   DNS Servers . . . . . . . . . . . : 10.66.0.2
                                       10.66.0.3
   NetBIOS over Tcpip. . . . . . . . : Enabled
```
Näiden tietojen perusteella saadaan piirrettyjä kaaviokuvia luokan verkosta:
![Luokan verkko](https://github.com/user-attachments/assets/55bcb5fc-6298-4995-8d7e-b7d3b54731ef)

## IPv4-osoitteet 
IPv4 osoiteissa on 32 bittiä. Osoite koostuu koneosasta (host) ja verkko-osasta (network). Teoriasssa verkko-osassa voi olla 1-31 bittiä, mutta käytännössä raja yleensä vedetään 8 bitin välein, jolloin puhutaan **luokallisista** (class based) osoitteista. Reitittimistä ja operaattoreiden asiaksverkoissa käytetään yleensä **luokattomia** (Classless Inter Domai Routing, CIDR) osoitteita, jossa maski määritellään tarpeen mukaan.

### Luokalliset IP-osoitteet
| Luokka | Bittimaski | Desimaalimaski | Osoitealue | Osoitteita / verkko |
|---|---|---|---|---|
A | /8 | 255.0.0.0 | 0.0.0.0 - 127.255.255.255 | 16milj
B | /16 | 255.255.0.0 | 128.0.0.0 - 191.255.255.255 | 65 536
C | /24 | 255.255.255.0 | 192.0.0.0 -223.255.255.255 | 256

Näiden lisäksi on myös D- ja E ne ei kuitenkaan ota kantaa verkkobittien määrään. D-luokka on ryhmäosoitteita varten (multicast group). Osoitteen alkuosa  (ensimmäinen okteti) on välillä 224 - 239. E-luokka  (Experimental) johon loput osoitteet kuuluvat, tarkoitettu tilapäisen käyttöön, kun kehitetään uusia protokollia.

### Luokattomat soitteet 
Luokallisia osoitteita käyttettäessä kone määrät ovat joko liian suuria tai liian pieniä. Suuret osoitesarjat (a- ja b- luokat) Voidaan jakaa peinempiin osiin, jolloin puhutaan aliverkottamisesta (subnetting) tai pieniä osoitesarjoja voi yhdistää suuremmaksi verkoksi yliverkottamalla (supernetting)

Esimerkiksi jaetaan A-luokka kahdeksi n. 8 miljoonan koneen verkoksi

Alkuperäinen A-luokka `10.0.0.0/8`16 milj. koneta. Desimaalimaski on 255.0.0.0 (255 on binääärilukuna 11111111 eli 8kpl 1-bittejä)

Jaetaan  verko kahtia lisäämällä maskiin 1 bitti `10.0.0.0./9` ja uusi desimaalimaski on255.128.0.0

`11111111 00000000 00000000 00000000`on 8 bitin maski ja desimaliesityksenä `255.0.0.0`
`11111111 10000000 00000000 00000000`on 9 bitin maski ja se desimaalimaskina `288.128.0.0`

> :bulb: Oktetti (octet)tarkoittaa 8 bitin ryhmää. Tietoliikenteessä ei käytetä termiä tavu, koska tavu voi olla  myös lyhyempi tai pidempi. Oktetti jossa kaikki bitit ovat 1-bittejä on desimaalilukuina 255. Jos kaikki bitit ovat 0:a desimaaliarvo on 0.

| Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
2:n potenssi | 2<sup>7</sup> | 2<sup>6</sup> | 2<sup>5</sup> | 2<sup>4</sup> | 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup>
Desimaaliluku | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1
Bittikuviop | 1 | 0 | 0 | 1 | 0 | 0| 0 | 1 |
Tulo | 128 | 0 | 0 | 16 | 0 | 0 | 0 | 1 | 

Tämän jälkeen tulot lasketaan yhteen `128 + 16 + 1 = 145`

Peitteessä 1-bittien ketjun pitää olla katkeamaton. Jos siinä on  0-bittejä 1-bittien välissä, peite on virheellinen. Viimeinen oktetti ei koskaan voi olla pariton. eli ensimmäinen 0:n jälkeen saa tulla vain 0-bittejä.

| Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
2:n potenssi | 2<sup>7</sup> | 2<sup>6</sup> | 2<sup>5</sup> | 2<sup>4</sup> | 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup>
Peitteen arvo | 128 | 0 | 0 | 16 | 0 | 0 | 0 | 1 | 
Bittimaski | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 

Sallitut oktetit ovat:
* 128
* 192
* 224
* 240
* 248
* 252

Lisäksi muissa kuin viimeisessä oktektissa voi kayttää 254 ja 255 arvoja.

### laitemäärän mitoutus
Konebittien määrä ratkaisee kunka monta laitetta verkoon mahtuu. Jos verkkobitejä on 8 (A-luokka) koneosoitteelle jää 24 bittiä: Osoitteella on silloin 2<sup>24</sup> kpl. Tässä tapauksessa n. 16 miljoonaa. Koneita voi kuitenkion olla vain 2<sup>24</sup> - 2kpl, koska itse verkolle varataan osoite. Toinen osoite tarvitaan, kun halutaan lähettää sama viesti verkon kaikille koneille.

####Verkon osoite
Verkon nosoitteessa kaikki koneosan bitit ovat 0-bittejä. esim. luokan verkon osite on ´192.168.253.0/24`Viimeinen oktetti on binääri lukuna `00000000` ja desimaalilukuna 0.

#### Levitys osoite
Kaikille koneille osoitetut viestit lähetetään IP-osoitteeseen, jonka kaikki bitit ovat 1-bittejä. Luokan verkossa se on `192.168.253.255/24`, jos viimeinen  oktetti on binäärimuodossa `11111111`ja desimaaliossassa 255. Tästä osoitteesta käytetään yleisesti  nimitystä **broadcast-osoite**. Täsmällinen termi olisi suunnattu levitysosoite (directed broadcast). Tämän lisäksi puhutaan ylesilevitysositteesta (broadcast address), jonka avulla lähetetään viesti kaikien verkkojen kaikille koneille. Osoite on silloin `255.255.255.255`. Tällä osoitteella varustettua liikennettä ei saa päästää oman organisaation ulkopuolelle.

Esimerkkejä seuraavassa taulukossa:
| Ip-osoite | Verkon osoite | Suunnattu levitysosoite |
|---|---|---|
10.66.0.62/16 | 10.66.0.0 | 10.66.255.255
172.18.64.1/16 | 172.18.0.0 | 172.18.255.255
192.168.253.100/24 | 192.168.253.0 | 192.168.253.255
83.38.132.1/30 | 83.38.132.0 | 83.38.132.3

Taulukon ensimmäisessä esimerkisä verkko- ja koneosan raja menee okteteittain. Viimeisessä on tehty maksimaalinen aliverkotus. Koneosaan jää anoastaan 2 bittiä.

* `00`verkko-osoite, 0 desimaalilukuna
* `01`koneosoite, 1 desimaalilukuna
* `10`koneosoite, 2 desimaalilukuna
* `11`suunnattu levitysosoite, 3 desimaaalilukuna

![Kotiverkko](https://github.com/user-attachments/assets/d860776d-c91d-4b21-bb7f-31ea20a7a880)

### Yliverkotus
Yliverkotuksessa (supernetting) yhdistetään peräkkäisiä osoitesarjoja toisiinsa. Yleensä tätä tehdään c-luokkien ositeella. esim. käytössä on 192.168. -alkuisia luokkia.

192.168.0.0/24 ja 192.168.1.0/24 voidaan yhdistää toisiinsa pienentämälä maski 23 bittiin. Tällöin syntyy uusi verkko 192.168.0.0/23, jonka verkko-osoite on 192.168.0.0 ja levitysosoite 192.168.1.255. Tällöin saadaa aikaiseksi n. 500 koneen verkko. Jos bittimäärä maskissa pinennetään 22:en saadan yhdistettyä 4 peräkkäistä verkkoa yhdeksi 1000 koneen verkoksi. 192.168.0.0, 192.168.1,0, 192.168.2.0 ja 192.168.3.0 osoitesarjat voidaan yhdistää keskenään, jolloin sadaan verkko 192.168.0.0/22, jonka verkko-osoite on 192.168.3.255.

> :warning: Yhdistäminen pitä aloittaa alusta eli esim. verkosta 192.168.0.0 Esim. verkkojen 192.168.1.0 ja 192.168.2.2 yhdistäminen ei ole mahdollista. Suuremman osoitesarjan jakaminen oienempiin verkkoihin on paljon helpompaa. Yliverkotuksessa kannattaa käyttää verkkolaskinta, koska se estää väärien verkkojen yhdistämiset. 

## Julkiset ja yksityiset osoitteet
internetissä tapahtuvassa liikenteessä IP-osoite on osoitettava ja rekisteröitävä organisaatiolle. Julkisesti näkyville palvelimille ja organisaation internettiin yhdistävällä reitittimellä pitää olla tälläinen **julkinen (public)** osoite. Organisaation sisäisissä verkossa sen sijaan käytetään **yksityisiä (private)** osoitteita, joita kukaan ei omista. Nämä osoitteet muutetaan internettiin suuntautuvassa liikenteessä julkisiksi osoitteeksi **osoitteenkääntöpalvelun (NAT, Network Address Tarnslation)** avulla. Yksityisiä osoitteita kutsutaan myös **intranet** osoitteiksi. Käytettävissä olevat yksityisosoitteet ilmenevät seuraaavasta taulukosta:

| Luokka | Sarjat |
|---|---|
A | 10.0.0.0/8
B | 172.16.0.0/16 - 172.31.0.0/16
C | 192.168.0.0/24 - 192.168.255.0/24

# Looginen ja fyysinen osoite
Kun tietokone haluaa lähettää dataa toiselle tietokoneelle, se selvittää ensin ovatko  IP- ositteet samassa verkossa vain erissä verkossa.

## Lähettäjä ja vastaanottaja samassa verkossa
1. Verrrataan pmaa IP-osoitetta `192.168.253.100`ja maskia `255.255.255.0` toisen koneen IP-osoitteeseen `192.168.253.110`ja _omaan_ maskiin
2. Jos tuloksena on sama verkko-osa,`192.168.253.0` ollaan samassa verkossa, jolloin lähetäminen onnistuu suoraan.
3. Selvitetään **ARP-kyselyllä**, mikä on vastaanottavan koneen fyysinen osoite.
4. Lähetetään viesti saatuun fyysiseen osoitteeseen `84-a9-3e-8c-24-70`

![ARP kysely](https://github.com/user-attachments/assets/ad47ca26-7c9b-4452-bbba-2d5b616fa057)

## Lähettää ja vastaja eri verkoissa
1. Verrrataan pmaa IP-osoitetta `192.168.253.110`ja maskin`255.255.255.0` toisen koneen IP-osoitteeseen ` ja _omaan_ maskiin
2. Jos tulos ei ole sama, vastaanottaja on toisessa verkossa ja paketti piotää lähettää lähimmälle reitittimelle eli ns. oletusyhdyskäytävälle.
3. Katsotaan omista setuksista, mikä on tämän reitittimen IP-osoite.
4. Kysytään ARP-kyselyllä reitittimen fyysinen osoite.
5. lähetetetään paketti reitittimen limoittaam fyysiseen osoitteeseen

ARP-kyselyiden vastauksenb tallenettaan tietokoneen ARP-välimuistiin (ARP Cache). Windows koneissa tieto pidetään välimuistissa 4 minuuttia. Aktiivilaitteiden ARP-välimuistista yleensä puoli tuntia.
Arp-välinuistin sisällön saa näkyviin komennolla `arp -a`

```shell
C:\Users\tammikim>arp -a

Interface: 192.168.253.103 --- 0xa
  Internet Address      Physical Address      Type
  192.168.253.1         c8-cb-b8-de-6b-00     dynamic
  192.168.253.100       9c-7b-ef-43-c9-13     dynamic
  192.168.253.101       84-a9-3e-8c-21-1b     dynamic
  192.168.253.102       84-a9-3e-8c-24-89     dynamic
  192.168.253.104       84-a9-3e-8c-24-92     dynamic
  192.168.253.105       84-a9-3e-8c-24-9b     dynamic
  192.168.253.106       84-a9-3e-8c-21-16     dynamic
  192.168.253.107       84-a9-3e-8c-24-40     dynamic
  192.168.253.108       84-a9-3e-8c-24-26     dynamic
  192.168.253.109       84-a9-3e-8c-1f-61     dynamic
  192.168.253.110       84-a9-3e-8c-24-70     dynamic
  192.168.253.111       84-a9-3e-8c-24-95     dynamic
  192.168.253.113       84-a9-3e-8c-1f-9e     dynamic
  192.168.253.114       84-a9-3e-8c-24-8c     dynamic
  192.168.253.115       84-a9-3e-8c-24-94     dynamic
  192.168.253.117       84-a9-3e-8c-21-1a     dynamic
  192.168.253.118       84-a9-3e-8c-24-63     dynamic
  192.168.253.119       84-a9-3e-8c-24-42     dynamic
  192.168.253.120       84-a9-3e-8c-1e-2a     dynamic
  192.168.253.255       ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
```
`ff-ff-ff-ff-ff-ff`  MAC-osoitteessa kaikki 48 bittiä ovat 1-bittejä. Tämä merkintä tarkoitttaa kaikkia koneita. Sitä käytetään lähetäessä levitys viestejä (broadcast). MAC-osoitteisssa käytetään heksadesimaalinumeroita. 8 1-bittiä on heksadesimaalimuodossa `ff`.

| Binääriluku | Desimaaliluku | Heksadesimaaliluku | 
|---|---|---| 
`00000000` | 0 | 0
`00000001` | 1 | 1
`00000010` | 2 | 2
`00000011`| 3 | 3
`00001010` | 10 | A
`00001011` |  11 | B
`00001100`| 12 | C
`00001111` | 15 | F 
`00011111`| 31 | 1F
`00101111`| 47 | 2F
`11110000`| 240 | F0
`11111111`| 255 | FF

> :bulb: Lukujärjestelmät mahdollistavat bittikuvioiden esittämisen lyhyemmässä muodosssa. Binääriluvut kantaluku 2, numerot 1 ja 0. Desimaaliluvut kanta luku 10, numerot 0-9, heksadesimaalikuluvut kantaluku 16, numerot16, numerot 0 - F. 0101 <sub>b</sub> desimalilukuna on 2<sup>0</sup> + 2<sup>2</sup> = 5. Kymmenjärjestelmällä lasketaan aivan samalla tavalla esim luku 123 on 3 x 10<sup>0</sup> + 1 x 10<sup>2</sup> eli 3 + 20 + 100. 10<sup>x</sup> on desimaalilukuna 0 x 16<sup>0</sup> + 1 x 16<sup>1</sup> = 16. 3C<sup>x</sup> -> 12 x 16<sup>1</sup>  + 3 x 16<sup>1</sup> = 12 + 48 = 60

### MAC-osoite 
Mac-osoite (Media Access Control) On Ethernet- ja langattomien verkkojen 48 bitin mittainen fyysinen osoite. 24 ensimmäistä bittiä kertovat verkkokortin valmistjan ja loput ovat kortin juoksevaa sarjanumeroa. Lähiverkossa ei saa olla kahta samaa MAC-osoitetta käyttävää laitetta!