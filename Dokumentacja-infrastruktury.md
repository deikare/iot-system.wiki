## Sposób uruchamiania infrastruktury:

### Generowanie certyfikatów:

* `./ca-generate-certs.sh` - skrypt generujący CA - certyfikat oraz klucz CA oraz dodaje cert CA do truststore'a montowanego we wszystkich składnikach Kafki
* `./zoo-generate-certs.sh` - skrypt generujący certyfikat oraz klucz Zookeepera (procesów administrujących Kafką), a także tworzy keystore i truststore dla każdego node'a Zookeepera
* `./zoo-generate-certs.sh` - skrypt generujący certyfikaty oraz klucze Zookeeperów (procesów administrujących Kafką), a także tworzy keystore i truststore dla każdego node'a Zookeepera
* `./kafka-generate-certs.sh` - skrypt generujący certyfikaty oraz klucze brokerów Kafki, a także tworzy keystore i truststore dla każdego node'a Kafki
* `./kafka-client-generate-certs.sh` - skrypt generujący certyfikaty oraz klucze klientów Kafki, a także tworzy keystore i truststore dla każdego klienta
* `./traefik-generate-certs.sh` - skrypt generujący certyfikat oraz klucz Traefika - Traefik jest w tym przypadku reverse proxy gwarantujący mTLSa pomiędzy hubem, a Influxdb - sam Influxdb umożliwia tylko TLS uwierzytelniający serwer bazy danych klientom

### Uruchamianie infrastruktury:

* `docker-compose up -d zoo1 zoo2 zoo3` - uruchomienie Zookeeperów
* w oddzielnej konsoli `docker-compose logs -f` - uruchamia się w ten sposób proces pokazujący logi poszczególnych kontenerów
* `docker-compose up -d kafka1 kafka2 kafka3` - uruchomienie brokerów Kafki
* `docker-compose up -d reverse-proxy` - uruchomienie Traefika
* `docker-compose up -d influxdb` - uruchomienie bazy danych Influxdb
* `docker-compose up -d influxdb_init` - uruchomienie procesu inicjalizującego Influxdb

## Sposób podłączenia komponentów
![your-UML-diagram-name](http://www.plantuml.com/plantuml/png/NOzD3eCW48Ntd8AuzmgDzsXS33fKmm-6CadJfdSlTOXZPCDxRrw-WU5P81SANcqmENYWxZp4Jd-KhkU-a1dLLsRJ4YZ3CIuPqAvkPEV0EcZwdP93t30tlqRhwJMRPcrEiJHjAXpZ_D-pxzDzVpkXkSkfT0_5kU15NZZ2veSAuvBopTdf6qDjKl0_)
