# SW3 · Referencia de comandos

Switch de acceso de las VLAN internas conectado a SMC1 por Port-channel2.

[Índice de dispositivos](../../README.md) · [Configuración TXT](../../MAIN/SW3.txt) · [Procedimiento TXT](../procesos/SW3.txt)

Las filas siguen el orden del TXT. El número de línea lleva al comando correspondiente en el archivo.

La confianza para DHCP y ARP se limita a `Port-channel2` hacia SMC1. DHCP snooping protege las VLAN 2 a 6 y DAI valida ARP en las VLAN 3 a 6. La VLAN 2 tiene servidores con direcciones estáticas y requeriría sus asociaciones IP–MAC reales antes de habilitar DAI allí.

## Acceso e identificación

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [1](../../MAIN/SW3.txt#L1) | `enable` | Pasa del modo EXEC de usuario (`>`) a EXEC privilegiado (`#`), desde donde se puede configurar el equipo. |
| [2](../../MAIN/SW3.txt#L2) | `configure terminal` | Abre el modo de configuración global desde la consola. Los ajustes se aplican a la configuración en ejecución. |
| [3](../../MAIN/SW3.txt#L3) | `hostname SW3` | Asigna el nombre `SW3` al equipo y actualiza el nombre que aparece en la consola. |
| [4](../../MAIN/SW3.txt#L4) | `banner motd #ADVERTENCIA: Acceso solo autorizado. Luis Daniel Medrano Duran - 20260536#` | Define el aviso de acceso autorizado que IOS muestra al conectarse. Los dos caracteres `#` delimitan el mensaje. |

## VLAN 2 · Servidores

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [5](../../MAIN/SW3.txt#L5) | `vlan 2` | Crea o selecciona la VLAN 2 (Servidores), un dominio de difusión de capa 2. |
| [6](../../MAIN/SW3.txt#L6) | `name Servidores` | Guarda `Servidores` como nombre descriptivo de la VLAN 2. El número de VLAN identifica el tráfico en los enlaces. |
| [7](../../MAIN/SW3.txt#L7) | `exit` | Cierra el bloque `VLAN 2` y vuelve al modo de configuración global. |

## VLAN 3 · Empleados

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [8](../../MAIN/SW3.txt#L8) | `vlan 3` | Crea o selecciona la VLAN 3 (Empleados), un dominio de difusión de capa 2. |
| [9](../../MAIN/SW3.txt#L9) | `name Empleados` | Guarda `Empleados` como nombre descriptivo de la VLAN 3. El número de VLAN identifica el tráfico en los enlaces. |
| [10](../../MAIN/SW3.txt#L10) | `exit` | Cierra el bloque `VLAN 3` y vuelve al modo de configuración global. |

## VLAN 4 · Finanzas

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [11](../../MAIN/SW3.txt#L11) | `vlan 4` | Crea o selecciona la VLAN 4 (Finanzas), un dominio de difusión de capa 2. |
| [12](../../MAIN/SW3.txt#L12) | `name Finanzas` | Guarda `Finanzas` como nombre descriptivo de la VLAN 4. El número de VLAN identifica el tráfico en los enlaces. |
| [13](../../MAIN/SW3.txt#L13) | `exit` | Cierra el bloque `VLAN 4` y vuelve al modo de configuración global. |

## VLAN 5 · TI

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [14](../../MAIN/SW3.txt#L14) | `vlan 5` | Crea o selecciona la VLAN 5 (TI), un dominio de difusión de capa 2. |
| [15](../../MAIN/SW3.txt#L15) | `name TI` | Guarda `TI` como nombre descriptivo de la VLAN 5. El número de VLAN identifica el tráfico en los enlaces. |
| [16](../../MAIN/SW3.txt#L16) | `exit` | Cierra el bloque `VLAN 5` y vuelve al modo de configuración global. |

## VLAN 6 · Wi-Fi

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [17](../../MAIN/SW3.txt#L17) | `vlan 6` | Crea o selecciona la VLAN 6 (Wi-Fi), un dominio de difusión de capa 2. |
| [18](../../MAIN/SW3.txt#L18) | `name WIFI` | Guarda `WIFI` como nombre descriptivo de la VLAN 6. El número de VLAN identifica el tráfico en los enlaces. |
| [19](../../MAIN/SW3.txt#L19) | `exit` | Cierra el bloque `VLAN 6` y vuelve al modo de configuración global. |

## VLAN 7 · Nativa

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [20](../../MAIN/SW3.txt#L20) | `vlan 7` | Crea o selecciona la VLAN 7 (Nativa), un dominio de difusión de capa 2. |
| [21](../../MAIN/SW3.txt#L21) | `name Nativa` | Guarda `Nativa` como nombre descriptivo de la VLAN 7. El número de VLAN identifica el tráfico en los enlaces. |
| [22](../../MAIN/SW3.txt#L22) | `exit` | Cierra el bloque `VLAN 7` y vuelve al modo de configuración global. |

## Puertos FastEthernet0/1 - 3

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [23](../../MAIN/SW3.txt#L23) | `interface range FastEthernet0/1 - 3` | Selecciona `FastEthernet0/1 - 3` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [24](../../MAIN/SW3.txt#L24) | `switchport mode access` | Fija el puerto en modo de acceso de capa 2 para conectar equipos a una sola VLAN de datos. |
| [25](../../MAIN/SW3.txt#L25) | `switchport access vlan 2` | Asigna el puerto de acceso a la VLAN 2 (Servidores). Las tramas de datos sin etiqueta que llegan por el puerto pertenecen a esta VLAN. |
| [26](../../MAIN/SW3.txt#L26) | `switchport port-security` | Activa el control de direcciones MAC de origen en el puerto de acceso seleccionado. |
| [27](../../MAIN/SW3.txt#L27) | `switchport port-security maximum 2` | Limita a 2 el número de direcciones MAC seguras que se admiten en cada puerto seleccionado. |
| [28](../../MAIN/SW3.txt#L28) | `switchport port-security violation shutdown` | Pone el puerto en estado `err-disabled` cuando se produce una infracción de seguridad, como la llegada de una MAC nueva después de alcanzar el límite. |
| [29](../../MAIN/SW3.txt#L29) | `spanning-tree portfast` | Permite que un puerto de borde pase rápidamente al estado de reenvío al levantarse el enlace. Spanning Tree sigue funcionando en el puerto. |
| [30](../../MAIN/SW3.txt#L30) | `spanning-tree bpduguard enable` | Hace que el puerto pase a `err-disabled` al recibir una BPDU. Se aplica al puerto seleccionado, incluidos los troncales de borde indicados en SW4. |
| [31](../../MAIN/SW3.txt#L31) | `exit` | Cierra el bloque `FastEthernet0/1 - 3` y vuelve al modo de configuración global. |

## Puertos FastEthernet0/4 - 8

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [32](../../MAIN/SW3.txt#L32) | `interface range FastEthernet0/4 - 8` | Selecciona `FastEthernet0/4 - 8` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [33](../../MAIN/SW3.txt#L33) | `switchport mode access` | Fija el puerto en modo de acceso de capa 2 para conectar equipos a una sola VLAN de datos. |
| [34](../../MAIN/SW3.txt#L34) | `switchport access vlan 3` | Asigna el puerto de acceso a la VLAN 3 (Empleados). Las tramas de datos sin etiqueta que llegan por el puerto pertenecen a esta VLAN. |
| [35](../../MAIN/SW3.txt#L35) | `switchport port-security` | Activa el control de direcciones MAC de origen en el puerto de acceso seleccionado. |
| [36](../../MAIN/SW3.txt#L36) | `switchport port-security maximum 2` | Limita a 2 el número de direcciones MAC seguras que se admiten en cada puerto seleccionado. |
| [37](../../MAIN/SW3.txt#L37) | `switchport port-security violation shutdown` | Pone el puerto en estado `err-disabled` cuando se produce una infracción de seguridad, como la llegada de una MAC nueva después de alcanzar el límite. |
| [38](../../MAIN/SW3.txt#L38) | `spanning-tree portfast` | Permite que un puerto de borde pase rápidamente al estado de reenvío al levantarse el enlace. Spanning Tree sigue funcionando en el puerto. |
| [39](../../MAIN/SW3.txt#L39) | `spanning-tree bpduguard enable` | Hace que el puerto pase a `err-disabled` al recibir una BPDU. Se aplica al puerto seleccionado, incluidos los troncales de borde indicados en SW4. |
| [40](../../MAIN/SW3.txt#L40) | `exit` | Cierra el bloque `FastEthernet0/4 - 8` y vuelve al modo de configuración global. |

## Puertos FastEthernet0/9 - 11

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [41](../../MAIN/SW3.txt#L41) | `interface range FastEthernet0/9 - 11` | Selecciona `FastEthernet0/9 - 11` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [42](../../MAIN/SW3.txt#L42) | `switchport mode access` | Fija el puerto en modo de acceso de capa 2 para conectar equipos a una sola VLAN de datos. |
| [43](../../MAIN/SW3.txt#L43) | `switchport access vlan 4` | Asigna el puerto de acceso a la VLAN 4 (Finanzas). Las tramas de datos sin etiqueta que llegan por el puerto pertenecen a esta VLAN. |
| [44](../../MAIN/SW3.txt#L44) | `switchport port-security` | Activa el control de direcciones MAC de origen en el puerto de acceso seleccionado. |
| [45](../../MAIN/SW3.txt#L45) | `switchport port-security maximum 2` | Limita a 2 el número de direcciones MAC seguras que se admiten en cada puerto seleccionado. |
| [46](../../MAIN/SW3.txt#L46) | `switchport port-security violation shutdown` | Pone el puerto en estado `err-disabled` cuando se produce una infracción de seguridad, como la llegada de una MAC nueva después de alcanzar el límite. |
| [47](../../MAIN/SW3.txt#L47) | `spanning-tree portfast` | Permite que un puerto de borde pase rápidamente al estado de reenvío al levantarse el enlace. Spanning Tree sigue funcionando en el puerto. |
| [48](../../MAIN/SW3.txt#L48) | `spanning-tree bpduguard enable` | Hace que el puerto pase a `err-disabled` al recibir una BPDU. Se aplica al puerto seleccionado, incluidos los troncales de borde indicados en SW4. |
| [49](../../MAIN/SW3.txt#L49) | `exit` | Cierra el bloque `FastEthernet0/9 - 11` y vuelve al modo de configuración global. |

## Puertos FastEthernet0/12 - 13

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [50](../../MAIN/SW3.txt#L50) | `interface range FastEthernet0/12 - 13` | Selecciona `FastEthernet0/12 - 13` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [51](../../MAIN/SW3.txt#L51) | `switchport mode access` | Fija el puerto en modo de acceso de capa 2 para conectar equipos a una sola VLAN de datos. |
| [52](../../MAIN/SW3.txt#L52) | `switchport access vlan 5` | Asigna el puerto de acceso a la VLAN 5 (TI). Las tramas de datos sin etiqueta que llegan por el puerto pertenecen a esta VLAN. |
| [53](../../MAIN/SW3.txt#L53) | `switchport port-security` | Activa el control de direcciones MAC de origen en el puerto de acceso seleccionado. |
| [54](../../MAIN/SW3.txt#L54) | `switchport port-security maximum 2` | Limita a 2 el número de direcciones MAC seguras que se admiten en cada puerto seleccionado. |
| [55](../../MAIN/SW3.txt#L55) | `switchport port-security violation shutdown` | Pone el puerto en estado `err-disabled` cuando se produce una infracción de seguridad, como la llegada de una MAC nueva después de alcanzar el límite. |
| [56](../../MAIN/SW3.txt#L56) | `spanning-tree portfast` | Permite que un puerto de borde pase rápidamente al estado de reenvío al levantarse el enlace. Spanning Tree sigue funcionando en el puerto. |
| [57](../../MAIN/SW3.txt#L57) | `spanning-tree bpduguard enable` | Hace que el puerto pase a `err-disabled` al recibir una BPDU. Se aplica al puerto seleccionado, incluidos los troncales de borde indicados en SW4. |
| [58](../../MAIN/SW3.txt#L58) | `exit` | Cierra el bloque `FastEthernet0/12 - 13` y vuelve al modo de configuración global. |

## Puertos FastEthernet0/14 - 18

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [59](../../MAIN/SW3.txt#L59) | `interface range FastEthernet0/14 - 18` | Selecciona `FastEthernet0/14 - 18` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [60](../../MAIN/SW3.txt#L60) | `switchport mode access` | Fija el puerto en modo de acceso de capa 2 para conectar equipos a una sola VLAN de datos. |
| [61](../../MAIN/SW3.txt#L61) | `switchport access vlan 6` | Asigna el puerto de acceso a la VLAN 6 (Wi-Fi). Las tramas de datos sin etiqueta que llegan por el puerto pertenecen a esta VLAN. |
| [62](../../MAIN/SW3.txt#L62) | `switchport port-security` | Activa el control de direcciones MAC de origen en el puerto de acceso seleccionado. |
| [63](../../MAIN/SW3.txt#L63) | `switchport port-security maximum 2` | Limita a 2 el número de direcciones MAC seguras que se admiten en cada puerto seleccionado. |
| [64](../../MAIN/SW3.txt#L64) | `switchport port-security violation shutdown` | Pone el puerto en estado `err-disabled` cuando se produce una infracción de seguridad, como la llegada de una MAC nueva después de alcanzar el límite. |
| [65](../../MAIN/SW3.txt#L65) | `spanning-tree portfast` | Permite que un puerto de borde pase rápidamente al estado de reenvío al levantarse el enlace. Spanning Tree sigue funcionando en el puerto. |
| [66](../../MAIN/SW3.txt#L66) | `spanning-tree bpduguard enable` | Hace que el puerto pase a `err-disabled` al recibir una BPDU. Se aplica al puerto seleccionado, incluidos los troncales de borde indicados en SW4. |
| [67](../../MAIN/SW3.txt#L67) | `exit` | Cierra el bloque `FastEthernet0/14 - 18` y vuelve al modo de configuración global. |

## Puertos GigabitEthernet0/1 - 2

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [68](../../MAIN/SW3.txt#L68) | `interface range GigabitEthernet0/1 - 2` | Selecciona `GigabitEthernet0/1 - 2` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [69](../../MAIN/SW3.txt#L69) | `switchport mode trunk` | Fija el enlace en modo troncal de capa 2 y permite aplicar una lista de VLAN y una VLAN nativa. |
| [70](../../MAIN/SW3.txt#L70) | `switchport trunk native vlan 7` | Usa la VLAN 7 como nativa de la troncal. Con el comportamiento 802.1Q estándar, las tramas sin etiqueta de este enlace se asignan a esa VLAN. |
| [71](../../MAIN/SW3.txt#L71) | `switchport trunk allowed vlan 2-7` | Fija la lista de VLAN transportadas por la troncal en `2-7`. La lista debe corresponder con la configuración del otro extremo. |
| [72](../../MAIN/SW3.txt#L72) | `switchport nonegotiate` | Desactiva las tramas de negociación DTP. El modo se fija localmente y LACP conserva su propia negociación si se usa un EtherChannel. |
| [73](../../MAIN/SW3.txt#L73) | `channel-group 2 mode active` | Añade los puertos seleccionados a `Port-channel2`. El modo `active` inicia la negociación LACP para agrupar los enlaces físicos. |
| [74](../../MAIN/SW3.txt#L74) | `exit` | Cierra el bloque `GigabitEthernet0/1 - 2` y vuelve al modo de configuración global. |

## Port-channel2

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [75](../../MAIN/SW3.txt#L75) | `interface Port-channel2` | Abre `Port-channel2`, la interfaz lógica del EtherChannel. En este bloque se configuran los parámetros de la troncal del conjunto. |
| [76](../../MAIN/SW3.txt#L76) | `switchport mode trunk` | Fija el enlace en modo troncal de capa 2 y permite aplicar una lista de VLAN y una VLAN nativa. |
| [77](../../MAIN/SW3.txt#L77) | `switchport trunk native vlan 7` | Usa la VLAN 7 como nativa de la troncal. Con el comportamiento 802.1Q estándar, las tramas sin etiqueta de este enlace se asignan a esa VLAN. |
| [78](../../MAIN/SW3.txt#L78) | `switchport trunk allowed vlan 2-7` | Fija la lista de VLAN transportadas por la troncal en `2-7`. La lista debe corresponder con la configuración del otro extremo. |
| [79](../../MAIN/SW3.txt#L79) | `switchport nonegotiate` | Desactiva las tramas de negociación DTP. El modo se fija localmente y LACP conserva su propia negociación si se usa un EtherChannel. |
| [80](../../MAIN/SW3.txt#L80) | `ip dhcp snooping trust` | Acepta mensajes DHCP de servidor por la interfaz seleccionada. Se aplica a un enlace por donde pueden llegar respuestas legítimas. |
| [81](../../MAIN/SW3.txt#L81) | `ip arp inspection trust` | Exime a los paquetes ARP entrantes en esta interfaz de la validación dinámica de ARP. La confianza se configura por separado de DHCP snooping. |
| [82](../../MAIN/SW3.txt#L82) | `exit` | Cierra el bloque `Port-channel2` y vuelve al modo de configuración global. |

## Ajustes globales del switch

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [83](../../MAIN/SW3.txt#L83) | `ip dhcp snooping` | Habilita DHCP snooping de forma global. En las VLAN indicadas por separado, filtra mensajes de servidor recibidos por puertos no confiables y registra asociaciones de clientes. |
| [84](../../MAIN/SW3.txt#L84) | `ip dhcp snooping vlan 2-6` | Aplica DHCP snooping a las VLAN `2-6`. Cada coma separa VLAN y cada guion expresa un rango inclusivo. |
| [85](../../MAIN/SW3.txt#L85) | `no ip dhcp snooping information option` | Deshabilita la inserción de Option 82 por DHCP snooping. El filtrado y el registro de asociaciones DHCP siguen activos en las VLAN habilitadas. |
| [86](../../MAIN/SW3.txt#L86) | `ip arp inspection vlan 3-6` | Activa DAI para las VLAN `3-6`. En puertos no confiables verifica los mensajes ARP contra asociaciones válidas de IP y MAC, normalmente aprendidas por DHCP snooping. |

## Vlan5

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [87](../../MAIN/SW3.txt#L87) | `interface Vlan5` | Abre la interfaz virtual (SVI) de la VLAN 5 (TI). Puede funcionar como puerta de enlace o como interfaz de gestión según el equipo. |
| [88](../../MAIN/SW3.txt#L88) | `ip address 5.36.75.93 255.255.255.224` | Asigna `5.36.75.93/27` como IP de gestión de SW3 en la VLAN 5. La máscara `255.255.255.224` define la parte de red y de host. |
| [89](../../MAIN/SW3.txt#L89) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [90](../../MAIN/SW3.txt#L90) | `exit` | Cierra el bloque `Vlan5` y vuelve al modo de configuración global. |

## Puerta de enlace de gestión

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [91](../../MAIN/SW3.txt#L91) | `ip default-gateway 5.36.75.65` | Establece `5.36.75.65` como puerta de enlace para el tráfico de gestión del switch de capa 2 hacia otras redes. |

## Puertos FastEthernet0/19 - 24

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [92](../../MAIN/SW3.txt#L92) | `interface range FastEthernet0/19 - 24` | Selecciona `FastEthernet0/19 - 24` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [93](../../MAIN/SW3.txt#L93) | `shutdown` | Deshabilita administrativamente el puerto o rango seleccionado para que los puertos sin uso queden fuera de servicio. |
| [94](../../MAIN/SW3.txt#L94) | `exit` | Cierra el bloque `FastEthernet0/19 - 24` y vuelve al modo de configuración global. |

## Guardado

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [95](../../MAIN/SW3.txt#L95) | `end` | Regresa directamente a EXEC privilegiado, incluso si hay un submodo de configuración abierto. |
| [96](../../MAIN/SW3.txt#L96) | `write memory` | Copia la configuración en ejecución al almacenamiento de inicio para conservarla después del reinicio. |

## Documentación de Cisco

- [Cisco · Configuración de EtherChannel y LACP](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_2_e/configuration/guide/b_1522e_2960_2960c_2960s_2960sf_2960p_cg/m_1522e_layer2_etherchanl_2960_2960s_cg.html)
- [Cisco · DHCP snooping en Catalyst](https://www.cisco.com/c/en/us/support/docs/ip/dynamic-host-configuration-protocol-dhcp-dhcpv6/217055-operate-and-troubleshoot-dhcp-snooping.html)
- [Cisco · Inspección dinámica de ARP](https://www.cisco.com/c/en/us/support/docs/switches/lan-switch-software/222274-troubleshoot-dynamic-arp-inspection-dai.html)
- [Cisco · PortFast y BPDU Guard](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swstpopt.html)
