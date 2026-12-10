# SMC1 · Referencia de comandos

Switch multicapa con enrutamiento entre las VLAN internas, relay DHCP y gestión por SSH.

[Índice de dispositivos](../../README.md) · [Configuración TXT](../../MAIN/SMC1.txt) · [Procedimiento TXT](../procesos/SMC1.txt)

Las filas siguen el orden del TXT. El número de línea lleva al comando correspondiente en el archivo.

Completa las dos claves SSH en una copia local del TXT. Las SVI de las VLAN 3 a 6 reenvían solicitudes DHCP a R3-DHCP y prestan servicio como puertas de enlace. La SVI de la VLAN 2 conecta la red de servidores, donde se ubica el DNS anunciado por DHCP.

## Acceso e identificación

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [1](../../MAIN/SMC1.txt#L1) | `enable` | Pasa del modo EXEC de usuario (`>`) a EXEC privilegiado (`#`), desde donde se puede configurar el equipo. |
| [2](../../MAIN/SMC1.txt#L2) | `configure terminal` | Abre el modo de configuración global desde la consola. Los ajustes se aplican a la configuración en ejecución. |
| [3](../../MAIN/SMC1.txt#L3) | `hostname SMC1` | Asigna el nombre `SMC1` al equipo y actualiza el nombre que aparece en la consola. |
| [4](../../MAIN/SMC1.txt#L4) | `banner motd #ADVERTENCIA: Acceso solo autorizado. Luis Daniel Medrano Duran - 20260536#` | Define el aviso de acceso autorizado que IOS muestra al conectarse. Los dos caracteres `#` delimitan el mensaje. |

## VLAN 2 · Servidores

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [5](../../MAIN/SMC1.txt#L5) | `vlan 2` | Crea o selecciona la VLAN 2 (Servidores), un dominio de difusión de capa 2. |
| [6](../../MAIN/SMC1.txt#L6) | `name Servidores` | Guarda `Servidores` como nombre descriptivo de la VLAN 2. El número de VLAN identifica el tráfico en los enlaces. |
| [7](../../MAIN/SMC1.txt#L7) | `exit` | Cierra el bloque `VLAN 2` y vuelve al modo de configuración global. |

## VLAN 3 · Empleados

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [8](../../MAIN/SMC1.txt#L8) | `vlan 3` | Crea o selecciona la VLAN 3 (Empleados), un dominio de difusión de capa 2. |
| [9](../../MAIN/SMC1.txt#L9) | `name Empleados` | Guarda `Empleados` como nombre descriptivo de la VLAN 3. El número de VLAN identifica el tráfico en los enlaces. |
| [10](../../MAIN/SMC1.txt#L10) | `exit` | Cierra el bloque `VLAN 3` y vuelve al modo de configuración global. |

## VLAN 4 · Finanzas

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [11](../../MAIN/SMC1.txt#L11) | `vlan 4` | Crea o selecciona la VLAN 4 (Finanzas), un dominio de difusión de capa 2. |
| [12](../../MAIN/SMC1.txt#L12) | `name Finanzas` | Guarda `Finanzas` como nombre descriptivo de la VLAN 4. El número de VLAN identifica el tráfico en los enlaces. |
| [13](../../MAIN/SMC1.txt#L13) | `exit` | Cierra el bloque `VLAN 4` y vuelve al modo de configuración global. |

## VLAN 5 · TI

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [14](../../MAIN/SMC1.txt#L14) | `vlan 5` | Crea o selecciona la VLAN 5 (TI), un dominio de difusión de capa 2. |
| [15](../../MAIN/SMC1.txt#L15) | `name TI` | Guarda `TI` como nombre descriptivo de la VLAN 5. El número de VLAN identifica el tráfico en los enlaces. |
| [16](../../MAIN/SMC1.txt#L16) | `exit` | Cierra el bloque `VLAN 5` y vuelve al modo de configuración global. |

## VLAN 6 · Wi-Fi

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [17](../../MAIN/SMC1.txt#L17) | `vlan 6` | Crea o selecciona la VLAN 6 (Wi-Fi), un dominio de difusión de capa 2. |
| [18](../../MAIN/SMC1.txt#L18) | `name WIFI` | Guarda `WIFI` como nombre descriptivo de la VLAN 6. El número de VLAN identifica el tráfico en los enlaces. |
| [19](../../MAIN/SMC1.txt#L19) | `exit` | Cierra el bloque `VLAN 6` y vuelve al modo de configuración global. |

## VLAN 7 · Nativa

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [20](../../MAIN/SMC1.txt#L20) | `vlan 7` | Crea o selecciona la VLAN 7 (Nativa), un dominio de difusión de capa 2. |
| [21](../../MAIN/SMC1.txt#L21) | `name Nativa` | Guarda `Nativa` como nombre descriptivo de la VLAN 7. El número de VLAN identifica el tráfico en los enlaces. |
| [22](../../MAIN/SMC1.txt#L22) | `exit` | Cierra el bloque `VLAN 7` y vuelve al modo de configuración global. |

## Administración por SSH

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [23](../../MAIN/SMC1.txt#L23) | `ip domain-name itla.local` | Configura el dominio IOS `itla.local`. Junto con el nombre del equipo se usa al generar las claves RSA para SSH. |
| [24](../../MAIN/SMC1.txt#L24) | `username Admin secret CLAVE_LOCAL_ADMIN` | Crea la cuenta local `Admin` y define su secreto de autenticación. Sustituye `CLAVE_LOCAL_ADMIN` por la clave en una copia local antes de aplicar el bloque. |
| [25](../../MAIN/SMC1.txt#L25) | `username 20260536 secret CLAVE_LOCAL_20260536` | Crea la cuenta local `20260536` y define su secreto de autenticación. Sustituye `CLAVE_LOCAL_20260536` por la clave en una copia local antes de aplicar el bloque. |
| [26](../../MAIN/SMC1.txt#L26) | `crypto key generate rsa general-keys modulus 1024` | Genera el par de claves RSA de uso general con módulo de 1024 bits según el TXT. El servidor lo utiliza para establecer conexiones SSH. |
| [27](../../MAIN/SMC1.txt#L27) | `ip ssh version 2` | Selecciona la versión 2 del protocolo para el acceso SSH al equipo. |
| [28](../../MAIN/SMC1.txt#L28) | `line vty 0 4` | Selecciona las líneas virtuales 0 a 4, inclusive, y abre el submodo de autenticación y transporte remoto. |
| [29](../../MAIN/SMC1.txt#L29) | `login local` | Autentica los accesos a las VTY con los usuarios locales creados mediante `username`. |
| [30](../../MAIN/SMC1.txt#L30) | `transport input ssh` | Limita los protocolos entrantes de estas VTY a SSH para que la sesión remota se establezca cifrada. |
| [31](../../MAIN/SMC1.txt#L31) | `exit` | Cierra el bloque `VTY 0–4` y vuelve al modo de configuración global. |

## Ajustes globales del switch

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [32](../../MAIN/SMC1.txt#L32) | `ip routing` | Habilita el enrutamiento IPv4 en el switch multicapa para comunicar sus SVI con otras redes a través del puerto enrutado. |
| [33](../../MAIN/SMC1.txt#L33) | `ip dhcp snooping` | Habilita DHCP snooping de forma global. En las VLAN indicadas por separado, filtra mensajes de servidor recibidos por puertos no confiables y registra asociaciones de clientes. |
| [34](../../MAIN/SMC1.txt#L34) | `ip dhcp snooping vlan 2-6` | Aplica DHCP snooping a las VLAN `2-6`. Cada coma separa VLAN y cada guion expresa un rango inclusivo. |
| [35](../../MAIN/SMC1.txt#L35) | `no ip dhcp snooping information option` | Deshabilita la inserción de Option 82 por DHCP snooping. El filtrado y el registro de asociaciones DHCP siguen activos en las VLAN habilitadas. |
| [36](../../MAIN/SMC1.txt#L36) | `ip arp inspection vlan 3-6` | Activa DAI para las VLAN `3-6`. En puertos no confiables verifica los mensajes ARP contra asociaciones válidas de IP y MAC, normalmente aprendidas por DHCP snooping. |

## GigabitEthernet1/1/1

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [37](../../MAIN/SMC1.txt#L37) | `interface GigabitEthernet1/1/1` | Abre el modo de configuración del puerto físico `GigabitEthernet1/1/1`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [38](../../MAIN/SMC1.txt#L38) | `no switchport` | Convierte el puerto físico en una interfaz de capa 3 para asignarle una dirección IPv4 y enrutar por él. |
| [39](../../MAIN/SMC1.txt#L39) | `ip address 5.36.75.98 255.255.255.252` | Asigna `5.36.75.98/30` como extremo de SMC1 hacia R3-DHCP. La máscara `255.255.255.252` define la parte de red y de host. |
| [40](../../MAIN/SMC1.txt#L40) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [41](../../MAIN/SMC1.txt#L41) | `exit` | Cierra el bloque `GigabitEthernet1/1/1` y vuelve al modo de configuración global. |

## Puertos GigabitEthernet1/0/22 - 23

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [42](../../MAIN/SMC1.txt#L42) | `interface range GigabitEthernet1/0/22 - 23` | Selecciona `GigabitEthernet1/0/22 - 23` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [43](../../MAIN/SMC1.txt#L43) | `switchport mode trunk` | Fija el enlace en modo troncal de capa 2 y permite aplicar una lista de VLAN y una VLAN nativa. |
| [44](../../MAIN/SMC1.txt#L44) | `switchport trunk native vlan 7` | Usa la VLAN 7 como nativa de la troncal. Con el comportamiento 802.1Q estándar, las tramas sin etiqueta de este enlace se asignan a esa VLAN. |
| [45](../../MAIN/SMC1.txt#L45) | `switchport trunk allowed vlan 2-7` | Fija la lista de VLAN transportadas por la troncal en `2-7`. La lista debe corresponder con la configuración del otro extremo. |
| [46](../../MAIN/SMC1.txt#L46) | `switchport nonegotiate` | Desactiva las tramas de negociación DTP. El modo se fija localmente y LACP conserva su propia negociación si se usa un EtherChannel. |
| [47](../../MAIN/SMC1.txt#L47) | `ip dhcp snooping trust` | Acepta mensajes DHCP de servidor por la interfaz seleccionada. Se aplica a un enlace por donde pueden llegar respuestas legítimas. |
| [48](../../MAIN/SMC1.txt#L48) | `ip arp inspection trust` | Exime a los paquetes ARP entrantes en esta interfaz de la validación dinámica de ARP. La confianza se configura por separado de DHCP snooping. |
| [49](../../MAIN/SMC1.txt#L49) | `channel-group 2 mode active` | Añade los puertos seleccionados a `Port-channel2`. El modo `active` inicia la negociación LACP para agrupar los enlaces físicos. |
| [50](../../MAIN/SMC1.txt#L50) | `exit` | Cierra el bloque `GigabitEthernet1/0/22 - 23` y vuelve al modo de configuración global. |

## Port-channel2

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [51](../../MAIN/SMC1.txt#L51) | `interface Port-channel2` | Abre `Port-channel2`, la interfaz lógica del EtherChannel. En este bloque se configuran los parámetros de la troncal del conjunto. |
| [52](../../MAIN/SMC1.txt#L52) | `switchport mode trunk` | Fija el enlace en modo troncal de capa 2 y permite aplicar una lista de VLAN y una VLAN nativa. |
| [53](../../MAIN/SMC1.txt#L53) | `switchport trunk native vlan 7` | Usa la VLAN 7 como nativa de la troncal. Con el comportamiento 802.1Q estándar, las tramas sin etiqueta de este enlace se asignan a esa VLAN. |
| [54](../../MAIN/SMC1.txt#L54) | `switchport trunk allowed vlan 2-7` | Fija la lista de VLAN transportadas por la troncal en `2-7`. La lista debe corresponder con la configuración del otro extremo. |
| [55](../../MAIN/SMC1.txt#L55) | `switchport nonegotiate` | Desactiva las tramas de negociación DTP. El modo se fija localmente y LACP conserva su propia negociación si se usa un EtherChannel. |
| [56](../../MAIN/SMC1.txt#L56) | `exit` | Cierra el bloque `Port-channel2` y vuelve al modo de configuración global. |

## GigabitEthernet1/0/24

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [57](../../MAIN/SMC1.txt#L57) | `interface GigabitEthernet1/0/24` | Abre el modo de configuración del puerto físico `GigabitEthernet1/0/24`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [58](../../MAIN/SMC1.txt#L58) | `switchport mode trunk` | Fija el enlace en modo troncal de capa 2 y permite aplicar una lista de VLAN y una VLAN nativa. |
| [59](../../MAIN/SMC1.txt#L59) | `switchport trunk native vlan 7` | Usa la VLAN 7 como nativa de la troncal. Con el comportamiento 802.1Q estándar, las tramas sin etiqueta de este enlace se asignan a esa VLAN. |
| [60](../../MAIN/SMC1.txt#L60) | `switchport trunk allowed vlan 5-7` | Fija la lista de VLAN transportadas por la troncal en `5-7`. La lista debe corresponder con la configuración del otro extremo. |
| [61](../../MAIN/SMC1.txt#L61) | `switchport nonegotiate` | Desactiva las tramas de negociación DTP. El modo se fija localmente y LACP conserva su propia negociación si se usa un EtherChannel. |
| [62](../../MAIN/SMC1.txt#L62) | `ip dhcp snooping trust` | Acepta mensajes DHCP de servidor por la interfaz seleccionada. Se aplica a un enlace por donde pueden llegar respuestas legítimas. |
| [63](../../MAIN/SMC1.txt#L63) | `ip arp inspection trust` | Exime a los paquetes ARP entrantes en esta interfaz de la validación dinámica de ARP. La confianza se configura por separado de DHCP snooping. |
| [64](../../MAIN/SMC1.txt#L64) | `exit` | Cierra el bloque `GigabitEthernet1/0/24` y vuelve al modo de configuración global. |

## Vlan2

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [65](../../MAIN/SMC1.txt#L65) | `interface Vlan2` | Abre la interfaz virtual (SVI) de la VLAN 2 (Servidores). Puede funcionar como puerta de enlace o como interfaz de gestión según el equipo. |
| [66](../../MAIN/SMC1.txt#L66) | `ip address 5.36.74.129 255.255.255.128` | Asigna `5.36.74.129/25` como puerta de enlace de Servidores. La máscara `255.255.255.128` define la parte de red y de host. |
| [67](../../MAIN/SMC1.txt#L67) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [68](../../MAIN/SMC1.txt#L68) | `exit` | Cierra el bloque `Vlan2` y vuelve al modo de configuración global. |

## Vlan3

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [69](../../MAIN/SMC1.txt#L69) | `interface Vlan3` | Abre la interfaz virtual (SVI) de la VLAN 3 (Empleados). Puede funcionar como puerta de enlace o como interfaz de gestión según el equipo. |
| [70](../../MAIN/SMC1.txt#L70) | `ip address 5.36.74.1 255.255.255.128` | Asigna `5.36.74.1/25` como puerta de enlace de Empleados. La máscara `255.255.255.128` define la parte de red y de host. |
| [71](../../MAIN/SMC1.txt#L71) | `ip helper-address 5.36.75.97` | Reenvía como unicast a R3-DHCP (`5.36.75.97`) las solicitudes DHCP recibidas por difusión en `Vlan3`. El relay aporta su dirección de interfaz para que el servidor seleccione el pool. |
| [72](../../MAIN/SMC1.txt#L72) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [73](../../MAIN/SMC1.txt#L73) | `exit` | Cierra el bloque `Vlan3` y vuelve al modo de configuración global. |

## Vlan4

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [74](../../MAIN/SMC1.txt#L74) | `interface Vlan4` | Abre la interfaz virtual (SVI) de la VLAN 4 (Finanzas). Puede funcionar como puerta de enlace o como interfaz de gestión según el equipo. |
| [75](../../MAIN/SMC1.txt#L75) | `ip address 5.36.75.1 255.255.255.224` | Asigna `5.36.75.1/27` como puerta de enlace de Finanzas. La máscara `255.255.255.224` define la parte de red y de host. |
| [76](../../MAIN/SMC1.txt#L76) | `ip helper-address 5.36.75.97` | Reenvía como unicast a R3-DHCP (`5.36.75.97`) las solicitudes DHCP recibidas por difusión en `Vlan4`. El relay aporta su dirección de interfaz para que el servidor seleccione el pool. |
| [77](../../MAIN/SMC1.txt#L77) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [78](../../MAIN/SMC1.txt#L78) | `exit` | Cierra el bloque `Vlan4` y vuelve al modo de configuración global. |

## Vlan5

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [79](../../MAIN/SMC1.txt#L79) | `interface Vlan5` | Abre la interfaz virtual (SVI) de la VLAN 5 (TI). Puede funcionar como puerta de enlace o como interfaz de gestión según el equipo. |
| [80](../../MAIN/SMC1.txt#L80) | `ip address 5.36.75.65 255.255.255.224` | Asigna `5.36.75.65/27` como puerta de enlace de TI. La máscara `255.255.255.224` define la parte de red y de host. |
| [81](../../MAIN/SMC1.txt#L81) | `ip helper-address 5.36.75.97` | Reenvía como unicast a R3-DHCP (`5.36.75.97`) las solicitudes DHCP recibidas por difusión en `Vlan5`. El relay aporta su dirección de interfaz para que el servidor seleccione el pool. |
| [82](../../MAIN/SMC1.txt#L82) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [83](../../MAIN/SMC1.txt#L83) | `exit` | Cierra el bloque `Vlan5` y vuelve al modo de configuración global. |

## Vlan6

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [84](../../MAIN/SMC1.txt#L84) | `interface Vlan6` | Abre la interfaz virtual (SVI) de la VLAN 6 (Wi-Fi). Puede funcionar como puerta de enlace o como interfaz de gestión según el equipo. |
| [85](../../MAIN/SMC1.txt#L85) | `ip address 5.36.72.1 255.255.254.0` | Asigna `5.36.72.1/23` como puerta de enlace de Wi-Fi. La máscara `255.255.254.0` define la parte de red y de host. |
| [86](../../MAIN/SMC1.txt#L86) | `ip helper-address 5.36.75.97` | Reenvía como unicast a R3-DHCP (`5.36.75.97`) las solicitudes DHCP recibidas por difusión en `Vlan6`. El relay aporta su dirección de interfaz para que el servidor seleccione el pool. |
| [87](../../MAIN/SMC1.txt#L87) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [88](../../MAIN/SMC1.txt#L88) | `exit` | Cierra el bloque `Vlan6` y vuelve al modo de configuración global. |

## Enrutamiento estático

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [89](../../MAIN/SMC1.txt#L89) | `ip route 0.0.0.0 0.0.0.0 5.36.75.97` | Instala la ruta por defecto IPv4 (`0.0.0.0/0`) vía `5.36.75.97` (R3-DHCP). Se utiliza cuando no hay una ruta más específica y el siguiente salto es resoluble. |

## Puertos GigabitEthernet1/0/1 - 21

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [90](../../MAIN/SMC1.txt#L90) | `interface range GigabitEthernet1/0/1 - 21` | Selecciona `GigabitEthernet1/0/1 - 21` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [91](../../MAIN/SMC1.txt#L91) | `shutdown` | Deshabilita administrativamente el puerto o rango seleccionado para que los puertos sin uso queden fuera de servicio. |
| [92](../../MAIN/SMC1.txt#L92) | `exit` | Cierra el bloque `GigabitEthernet1/0/1 - 21` y vuelve al modo de configuración global. |

## Puertos GigabitEthernet1/1/2 - 4

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [93](../../MAIN/SMC1.txt#L93) | `interface range GigabitEthernet1/1/2 - 4` | Selecciona `GigabitEthernet1/1/2 - 4` para aplicar los comandos del bloque a todos esos puertos. Las comas separan selecciones y los guiones indican rangos. |
| [94](../../MAIN/SMC1.txt#L94) | `shutdown` | Deshabilita administrativamente el puerto o rango seleccionado para que los puertos sin uso queden fuera de servicio. |
| [95](../../MAIN/SMC1.txt#L95) | `exit` | Cierra el bloque `GigabitEthernet1/1/2 - 4` y vuelve al modo de configuración global. |

## Guardado

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [96](../../MAIN/SMC1.txt#L96) | `end` | Regresa directamente a EXEC privilegiado, incluso si hay un submodo de configuración abierto. |
| [97](../../MAIN/SMC1.txt#L97) | `write memory` | Copia la configuración en ejecución al almacenamiento de inicio para conservarla después del reinicio. |

## Documentación de Cisco

- [Cisco · Agente de relay DHCP](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr/configuration/xe-2/dhcp-relay-agent-xe.html)
- [Cisco · Configuración de SSH en IOS](https://www.cisco.com/c/en/us/support/docs/security-vpn/secure-shell-ssh/4145-ssh.html)
- [Cisco · Configuración de EtherChannel y LACP](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_2_e/configuration/guide/b_1522e_2960_2960c_2960s_2960sf_2960p_cg/m_1522e_layer2_etherchanl_2960_2960s_cg.html)
- [Cisco · DHCP snooping en Catalyst](https://www.cisco.com/c/en/us/support/docs/ip/dynamic-host-configuration-protocol-dhcp-dhcpv6/217055-operate-and-troubleshoot-dhcp-snooping.html)
- [Cisco · Inspección dinámica de ARP](https://www.cisco.com/c/en/us/support/docs/switches/lan-switch-software/222274-troubleshoot-dynamic-arp-inspection-dai.html)
