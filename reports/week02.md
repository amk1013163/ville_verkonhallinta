# VERKONHALLINTA TEHTÄVÄ 2 -- DOKUMENTAATIO



1. JOHDANTO

SNMP (Simple Network Management Protocol) on verkkolaitteiden ja palvelimien valvontaan tarkoitettu protokolla. Sen avulla voidaan kerätä tietoja esimerkiksi laitteen nimestä, käyttöjärjestelmästä, käyttöajasta ja verkkorajapinnoista.




2. ASENNUS


SNMP-agentti asennettiin web1-, db1- ja branch-client-laitteille Docker-konttien sisällä. 
Asennus tehtiin seuraavilla komennoilla:

apt update
apt install snmp snmpd -y

SNMP-agentti käynnistettiin komennolla: service snmpd start


3. KERATYT TIEDOT


SNMP:n avulla kerättiin järjestelmätiedot kolmesta verkon laitteesta: web1, db1 ja branch-client.

| Laite | Nimi| Käyttöjärjestelmä |

| web1 | web1 | Linux 6.18.33.2-microsoft-standard-WSL2, x86_64    

| db1 | db1   | Linux 6.18.33.2-microsoft-standard-WSL2, x86_64    

| branch-client | branch-client | Linux 6.18.33.2-microsoft-standard-WSL2, x86_64 |

-----------------------------------------------------

| Uptime |
- web1: `148702`-> noin 24 min 47 s
- db1: `23546`-> noin 3 min 55 s
- branch-client: `15566` -> noin 2 min 36 s

SNMP-kyselyt suoritettiin ansible-palvelimelta käyttäen SNMPv2c-protokollaa ja yhteisönimeä public.




4. VERKKORAJAPINNAT

SNMP-kyselyllä "ifDescr" löytyi web1-palvelimelta kaksi verkkorajapintaa.
Rajapinnat löytyivät nimellä "lo" ja "eth0"

- Rajapinta 1: iso.3.6.1.2.1.2.2.1.2.1 = STRING: "lo"
- Rajapinta 2: iso.3.6.1.2.1.2.2.1.2.12 = STRING: "eth0"









5. OID-ANALYYSI


sysName.0	| Järjestelmän nimi |

sysDescr.0	| Järjestelmän ja käyttöjärjestelmän kuvaus |

sysUpTime.0	| Järjestelmän käyttöaika siitä lähtien, kun SNMP-agentti/järjestelmä käynnistyi |

ifDescr	| Verkkorajapintojen nimet ja kuvaukset |

ifOperStatus | Verkkorajapinnan toimintatila, esimerkiksi ylhäällä tai alhaalla |







6. POHDINTA

SNMP soveltuu hyvin osaksi nykyaikaista verkonhallintaa ja valvontaa, koska sen avulla voidaan kerätä keskitetysti tietoa verkon laitteista ilman, että jokaiselle laitteelle tarvitsee kirjautua erikseen. 

SNMP:n avulla verkon ylläpitäjä voi seurata useita laitteita samasta paikasta. Kerättyjä tietoja voidaan käyttää esimerkiksi verkon tilan seuraamiseen ja ongelmien havaitsemiseen. SNMP sopii myös yhteen erilaisten valvontajärjestelmien kanssa, joten sitä voidaan käyttää osana suurempaa verkonvalvontakokonaisuutta.

SNMP:n rajoituksena on esimerkiksi se, että kerättävät tiedot riippuvat laitteen SNMP-agentista ja sen tukemista MIB-tiedoista

Opin, miten SNMP:tä käytetään verkkolaitteiden ja palvelimien tietojen keräämiseen. Opin myös asentamaan SNMP-agentin laitteille ja tekemään SNMP-kyselyitä Ansible-palvelimelta. Lisäksi opin käyttämään OID-tunnuksia esimerkiksi laitteen nimen, käyttöjärjestelmän ja käyttöajan hakemiseen.





