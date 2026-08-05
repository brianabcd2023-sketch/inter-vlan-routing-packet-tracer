# Enrutamiento Inter-VLAN en Cisco Packet Tracer

Simulación de red de área local con segmentación de VLANs y enrutamiento inter-VLAN implementado mediante un switch multicapa (Capa 3) en Cisco Packet Tracer.

## Características del Proyecto

* **Segmentación de Red (VLANs):** Creación y gestión de la VLAN 10 (Administrador) y VLAN 20 (Sistemas) para separar lógicamente el tráfico de la red.
* **Puertos Troncales (Trunk):** Configuración de enlaces troncales mediante el protocolo IEEE 802.1Q para permitir el flujo de múltiples VLANs entre los switches.
* **Enrutamiento Capa 3:** Uso de un switch multicapa para interconectar las diferentes subredes de manera eficiente.

## Tecnologías y Herramientas Utilizadas

* **Cisco Packet Tracer:** Software de simulación de redes.
* **Protocolos / Tecnologías:** VLANs, 802.1Q (Trunking), Switch Multilayer.

## Contenido del Repositorio

* `red-lan-vlan-routing-packet-tracer.pkt`: Archivo principal del proyecto listo para abrir y ejecutar en Cisco Packet Tracer.
* `TOPOLOGIA.png`: Vista general de la topología de la red implementada.
* `vlan10vlan20.png`: Verificación de las VLANs creadas y puertos asignados (`show vlan brief`).
* `trunk.png`: Comprobación del estado del puerto troncal y VLANs permitidas (`show interfaces trunk`).
