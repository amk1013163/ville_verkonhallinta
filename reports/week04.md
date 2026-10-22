# VERKONHALLINTA TEHTÄVÄ 4 -- DOKUMENTAATIO

##### HUOM! - KÄYTIN TEHTÄVÄSSÄ APUNA TEKOÄLYÄ 

1. JOHDANTO

Tässä tehtävässä tutustutaan Ansibleen ja Infrastructure as Code -periaatteeseen verkonhallinnassa. Tavoitteena on oppia hallitsemaan useita laitteita keskitetysti sekä automatisoimaan ohjelmistojen asennuksia ja järjestelmien konfigurointia.


2. INVENTORY

Ensimmäinen playbook
ping.yml sisältää kaksi testiä. Ensimmäisessä osassa Ansible testaa linux_hosts-ryhmään kuuluvien Linux-koneiden yhteyden toimivuutta ansible.builtin.ping-moduulilla. Toisessa osassa Ansible testaa reitittimet routers-ryhmästä suorittamalla niillä show version -komennon.
Playbook suoritettiin onnistuneesti web1-palvelimelle, joten Ansible-yhteys siihen toimii. Muiden Linux-koneiden kohdalla yhteys epäonnistui, koska niiden SSH-palvelu ei ollut käynnissä. Reitittimien testaus epäonnistui, koska Ansible-ympäristöstä puuttui paramiko-kirjasto. 
Tuloksista voidaan päätellä, että playbook toimii, mutta kaikkien laitteiden hallinta edellyttää toimivia SSH-yhteyksiä ja reitittimien tapauksessa tarvittavia Ansible-riippuvuuksia.



3. SNMP PLAYBOOK

SNMP:n asennus automatisoitiin Ansible-playbookilla install-snmp.yml. Playbook päivittää pakettilistan, asentaa snmp- ja snmpd-paketit sekä luo SNMP-konfiguraation. Lisäksi playbook yrittää käynnistää SNMP-palvelun ja tarkistaa prosessin toiminnan.

Playbook suoritettiin web1-, db1- ja branch-client-koneille. SNMP-paketit asentuivat onnistuneesti kaikille kolmelle koneelle ja konfiguraatiotiedosto päivitettiin.

Playbookin palvelun käynnistysvaihe epäonnistui konteissa virheeseen Service is in unknown state. SNMP-palvelu voitiin kuitenkin käynnistää manuaalisesti komennolla `service snmpd start.

SNMP:n toiminta varmistettiin snmpwalk-komennolla. Tulokset olivat:

-web1: STRING: web1
-db1: STRING: db1
-branch-client: STRING: "branch-client"

Testien perusteella SNMP-agentti toimii kaikilla kolmella palvelimella.

4. Node EXPORTER PLAYBOOK

Node Exporterin asennus automatisoitiin Ansible-playbookilla install-node-exporter.yml. Playbook asentaa tarvittavat wget- ja tar-paketit, luo asennushakemiston, lataa Node Exporterin, purkaa paketin ja asentaa Node Exporter -binäärin.

Playbook käynnistää Node Exporterin taustalle ja tarkistaa sen toiminnan HTTP-pyynnöllä osoitteeseen http://localhost:9100/metrics.

Playbook suoritettiin web1- ja db1 koneille. Molemmat suoritettiin onnistuneesti ilman virheitä:

-web1: Node Exporter running on web1
-db1: Node Exporter running on db1

Molemmilla koneilla kaikki kahdeksan tehtävää suoritettiin onnistuneesti (ok=8, failed=0`). /metrics-osoitteen tarkistus palautti onnistuneen vastauksen.



Järjestelmätietojen kerääminen

Ansiblella kerättiin järjestelmätietoja setup-moduulilla. Kerätyt tiedot olivat käyttöjärjestelmä, IP-osoite, CPU-ytimien määrä ja muistin määrä.

| web1 | Ubuntu | 172.20.20.6 | 12 | 7905 MB |

| db1 | Ubuntu | 172.20.20.3 | 12 | 7905 MB |

| branch-client | Ubuntu | 172.20.20.7 | 12 | 7905 MB |

Kaikki kolme laitetta ovat Ubuntu-koneita ja niiden käytettävissä oleva CPU- ja muistimäärä ovat samat. IP-osoitteet ovat Containerlabin management-verkon osoitteita.




5. VERTAILU

Manuaalisessa asennuksessa jokainen palvelin täytyy konfiguroida erikseen. Esimerkiksi SNMP:n ja Node Exporterin asennuksessa komennot joudutaan suorittamaan jokaisella koneella erikseen. Tämä vie enemmän aikaa ja lisää virheiden mahdollisuutta.

Ansiblella samat tehtävät voidaan automatisoida playbookeihin. Yksi playbook voidaan suorittaa usealle palvelimelle, jolloin asennukset ja konfiguraatiot tehdään samalla tavalla kaikille koneille.

Ansiblella tehdyn automatisoinnin etuja ovat:

-asennusten nopeutuminen
-yhdenmukaiset konfiguraatiot
-pienempi inhimillisten virheiden riski
-helppo toistettavuus
-useiden koneiden hallinta samanaikaisesti

Tehtävässä havaittiin myös, että automaatio edellyttää toimivia yhteyksiä kohdekoneille. Esimerkiksi SSH-palvelun täytyi olla käynnissä, jotta Ansible pystyi suorittamaan tehtäviä palvelimilla.



Infrastructure as Code tarkoittaa sitä, että infrastruktuurin asetukset ja hallinta määritellään koodina tai konfiguraatiotiedostoina. Tässä tehtävässä Ansible-playbookit toimivat infrastruktuurin määrittelynä.

Esimerkiksi SNMP:n ja Node Exporterin asennus voidaan määritellä playbookissa kerran ja suorittaa sen jälkeen usealle koneelle. Tämä tekee ympäristön hallinnasta järjestelmällisempää ja helpommin toistettavaa.

Automatisointi on erityisen hyödyllistä silloin, kun hallittavia palvelimia on paljon tai samoja muutoksia joudutaan tekemään toistuvasti.




6. YHTEENVETO

Tehtävässä tutustuttiin Ansibleen ja Infrastructure as Code periaatteeseen. Ansiblella hallittiin useita verkon laitteita inventory-tiedoston ja playbookien avulla.

SNMP:n ja Node Exporterin asennuksia automatisoitiin playbookeilla. Lisäksi Ansiblella kerättiin palvelimilta järjestelmätietoja, kuten käyttöjärjestelmä, IP-osoite, CPU-ytimien määrä ja muistin määrä.

Tehtävästä ymmärsin, että Ansible vähentää manuaalisen työn määrää ja tekee konfiguraatioista yhdenmukaisempia. Samalla opin, että automatisointi edellyttää toimivia yhteyksiä hallittaville laitteille ja oikein määritettyä ympäristöä.










