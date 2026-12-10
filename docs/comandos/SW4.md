# SW4 · Referencia de comandos

Switch de acceso Wi-Fi con gestión por la VLAN 5 de TI.

[Índice de dispositivos](../../README.md) · [Configuración TXT](../../MAIN/SW4.txt) · [Procedimiento TXT](../procesos/SW4.txt)

Las filas siguen el orden del TXT. El número de línea lleva al comando correspondiente en el archivo.

Fa0/2–3 usan VLAN nativa 6 y Gi0/1 usa VLAN nativa 7. La confianza ARP de Gi0/2 y la confianza DHCP son ajustes independientes.

## Acceso e identificación

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [1](../../MAIN/SW4.txt#L1) | `enable` | Pasa del modo EXEC de usuario (`>`) a EXEC privilegiado (`#`), desde donde se puede configurar el equipo. |
| [2](../../MAIN/SW4.txt#L2) | `configure terminal` | Abre el modo de configuración global desde la consola. Los ajustes se aplican a la configuración en ejecución. |
| [3](../../MAIN/SW4.txt#L3) | `hostname SW4` | Asigna el nombre `SW4` al equipo y actualiza el nombre que aparece en la consola. |
| [4](../../MAIN/SW4.txt#L4) | `banner motd #ADVERTENCIA: Acceso solo autorizado. Luis Daniel Medrano Duran - 20260536#` | Define el aviso de acceso autorizado que IOS muestra al conectarse. Los dos caracteres `#` delimitan el mensaje. |

## VLAN 5 · TI

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [5](../../MAIN/SW4.txt#L5) | `vlan 5` | Crea o selecciona la VLAN 5 (TI), un dominio de difusión de capa 2. |
| [6](../../MAIN/SW4.txt#L6) | `name TI` | Guarda `TI` como nombre descriptivo de la VLAN 5. El número de VLAN identifica el tráfico en los enlaces. |
| [7](../../MAIN/SW4.txt#L7) | `exit` | Cierra el bloque `VLAN 5` y vuelve al modo de configuración global. |

## VLAN 6 · Wi-Fi

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [8](../../MAIN/SW4.txt#L8) | `vlan 6` | Crea o selecciona la VLAN 6 (Wi-Fi), un dominio de difusión de capa 2. |
| [9](../../MAIN/SW4.txt#L9) | `name WIFI` | Guarda `WIFI` como nombre descriptivo de la VLAN 6. El número de VLAN identifica el tráfico en los enlaces. |
| [10](../../MAIN/SW4.txt#L10) | `exit` | Cierra el bloque `VLAN 6` y vuelve al modo de configuración global. |

## VLAN 7 · Nativa

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [11](../../MAIN/SW4.txt#L11) | `vlan 7` | Crea o selecciona la VLAN 7 (Nativa), un dominio de difusión de capa 2. |
| [12](../../MAIN/SW4.txt#L12) | `name Nativa` | Guarda `Nativa` como nombre descriptivo de la VLAN 7. El número de VLAN identifica el tráfico en los enlaces. |
| [13](../../MAIN/SW4.txt#L13) | `exit` | Cierra el bloque `VLAN 7` y vuelve al modo de configuración global. |

## Ajustes globales del switch

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [14](../../MAIN/SW4.txt#L14) | `ip dhcp snooping` | Habilita DHCP snooping de forma global. En las VLAN indicadas por separado, filtra mensajes de servidor recibidos por puertos no confiables y registra asociaciones de clientes. |
| [15](../../MAIN/SW4.txt#L15) | `ip dhcp snooping vlan 5-6` | Aplica DHCP snooping a las VLAN `5-6`. Cada coma separa VLAN y cada guion expresa un rango inclusivo. |
| [16](../../MAIN/SW4.txt#L16) | `no ip dhcp snooping information option` | Deshabilita la inserción de Option 82 por DHCP snooping. El filtrado y el registro de asociaciones DHCP siguen activos en las VLAN habilitadas. |
| [17](../../MAIN/SW4.txt#L17) | `ip arp inspection vlan 5-6` | Activa DAI para las VLAN `5-6`. En puertos no confiables verifica los mensajes ARP contra asociaciones válidas de IP y MAC, normalmente aprendidas por DHCP snooping. |

## Puertos FastEthernet0/2 - 3

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [18](../../MAIN/SW4.txt#L18) | `interface range FastEthernet0/2 - 3` | Selecciona `FastEthernet0/2 - 3` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [19](../../MAIN/SW4.txt#L19) | `switchport mode trunk` | Fija el enlace en modo troncal de capa 2 y permite aplicar una lista de VLAN y una VLAN nativa. |
| [20](../../MAIN/SW4.txt#L20) | `switchport trunk native vlan 6` | Usa la VLAN 6 como nativa de la troncal. Con el comportamiento 802.1Q estándar, las tramas sin etiqueta de este enlace se asignan a esa VLAN. |
| [21](../../MAIN/SW4.txt#L21) | `switchport trunk allowed vlan 6` | Fija la lista de VLAN transportadas por la troncal en `6`. La lista debe corresponder con la configuración del otro extremo. |
| [22](../../MAIN/SW4.txt#L22) | `switchport nonegotiate` | Desactiva las tramas de negociación DTP. El modo se fija localmente y LACP conserva su propia negociación si se usa un EtherChannel. |
| [23](../../MAIN/SW4.txt#L23) | `spanning-tree bpduguard enable` | Hace que el puerto pase a `err-disabled` al recibir una BPDU. Se aplica al puerto seleccionado, incluidos los troncales de borde indicados en SW4. |
| [24](../../MAIN/SW4.txt#L24) | `exit` | Cierra el bloque `FastEthernet0/2 - 3` y vuelve al modo de configuración global. |

## GigabitEthernet0/1

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [25](../../MAIN/SW4.txt#L25) | `interface GigabitEthernet0/1` | Abre el modo de configuración del puerto físico `GigabitEthernet0/1`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [26](../../MAIN/SW4.txt#L26) | `switchport mode trunk` | Fija el enlace en modo troncal de capa 2 y permite aplicar una lista de VLAN y una VLAN nativa. |
| [27](../../MAIN/SW4.txt#L27) | `switchport trunk native vlan 7` | Usa la VLAN 7 como nativa de la troncal. Con el comportamiento 802.1Q estándar, las tramas sin etiqueta de este enlace se asignan a esa VLAN. |
| [28](../../MAIN/SW4.txt#L28) | `switchport trunk allowed vlan 5-7` | Fija la lista de VLAN transportadas por la troncal en `5-7`. La lista debe corresponder con la configuración del otro extremo. |
| [29](../../MAIN/SW4.txt#L29) | `switchport nonegotiate` | Desactiva las tramas de negociación DTP. El modo se fija localmente y LACP conserva su propia negociación si se usa un EtherChannel. |
| [30](../../MAIN/SW4.txt#L30) | `ip dhcp snooping trust` | Acepta mensajes DHCP de servidor por la interfaz seleccionada. Se aplica a un enlace por donde pueden llegar respuestas legítimas. |
| [31](../../MAIN/SW4.txt#L31) | `ip arp inspection trust` | Exime a los paquetes ARP entrantes en esta interfaz de la validación dinámica de ARP. La confianza se configura por separado de DHCP snooping. |
| [32](../../MAIN/SW4.txt#L32) | `exit` | Cierra el bloque `GigabitEthernet0/1` y vuelve al modo de configuración global. |

## GigabitEthernet0/2

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [33](../../MAIN/SW4.txt#L33) | `interface GigabitEthernet0/2` | Abre el modo de configuración del puerto físico `GigabitEthernet0/2`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [34](../../MAIN/SW4.txt#L34) | `switchport mode access` | Fija el puerto en modo de acceso de capa 2 para conectar equipos a una sola VLAN de datos. |
| [35](../../MAIN/SW4.txt#L35) | `switchport access vlan 6` | Asigna el puerto de acceso a la VLAN 6 (Wi-Fi). Las tramas de datos sin etiqueta que llegan por el puerto pertenecen a esta VLAN. |
| [36](../../MAIN/SW4.txt#L36) | `switchport port-security` | Activa el control de direcciones MAC de origen en el puerto de acceso seleccionado. |
| [37](../../MAIN/SW4.txt#L37) | `switchport port-security maximum 2` | Limita a 2 el número de direcciones MAC seguras que se admiten en cada puerto seleccionado. |
| [38](../../MAIN/SW4.txt#L38) | `switchport port-security violation shutdown` | Pone el puerto en estado `err-disabled` cuando se produce una infracción de seguridad, como la llegada de una MAC nueva después de alcanzar el límite. |
| [39](../../MAIN/SW4.txt#L39) | `spanning-tree portfast` | Permite que un puerto de borde pase rápidamente al estado de reenvío al levantarse el enlace. Spanning Tree sigue funcionando en el puerto. |
| [40](../../MAIN/SW4.txt#L40) | `spanning-tree bpduguard enable` | Hace que el puerto pase a `err-disabled` al recibir una BPDU. Se aplica al puerto seleccionado, incluidos los troncales de borde indicados en SW4. |
| [41](../../MAIN/SW4.txt#L41) | `ip arp inspection trust` | Exime a los paquetes ARP entrantes en esta interfaz de la validación dinámica de ARP. La confianza se configura por separado de DHCP snooping. |
| [42](../../MAIN/SW4.txt#L42) | `exit` | Cierra el bloque `GigabitEthernet0/2` y vuelve al modo de configuración global. |

## Vlan5

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [43](../../MAIN/SW4.txt#L43) | `interface Vlan5` | Abre la interfaz virtual (SVI) de la VLAN 5 (TI). Puede funcionar como puerta de enlace o como interfaz de gestión según el equipo. |
| [44](../../MAIN/SW4.txt#L44) | `ip address 5.36.75.94 255.255.255.224` | Asigna `5.36.75.94/27` como IP de gestión de SW4 en la VLAN 5. La máscara `255.255.255.224` define la parte de red y de host. |
| [45](../../MAIN/SW4.txt#L45) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [46](../../MAIN/SW4.txt#L46) | `exit` | Cierra el bloque `Vlan5` y vuelve al modo de configuración global. |

## Puerta de enlace de gestión

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [47](../../MAIN/SW4.txt#L47) | `ip default-gateway 5.36.75.65` | Establece `5.36.75.65` como puerta de enlace para el tráfico de gestión del switch de capa 2 hacia otras redes. |

## Puertos FastEthernet0/1 , FastEthernet0/4 - 24

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [48](../../MAIN/SW4.txt#L48) | `interface range FastEthernet0/1 , FastEthernet0/4 - 24` | Selecciona `FastEthernet0/1 , FastEthernet0/4 - 24` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [49](../../MAIN/SW4.txt#L49) | `shutdown` | Deshabilita administrativamente el puerto o rango seleccionado para que los puertos sin uso queden fuera de servicio. |
| [50](../../MAIN/SW4.txt#L50) | `exit` | Cierra el bloque `FastEthernet0/1 , FastEthernet0/4 - 24` y vuelve al modo de configuración global. |

## Guardado

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [51](../../MAIN/SW4.txt#L51) | `end` | Regresa directamente a EXEC privilegiado, incluso si hay un submodo de configuración abierto. |
| [52](../../MAIN/SW4.txt#L52) | `write memory` | Copia la configuración en ejecución al almacenamiento de inicio para conservarla después del reinicio. |

## Documentación de Cisco

- [Cisco · DHCP snooping en Catalyst](https://www.cisco.com/c/en/us/support/docs/ip/dynamic-host-configuration-protocol-dhcp-dhcpv6/217055-operate-and-troubleshoot-dhcp-snooping.html)
- [Cisco · Inspección dinámica de ARP](https://www.cisco.com/c/en/us/support/docs/switches/lan-switch-software/222274-troubleshoot-dynamic-arp-inspection-dai.html)
- [Cisco · PortFast y BPDU Guard](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swstpopt.html)
