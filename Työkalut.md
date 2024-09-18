# Verkonvianhaku

Työkalua käytetään testipakettien lähettämiseen. Kun yhteyttä halutaan testata, ohjelma lähettää ICMP Echo Request -viestinä testipaketin vastaanottajalle. Vastaanottaja läheettää (jos haluaa) paketin takaisin ICMP Echo Reply -viestinä. Komennolla voi selvittää nopeasti toimivatko IP-verkon peruspalvelut.

ping www.raseko.fi selvittää saadaanko DNS-palvelusta tieto koneen IP-osoitteesta. Jos saadaan IP-osoite, DNS-palvelin toimii. Tarvittaessa selvitetään, onko IP-osoite oikein käyttämällä NSLOOKUP-komentoa. ping 10.66.0.2selvittää muodostuuko yhteys tiettyyn IP-osoitteeseen. Pääsääntönä palomuureissa on se, että palvelimet vastaavat ICMP Echo -viesteihin ja työasemat eivät.

ping /? näyttää komennon syntaksin ja käytettävissä olevat parametrit.

```
C:\Users\skibi>ping /?

Usage: ping [-t] [-a] [-n count] [-l size] [-f] [-i TTL] [-v TOS]
            [-r count] [-s count] [[-j host-list] | [-k host-list]]
            [-w timeout] [-R] [-S srcaddr] [-c compartment] [-p]
            [-4] [-6] target_name

Options:
    -t             Ping the specified host until stopped.
                   To see statistics and continue - type Control-Break;
                   To stop - type Control-C.
    -a             Resolve addresses to hostnames.
    -n count       Number of echo requests to send.
    -l size        Send buffer size.
    -f             Set Don't Fragment flag in packet (IPv4-only).
    -i TTL         Time To Live.
    -v TOS         Type Of Service (IPv4-only. This setting has been deprecated
                   and has no effect on the type of service field in the IP
                   Header).
    -r count       Record route for count hops (IPv4-only).
    -s count       Timestamp for count hops (IPv4-only).
    -j host-list   Loose source route along host-list (IPv4-only).
    -k host-list   Strict source route along host-list (IPv4-only).
    -w timeout     Timeout in milliseconds to wait for each reply.
    -R             Use routing header to test reverse route also (IPv6-only).
                   Per RFC 5095 the use of this routing header has been
                   deprecated. Some systems may drop echo requests if
                   this header is used.
    -S srcaddr     Source address to use.
    -c compartment Routing compartment identifier.
    -p             Ping a Hyper-V Network Virtualization provider address.
    -4             Force using IPv4.
    -6             Force using IPv6.
```
Hakasulut `[ ]` tarkoittavat valinnaista (optional) parametria.

# NSLOOKUP
Työkalu on tarkoitettu nimenselvitysongelmien hakemiseen. Komennolla on suora ja interaktiivinen tila.`nslookup` `www.raseko.fi` selvittää oletusnimipalvelimelta, mitä IP-osoitteita kohdejärjestelmä käyttää. `nslookup` käynnistää interaktiivisen tilan, jossa voi kysyä useamman koneen tietoja tai hakea muita kuin osoitetietueita DNS-palvelimelta. Interaktiivisesta tilasta poistutaan `exit`-komennolla.

Komennon ohjeen saa näkyville interaktiivisessa tilassa komennolla `help`. Ohjeen alku näyttää seuraavalta:

`nslookup www.raseko.fi 8.8.8.8` komennolla kysytään rasekon web-palvelimen tietoja Googlen DNS-palvelimelta `8.8.8.8`.
![image](https://github.com/user-attachments/assets/c42679f4-b933-40f2-b97d-fdab3fc273ab)

Koneen asetuksissa on määritelty käytettävissä olevat DNS-palvelimet. Yleensä ne ovat AD-integroidut oman siväverkon / DNS-palvelimet. Niiden tehtävänä on vastata oman organisaation koneita koskeviin kyselyihin. Jos kysytään ulkopuolisten (internetissä olevien) koneiden osoitteita, kysely ohjataan oman operaattorin DNS-palvelimille. Niiden välimuistista tieto löytyy suurella todennäköisyydellä. Jos tietoa ei saada kysytään osoitetta juuritason palvelimilta.
