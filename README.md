# Trabajos Prácticos

## TP1 Redes: Protocolo SNMP e implementación de Zabbix Y Grafana

Este documento detalla la implementación de un sistema de **monitoreo de red** completo en un entorno virtualizado.
* El objetivo fue adquirir experiencia en la implementación y configuración de **Zabbix** y **Grafana**, utilizando el protocolo **SNMP**.
* El entorno de simulación fue construido con GNS3 (usando routers y switches Mikrotik) y los servicios de monitoreo (Zabbix Server, Grafana, y MySQL) se desplegaron mediante contenedores Docker.
* Se configuró el monitoreo de métricas clave (CPU, memoria, tráfico de interfaces) vía SNMP.
* Se realizó una transición de la configuración inicial SNMPv2 a SNMPv3, implementando un esquema de seguridad con autenticación SHA1 y cifrado AES128.
* Se definieron alertas críticas en Zabbix para condiciones como: indisponibilidad de hosts por ICMP, uso de CPU > 80%, y uso de RAM > 70%.

***

## TP1 Redes: Implementación y Análisis de IPv6

Este documento contiene una exploración teórica y conceptual sobre el estándar de direccionamiento **IPv6**.
* Se analizó la **terminología** y el **formato** de la dirección IPv6.
* Se detallaron los **mecanismos de autoconfiguración** de direcciones IPv6:
    * Stateless Address Autoconfiguration (SLAAC).
    * SLAAC con DHCPv6 Sin Estado.
    * DHCPv6 Con Estado.
* Se describieron los protocolos fundamentales, como ICMPv6 y el Neighbor Discovery Protocol (NDP), enfatizando sus funciones en el entorno de IPv6.

***

## TP2 Comunicaciones: Configuración de VLANs y WAN en GNS3

Este informe se centra en la instalación del entorno de simulación y la configuración de redes segmentadas y enlaces WAN.
* El entorno de trabajo requirió la instalación de **VirtualBox** y la creación de una **"VPS" con Debian** para alojar el simulador **GNS3**.
* Se utilizaron dos routers **MikroTik RB2011UiAS** (ROU-01 y ROU-02) para la simulación de la red.
* Segmentación LAN con VLANs: Se configuraron cuatro VLANs en la interfaz *ether2* de cada router:
    * **VLAN 10** (Gestión): `10.11.0.x/24`.
    * **VLAN 20** (Servicio): `192.12.10.x/24`.
    * **VLAN 30** (VoIP): `172.13.30.x/24`.
    * **VLAN 40** (WiFi Cortesía): `172.14.40.x/24`.
* Conexión WAN: Se estableció un enlace punto a punto (`/30`) entre la interfaz *eth 02* de ROU-01 (`10.10.10.1/30`) y la de ROU-02 (`10.10.10.2/30`).
* Acceso a Internet: ROU-01 obtuvo acceso a Internet mediante **DHCP** y se configuró el firewall para permitir que ROU-02 accediera a la red externa a través de ROU-01.
