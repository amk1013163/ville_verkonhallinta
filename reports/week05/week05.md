# VERKONHALLINTA TEHTÄVÄ 5 -- DOKUMENTAATIO



# 1. JOHDANTO

Tietoturva on tärkeä osa verkonhallintaa. Verkkoliikenteen analysoinnilla voidaan havaita epäilyttävää toimintaa, kuten porttiskannauksia. Lokit puolestaan auttavat selvittämään järjestelmän tapahtumia, virheitä ja mahdollisia tietoturvaongelmia.

tehtävässä tutustuin tcpdump-työkaluun, Nmap-porttiskannaukseen, Wiresharkiin ja Linux-kontin lokitietoihin.


# 2. KAAPPAUS

Verkkoliikenne kerättiin tcpdumpilla web1-kontissa. Aluksi tehtävän ohjeessa mainittua eth1-verkkoliitäntää ei löytynyt, joten tarkistin käytettävissä olevat verkkoliitännät komennolla ip -br addr. Kontissa käytössä oleva verkkoliitäntä oli eth0.

Liikenne kaapattiin seuraavalla komennolla: tcpdump -i eth0 -w /tmp/web1.pcap


tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
^C2042 packets captured
2042 packets received by filter
0 packets dropped by kernel
root@web1:/#

-------------------------------------------------------

┌──(root㉿attacker)-[/]
└─# nmap 172.20.20.4
Starting Nmap 7.99 ( https://nmap.org ) at 2026-10-21 17:38 +0000
Nmap scan report for clab-hamk-verkonhallinta-golden-web1.clab-mgmt (172.20.20.4)
Host is up (0.000011s latency).
All 1000 scanned ports on clab-hamk-verkonhallinta-golden-web1.clab-mgmt (172.20.20.4) are in ignored states.
Not shown: 1000 closed tcp ports (reset)
MAC Address: 02:42:AC:14:14:04 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 0.18 seconds

┌──(root㉿attacker)-[/]
└─#



- Kaappaus: 2042 pakettia tallennettiin, eikä ytimen mukaan paketteja pudonnut.

- Skannauksen lähde: attacker (172.20.20.6).

- Kohde: web1 (172.20.20.4).

- Testatut portit: Nmapin oletusskannauksessa 1000 TCP-porttia.

- Vastaukset: kaikki 1000 porttia ilmoitettiin suljetuiksi; palvelin vastasi TCP RST paketeilla.

Kaappaustiedosto kopioitiin web1-kontista Ubuntu ympäristön projektikansioon¨



# 3. PORTTISKANNAUS

Porttiskannaus suoritettiin attacker-kontista komennolla:

nmap 172.20.20.4

Nmap ilmoitti kohteen olevan tavoitettavissa. Kaikki 1000 tarkastettua TCP-porttia olivat suljettuja. Skannauksen tuloksessa mainittiin, että portit olivat tilassa closed ja että yhteysyrityksiin vastattiin TCP reset -vastauksilla.

tcpdump-tulosteessa näkyi attacker-kontin osoitteesta 172.20.20.6 lähetettyjä TCP SYN -paketteja web1-kontin osoitteeseen 172.20.20.4. Esimerkkejä tarkastelluista kohdeporteista olivat 3389, 587, 53, 80, 443 ja 445.

SYN-paketti ilmaisee TCP-yhteyden muodostamisen aloitusyrityksen. Kohteen RST, ACK -vastaus osoittaa, ettei kyseistä TCP-yhteyttä muodostettu. Useiden eri porttien nopea kokeileminen on tyypillinen porttiskannauksen tunnusmerkki.



# 4. WIRESHARK

Kaappaustiedosto avattiin Wiresharkissa. 

Skannauksen lähdeosoite oli 172.20.20.6, joka oli käyttämämme attacker-kontin osoite.
Kaappauksessa näkyi myös lähdeosoite 172.20.20.15, josta tuli SYN-paketteja.

Nmap skannasi kohteen 172.20.20.4 1000 tavallista TCP-porttia. Kaappauksen tulosteessa näkyi muun muassa seuraavia kohdeportteja: 3389, 587, 53, 80, 5900, 143, 25, 23, 443, 8888, 1720, 445

Palvelin lähetti RST, ACK -vastauksia. Ne tarkoittavat tässä yhteydessä, että TCP-yhteys hylättiin eikä yhteyttä muodostettu. Nmapin tuloksen mukaan kaikki 1000 tarkastettua porttia olivat suljettuja.


# 5. LOKI-ANALYYSI

Lokitietoja tutkittiin web1-kontissa, seuraavilla komennoilla:

cat /var/log/syslog
journalctl

Kontissa löytyi seuraavia lokitiedostoja:

- bootstrap.log – järjestelmän alustukseen ja pakettien asennukseen liittyviä tapahtumia.
- dpkg.log – ohjelmistopakettien käsittelyyn liittyviä tietoja.
- apt/history.log ja apt/term.log – paketinhallinnan tapahtumia ja tulosteita.
- wtmp, btmp, lastlog ja faillog – kirjautumisiin liittyviä lokitiedostoja.

Komento last ei näyttänyt varsinaisia kirjautumistapahtumia. bootstrap.log-tiedoston lopussa näkyi ohjelmistopakettien asennukseen liittyviä merkintöjä.

Lokien perusteella porttiskannausta tai siihen liittyviä kirjautumisyrityksiä ei voitu vahvistaa. Kontin lokitietojen saatavuus oli rajallinen, mikä vaikeutti tapahtumien tutkimista.




# 6. TURVALLISUUSARVIO

Mikä on turvallista: 
- Nmap-skannauksessa kaikki 1000 tarkastettua TCP-porttia olivat suljettuja.


Mitkä ovat tietoturvariskejä:
- Attacker-kontista lähetettiin TCP SYN -paketteja useisiin eri kohdeportteihin, mikä viittaa porttiskannaukseen.


Mitä pitäisi parantaa:
- web1-kontista puuttuivat tavalliset järjestelmälokit, kuten /var/log/syslog, mikä vaikeutti epäilyttävien tapahtumien tutkimista.

Porttiskannaus näkyi verkkoliikenteessä useina eri kohdeportteihin lähetettyinä SYN-paketteina. Lokit eivät tässä ympäristössä tarjonneet vastaavaa näyttöä skannauksesta. Tämä osoittaa, että verkkoliikenteen analysointi ja lokien seuranta täydentävät toisiaan.




# 7. YHTEENVETO

Opin käyttämään tcpdumpia verkkoliikenteen tallentamiseen, Nmapia porttiskannaukseen ja Wiresharkia pakettien analysointiin. Harjoituksen aikana havaitsin useita TCP yhteyden aloitusyrityksiä eri portteihin sekä kohteen palauttamia RST ja ACK vastauksia.

Opin myös, että DNS tai HTTP pakettien puuttuminen yksittäisestä kaappauksesta ei tarkoita, ettei kyseistä liikennettä esiintyisi muualla. Lokianalyysissä havaitsin, että konttiympäristössä kaikkia tavallisia järjestelmälokeja ei välttämättä ole saatavilla.

Tehtävä osoitti, että tehokas tietoturvavalvonta edellyttää sekä verkkoliikenteen analysointia että riittävää lokitusta. Näiden yhdistäminen voi helpottaa epäilyttävän toiminnan havannointia ja tapahtumien selvitystä.





