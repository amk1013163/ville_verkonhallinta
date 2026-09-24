# VERKONHALLINTA TEHTÄVÄ 1 -- DOKUMENTAATIO



1. ## JOHDANTO

Ympäristön tarkoituksena on harjoitella verkon hallintaa ja
dokumentointia. Ympäristössä on useita verkkoja, reitittimiä,
palvelimia, työasemia sekä verkon valvonta- ja hallintapalveluita. Sen
avulla voidaan harjoitella esimerkiksi IP-osoitteiden, reitityksen,
yhteyksien ja verkkolaitteiden hallintaa.



2. ## VERKKOKAAVIO

## -katso kaavio pdf



3. ## LAITELUETTELO


  -----------------------------------------------------------------------
  Laite                               Tarkoitus
  ----------------------------------- -----------------------------------
  r1                                  Reititin, joka yhdistää
                                      käyttäjäverkon muuhun verkkoon

  r2                                  Keskeinen reititin, joka yhdistää
                                      verkon eri osat.

  r3   
                                      Reititin, joka yhdistää sivukonttorin verkon muuhun verkkoon.
                                                                    

  client1                             Ubuntu kone / asiakaskone, jota
                                      voidaan käytätä verkkoyhteyksien
                                      testaamiseen

  attacker                            Kali Linux -kone, jota käytetään
                                      tietoturvatestaukseen ja
                                      hyökkäysten simulointiin.

  web1                                Web-palvelin, joka tarjoaa
                                      verkkopalveluja,

  db1                                 Palvelin, jota käytetään
                                      tietokantapalveluna ja tietojen
                                      tallentamiseen

  branch-client   
                                      Sivukonttorin asiakaskone, etätoimipiste.                   

  ansible                             Verkon automatisointiin ja
                                      laitteiden hallintaan käytettävä
                                      hallintakone.

  prometheus                          Verkon ja järjestelmien
                                      monitorointiin käytettävä palvelu,
                                      joka kerää mittaustietoja.

  grafana                             Monitorointitietojen
                                      visualisointiin käytettävä palvelu.

  zabbix                              Verkon ja järjestelmien
                                      monitorointiin ja valvontaan
                                      käytettävä järjestelmä.
  -----------------------------------------------------------------------





## 4. IP-SUUNNITELMA


 Verkko           Tarkoitus           Yhdyskäytävä
  ---------------- ------------------- ---------------------------------------
  10.10.10.0/24    user LAN            r1 -- 10.10.10.1
  10.10.20.0/24    Server LAN          r2 -- 10.10.20.1
  10.10.30.0/24    Branch office LAN   r3 -- 10.10.30.1
  10.10.99.0/24    Management LAN      r2 -- 10.10.99.1
  10.255.12.0/30                       r1 -- 10.255.12.1 / r2 -- 10.255.12.2
  10.255.23.0/30                       r2 -- 10.255.23.1 / r3 -- 10.255.23.2

-   10.10.10.0/24: r1, client1, attacker

-   10.10.20.0/24: r2, web1, db1

-   10.10.30.0/24: r3, branch-client

-   10.10.99.0/24: r2, ansible, prometheus, grafana, zabbix

-   10.255.12.0/30: r1, r2

-   10.255.23.0/30: r2, r3






  5. ## REITITYKSEN ANALYYSI
  -- --------------------------


## Yhteydet:
client1:ltä ei löytynyt yhteyttä web1-palvelimeen
(10.10.20.101) eikä branch-clientiin (10.10.30.101). Molemmissa
ping-testeissä oli 100 % packet loss.

## Reitti:
 Traceroute branch-clientille kulki ensin osoitteeseen
172.20.20.1, sitten osoitteeseen 172.26.208.1 ja 192.168.1.1. Tämän
jälkeen kohteesta ei saatu vastausta.

## Reitittimet: 
Tehtävän topologiassa liikenteen pitäisi kulkea reittiä
R1-R2-R3, mutta tässä testissä näitä reitittimiä ei saavutettu. client1
käyttää tällä hetkellä management-verkon osoitetta 172.20.20.7 eikä User
LANin osoitetta 10.10.10.101.


## -katso kuvat pdf




 6. ## YHTEENVETO

Verkon dokumentaation muodostamisessa eniten aikaa kului verkkojen,
laitteiden ja IP-osoitteiden selvittämiseen. Tietoja piti etsiä
projektin konfiguraatiotiedostoista ja komentojen tulosteista. Myös
reitityksen tutkiminen vei aikaa, koska client1:n asetukset eivät
vastanneet täysin tehtävän topologiaa ja yhteyksissä oli ongelmia.

Hyvä dokumentaatio auttaa IT-asiantuntijaa ymmärtämään verkon rakenteen
ja laitteiden väliset yhteydet nopeasti. IP-osoitteet, reitittimet,
verkot ja reititykset ovat helposti löydettävissä yhdestä paikasta. Tämä
helpottaa erityisesti verkon ylläpitoa, vianmääritystä ja
ongelmatilanteiden selvittämistä.