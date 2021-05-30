Welcome to the iot-system wiki!

```plantuml
    package "lan" {
        [hub]
    }
    package "chmura" {
        [traefik]
        [kafka]
        [zookeeper]
        [influxdb]
        [front]
        [backend]
    }
    [hub] <--> [traefik]
    [front] --> [backend]
    [backend] --> [influxdb]
    [influxdb] <--> [traefik]
    [hub] --> [kafka]
    [backend] --> [kafka]
    [kafka] --> [zookeeper]

```