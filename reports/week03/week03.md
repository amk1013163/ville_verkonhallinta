# VERKONHALLINTA TEHTÄVÄ 3 -- DOKUMENTAATIO



1. JOHDANTO

Prometheus on metriikkapohjainen valvontajärjestelmä, jonka avulla voidaan kerätä ja seurata tietoa palvelimista ja verkkoympäristöistä. Node Exporter mahdollistaa Linux-järjestelmän suorituskykymittareiden keräämisen Prometheukselle. Grafanan avulla kerätyt tiedot voidaan esittää selkeinä kuvaajina.

Tässä tehtävässä asennettiin Node Exporter web1-palvelimelle, tarkistettiin metriikoiden kerääminen Prometheuksella ja rakennettiin Grafanaan dashboard järjestelmän suorituskyvyn seurantaa varten.




2. Node Exporterin käyttöönotto

Node Exporter asennettiin web1-palvelimelle Docker-kontin sisällä.

Ensin päivitettiin pakettilistat ja asennettiin tarvittavat työkalut:

bash
apt update
apt install wget tar -y

Node Exporter ladattiin GitHubista ja purettiin:
wget https://github.com/prometheus/node_exporter/releases/download/v1.12.1/node_exporter-1.12.1.linux-amd64.tar.gz
tar xvf node_exporter-1.12.1.linux-amd64.tar.gz
cd node_exporter-1.12.1.linux-amd64

Käyttöönotto:
./node_exporter --web.listen-address=0.0.0.0:9100

Toiminnan testaus:
curl http://127.0.0.1:9100/metrics


Komento palautti metriikoita, kuten:
node_cpu_seconds_total
node_memory_MemTotal_bytes
node_filesystem_size_bytes

Node Exporter toimi siis onnistuneesti ja tarjosi metriikat Prometheuksen kerättäväksi.


3. Prometheus

Prometheuksen käyttöliittymä avattiin selaimella osoitteesta:

http://localhost:9090

Prometheuksen Status -> Targets -näkymässä tarkistettiin Node Exporterin tila.

web1 näkyi Prometheuksen target-listassa seuraavasti:

http://web1:9100/metrics

Targetin tila oli UP, joten Prometheus pystyi hakemaan metriikat web1-palvelimelta.



4. Dashboard

-katso kuvat






5. Kuormitustesti

Järjestelmän toimintaa testattiin aiheuttamalla kuormaa CPU:lle ja levylle.

CPU-kuormitus aiheutettiion komennolla: yes > /dev/null

Kuormituksen aikana Grafanan CPU-kuvaajassa näkyi nousu noin 9 prosentista noin 17 prosenttiin.



Levykuormitus toteutettiin komennolla:
dd if=/dev/zero of=testfile.img bs=1M count=500

Komento suoritettiin onnistuneesti. Disk-paneelissa näkyi muutos testin aikana. Käyttöaste nousi noin arvosta 6,02 % arvoon 6,07 %.




6. SNMP vs Prometheus



| Ominaisuus | SNMP | Prometheus |

| Tiedonkeruu | SNMP-kyselee agentilta | Prometheus kerää metriikoita exportereilta |

| Käyttöönotto | Agentti ja SNMP-konfiguraatio | Exporter ja Prometheus-konfiguraatio |

| Mittarien määrä | Riippuu MIB-objekteista | Paljon erilaisia metriikoita |

| Visualisointi | Ei omaa visualisointia | Grafana voidaan yhdistää visualisointiin |

| Hälytysmahdollisuudet | Erillinen järjestelmä tarvitaan hälytyksiin | Alertmanager mahdollistaa hälytykset |

| Soveltuvuus pilviympäristöihin | Toimii myös pilviympäristöissä | Soveltuu hyvin kontti- ja pilviympäristöihin |


------------------------------------------------------------------------------------------------------------------------

Prometheus tarjoaa jatkuvan metriikkapohjaisen seurannan ja mahdollistaa tietojen tarkastelun ajan kuluessa. Tässä tehtävässä sen avulla voitiin seurata esimerkiksi CPU:n, muistin, levyn ja verkkoliikenteen muutoksia Grafanassa.

Tärkeitä metriikoita ovat esimerkiksi CPU:n käyttöaste, muistin käyttö, levytila ja verkkoliikenne. Niiden avulla voidaan havaita järjestelmän kuormitusta ja mahdollisia ongelmia.

Dashboard kokoaa tärkeät tiedot yhteen näkymään. Ylläpitäjä voi nopeasti nähdä järjestelmän tilan ja huomata muutoksia ilman, että tietoja tarvitsee hakea erikseen komentoriviltä.

Dashboardiin voisi lisätä esimerkiksi järjestelmän kuormitusajan (load average), verkkovirheiden määrän, levytilan käyttöasteen sekä prosessien määrän.

Valvontadata auttaa vertaamaan järjestelmän toimintaa eri ajankohtina ja havaitsemaan poikkeamia. Esimerkiksi CPU:n tai muistin äkillinen nousu voi auttaa löytämään suorituskykyongelman aiheuttajan.



7. Yhteenveto


Tehtävässä Node Exporter asennettiin web1-palvelimelle ja sen metriikat saatiin Prometheuksen kerättäväksi. Prometheus havaitsi web1:n targetin tilassa UP.

Grafanaan rakennettiin Golden Topology Monitoring -dashboard, jossa seurattiin CPU:n, muistin, levyn ja verkkoliikenteen käyttöä.
Kuormitustestien avulla havaittiin, että järjestelmän resurssien käyttö muuttuu kuormituksen aikana. 
Grafanan avulla nämä muutokset voitiin nähdä helposti kuvaajista.

Tehtävässä opin Node Exporterin, Prometheuksen ja Grafanan peruskäyttöä sekä sitä, miten valvontadataa voidaan hyödyntää vaikka järjestelmän suorituskyvyn seurannassa.





