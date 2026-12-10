# SW2 · Referencia de comandos

Switch de acceso académico y raíz prevista de Spanning Tree para las VLAN 300, 500 y 999.

[Índice de dispositivos](../../README.md) · [Configuración TXT](../../MAIN/SW2.txt) · [Procedimiento TXT](../procesos/SW2.txt)

Las filas siguen el orden del TXT. El número de línea lleva al comando correspondiente en el archivo.

La elección de raíz de Spanning Tree se comprueba por VLAN. `root primary` ajusta la prioridad del puente cuando se aplica.

## Acceso e identificación

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [1](../../MAIN/SW2.txt#L1) | `enable` | Pasa del modo EXEC de usuario (`>`) a EXEC privilegiado (`#`), desde donde se puede configurar el equipo. |
| [2](../../MAIN/SW2.txt#L2) | `configure terminal` | Abre el modo de configuración global desde la consola. Los ajustes se aplican a la configuración en ejecución. |
| [3](../../MAIN/SW2.txt#L3) | `hostname SW2` | Asigna el nombre `SW2` al equipo y actualiza el nombre que aparece en la consola. |
| [4](../../MAIN/SW2.txt#L4) | `banner motd #ADVERTENCIA: Acceso solo autorizado. Luis Daniel Medrano Duran - 20260536#` | Define el aviso de acceso autorizado que IOS muestra al conectarse. Los dos caracteres `#` delimitan el mensaje. |

## VLAN 300 · Docentes y estudiantes

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [5](../../MAIN/SW2.txt#L5) | `vlan 300` | Crea o selecciona la VLAN 300 (Docentes y estudiantes), un dominio de difusión de capa 2. |
| [6](../../MAIN/SW2.txt#L6) | `name Docentes/Estudiantes` | Guarda `Docentes/Estudiantes` como nombre descriptivo de la VLAN 300. El número de VLAN identifica el tráfico en los enlaces. |
| [7](../../MAIN/SW2.txt#L7) | `exit` | Cierra el bloque `VLAN 300` y vuelve al modo de configuración global. |

## VLAN 500 · Académicos

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [8](../../MAIN/SW2.txt#L8) | `vlan 500` | Crea o selecciona la VLAN 500 (Académicos), un dominio de difusión de capa 2. |
| [9](../../MAIN/SW2.txt#L9) | `name Academicos` | Guarda `Academicos` como nombre descriptivo de la VLAN 500. El número de VLAN identifica el tráfico en los enlaces. |
| [10](../../MAIN/SW2.txt#L10) | `exit` | Cierra el bloque `VLAN 500` y vuelve al modo de configuración global. |

## VLAN 999 · Administración y nativa

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [11](../../MAIN/SW2.txt#L11) | `vlan 999` | Crea o selecciona la VLAN 999 (Administración y nativa), un dominio de difusión de capa 2. |
| [12](../../MAIN/SW2.txt#L12) | `name Admin/Nativa` | Guarda `Admin/Nativa` como nombre descriptivo de la VLAN 999. El número de VLAN identifica el tráfico en los enlaces. |
| [13](../../MAIN/SW2.txt#L13) | `exit` | Cierra el bloque `VLAN 999` y vuelve al modo de configuración global. |

## Ajustes globales del switch

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [14](../../MAIN/SW2.txt#L14) | `ip dhcp snooping` | Habilita DHCP snooping de forma global. En las VLAN indicadas por separado, filtra mensajes de servidor recibidos por puertos no confiables y registra asociaciones de clientes. |
| [15](../../MAIN/SW2.txt#L15) | `ip dhcp snooping vlan 300,500,999` | Aplica DHCP snooping a las VLAN `300,500,999`. Cada coma separa VLAN y cada guion expresa un rango inclusivo. |
| [16](../../MAIN/SW2.txt#L16) | `no ip dhcp snooping information option` | Deshabilita la inserción de Option 82 por DHCP snooping. El filtrado y el registro de asociaciones DHCP siguen activos en las VLAN habilitadas. |
| [17](../../MAIN/SW2.txt#L17) | `ip arp inspection vlan 300,500,999` | Activa DAI para las VLAN `300,500,999`. En puertos no confiables verifica los mensajes ARP contra asociaciones válidas de IP y MAC, normalmente aprendidas por DHCP snooping. |
| [18](../../MAIN/SW2.txt#L18) | `spanning-tree vlan 300,500,999 root primary` | Ajusta la prioridad de puente de SW2 para favorecer que sea raíz de Spanning Tree en las VLAN `300,500,999`. La elección efectiva depende de los demás puentes. |

## Puertos FastEthernet0/6 , FastEthernet0/20

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [19](../../MAIN/SW2.txt#L19) | `interface range FastEthernet0/6 , FastEthernet0/20` | Selecciona `FastEthernet0/6 , FastEthernet0/20` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [20](../../MAIN/SW2.txt#L20) | `switchport mode access` | Fija el puerto en modo de acceso de capa 2 para conectar equipos a una sola VLAN de datos. |
| [21](../../MAIN/SW2.txt#L21) | `switchport access vlan 300` | Asigna el puerto de acceso a la VLAN 300 (Docentes y estudiantes). Las tramas de datos sin etiqueta que llegan por el puerto pertenecen a esta VLAN. |
| [22](../../MAIN/SW2.txt#L22) | `switchport port-security` | Activa el control de direcciones MAC de origen en el puerto de acceso seleccionado. |
| [23](../../MAIN/SW2.txt#L23) | `switchport port-security maximum 2` | Limita a 2 el número de direcciones MAC seguras que se admiten en cada puerto seleccionado. |
| [24](../../MAIN/SW2.txt#L24) | `switchport port-security violation shutdown` | Pone el puerto en estado `err-disabled` cuando se produce una infracción de seguridad, como la llegada de una MAC nueva después de alcanzar el límite. |
| [25](../../MAIN/SW2.txt#L25) | `spanning-tree portfast` | Permite que un puerto de borde pase rápidamente al estado de reenvío al levantarse el enlace. Spanning Tree sigue funcionando en el puerto. |
| [26](../../MAIN/SW2.txt#L26) | `spanning-tree bpduguard enable` | Hace que el puerto pase a `err-disabled` al recibir una BPDU. Se aplica al puerto seleccionado, incluidos los troncales de borde indicados en SW4. |
| [27](../../MAIN/SW2.txt#L27) | `exit` | Cierra el bloque `FastEthernet0/6 , FastEthernet0/20` y vuelve al modo de configuración global. |

## Puertos FastEthernet0/9 , FastEthernet0/17

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [28](../../MAIN/SW2.txt#L28) | `interface range FastEthernet0/9 , FastEthernet0/17` | Selecciona `FastEthernet0/9 , FastEthernet0/17` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [29](../../MAIN/SW2.txt#L29) | `switchport mode access` | Fija el puerto en modo de acceso de capa 2 para conectar equipos a una sola VLAN de datos. |
| [30](../../MAIN/SW2.txt#L30) | `switchport access vlan 500` | Asigna el puerto de acceso a la VLAN 500 (Académicos). Las tramas de datos sin etiqueta que llegan por el puerto pertenecen a esta VLAN. |
| [31](../../MAIN/SW2.txt#L31) | `switchport port-security` | Activa el control de direcciones MAC de origen en el puerto de acceso seleccionado. |
| [32](../../MAIN/SW2.txt#L32) | `switchport port-security maximum 2` | Limita a 2 el número de direcciones MAC seguras que se admiten en cada puerto seleccionado. |
| [33](../../MAIN/SW2.txt#L33) | `switchport port-security violation shutdown` | Pone el puerto en estado `err-disabled` cuando se produce una infracción de seguridad, como la llegada de una MAC nueva después de alcanzar el límite. |
| [34](../../MAIN/SW2.txt#L34) | `spanning-tree portfast` | Permite que un puerto de borde pase rápidamente al estado de reenvío al levantarse el enlace. Spanning Tree sigue funcionando en el puerto. |
| [35](../../MAIN/SW2.txt#L35) | `spanning-tree bpduguard enable` | Hace que el puerto pase a `err-disabled` al recibir una BPDU. Se aplica al puerto seleccionado, incluidos los troncales de borde indicados en SW4. |
| [36](../../MAIN/SW2.txt#L36) | `exit` | Cierra el bloque `FastEthernet0/9 , FastEthernet0/17` y vuelve al modo de configuración global. |

## GigabitEthernet0/1

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [37](../../MAIN/SW2.txt#L37) | `interface GigabitEthernet0/1` | Abre el modo de configuración del puerto físico `GigabitEthernet0/1`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [38](../../MAIN/SW2.txt#L38) | `switchport mode trunk` | Fija el enlace en modo troncal de capa 2 y permite aplicar una lista de VLAN y una VLAN nativa. |
| [39](../../MAIN/SW2.txt#L39) | `switchport trunk native vlan 999` | Usa la VLAN 999 como nativa de la troncal. Con el comportamiento 802.1Q estándar, las tramas sin etiqueta de este enlace se asignan a esa VLAN. |
| [40](../../MAIN/SW2.txt#L40) | `switchport trunk allowed vlan 300,500,999` | Fija la lista de VLAN transportadas por la troncal en `300,500,999`. La lista debe corresponder con la configuración del otro extremo. |
| [41](../../MAIN/SW2.txt#L41) | `switchport nonegotiate` | Desactiva las tramas de negociación DTP. El modo se fija localmente y LACP conserva su propia negociación si se usa un EtherChannel. |
| [42](../../MAIN/SW2.txt#L42) | `ip dhcp snooping trust` | Acepta mensajes DHCP de servidor por la interfaz seleccionada. Se aplica a un enlace por donde pueden llegar respuestas legítimas. |
| [43](../../MAIN/SW2.txt#L43) | `ip arp inspection trust` | Exime a los paquetes ARP entrantes en esta interfaz de la validación dinámica de ARP. La confianza se configura por separado de DHCP snooping. |
| [44](../../MAIN/SW2.txt#L44) | `exit` | Cierra el bloque `GigabitEthernet0/1` y vuelve al modo de configuración global. |

## Puertos FastEthernet0/23 - 24

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [45](../../MAIN/SW2.txt#L45) | `interface range FastEthernet0/23 - 24` | Selecciona `FastEthernet0/23 - 24` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [46](../../MAIN/SW2.txt#L46) | `switchport mode trunk` | Fija el enlace en modo troncal de capa 2 y permite aplicar una lista de VLAN y una VLAN nativa. |
| [47](../../MAIN/SW2.txt#L47) | `switchport trunk native vlan 999` | Usa la VLAN 999 como nativa de la troncal. Con el comportamiento 802.1Q estándar, las tramas sin etiqueta de este enlace se asignan a esa VLAN. |
| [48](../../MAIN/SW2.txt#L48) | `switchport trunk allowed vlan 300,500,999` | Fija la lista de VLAN transportadas por la troncal en `300,500,999`. La lista debe corresponder con la configuración del otro extremo. |
| [49](../../MAIN/SW2.txt#L49) | `switchport nonegotiate` | Desactiva las tramas de negociación DTP. El modo se fija localmente y LACP conserva su propia negociación si se usa un EtherChannel. |
| [50](../../MAIN/SW2.txt#L50) | `ip dhcp snooping trust` | Acepta mensajes DHCP de servidor por la interfaz seleccionada. Se aplica a un enlace por donde pueden llegar respuestas legítimas. |
| [51](../../MAIN/SW2.txt#L51) | `ip arp inspection trust` | Exime a los paquetes ARP entrantes en esta interfaz de la validación dinámica de ARP. La confianza se configura por separado de DHCP snooping. |
| [52](../../MAIN/SW2.txt#L52) | `channel-group 1 mode active` | Añade los puertos seleccionados a `Port-channel1`. El modo `active` inicia la negociación LACP para agrupar los enlaces físicos. |
| [53](../../MAIN/SW2.txt#L53) | `exit` | Cierra el bloque `FastEthernet0/23 - 24` y vuelve al modo de configuración global. |

## Port-channel1

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [54](../../MAIN/SW2.txt#L54) | `interface Port-channel1` | Abre `Port-channel1`, la interfaz lógica del EtherChannel. En este bloque se configuran los parámetros de la troncal del conjunto. |
| [55](../../MAIN/SW2.txt#L55) | `switchport mode trunk` | Fija el enlace en modo troncal de capa 2 y permite aplicar una lista de VLAN y una VLAN nativa. |
| [56](../../MAIN/SW2.txt#L56) | `switchport trunk native vlan 999` | Usa la VLAN 999 como nativa de la troncal. Con el comportamiento 802.1Q estándar, las tramas sin etiqueta de este enlace se asignan a esa VLAN. |
| [57](../../MAIN/SW2.txt#L57) | `switchport trunk allowed vlan 300,500,999` | Fija la lista de VLAN transportadas por la troncal en `300,500,999`. La lista debe corresponder con la configuración del otro extremo. |
| [58](../../MAIN/SW2.txt#L58) | `switchport nonegotiate` | Desactiva las tramas de negociación DTP. El modo se fija localmente y LACP conserva su propia negociación si se usa un EtherChannel. |
| [59](../../MAIN/SW2.txt#L59) | `exit` | Cierra el bloque `Port-channel1` y vuelve al modo de configuración global. |

## Vlan999

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [60](../../MAIN/SW2.txt#L60) | `interface Vlan999` | Abre la interfaz virtual (SVI) de la VLAN 999 (Administración y nativa). Puede funcionar como puerta de enlace o como interfaz de gestión según el equipo. |
| [61](../../MAIN/SW2.txt#L61) | `ip address 5.36.75.117 255.255.255.248` | Asigna `5.36.75.117/29` como IP de gestión de SW2 en la VLAN 999. La máscara `255.255.255.248` define la parte de red y de host. |
| [62](../../MAIN/SW2.txt#L62) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [63](../../MAIN/SW2.txt#L63) | `exit` | Cierra el bloque `Vlan999` y vuelve al modo de configuración global. |

## Puerta de enlace de gestión

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [64](../../MAIN/SW2.txt#L64) | `ip default-gateway 5.36.75.113` | Establece `5.36.75.113` como puerta de enlace para el tráfico de gestión del switch de capa 2 hacia otras redes. |

## Puertos FastEthernet0/1 - 5 , FastEthernet0/7 - 8 , FastEthernet0/10 - 16 , FastEthernet0/18 - 19 , FastEthernet0/21 - 22

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [65](../../MAIN/SW2.txt#L65) | `interface range FastEthernet0/1 - 5 , FastEthernet0/7 - 8 , FastEthernet0/10 - 16 , FastEthernet0/18 - 19 , FastEthernet0/21 - 22` | Selecciona `FastEthernet0/1 - 5 , FastEthernet0/7 - 8 , FastEthernet0/10 - 16 , FastEthernet0/18 - 19 , FastEthernet0/21 - 22` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [66](../../MAIN/SW2.txt#L66) | `shutdown` | Deshabilita administrativamente el puerto o rango seleccionado para que los puertos sin uso queden fuera de servicio. |
| [67](../../MAIN/SW2.txt#L67) | `exit` | Cierra el bloque `FastEthernet0/1 - 5 , FastEthernet0/7 - 8 , FastEthernet0/10 - 16 , FastEthernet0/18 - 19 , FastEthernet0/21 - 22` y vuelve al modo de configuración global. |

## GigabitEthernet0/2

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [68](../../MAIN/SW2.txt#L68) | `interface GigabitEthernet0/2` | Abre el modo de configuración del puerto físico `GigabitEthernet0/2`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [69](../../MAIN/SW2.txt#L69) | `shutdown` | Deshabilita administrativamente el puerto o rango seleccionado para que los puertos sin uso queden fuera de servicio. |
| [70](../../MAIN/SW2.txt#L70) | `exit` | Cierra el bloque `GigabitEthernet0/2` y vuelve al modo de configuración global. |

## Guardado

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [71](../../MAIN/SW2.txt#L71) | `end` | Regresa directamente a EXEC privilegiado, incluso si hay un submodo de configuración abierto. |
| [72](../../MAIN/SW2.txt#L72) | `write memory` | Copia la configuración en ejecución al almacenamiento de inicio para conservarla después del reinicio. |

## Documentación de Cisco

- [Cisco · Configuración de EtherChannel y LACP](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_2_e/configuration/guide/b_1522e_2960_2960c_2960s_2960sf_2960p_cg/m_1522e_layer2_etherchanl_2960_2960s_cg.html)
- [Cisco · DHCP snooping en Catalyst](https://www.cisco.com/c/en/us/support/docs/ip/dynamic-host-configuration-protocol-dhcp-dhcpv6/217055-operate-and-troubleshoot-dhcp-snooping.html)
- [Cisco · Inspección dinámica de ARP](https://www.cisco.com/c/en/us/support/docs/switches/lan-switch-software/222274-troubleshoot-dynamic-arp-inspection-dai.html)
- [Cisco · PortFast y BPDU Guard](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swstpopt.html)
